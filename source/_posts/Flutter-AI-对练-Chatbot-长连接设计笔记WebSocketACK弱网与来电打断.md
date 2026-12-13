---
title: Flutter AI 对练 Chatbot 长连接设计笔记：WebSocket、ACK、弱网与来电打断
date: 2026-12-13
tags: [Flutter, WebSocket, Protobuf, LiveKit, 弱网, 音频]
---

> 一份可以反复查的笔记：先看「速查」，需要细节再跳到对应章节。

## 目录

- [0. 速查（TL;DR）](#0-速查tldr)
- [1. 整体架构](#1-整体架构)
- [2. WebSocket 链路](#2-websocket-链路)
  - [2.1 建连流程](#21-建连流程)
  - [2.2 协议格式](#22-协议格式)
  - [2.3 心跳与断开](#23-心跳与断开)
  - [2.4 发送队列与 ACK](#24-发送队列与-ack)
  - [2.5 断线恢复](#25-断线恢复)
- [3. 实时对练：LiveKit 链路](#3-实时对练livekit-链路)
- [4. FAQ](#4-faq)
- [5. 踩坑记录](#5-踩坑记录)
- [6. Checklist：自己实现一个可靠长连接](#6-checklist自己实现一个可靠长连接)

---

## 0. 速查（TL;DR）

| 问题 | 一句话结论 |
|---|---|
| 用了什么库？ | `web_socket_channel`（`dart:io` 实现），**不走** iOS 原生的 URLSession / SocketRocket |
| 数据格式？ | Protobuf 封包；上行 body 用 Protobuf，下行 body 用 JSON |
| 推荐格式？ | 音频用二进制，控制消息用 JSON，外层统一 Protobuf 封包，避免上下行两套 schema |
| seq / ack 必须吗？ | 协议不要求；做断线重连时必须要**请求 id + 下行游标 + 服务端幂等** |
| 弱网怎么办？ | 断连、ACK 超时、发送失败分开处理；指数退避 + 抖动 + 监听网络变化；超过上限交给用户 |
| 来电打断？ | 监听 `audio_session` 打断事件；客户端暂停并**尽力**通知服务端；服务端靠心跳兜底 |

**关键参数（当前实现）**

| 参数 | 值 | 备注 |
|---|---|---|
| 心跳间隔 | 30s | 协议层 ping 帧 + 应用层 `ping` 消息 |
| 接收超时 | 60s | 60s 没收到任何消息即判定链路失效（建议 45s） |
| 普通消息 ACK 超时 | 30s | |
| 语音分片 ACK 超时 | 7s，重试 3 次 | sid 超时后丢弃后续分片 |
| 单次重连上限 | 90s | |
| 重连重试 | 5 次，3/6/9/12/15s | 线性退避，建议改为指数 + 抖动 |

---

## 1. 整体架构

| 模式 | 交互 | 长连接 |
|---|---|---|
| 普通模式 | 文字 / 语音一问一答 | WebSocket（Protobuf 封包 + JSON 载荷） |
| 实时对练 | 全双工语音对话 | HTTP 拿 token → LiveKit（WebRTC 音频 + data channel） |
| TTS 播报 | AI 回复的语音 | 独立的 **SSE** 流，边收边播，不占 WebSocket |

普通模式分层：

```
PracticeViewModel        业务编排：初始化、重连、恢复会话
 ├─ ChatRequestService   发送：构造请求 → 放进发送队列
 │   └─ SendQueue        串行发送 + ACK + 超时重试
 ├─ AppWebSocket         通用连接层（封装 web_socket_channel）
 ├─ PushResponseParser   按 path 分发服务端推送
 └─ ReceiveQueue         收到的卡片串行处理（如等 TTS 播完再处理下一张）
```

一轮对话的时序：

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant T as TTS(SSE)
    C->>S: 建连（握手头带鉴权）
    C->>S: ping
    S-->>C: ping 回包（判定连接成功）
    C->>S: chat/scene_start
    S-->>C: push/ack
    S-->>C: push/cards（开场白）
    C->>T: 拉取语音流
    T-->>C: 音频分片（边收边播）
    C->>S: chat/voice（seq=0..n, fin）
    S-->>C: push/ack（逐片）
    S-->>C: push/text_stream（流式文字）
    S-->>C: push/cards（AI 回复）
```

---

## 2. WebSocket 链路

### 2.1 建连流程

1. **选地址**：按部署区域选择 `wss://<host>/<path>`；开发环境从 API host 中解析站点名拼接。
2. **鉴权放握手头**：原生侧下发的公共请求头（token、设备 id 等）URL 编码后放进 headers。
3. **代理**：配置了代理时，自建 `HttpClient` 并设置 `findProxy`，传给 `IOWebSocketChannel.connect(customClient:)`。
4. **以业务回包判定成功**：建连后立即发应用层 `ping`，**收到第一条回包才算连上**，而不是握手完成就算。
5. 连上后发送 `scene_start`，服务端推送开场白。

```dart
final completer = Completer<bool>();
_ws = AppWebSocket(
  uri,
  headers: headers,
  pingInterval: const Duration(seconds: 30),
  receiveMessageTimeout: const Duration(seconds: 60),
  onResponse: (resp, payload) {
    if (!completer.isCompleted) completer.complete(true);
    _parser.parse(resp, payload);
  },
  onGetPingMessage: (_) {
    if (!completer.isCompleted) completer.complete(true);
  },
  onError: (e) {
    if (!completer.isCompleted) completer.completeError(e);
  },
  onDone: (info) { if (info.shouldReconnect) _recoverPractice(); },
  onReceivedMessageTimeout: _recoverPractice,
);
_ws.initSocket();
return completer.future;
```

### 2.2 协议格式

```protobuf
message Request  { string sid = 1; string path = 2; map<string,string> header = 3; bytes body = 4; }
message Response { string sid = 1; string path = 2; int32 status_code = 3; bytes body = 4; }
```

| 方向 | path | 说明 |
|---|---|---|
| 上行 | `chat/scene_start` | 开始 / 恢复场景（可带 practiceId、maxMsgId） |
| 上行 | `chat/text` | 发送文字 |
| 上行 | `chat/voice` | 语音分片（PCM 16kHz，sid + seq + fin） |
| 上行 | `chat/radio_choose` / `chat/revise_choose` | 选项、纠正选择 |
| 下行 | `push/ack` | 送达确认 |
| 下行 | `push/cards` | 消息卡片（AI 回复、开场白） |
| 下行 | `push/text_stream` | 流式文字 |
| 下行 | `push/status` | 会话状态（含 practiceId） |
| 下行 | `push/evaluation` | 评价结果 |
| 双向 | `ping` | 应用层心跳 |

### 2.3 心跳与断开

- 每次心跳检查「最后收到消息的时间」，超过接收超时即触发恢复。
- `onDone` 按 close code 决定是否重连：

| close code | 含义 | 是否重连 |
|---|---|---|
| 1000 / 0 | 正常关闭 | 否 |
| 1001 | 对端离开（弱网常见） | 是 |
| 1002 | 协议错误 | 是 |
| 1005 / 1006 | 无状态码 / 异常关闭 | 是 |
| 1011 | 服务端内部错误 | 是 |
| 1003 / 1007 / 1008 / 1009 / 1010 / 1015 | 数据、策略、扩展、TLS 问题 | 否（需排查） |
| 其他 | 未知 | 是 |

### 2.4 发送队列与 ACK

- 每条消息生成 `ackId = path_sid_seq`，放入**串行队列**；收到 `push/ack` 才出队。
- 语音分片：同一句共享 `sid`，`seq` 递增，`fin` 表示结束（或取消 `-1`）。
- 某个 `sid` 超时后，该句后续分片直接丢弃。
- AI 回复全部是服务端主动推送；上行请求的返回只代表「已收到」。

### 2.5 断线恢复

```mermaid
stateDiagram-v2
    [*] --> Connecting
    Connecting --> Connected: 首个回包
    Connecting --> Backoff: 失败 / 超时
    Connected --> Recovering: onDone(需重连) / 接收超时
    Recovering --> Connecting
    Backoff --> Connecting: 未达上限
    Backoff --> Failed: 达到上限
    Failed --> Connecting: 用户点「重试」
    Failed --> [*]: 用户点「退出」
```

恢复要点：重连成功后重新发 `scene_start`，带上**最后收到的 `practiceId` + `maxMsgId`**，服务端从该游标补发断线期间的消息。

---

## 3. 实时对练：LiveKit 链路

1. `POST /voice_agent/start` → 拿到 `livekit_url`、`token`、`practice_id`。
2. `livekit_client` 建 Room 并连接：音频走 WebRTC 轨道，字幕、轮次结束等事件走 data channel。
3. 连接后断言：session 无错误 **且** 麦克风轨已发布。
4. 暂停 / 恢复 / 结束：HTTP 接口 + `practice_id`。
5. 保活：watchdog + 连接探针；被系统打断后**一律重建连接**，不依赖内置重连。

---

## 4. FAQ

### Q1：Flutter 的 WebSocket 在 iOS 上用的是三方库吗？

**结论**：不是 iOS 原生库。

- `IOWebSocketChannel` 底层是 `dart:io` 的 `WebSocket`，Dart 运行时基于 socket 实现，iOS / Android 同一份代码。
- `web_socket_channel` 是 Dart 团队维护的 pub 包。
- 原生工程里如果有 SocketRocket 之类的库，与 Flutter 链路无关；代理等能力需要在 Dart 侧单独实现。

### Q2：JSON 还是 Protobuf？

**结论**：音频必须二进制；其余可以 JSON；外层统一封包。

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 纯 JSON 文本帧 | 可读、调试方便 | 音频只能 base64（+33%） | 无音频的纯文本聊天 |
| Protobuf 封包 + JSON body | 兼顾性能与迭代速度 | 两种格式并存 | **推荐**（body 按类型区分，header 带 content-type） |
| 全量 Protobuf | 体积小、强类型 | 不可读、改字段要重新生成代码 | 高频、强性能要求 |

### Q3：seq、messageId、ack 是必须的吗？

**结论**：不是 WebSocket 协议要求的，是「可靠消息层」需要的。WebSocket 只保证**单条连接内**有序不丢，断线后在途消息会丢、也不知道对端收没收到。

| 字段 | 作用 | 必要性 |
|---|---|---|
| 请求 id（sid） | 对应响应 / ACK，重发幂等 | **必须** |
| 下行游标（msgId） | 重连后补发 | **必须** |
| 服务端幂等 | 重发不重复处理 | **必须** |
| ack | 确认送达、驱动重发 | 推荐 |
| seq | 分片排序、去重 | 有分片时需要 |
| 会话 id | 恢复会话 | 有会话概念时需要 |

其余（path 设计、消息类型、卡片串行策略）都是业务设计。

### Q4：弱网怎么处理？「都超时后指数退避，再不行判定失败」可以吗？

**结论**：大方向可以，但三类信号要分开处理。

| 信号 | 层级 | 处理 |
|---|---|---|
| 心跳超时 / 连接断开 | 连接层 | **立即重连**；超时取 2～3 个心跳周期 |
| ACK 超时 | 消息层 | 先在当前连接**同 id 重发** 1～2 次，仍失败再升级为重连 |
| 发送失败（sink 异常 / channel 为空） | 连接层 | 直接重连，消息留在队列，连上后再发 |

补充策略：

1. **退避**：指数 + 抖动，例如 1 → 2 → 4 → 8s，封顶 30s，±20% 随机。
2. **网络监听**（`connectivity_plus`）：网络恢复或切换时立即重连并重置退避；无网时不重试，直接提示。
3. **上限**：总时长或总次数（如 60～90s / 5 次），之后交给用户「重试 / 退出」；期间锁输入、显示「重连中」。
4. **恢复**：会话 id + 游标恢复，只重发未 ACK 的消息；半句语音直接丢弃，让用户重说。

### Q5：被来电打断怎么办？

**结论**：UI 暂停 + 通知服务端可以，但通知只能「尽力而为」，服务端必须兜底。

| 阶段 | 客户端 | 服务端 |
|---|---|---|
| 检测 | `audio_session.interruptionEventStream` + `AppLifecycleState`（来电不一定进后台） | — |
| 打断开始 | 停录音（未发完的语音发 `fin=-1`）→ 停 TTS、断 SSE → 暂停计时、锁输入 | 收到 pause 后停止生成和推送 |
| 通知失败 | — | 心跳超时 / 断开时**自动进入暂停** |
| 恢复 | 等用户点「继续」；检查连接，断了先重连恢复，再发 resume | 收到 resume 后继续 |
| 连接 | 短来电不主动断 WebSocket，靠心跳维持；长时间后台被断就走重连 | — |

实时对练（LiveKit）的两个细节：

- 打断结束后**一律重建连接**：音频会话被系统抢走过，旧链路不可靠。
- 区分两条恢复路径：短来电（未进后台）由打断监听触发；进过后台的交给生命周期统一恢复，避免两边同时调用 `resume()`。

---

## 5. 踩坑记录

| 问题 | 后果 | 修复 |
|---|---|---|
| `"错误" + payloadMap`（字符串拼 Map） | 抛 `TypeError`，原始错误信息丢失 | 用插值 `"错误 $payloadMap"` |
| `onError` 只清空 channel，由定时器静默重建 | 连接恢复了，但业务会话没恢复（没重发 `scene_start`） | 连接层重连与业务层恢复走同一个出口 |
| dispose 时 `close()` 了自定义 `HttpClient`，重连时复用 | 配置代理时重连失败 | 每次建连新建 client |
| 普通模式没有监听音频打断 | 来电时录音被切断，已发分片没有取消；TTS / SSE 不停 | 接入 `interruptionEventStream`，见 Q5 |
| 重连为线性退避、接收超时 60s | 断线感知慢，同时重连可能形成峰值 | 指数 + 抖动，超时缩到 45s |

---

## 6. Checklist：自己实现一个可靠长连接

**连接层**
- [ ] 鉴权放握手头，代理通过自定义 `HttpClient` 支持
- [ ] 以首个业务回包（而不是握手完成）判定连接成功
- [ ] 应用层心跳 + 接收超时检测
- [ ] 按 close code 区分是否重连
- [ ] 指数退避 + 抖动，监听网络变化，设置总上限

**消息层**
- [ ] 每条请求带唯一 id，服务端按 id 幂等
- [ ] 发送队列 + ACK + 超时重发
- [ ] 下行消息带游标，重连后按游标补发
- [ ] 分片消息带 seq / fin，支持取消

**业务层**
- [ ] 连接恢复与会话恢复走同一个出口
- [ ] 重连期间锁输入、显示状态，失败后交给用户选择
- [ ] 监听音频打断：停录音、停播放、暂停计时、通知服务端
- [ ] 服务端有断线自动暂停的兜底
