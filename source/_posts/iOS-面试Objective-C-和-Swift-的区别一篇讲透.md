---
title: iOS 面试：Objective-C 和 Swift 的区别，一篇讲透（附 9 道高频追问和混编踩坑实录）
date: 2026-11-30 23:42:31
tags: [iOS, Swift, Objective-C, 面试]
---

# iOS 面试：Objective-C 和 Swift 的区别，一篇讲透（附 9 道高频追问和混编踩坑实录）

> 「OC 和 Swift 有什么区别」几乎是 iOS 面试的必考题。它看起来像送分题，但面试官会顺着你的回答一路追问到方法派发、内存布局和 Runtime。本文先给出一套能直接开口的回答框架，再整理 9 道高频追问的参考答案，最后分享 4 个混编项目里真实常见的坑。

---

## 一、先说结论：一句开场白

> OC 是 C 的超集，靠 Runtime 的**消息发送**实现动态性，灵活但不太安全。Swift 是**静态强类型**语言，类型安全，**值类型优先**，鼓励面向协议编程。它默认用静态派发和 vtable 派发，所以性能更好，代价是动态性弱一些。

说完这句，再按下面 10 个点展开。为了方便记忆，我把它们压缩成一句口诀：

**安值派动存，协枚并能混**

| 口诀 | 区别点 | 一句话 |
|---|---|---|
| 安 | 类型安全 | OC 弱类型，给 nil 发消息静默返回；Swift 强类型，用 Optional 在编译期强制处理空值 |
| 值 | 值类型 | Swift 的 struct、enum、String、Array 都是值类型，靠写时复制兼顾安全和性能 |
| 派 | 方法派发 | OC 全走 `objc_msgSend`；Swift 有静态派发、vtable、witness table |
| 动 | 动态性 | OC Runtime 能 Swizzle、KVO、关联对象；纯 Swift 只有 Mirror 只读反射 |
| 存 | 内存管理 | 都是 ARC；Swift 多了 `unowned`，闭包用捕获列表打破循环引用 |
| 协 | 协议 | OC 协议只能声明；Swift 协议有默认实现和关联类型 |
| 枚 | 枚举与语法 | Swift 枚举可带关联值；错误处理用 `throws`；以模块为命名空间 |
| 并 | 并发 | OC 靠 GCD 和锁；Swift 有 async/await、actor，Swift 6 编译期检查数据竞争 |
| 能 | 性能与 ABI | Swift 能内联和泛型特化；Swift 5 实现 ABI 稳定 |
| 混 | 混编 | OC 调 Swift 用 `-Swift.h`，Swift 调 OC 用 Bridging Header |

---

## 二、10 个区别点详解

### 1. 类型系统与空值

| | OC | Swift |
|---|---|---|
| 类型检查 | 弱，`id` 能指向任何对象 | 强类型 + 类型推断，编译期严格检查 |
| 空值 | 给 nil 发消息不崩，返回 0/nil | Optional（`?`、`!`、`if let`、`guard let`） |
| 集合 | NSArray 只放对象，泛型只是提示 | 真泛型，`[Int]` 直接放值类型 |
| 整数溢出 | 不检查 | 默认 trap，`&+` 允许溢出 |

Optional 的本质是一个枚举：`enum Optional<Wrapped> { case none, some(Wrapped) }`。

### 2. 值类型和引用类型

- OC 几乎全是对象（引用类型），值类型只有 C 的 struct 和基本类型。
- Swift 的 `struct`、`enum`、`tuple` 是值类型，标准库的 String、Array、Dictionary 也是 struct。
- 标准库集合有 **Copy-on-Write（写时复制）**：赋值时只共享底层存储，写入前判断引用是否唯一，不唯一才真正拷贝。
- 值类型更容易保证线程安全，通常在栈上分配，没有引用计数开销。

### 3. 方法派发

**OC**：所有方法调用都是 `objc_msgSend`。先查方法缓存，再查方法列表，再沿父类链往上找，都找不到就进入消息转发。

**Swift** 有三种派发方式：

1. **直接派发（静态）**：struct、enum 的方法，`final`、`private` 方法，extension 里的方法。编译器可以内联。
2. **函数表派发**：class 用 vtable，协议用 witness table（PWT）。
3. **消息派发**：只有标了 `@objc dynamic` 的成员。

### 4. 动态性与 Runtime

OC 的 Runtime 支持 Method Swizzling、关联对象、KVO、运行时添加方法和类、`performSelector`，AOP、埋点、热修复都建立在这些能力上。

纯 Swift 类型基本没有这些能力，只能用 `Mirror` 做只读反射。想在 Swift 里用 KVO 或 Swizzle，需要继承 NSObject 并加 `@objc dynamic`。

### 5. 内存管理

- 两者都是 ARC。
- OC 用 `weak`、`assign`、`__unsafe_unretained`；Swift 用 `weak`（必须是 Optional）和 `unowned`（对象释放后访问会崩）。
- block 和闭包都会造成循环引用：OC 写 `__weak typeof(self) weakSelf`，Swift 写 `[weak self]`。
- 底层实现上，Swift 的引用计数存放在对象头里，出现 weak 引用时才创建 side table；OC 用全局的 SideTable 存放弱引用表。

### 6. 面向协议编程

OC 的协议只能声明方法，主要用来做代理。Swift 的协议可以通过 extension 提供默认实现，支持 `associatedtype` 和 `where` 约束，class、struct、enum 都能遵守，很多原本靠继承实现的复用可以改用组合。

### 7. 枚举、错误处理与语法

- **枚举**：OC 的枚举就是整数；Swift 枚举可以带关联值、方法、遵守协议，`switch` 要求穷尽。
- **错误处理**：OC 用 `NSError **` 传出参数；Swift 用 `throws`、`do-catch`、`Result`，Swift 6 支持 typed throws。
- **工程**：Swift 没有 .h/.m 分离，以模块为命名空间；OC 只能靠类名前缀避免冲突。
- **语法**：`guard`、`defer`、属性观察器、Property Wrapper、Result Builder（SwiftUI 的基础）。

### 8. 并发

OC 依赖 GCD、NSOperation 和各种锁。Swift 提供 async/await、Task、`actor`、`@MainActor`、`Sendable`。在 Swift 6 语言模式下，跨并发域传递非 Sendable 的值会直接编译报错。

### 9. 性能与 ABI

- 静态派发、内联、泛型特化、值类型栈分配，让 Swift 理论上比 OC 更快。但大量桥接 OC 类型、滥用 `any` 都会拖慢性能。
- **Swift 5 实现 ABI 稳定**，iOS 12.2 起系统内置 Swift 运行时，App 不再需要打包标准库。Swift 5.1 实现模块稳定。
- Swift 的编译速度普遍比 OC 慢，类型推断复杂时尤其明显。

### 10. 混编方式

- OC 调 Swift：`#import "ProductName-Swift.h"`，被调用的类需继承 NSObject 或用 `@objc` 暴露。
- Swift 调 OC：通过 Bridging Header 或 module map。
- 给 OC 接口加上 `NS_SWIFT_NAME`、`nullable`/`nonnull` 和轻量泛型，Swift 侧会好用很多。

---

## 三、9 道高频追问

### 追问 1：struct 和 class 怎么选？分别分配在哪里？

**默认用 struct。需要身份（identity）、继承、共享可变状态或要和 OC 交互时，才用 class。**

| 用 struct | 用 class |
|---|---|
| 数据模型、配置、DTO | 需要用 `===` 判断是否同一对象 |
| 希望赋值即拷贝、互不影响 | 多处共享同一份可变状态 |
| 多线程下想少操心 | 需要继承，或与 OC 混编 |
| 不需要 deinit | 需要 deinit 释放资源 |

class 实例一定在堆上，栈上只存引用。struct 通常在栈上或内联在外层对象中，但以下情况会上堆：

- 被逃逸闭包捕获；
- 作为 class 的属性；
- 装进 `any Protocol` 且体积超过 3 个字长；
- 包含引用类型成员时，本体可能还在栈上，但成员指向堆，拷贝时要逐个 retain。所以成员多、引用类型多的 struct，拷贝开销不一定比 class 小。

### 追问 2：Copy-on-Write 怎么实现？自定义类型怎么支持？

值类型内部持有一个 class 存储，赋值时只共享引用，写入前用 `isKnownUniquelyReferenced` 判断，不唯一才拷贝。**注意：自己写的 struct 默认没有 COW。**

```swift
final class Storage {
    var data: [Int]
    init(data: [Int]) { self.data = data }
}

struct MyValue {
    private var storage = Storage(data: [])

    var data: [Int] {
        get { storage.data }
        set {
            if !isKnownUniquelyReferenced(&storage) {
                storage = Storage(data: newValue)   // 不唯一：拷贝一份新的
            } else {
                storage.data = newValue             // 唯一：原地修改
            }
        }
    }
}
```

- `isKnownUniquelyReferenced` 只能用于 Swift 原生类，参数必须是 `inout`。
- COW 本身不是线程安全的，多线程写同一个变量仍需加锁。

### 追问 3：`@objc` 和 `dynamic` 有什么区别？

**`@objc` 负责暴露给 OC Runtime，`dynamic` 负责强制走消息派发。**

| | `@objc` | `@objc dynamic` |
|---|---|---|
| OC 能否调用 | 能 | 能 |
| Swift 内部调用 | 仍可能走 vtable 甚至内联 | 一定走 `objc_msgSend` |
| Swizzle / KVO | 不可靠 | 可以 |

Swift 4 起 `dynamic` 不再自动推断出 `@objc`，所以通常两个一起写。`@objcMembers` 会给整个类的成员加 `@objc`，但不会加 `dynamic`。

### 追问 4：协议 extension 默认实现的派发问题

```swift
protocol P { func a() }
extension P {
    func a() { print("P.a") }
    func b() { print("P.b") }   // 协议里没有声明
}
struct S: P {
    func a() { print("S.a") }
    func b() { print("S.b") }
}

let x: P = S()
x.a()   // S.a
x.b()   // P.b   ← 坑在这里
let y = S()
y.b()   // S.b
```

`a()` 是协议要求，进入 witness table，按**运行时的实际类型**派发。`b()` 只在 extension 里定义，是静态派发，按变量的**声明类型**决定调用谁。

还有一个类继承版本的坑：

```swift
class Base: P { }               // 没实现 a()，用的是默认实现
class Sub: Base {
    func a() { print("Sub.a") }
}
let z: P = Sub()
z.a()   // P.a
```

`Base` 遵守 P 时，witness table 里登记的是默认实现，`Sub` 的 `a()` 不在表里。解决办法是在 `Base` 里显式实现 `a()`，`Sub` 再 `override`。

### 追问 5：`weak` 和 `unowned` 怎么选？

**对方可能先于自己释放，就用 `weak`；能确定对方生命周期不短于自己，才用 `unowned`。拿不准就用 `weak`。**

| | weak | unowned |
|---|---|---|
| 类型 | 必须是 Optional 的 `var` | 可以非 Optional、可以 `let` |
| 对象释放后 | 自动变为 nil | 访问即 crash |
| 开销 | 首次 weak 引用时创建 side table | 对象头里一个计数，更轻 |
| 典型场景 | delegate、异步回调 | 生命周期绑定的关系，如 `lazy` 闭包中引用 self |

底层细节：强引用计数归零时执行 deinit，但只要 unowned 计数没归零，对象内存就不会回收，再访问时 Runtime 会检测到并 trap。weak 指向的是 side table，对象释放后 side table 仍在，所以能安全读到 nil。`unowned(unsafe)` 不做检查，等同于 OC 的 `__unsafe_unretained`。

### 追问 6：OC 的消息转发流程？Swift 里能用吗？

1. `objc_msgSend(receiver, sel)`，通过 isa 找到类；
2. 查方法缓存 `cache_t`；
3. 查方法列表，沿父类链逐级查找；
4. **动态方法解析**：`+resolveInstanceMethod:`，可以用 `class_addMethod` 补上实现；
5. **快速转发**：`-forwardingTargetForSelector:`，换一个对象接收消息；
6. **完整转发**：`-methodSignatureForSelector:` 返回签名，再调用 `-forwardInvocation:`；
7. 仍未处理：`-doesNotRecognizeSelector:`，抛出 unrecognized selector 并崩溃。

常见用途：防 unrecognized selector 崩溃、多播代理、用 `NSProxy` 做弱引用代理解决 NSTimer 的循环引用。

在 Swift 中，纯 Swift 类调用不存在的方法会直接编译报错。NSObject 子类可以重写 `resolveInstanceMethod` 和 `forwardingTarget(for:)`，但 NSInvocation 在 Swift 中不可用，无法实现第 6 步。

### 追问 7：逃逸闭包和非逃逸闭包有什么区别？

函数返回后仍可能被调用的闭包需要标 `@escaping`；Swift 3 起闭包参数默认非逃逸。

| | 非逃逸 | `@escaping` |
|---|---|---|
| 生命周期 | 函数返回前执行完 | 可能在函数返回后执行 |
| 内存 | 上下文可放在栈上，不 retain | 上下文拷到堆上，捕获的引用会被 retain |
| self | 可省略 `self.` | 必须显式写 self |
| 例子 | `map`、`filter` | 网络回调、`DispatchQueue.async` |

注意：可选类型的闭包参数 `(() -> Void)?` 是隐式逃逸的，因为它被包在 Optional 枚举里。

### 追问 8：`some` 和 `any` 有什么区别？

**`some` 是不透明类型，具体类型在编译期固定，只是对调用方隐藏；`any` 是存在类型，像一个能装任意遵守者的盒子。**

| | `some P` | `any P` |
|---|---|---|
| 具体类型 | 编译期确定且唯一 | 运行时确定，可以变 |
| 派发 | 可静态派发、泛型特化 | 通过 witness table 动态派发 |
| 内存 | 直接存储具体类型 | existential container：3 字长缓冲区 + 元数据 + PWT，放不下时上堆 |

```swift
func makeView() -> some View { Text("hi") }      // SwiftUI 的 body
var shapes: [any Shape] = [Circle(), Square()]   // 异构集合只能用 any
func draw(_ s: some Shape) { }                   // Swift 5.7 起等价于 <T: Shape>
```

建议优先使用 `some` 或泛型，确实需要异构集合时再用 `any`。

### 追问 9：混编项目里遇到过哪些坑？

这道题最好讲亲身经历。常见的坑有：头文件循环引用、Swift 类型在 OC 中不可见、nullability 缺失导致崩溃、字符串反射找不到 Swift 类、KVO 和 Swizzle 不生效、OC 枚举需要 `@unknown default`、String 与 NSString 桥接开销、CocoaPods 模块化配置、Bridging Header 过大拖慢编译。

下一节挑 4 个最典型的展开讲。

---

## 四、混编踩坑实录

### 坑 1：nullability 没标注，Swift 侧线上崩溃

**现象**：新写的 Swift 页面上线后出现崩溃，日志是 `Unexpectedly found nil while implicitly unwrapping an Optional value`。

```objc
// OC 老代码，没有 nullability 标注
@interface UserInfo : NSObject
@property (nonatomic, copy) NSString *nickName;   // 部分老账号为 nil
@end
```

```swift
// Swift 侧看到的类型是 String!
let title: String = user.nickName      // nickName 为 nil 时崩溃
```

**原因**：未标注 nullability 的 OC 接口会被导入成隐式解包的 `String!`，编译器不报错，写的人也容易默认它不为空。而 OC 给 nil 发消息不会崩，所以问题在老代码里一直没有暴露。

**解决**：先用 `user.nickName ?? ""` 止血；再在 OC 头文件加上 `NS_ASSUME_NONNULL_BEGIN/END`，把可能为空的字段标成 `nullable`，让 Swift 看到的是 `String?`。

**预防**：OC 新增或修改的头文件必须包在 `NS_ASSUME_NONNULL` 中，并开启 `-Wnullability-completeness` 警告。

### 坑 2：路由用字符串反射找不到 Swift 类

**现象**：项目路由是配置驱动的，通过 `NSClassFromString(@"OrderDetailViewController")` 创建页面。页面用 Swift 重写后，反射返回 nil，点击没有反应。

**排查**：打印 `NSStringFromClass(OrderDetailViewController.self)`，得到 `OrderModule.OrderDetailViewController`。

**原因**：Swift 类在 Runtime 中的名字带有模块名前缀。同理，模块拆分或 target 改名后，用 `NSKeyedArchiver` 归档过的旧数据也会解档失败。

**解决**：

```swift
@objc(OrderDetailViewController)          // 固定 OC Runtime 中的类名
class OrderDetailViewController: UIViewController { }
```

旧归档数据用 `NSKeyedUnarchiver.setClass(_:forClassName:)` 做映射兼容。

**预防**：会被字符串反射、路由或归档用到的 Swift 类，一律加 `@objc(固定名)`。

### 坑 3：KVO 监听 Swift 属性没有回调

**现象**：OC 的下载页面用 KVO 监听进度，数据模型迁移到 Swift 后进度条不动了，没有报错也没有崩溃。

```swift
class DownloadTask: NSObject {
    @objc var progress: Double = 0      // 只加了 @objc
}
```

**原因**：`@objc` 只是暴露属性，Swift 内部赋值时直接写内存，不经过 setter 的消息发送。而 KVO 依赖 Runtime 动态生成子类并重写 setter，赋值没走 setter，自然收不到通知。

**解决**：改为 `@objc dynamic var progress: Double = 0`。

同样的原因也会导致 Method Swizzling 失效：从 Swift 侧调用被交换的方法时，不经过 Runtime，交换不生效。

### 坑 4：头文件循环引用导致编译失败

**现象**：OC 的 `OrderManager` 需要一个参数类型为 Swift 类 `OrderModel` 的方法，于是在 `.h` 里 `#import "App-Swift.h"`，结果整个工程编译报错，错误还出现在不相关的文件里。

**原因**：`OrderManager.h` 在 Bridging Header 中，Swift 编译时要先读它；而它又依赖 `App-Swift.h`，后者要等 Swift 编译完才生成，形成循环依赖。

**解决**：

```objc
// OrderManager.h：只做前向声明
@class OrderModel;
- (void)submit:(OrderModel *)order;

// OrderManager.m：在这里才 import
#import "App-Swift.h"
```

**预防**：约定 `-Swift.h` 只能在 `.m` 中 import，Bridging Header 只放 Swift 真正需要的头文件，同时也能加快编译。

---

## 五、面试时怎么讲

1. **先给结论再展开**：开场白加口诀，让面试官知道你的回答有结构。
2. **每个点先说一句话**：细节留给追问，不要一口气把所有内容倒出来。
3. **主动引向自己擅长的方向**：比如讲到方法派发时提一句“协议 extension 有个派发的坑”，往往就能把面试官引到你准备过的题目上。
4. **混编的坑一定讲亲身经历**：按“现象 → 排查 → 原因 → 解决 → 预防”讲，排查细节最能证明你真的遇到过，结尾落到团队规范上会更加分。

祝面试顺利。
