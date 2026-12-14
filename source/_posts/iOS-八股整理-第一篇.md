---
title: iOS 八股整理 第一篇
date: 2026-12-14 12:30:32
tags: 
---

> 这是 iOS 面试知识点系列的第一篇，覆盖 OC 底层（内存管理、Runtime、KVC/KVO、Block、RunLoop、多线程）和 Swift 核心（方法派发、class 与 protocol、lazy、Swift Concurrency）两条主线，共 18 个高频考点。
>
> **使用方法**
> - 每节开头的 **一句话回答**：面试时先说的结论。
> - 每节末尾的 **追问链**：面试官常见的追问顺序，按顺序都能答上来就算掌握了这个知识点。
> - **⚠️ 常见误区**：容易说错的地方，也是面试中的加分点。
> - **➕ 延伸**：面试中常被追问的扩展内容。
> - 最后的 **一页速记** 适合面试前快速过一遍。

<!-- more -->

## 目录
1. [启动优化：+load 方法](#1-启动优化load-方法)
2. [属性修饰符：copy / strong / weak](#2-属性修饰符copy--strong--weak)
3. [引用计数什么时候 +1](#3-引用计数什么时候-1)
4. [atomic / nonatomic 与线程安全、锁](#4-atomic--nonatomic-与线程安全锁)
5. [KVC](#5-kvc)
6. [KVO](#6-kvo)
7. [Runtime 典型应用 & Method Swizzling](#7-runtime-典型应用--method-swizzling)
8. [Swift 元组 Tuple](#8-swift-元组-tuple)
9. [Swift 方法派发机制](#9-swift-方法派发机制)
10. [Swift：class vs struct/protocol、@objc / dynamic](#10-swiftclass-vs-structprotocolobjc--dynamic)
11. [Swift lazy](#11-swift-lazy)
12. [Swift Concurrency：async/await、Task、actor](#12-swift-concurrencyasyncawaittaskactor)
13. [weak 原理与引用计数存储](#13-weak-原理与引用计数存储)
14. [循环引用](#14-循环引用)
15. [Block](#15-block)
16. [RunLoop](#16-runloop)
17. [GCD 与多线程](#17-gcd-与多线程)
18. [Category、Extension 与关联对象](#18-categoryextension-与关联对象)
19. [一页速记](#19-一页速记)

---

## 1. 启动优化：+load 方法

> **一句话回答**：`+load` 在 pre-main 阶段被主线程同步调用，里面的耗时会全部算进启动时间。优化思路是能删就删、能懒加载就懒加载、能延后就延后。

**为什么 +load 拖慢启动**
- `+load` 在 **pre-main 阶段**（dyld 加载完镜像、ObjC runtime 初始化时）**同步调用**，每个实现了 `+load` 的类 / 分类都会调用一次，而且主线程阻塞。
- 调用顺序：父类 → 子类 → 分类；分类的 `+load` 不会覆盖本类的 `+load`（它是直接按函数指针调用的，不走 `objc_msgSend`）。

**常见耗时内容**
- Method Swizzling（交换方法本身不慢，但数量多时会累积，而且会刷新方法缓存）
- 注册路由 / 注册服务、读取配置、文件 I/O、初始化第三方 SDK、创建单例

**优化手段**
| 手段 | 说明 |
|---|---|
| 删掉不必要的 `+load` | 盘点工程和三方库里所有 `+load`（可用 `nm`/LinkMap 或 hook 统计） |
| 改到 `+initialize` | 首次给该类发消息时才调用，属于懒加载。⚠️ 子类没实现时会再调父类的 `+initialize`，要加 `if (self == [XXX class])` 判断 |
| 改为懒加载 / `dispatch_once` | 真正用到时再初始化 |
| 延后到首屏之后 | 非首屏必需的 SDK、注册逻辑放到 `didFinishLaunching` 之后，或首帧渲染后异步执行 |
| 注册类逻辑改成编译期 | 例如用 `__attribute__((section))` 把路由信息写进 Mach-O 段，启动后按需读取，不必在 load 里注册 |
| Swizzling 收敛 | 只保留必要的交换；能延后的延后（但必须在相关方法第一次被调用之前完成） |

**➕ 延伸：启动优化全貌**
- **pre-main**：dylib 加载（减少动态库，合并或改成静态库）、rebase/bind（减少类、分类、selector 数量）、ObjC setup、initializers（`+load`、C++ 静态构造函数、`__attribute__((constructor))`）。
- **main 之后**：`didFinishLaunching` 里的任务分级（必须 / 可延后 / 可异步）、首屏 VC 渲染优化。
- **度量**：Xcode Instruments 的 *App Launch* 模板、Xcode Organizer 的 Launch 指标、`os_signpost` 打点。（`DYLD_PRINT_STATISTICS` 在 iOS 15+ 的 dyld4 上已经不再输出。）
- 其他：二进制重排（Order File，减少 Page Fault）。

**追问链**：`+load` 和 `+initialize` 的区别（调用时机、是否走 msgSend、分类是否覆盖）→ 父类、子类、分类的 `+load` 调用顺序 → pre-main 阶段都做了什么 → 二进制重排的原理（Page Fault）→ 怎么度量启动时间

---

## 2. 属性修饰符：copy / strong / weak

> **一句话回答**：有可变子类的值类型（NSString、NSArray、block）用 copy，防止被外部修改；视图等普通对象用 strong，IBOutlet 和 delegate 用 weak。copy 的本质是调用 `copyWithZone:`，没有遵守 NSCopying 的类用 copy 会崩溃。

### 2.1 UILabel 等视图能不能用 copy？
- **不能。** UILabel 的继承链是 UIView → UIResponder → NSObject，它**没有遵守 `NSCopying`**。copy 的 setter 会调用 `copyWithZone:`，结果直接 **崩溃（unrecognized selector）**。
  - ⚠️ 常见误区：有人说"要么崩溃，要么生成一个异常对象"。实际上就是崩溃，不会生成"异常对象"。
- 视图的语义是"持有同一个对象"，所以用 `strong`；**➕ `IBOutlet` 通常用 `weak`**（父视图已经强引用了它）。

### 2.2 NSString / NSArray 为什么用 copy 而不是 strong？
- 用 strong 也能编译，但如果外部传进来的是 `NSMutableString` / `NSMutableArray`，外部之后再修改，**属性的值会被悄悄改掉**。
- 用 copy 的话，无论传入的是可变还是不可变对象，存下的都是不可变的值，可以避免这种问题。
- 适用范围：所有有可变子类的值类型，比如 `NSString`、`NSArray`、`NSDictionary`、`NSSet`，**还有 block**（MRC 下必须用 copy 把 block 拷到堆上；ARC 下写 copy 是惯例）。
- **➕ 反过来的坑**：`NSMutableArray` 属性**不能**用 copy。copy 返回的是不可变的 `NSArray`，之后调用 `addObject:` 会崩溃。

### 2.3 copy 与 strong 的 setter 伪代码（MRC 视角）
```objc
// strong / retain
- (void)setName:(NSString *)name {
    if (_name != name) {
        [_name release];
        _name = [name retain];   // 原对象引用计数 +1
    }
}

// copy
- (void)setName:(NSString *)name {
    if (_name != name) {
        [_name release];
        _name = [name copy];     // copy 返回的对象已经是 +1，归我们持有
    }
}
```
⚠️ 常见误区：认为 copy 拿到副本之后还要再 retain 一次。这是错的。`copy` 返回的就是调用方持有的对象（+1），**不需要再 retain**；再 retain 一次会导致内存泄漏。

### 2.4 copy 会不会让原对象引用计数 +1？
| 传入对象 | `copy` 的行为 | 引用计数变化 |
|---|---|---|
| 不可变对象（如 `NSString`） | 浅拷贝：直接返回 self（相当于 retain） | **原对象 +1** |
| 可变对象（如 `NSMutableString`） | 深拷贝：生成新的不可变对象 | 原对象不变，**新对象引用计数为 1**，由属性持有 |

- ➕ `mutableCopy` 一定会生成新对象（容器本身是新的，但**容器里的元素仍然是浅拷贝**，即"单层深拷贝"）。
- ➕ 短字符串可能是 **Tagged Pointer**，字面量字符串是常量，它们的 retainCount 没有参考意义，不要拿 `retainCount` 来验证。

**追问链**：NSString 为什么用 copy → 深拷贝和浅拷贝的区别 → `mutableCopy` 会不会拷贝容器里的元素 → copy 后引用计数怎么变 → block 为什么用 copy（→ 第 15 节）→ 自定义类怎么支持 copy（遵守 NSCopying，实现 `copyWithZone:`）

---

## 3. 引用计数什么时候 +1

> **一句话回答**：`alloc` / `new` / `copy` / `mutableCopy` 返回的对象，以及 `retain` 或 strong 持有，都会让引用计数 +1；weak 引用不会 +1。ARC 只是由编译器自动插入 retain 和 release，底层仍然是引用计数。

- **创建并持有**：`alloc` / `new` / `copy` / `mutableCopy` 开头的方法返回 +1 的对象。
- **持有已有对象**：`retain`；ARC 下赋值给 `strong` 变量或属性时，编译器会自动插入 retain。
- **copy 走浅拷贝**（不可变对象）：相当于对原对象 retain。
- ➕ **加入集合**：`NSArray` / `NSDictionary` 等会 retain 里面的元素（这也是循环引用的来源之一）。
- ➕ **Block 捕获**：block 拷贝到堆上时，会 retain 它捕获的 strong 对象（例如 self），这是 block 循环引用的根源。
- ➕ **不会 +1**：`weak`、`assign`、`__unsafe_unretained`；`autorelease` 只是把 -1 延后到自动释放池 drain 时执行。

口诀：**"谁创建或持有，谁 +1；用 weak 引用不 +1。"**

**追问链**：引用计数存在哪里（isa 的 extra_rc 和 SideTable，→ 第 13 节）→ weak 指针怎么自动置 nil → autorelease 对象什么时候释放（→ 第 16 节）→ 循环引用怎么产生、怎么解决（→ 第 14 节）

---

## 4. atomic / nonatomic 与线程安全、锁

> **一句话回答**：atomic 只保证单次 getter 和 setter 是原子的，不保证线程安全（例如 `count += 1` 这种组合操作，或者修改可变数组的内容）。所以属性统一用 nonatomic，线程安全由业务层加锁或用串行队列来保证。

### 4.1 atomic vs nonatomic
- OC 属性**默认是 atomic**；Swift 属性没有这两个修饰符。
- atomic 只保证**单次 getter / setter 本身是原子的**（读到的不会是写了一半的值），在 runtime 里通过自旋锁或 `os_unfair_lock` 实现。
- **atomic 不等于线程安全**：
  - 组合操作不安全：`self.count = self.count + 1` 是"读 + 写"两步，中间可能被别的线程插入。
  - 对象内部不安全：atomic 的 `NSMutableArray` 属性，`[self.array addObject:]` 并不受保护。
- 所以日常开发**统一用 nonatomic**（性能更好），线程安全由业务层自己加锁或用串行队列来保证。

### 4.2 "读不加锁，写加锁"对吗？
⚠️ 常见误区：**不对。** 只要有并发写，读也必须同步，否则可能读到不一致的状态，甚至崩溃。正确的分类是：

| 方案 | 读 | 写 | 典型实现 |
|---|---|---|---|
| 互斥锁 | 互斥 | 互斥 | `os_unfair_lock`、`pthread_mutex`、`NSLock`、`@synchronized`（最慢但最省事） |
| 读写锁（多读单写） | 多个读可以并发 | 写独占，并且和读互斥 | `pthread_rwlock`；**GCD 并发队列 + barrier** |
| 串行队列 | 排队 | 排队 | 自定义串行 `DispatchQueue` |

```objc
// 多读单写：GCD 并发队列 + barrier
- (id)objectForKey:(NSString *)key {
    __block id obj;
    dispatch_sync(_queue, ^{ obj = self.dict[key]; });                   // 并发读
    return obj;
}
- (void)setObject:(id)obj forKey:(NSString *)key {
    dispatch_barrier_async(_queue, ^{ self.dict[key] = obj; });          // 独占写
}
```
- ➕ Swift 侧：Swift Concurrency 的 `actor`（见第 12 节）；iOS 18+ 的 `Synchronization` 框架提供了 `Mutex`、`Atomic`。

**追问链**：atomic 底层怎么实现 → 举一个 atomic 仍然不安全的例子 → iOS 有哪些锁，性能怎么排（→ 第 17 节）→ 多读单写怎么实现 → 为什么 barrier 不能用在全局队列上 → 递归锁的使用场景

---

## 5. KVC

> **一句话回答**：KVC 通过字符串 key 间接访问属性，按"setter → 成员变量"的顺序查找，都找不到就调用 `setValue:forUndefinedKey:` 并抛异常。它常用于字典转模型和动态赋值，而且用 KVC 赋值会触发 KVO。

### 5.1 原理（`setValue:forKey:` 的查找顺序）
1. 找 setter：`setKey:` → `_setKey:`
2. 找不到时，如果 `+accessInstanceVariablesDirectly` 返回 YES（默认就是 YES），就按顺序直接找成员变量：`_key` → `_isKey` → `key` → `isKey`
3. 还找不到，就调用 `setValue:forUndefinedKey:`，默认会抛出 `NSUndefinedKeyException`（**崩溃**）

`valueForKey:` 的顺序：`getKey` → `key` → `isKey` → `_key`（再往后是集合相关方法 `countOfKey` 等）→ 成员变量 `_key` → `_isKey` → `key` → `isKey` → `valueForUndefinedKey:`。

- 底层依靠 **Runtime** 的动态方法查找和 ivar 访问能力实现（Foundation 中 NSObject 的分类 `NSKeyValueCoding`）。
- ➕ 支持 keyPath（`setValue:forKeyPath:` 例如 `@"person.name"`），也支持集合运算符（`@sum.price`、`@avg`、`@max`、`@distinctUnionOfObjects`）。
- ➕ 传 `nil` 给标量类型（如 int）会调用 `setNilValueForKey:`，默认会崩溃。

### 5.2 应用场景
- 字典转模型：**MJExtension**、JSONModel 等用 runtime 拿到属性列表，再用 KVC 赋值（YYModel 为了性能是直接调用 setter 的 IMP，不走 KVC）。
- 访问或修改私有属性（例如以前改 `UITextField` 的 `_placeholderLabel`，**iOS 13 起系统禁止，会崩溃**，不推荐使用）。
- 动态赋值、归档解档、集合运算等。
- 防崩溃：重写 `setValue:forUndefinedKey:` / `valueForUndefinedKey:` 做兜底。

**追问链**：赋值和取值的查找顺序 → 找不到 key 会怎样，怎么防崩溃 → 没有 setter 时用 KVC 赋值会不会触发 KVO → 字典转模型的完整流程 → 用 KVC 改私有属性有什么风险

---

## 6. KVO

> **一句话回答**：KVO 通过 isa-swizzling 实现。第一次添加观察者时，runtime 动态生成 `NSKVONotifying_原类` 子类，并把实例的 isa 指向它。子类重写的 setter 依次调用 willChange、原 setter、didChange，didChange 里再回调观察者。

### 6.1 实现原理（isa-swizzling）
1. **第一次** `addObserver:forKeyPath:options:context:` 时，runtime 会**动态创建**原类的子类 `NSKVONotifying_原类名`（之后复用）。
2. 把被观察**实例的 isa** 指向这个子类。
3. 子类重写以下方法：
   - **被观察属性的 setter**：内部调用 `_NSSetXXXValueAndNotify`，执行顺序是 `willChangeValueForKey:` → **`[super setXxx:]`（原类的 setter，真正修改值）** → `didChangeValueForKey:`
   - `class`：返回原类，隐藏这个中间类（用 `object_getClass()` 可以看到真实的类）
   - `dealloc`：做清理工作
   - `_isKVOA`：标记这是 KVO 生成的类
4. `didChangeValueForKey:` 内部会调用观察者的 `observeValueForKeyPath:ofObject:change:context:`，把新值和旧值放在 change 字典里传过去。
5. 移除所有观察者后，isa 会指回原类。

### 6.2 为什么子类的 setter 能改到原对象的值？
- 并**没有新建对象**，只是修改了**同一个实例**的 isa 指针。实例的内存布局（ivar）没有变，子类继承了父类的 ivar 布局，通过 `super` 调用原类的 setter，改的就是这块内存。
- 回调是**事后通知**：值已经改完了，回调只是告诉你"值变了"，不能在回调里决定要不要改。（如果想在改之前拦截，应该重写 setter，或者用 KVC 的 `validateValue:forKey:error:`。）

### 6.3 哪些操作会触发 KVO
| 操作 | 是否触发 |
|---|---|
| 调用 setter（包括点语法） | ✅ |
| KVC `setValue:forKey:` | ✅（**➕ 即使没有 setter、KVC 直接改成员变量，也会触发**，因为 KVC 内部会调用 will/didChange） |
| 直接改成员变量 `_name = xx` | ❌ |
| 直接改成员变量，并在前后手动调用 `willChangeValueForKey:` / `didChangeValueForKey:` | ✅（手动通知） |
| `[self.array addObject:]`（修改集合内部） | ❌，需要用 `mutableArrayValueForKey:` 获取代理数组后再操作 |

### 6.4 ➕ 补充要点
- **手动 KVO**：重写 `+automaticallyNotifiesObserversForKey:` 返回 NO 关闭自动通知，然后在 setter 里自己调用 will/did（可以只在值真正变化时才通知）。
- **依赖键**：`+keyPathsForValuesAffectingValueForKey:`（例如 fullName 依赖 firstName 和 lastName）。
- **常见崩溃**：重复 remove、移除没有添加过的观察者、观察者已释放但没有 remove（旧系统上）。
- `context` 用一个静态指针来区分父类和子类的观察，避免误处理。
- Swift 中：属性必须写成 `@objc dynamic var`，推荐使用 `observe(\.keyPath)` 返回的 `NSKeyValueObservation`，token 释放时会自动移除观察。
- 系统 KVO 的缺点（回调集中在一个方法、移除容易出错），推动了 FBKVOController 之类封装库的出现。

**追问链**：KVO 的原理 → 怎么证明 isa 被修改了（`object_getClass` 和 `[obj class]` 的结果不同）→ 直接改成员变量会不会触发 → 怎么手动触发 → 怎么监听数组元素的变化 → 哪些情况会崩溃 → Swift 里怎么使用 KVO

---

## 7. Runtime 典型应用 & Method Swizzling

> **一句话回答**：OC 的方法调用本质上是在运行时通过 `objc_msgSend` 发送消息。Runtime 提供了在运行时查找、添加、替换方法和类的能力，KVC、KVO、Swizzling、关联对象都建立在这个能力之上。

Runtime 的典型应用（面试可以按这个顺序列举）：
1. **消息机制**：`objc_msgSend` → 查缓存 → 查方法列表 → 沿父类链查找 → 动态方法解析（`resolveInstanceMethod:`）→ 快速转发（`forwardingTargetForSelector:`）→ 完整转发（`methodSignatureForSelector:` + `forwardInvocation:`）→ `doesNotRecognizeSelector:` 崩溃
   - 注意区分：**消息发送 / 派发**是正常调用流程；**消息转发**只是"找不到方法时"的兜底流程。
2. **KVC**：动态查找方法和 ivar
3. **KVO**：动态生成子类 + isa-swizzling
4. **Method Swizzling**：替换方法实现，用于无侵入埋点、防崩溃（如数组越界保护）、AOP 切面
5. **关联对象**：`objc_setAssociatedObject`，给分类"添加属性"
6. **字典转模型**：`class_copyPropertyList` / `class_copyIvarList`
7. 动态添加方法或类、遍历 ivar 实现自动归档等

**➕ Swizzling 的规范写法**
```objc
+ (void)load {
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        Class cls = [self class];
        SEL origSel = @selector(viewWillAppear:);
        SEL swzSel  = @selector(xx_viewWillAppear:);
        Method origM = class_getInstanceMethod(cls, origSel);
        Method swzM  = class_getInstanceMethod(cls, swzSel);
        // 先尝试添加：避免本类没实现、直接交换到父类的方法
        if (class_addMethod(cls, origSel, method_getImplementation(swzM), method_getTypeEncoding(swzM))) {
            class_replaceMethod(cls, swzSel, method_getImplementation(origM), method_getTypeEncoding(origM));
        } else {
            method_exchangeImplementations(origM, swzM);
        }
    });
}
- (void)xx_viewWillAppear:(BOOL)animated {
    [self xx_viewWillAppear:animated]; // 交换后，这里实际调用的是原实现，不会死循环
    // 埋点…
}
```
注意事项：只交换一次（dispatch_once）、不要误伤父类、类簇要交换真实的类（例如 `__NSArrayI`）、多个库交换同一个方法时可能冲突、对启动耗时有影响（见第 1 节）。

**追问链**：`objc_msgSend` 的完整流程 → 方法缓存（cache_t）是怎么设计的 → 消息转发的三个阶段，各自适合做什么 → Swizzling 有哪些坑 → 关联对象的原理（→ 第 18 节）→ 怎么用转发实现防 unrecognized selector 崩溃

---

## 8. Swift 元组 Tuple

> **一句话回答**：元组把多个值打包成一个临时的值类型，可以通过下标、标签或解构来取值，最常用于函数的多返回值。它不能遵守协议，结构复杂或需要对外暴露时应该用 struct。

- 把多个**相同或不同类型**的值打包成一个临时复合值，不需要定义 struct 或 class。
```swift
let http = (code: 404, msg: "Not Found")
http.code; http.0                 // 通过标签或下标访问
let (code, msg) = http            // 解构
let (c, _) = http                 // 用 _ 忽略某个值
func minMax(_ a: [Int]) -> (min: Int, max: Int) { … }   // 多返回值，最常用的场景
```
- 是**值类型**。
- 限制：
  - 不能遵守协议，也不能扩展（不能写 extension）；
  - 元素都是 Equatable / Comparable 时，可以直接用 `==`、`<` 比较（**最多 6 个元素**）；
  - 适合函数内部或临时数据。**需要对外暴露或结构复杂时，用 struct**。

**追问链**：元组和 struct 怎么选 → 元组能不能比较大小 → 元组是值类型还是引用类型

---

## 9. Swift 方法派发机制

> **一句话回答**：Swift 有四种派发方式：静态派发、vtable（class）、witness table（协议）和消息派发（`@objc dynamic`）。编译器会尽量优化成静态派发，以便内联，这是 Swift 比 OC 快的主要原因。

⚠️ 常见误区：下面两种说法都不准确：
- ✗ "四种并列：静态 / vtable / witness table / objc 消息转发"：最后一种应该叫**消息派发（objc_msgSend）**，不是"消息转发"。
- ✗ "纯 Swift 只有静态派发，涉及 OC 才有 vtable / witness table"：**vtable 和 witness table 都是纯 Swift 自己的机制**，跟 OC 无关。

| 派发方式 | 时机 | 典型场景 | 性能 |
|---|---|---|---|
| **静态派发 Static / Direct** | 编译期确定函数地址，可以内联 | struct / enum 的方法、`final` / `private` / `static` 方法、协议**扩展中没有在协议里声明**的方法、非 @objc 的 class extension 方法 | 最快 |
| **函数表派发 V-Table** | 运行时查类的虚函数表 | class 中可以被 override 的方法（非 final） | 快 |
| **协议见证表 Witness Table（PWT）** | 运行时查协议见证表 | 通过协议类型（`any P` existential）或未特化的泛型调用**协议要求的方法** | 快 |
| **消息派发 Message** | `objc_msgSend`，走 ObjC Runtime | `@objc dynamic` 修饰的方法和属性 | 最慢，但最灵活（可以 KVO、Swizzling） |

### 9.1 vtable / witness table 与内联、泛型特化的关系
⚠️ 常见误区：认为 vtable、witness table 分别对应内联、泛型特化。其实它们**不是对应关系**，而是两个层面的东西：
- vtable / witness table 是**派发机制**（运行时查表实现多态）。
- 内联、泛型特化、去虚拟化（devirtualization）是**编译器优化**：编译器如果能确定具体类型，就把查表调用优化成静态调用，甚至直接内联。
- 帮编译器做优化的方法：`final`、`private` / `fileprivate`、开启 **WMO（全模块优化）**、用泛型或 `some P` 代替 `any P`。

### 9.2 它们算"运行时"吗？
- 算**运行时多态**（运行时查表决定调用哪个函数），但**不是 ObjC Runtime**。Swift 有自己的 runtime（类型元数据等），但查表只是"取下标拿到函数指针然后调用"。
- OC 的 `objc_msgSend` 过程更重：isa → 查缓存 → 查方法列表 → 沿父类链查找 → 方法解析或转发。所以通常 Swift 查表比 OC 消息派发快。⚠️ 注意：OC 命中缓存时其实也很快，**Swift 真正的性能优势在于能静态派发 + 内联**，而不只是"查表比 objc_msgSend 快"。

### 9.3 ➕ 经典面试题：协议扩展方法的派发
```swift
protocol P { func a() }
extension P {
    func a() { print("P.a") }
    func b() { print("P.b") }   // 没有在协议中声明
}
struct S: P {
    func a() { print("S.a") }
    func b() { print("S.b") }
}
let p: P = S()
p.a()   // S.a：a 是协议要求，走 witness table，调用实际类型的实现
p.b()   // P.b：b 不是协议要求，静态派发，按声明类型 P 来调用
(S()).b() // S.b
```
结论：**想让实现类型能"重写"协议扩展里的方法，必须把这个方法声明在协议里。**

**追问链**：struct 的方法怎么派发 → 上面这道协议扩展题 → `final` 有什么作用 → `@objc` 和 `dynamic` 的区别 → WMO 做了什么 → 为什么说 Swift 比 OC 快

---

## 10. Swift：class vs struct/protocol、@objc / dynamic

> **一句话回答**：默认优先用 struct + protocol；需要引用语义（对象身份）、继承（UIKit）或者和 OC 交互时才用 class。`@objc` 只是把方法暴露给 OC，加上 `dynamic` 才会走 OC 的消息派发。

### 10.1 什么时候用 class
- 需要**引用语义 / 对象身份**（多个地方共享并修改同一个实例）
- 需要**继承**，尤其是 UIKit 体系（`UIViewController`、`UIView` 必须是 class）
- 需要和 **OC 交互**（继承 NSObject）、需要 `deinit`、需要控制生命周期（如管理资源或连接）

其他情况 Swift 推荐**优先使用 struct + protocol（面向协议编程）**：数据模型、配置、值对象一般用 struct。

### 10.2 协议用得多，witness table 就用得多吗？
- 不一定。用 `any P`（existential）调用时会走 witness table，**并且还有 existential container 的装箱开销**。
- 用**泛型 `<T: P>` 或 `some P`** 时，编译器通常可以**特化成静态派发**，这时就不查表了。
- 所以"协议用得多"不等于"性能差"，关键在于写法。

### 10.3 Swift 写控制器：什么时候需要 @objc / dynamic
- `class MyVC: UIViewController` 直接写就可以，因为它本身继承自 NSObject，和 OC 天然互通。
- **需要 `@objc` 的场景**（Swift 4 起不再自动推断 @objc，要显式写）：
  - `#selector(...)` 用到的方法：target-action、`NotificationCenter` 的 selector 写法、`perform(_:)`
  - 需要暴露给 OC 代码调用的方法和属性
  - 可选协议方法（`@objc protocol` + `@objc optional`）
- **需要 `@objc dynamic` 的场景**：KVO 观察的属性、需要被 Method Swizzling 的方法。
- ⚠️ 注意：**只写 `@objc` 只是让 OC 能看到这个方法，Swift 内部调用仍然可能走 vtable 或静态派发**；要强制走 `objc_msgSend`，必须加 `dynamic`。

**追问链**：struct 和 class 的区别（值语义和引用语义、存储位置、继承、`mutating`）→ Array 这类值类型为什么拷贝不慢（Copy-on-Write）→ `any P` 和 `some P` 的区别 → `#selector` 为什么需要 `@objc` → Swift 类不继承 NSObject 能不能被 KVO 观察（不能）

---

## 11. Swift lazy

> **一句话回答**：`lazy var` 在第一次访问时才初始化，并且只初始化一次。它适合创建成本高、或者依赖 self 的属性，但它不是线程安全的；全局变量和 `static let` 才是线程安全的懒加载。

- **第一次访问时才初始化，之后不再初始化**。
```swift
lazy var formatter: DateFormatter = {
    let f = DateFormatter(); f.dateFormat = "yyyy-MM-dd"; return f
}()
lazy var tableView: UITableView = { … }()   // 闭包里可以访问 self
```
- 适用场景：创建成本高的对象（Formatter、复杂视图）、初始化依赖 `self` 的属性、不一定会用到的属性。
- 限制和注意点：
  - 只能用于 `var`，不能用于 `let`；
  - **➕ 不是线程安全的**：多线程同时第一次访问时，可能被初始化多次；
  - 在 struct 中访问 lazy 属性属于 mutating 操作（`let` 修饰的实例不能访问）；
  - 全局变量和 `static` 属性**天生就是懒加载且线程安全的**（底层用 `swift_once` 实现），可以用来写单例：`static let shared = X()`。
- ➕ 还有懒序列 `array.lazy.map{}.filter{}`，可以避免生成中间数组。

**追问链**：lazy 是否线程安全 → 为什么 `let` 不能用 lazy → Swift 单例怎么写，为什么是线程安全的

---

## 12. Swift Concurrency：async/await、Task、actor

> **一句话回答**：async/await 是异步语法，Task 是异步任务的执行单元，actor 用来隔离可变状态、防止数据竞争。三者都属于 Swift Concurrency，由编译器在编译期检查并发安全，而不只是靠运行时加锁。

这三者都属于 **Swift Concurrency**（Swift 5.5 引入，iOS 13+ 可以使用；Swift 6 开始默认严格并发检查）。

| 概念 | 定位 | 说明 |
|---|---|---|
| `async` / `await` | **语法** | 声明和调用异步函数，用顺序写法代替回调嵌套；`await` 是**挂起点**（会让出线程，不阻塞线程） |
| `Task` | **异步任务的入口 / 单元** | 在同步上下文中启动异步工作；会继承当前 actor 上下文和优先级；`Task.detached` 不继承上下文；支持取消（**协作式**，需要自己检查 `Task.isCancelled` 或调用 `try Task.checkCancellation()`） |
| `async let` / `TaskGroup` | **结构化并发** | 并行执行多个子任务，父任务会等待它们完成，取消也会一并传递给子任务 |
| `actor` | **数据隔离** | 保护可变状态，同一时刻只有一个任务能执行 actor 内部的代码；从外部访问需要 `await` |
| `@MainActor` | 全局 actor | 保证代码在主线程执行，UI 代码都应该标注它 |
| `Sendable` | 类型约束 | 表示这个类型可以安全地跨并发域传递 |

```swift
actor Counter {
    private var value = 0
    func increment() -> Int { value += 1; return value }
}

let counter = Counter()
Task {
    async let a = fetchA()            // 并行
    async let b = fetchB()
    let (ra, rb) = try await (a, b)
    let n = await counter.increment() // 跨 actor 调用需要 await（排队）
    await MainActor.run { self.label.text = "\(n)" }
}
```

### 12.1 actor 是锁吗？是队列吗？
- 可以**近似理解为"自带串行队列的隔离容器"**：外部的访问需要排队，由编译器保证不会发生数据竞争（编译期检查，而不只是运行时加锁）。
- ⚠️ 和锁、串行队列的关键区别：**actor 是可重入的**。在 actor 方法内部 `await` 时，actor 会被释放给其他任务使用，**`await` 前后 actor 的状态可能已经变了**。所以不要假设 `await` 之后状态还和之前一样，检查和修改尽量放在同一段同步代码里完成。
- 排队等待时不阻塞线程（挂起，而不是阻塞），这一点和锁不同。

**追问链**：`await` 会不会阻塞线程 → `Task` 和 `Task.detached` 的区别 → 怎么取消任务 → actor 的可重入问题 → `@MainActor` 的作用 → `Sendable` 是什么 → 和 GCD 相比的优势（结构化、编译期检查、避免线程爆炸）

---

## 13. weak 原理与引用计数存储

> **一句话回答**：引用计数优先存在 isa 的 `extra_rc` 位里，存不下时转到 SideTable。weak 指针登记在 SideTable 的 weak 表中，以对象地址为 key；对象 dealloc 时，runtime 查这张表，把所有指向它的 weak 指针置为 nil。

### 13.1 isa 与引用计数的存储
- arm64 上的 isa 是 **nonpointer isa**（优化过的 isa），64 位里除了类指针，还存了一些标志位：

| 位 | 含义 |
|---|---|
| `nonpointer` | 是否是优化过的 isa |
| `has_assoc` | 是否设置过关联对象 |
| `has_cxx_dtor` | 是否有 C++ 析构函数或 ARC 管理的成员变量 |
| `shiftcls` | 类对象的地址 |
| `weakly_referenced` | 是否被 weak 指针引用过 |
| `has_sidetable_rc` | 引用计数是否溢出到了 SideTable |
| `extra_rc` | 存储引用计数 |

- 引用计数先存在 `extra_rc`；**溢出时把一半转移到 SideTable 的 `refcnts`**，并设置 `has_sidetable_rc`。
- **SideTables** 是一个全局哈希表（StripedMap），按对象地址分到不同的 SideTable 上，以减少锁竞争。每个 SideTable 包含：`spinlock`（锁）、`refcnts`（引用计数表）、`weak_table`（弱引用表）。

### 13.2 weak 的实现过程
1. `__weak id p = obj;` → 调用 `objc_initWeak` → `storeWeak`
2. 以 **obj 的地址为 key**，在 weak_table 里找到（或创建）对应的 `weak_entry`，把 **指针 p 的地址** 加进去（一个对象可以对应多个 weak 指针）。
3. 对象释放时调用 `dealloc` → `_objc_rootDealloc` → `rootDealloc`：
   - **快速路径**：如果是 nonpointer isa，并且没有 weak 引用、关联对象、C++ 析构、SideTable 引用计数，就直接 `free`。
   - 否则调用 `object_dispose` → `objc_destructInstance`：
     1. 调用 C++ 析构函数，并释放 ARC 管理的成员变量
     2. 移除关联对象
     3. `clearDeallocating`：**把 weak 表里所有指向这个对象的指针置为 nil**，并清除 SideTable 中的引用计数
   - 最后 `free` 掉内存。

### 13.3 相关对比
| 修饰符 | 引用计数 | 对象释放后 |
|---|---|---|
| strong | +1 | — |
| weak | 不变 | 自动置为 nil（安全） |
| assign / `__unsafe_unretained` | 不变 | 变成**野指针**（访问会崩溃）；assign 主要用于基本数据类型 |
| Swift `unowned` | 不变 | 访问会直接崩溃；适合能确定对方生命周期不短于自己的情况 |

- **weak 有性能开销**：读写 weak 指针要查哈希表并加锁，所以不要在高频代码里滥用。
- **Tagged Pointer**：短的 NSString、NSNumber、NSDate 等，值直接编码在指针里，不在堆上分配，也没有引用计数（retain 和 release 会直接返回），因此访问速度快、省内存。

**追问链**：引用计数存在哪 → weak 表的结构 → weak 指针为什么能自动置 nil → dealloc 的完整流程 → weak 和 assign 的区别 → Tagged Pointer 是什么 → 为什么 weak 有性能开销

---

## 14. 循环引用

> **一句话回答**：两个或多个对象互相强引用，引用计数永远降不到 0，就会造成内存泄漏。最常见的三种场景是 block 捕获 self、NSTimer 强引用 target、delegate 用了 strong。解决办法是用 weak 打破环，或者在合适的时机主动断开引用。

### 14.1 Block 循环引用
`self → block（被 self 的属性持有）→ self`
```objc
__weak typeof(self) weakSelf = self;
self.block = ^{
    __strong typeof(weakSelf) strongSelf = weakSelf;  // 防止 block 执行到一半时 self 被释放
    if (!strongSelf) return;
    [strongSelf doSomething];
};
```
- **weak-strong dance**：外面用 weak 打破循环；里面用 strong 保证 block 执行期间 self 不被释放。block 执行完，strongSelf 出了作用域就会释放，所以不会形成新的循环。
- 其他办法：把 self 作为 block 的参数传进去；用 `__block` 修饰变量，并在 block 里手动置为 nil（前提是 block 一定会被执行）。
- ⚠️ **不是所有 block 都会造成循环引用**：`[UIView animateWithDuration:]`、GCD 的 block、Masonry 的 block 都没有被 self 持有，所以直接用 self 没问题（只是会延长 self 的生命周期）。
- 注意：在 block 里直接访问成员变量 `_name`，等价于访问 `self->_name`，同样会捕获 self。

### 14.2 NSTimer / CADisplayLink
`RunLoop → timer → target(self)`，同时 self 也持有 timer。即使 self 改成弱引用 timer 也没用：RunLoop 一直持有 timer，timer 又强引用着 self，所以 **dealloc 永远不会被调用，在 dealloc 里 invalidate 也就不会执行**。
解决办法：
1. iOS 10+ 使用 block 形式的 API：`scheduledTimerWithTimeInterval:repeats:block:`，在 block 里用 weakSelf。
2. **NSProxy 中间对象**：让 proxy 弱引用 target，再通过 `forwardingTargetForSelector:` 把消息转发给 target。timer 强引用的是 proxy，不是 self。
3. 在 `viewWillDisappear` 或 `didMoveToParentViewController:` 里主动 invalidate。

### 14.3 delegate
- delegate 属性必须用 `weak`（一般是控制器持有 view，view 的 delegate 又指回控制器）。

### 14.4 Swift
```swift
self.handler = { [weak self] in
    guard let self else { return }
    self.doSomething()
}
```
- `[weak self]`：self 变成 Optional，最安全。
- `[unowned self]`：不是 Optional，self 释放后再访问会崩溃，只在能确定闭包不会比 self 活得更久时使用。

### 14.5 怎么检测
- Xcode 的 **Debug Memory Graph**、Instruments 的 **Leaks**
- 开源工具：**MLeaksFinder**（页面退出后检查对象是否被释放）、**FBRetainCycleDetector**（找出具体的引用环）

**追问链**：block 为什么会循环引用 → weak-strong dance 的原理 → 为什么 UIView 动画 block 不需要 weakSelf → NSTimer 为什么在 dealloc 里 invalidate 没用 → NSProxy 方案的原理 → Swift 中 weak 和 unowned 的区别 → 怎么检测内存泄漏

---

## 15. Block

> **一句话回答**：Block 本质上是一个封装了函数指针和捕获变量的 OC 对象（有 isa）。它分为全局、栈、堆三种类型；局部变量按值捕获，static 变量按指针捕获，全局变量不捕获；`__block` 会把变量包装成一个结构体，所以 block 内部可以修改它。

### 15.1 本质
```c
struct __block_impl {
    void *isa;      // 说明 block 是 OC 对象
    int Flags;
    int Reserved;
    void *FuncPtr;  // block 代码块的函数指针
};
// 实际的 block 结构体 = __block_impl + Desc（大小、copy/dispose 函数）+ 捕获的变量
```

### 15.2 三种类型
| 类型 | 条件 | 存储位置 |
|---|---|---|
| `__NSGlobalBlock__` | 没有捕获自动变量（局部变量） | 数据区 |
| `__NSStackBlock__` | 捕获了自动变量 | 栈（作用域结束就销毁） |
| `__NSMallocBlock__` | 栈 block 被 copy 之后 | 堆（引用计数管理） |

- ARC 下以下情况会**自动 copy 到堆上**：赋值给 strong 变量、作为函数返回值、作为 Cocoa 中带 `usingBlock` 的方法参数或 GCD API 的参数。
- 所以 block 属性用 copy：MRC 下必须这样写；ARC 下写 strong 其实也会自动 copy，但写 copy 是惯例。

### 15.3 变量捕获规则
| 变量类型 | 捕获方式 | 能否在 block 内修改 |
|---|---|---|
| 局部自动变量（基本类型） | **值拷贝** | ❌（需要用 `__block`） |
| 局部 static 变量 | **指针捕获** | ✅ |
| 全局变量 / 全局 static 变量 | **不捕获**，直接访问 | ✅ |
| 对象类型的局部变量 | 捕获指针；堆 block 会根据 strong 或 weak 修饰决定是否 retain | 指针不能改，**对象内容可以改**（比如 `[arr addObject:]` 不需要 `__block`） |

```objc
int a = 10;
void (^blk)(void) = ^{ NSLog(@"%d", a); };
a = 20;
blk();   // 输出 10：值捕获，捕获的是定义 block 时的值
```

### 15.4 `__block` 原理
- 编译器把 `__block int a` 包装成结构体 `__Block_byref_a_0 { isa; __forwarding; flags; size; int a; }`。
- block 捕获的是这个**结构体的指针**。
- block 被 copy 到堆上时，这个结构体也会被拷贝到堆上，并且**栈上结构体的 `__forwarding` 会指向堆上的副本**。之后不管是从栈上还是堆上访问，最终访问的都是同一份数据：`a->__forwarding->a`。
- ⚠️ ARC 下 `__block` 修饰的对象会被强引用（MRC 下不会），所以 `__block` 不能用来解决 ARC 下的循环引用（除非手动置 nil）。

### 15.5 Swift 闭包对比
- Swift 闭包默认**按引用捕获**变量（可以直接修改外部变量，也能看到外部之后的修改）；写在捕获列表 `[a]` 里的变量是**按值捕获**。

**追问链**：block 的本质 → 三种类型和判断条件 → ARC 下什么时候自动 copy → 为什么局部变量在 block 里不能直接修改 → `__block` 的原理和 `__forwarding` 的作用 → 修改捕获的可变数组的内容需不需要 `__block` → block 循环引用（→ 第 14 节）

---

## 16. RunLoop

> **一句话回答**：RunLoop 是一个事件处理循环：有事件时处理事件，没事时通过 `mach_msg` 进入休眠，有事件时再被唤醒。每个线程最多对应一个 RunLoop，主线程的 RunLoop 默认就在运行，子线程的 RunLoop 要在第一次获取时才会创建。

### 16.1 结构
```
CFRunLoop
 └─ Modes（每次只能运行在一个 Mode 下，切换 Mode 要先退出再重新进入）
     ├─ Source0：非基于 port，需要手动标记再唤醒（如 performSelector:onThread:、触摸事件的分发）
     ├─ Source1：基于 mach port，可以由内核唤醒（系统事件、线程间的 port 通信）
     ├─ Timers：NSTimer、performSelector:afterDelay:
     └─ Observers：监听 RunLoop 状态的变化
```
- 常用的 Mode：
  - `NSDefaultRunLoopMode`：默认 Mode
  - `UITrackingRunLoopMode`：ScrollView 滑动时使用
  - `NSRunLoopCommonModes`：一个**标记**，不是真正的 Mode。注册到它上面的事件，会同时作用于所有带 common 标记的 Mode（默认 Mode 和滑动 Mode）。
- 线程和 RunLoop 的关系：一一对应，保存在一个全局字典里（key 是线程）；线程结束时 RunLoop 也随之销毁。

### 16.2 Observer 监听的状态与运行流程
`Entry` → `BeforeTimers` → `BeforeSources` → 处理 Source0 → （有 Source1 就去处理）→ `BeforeWaiting`（进入休眠）→ `AfterWaiting`（被 Timer、Source1 或 GCD 主队列唤醒）→ 处理唤醒它的事件 → 回到 BeforeTimers 继续循环 …… → `Exit`

### 16.3 典型应用（面试重点）
| 场景 | 原理 |
|---|---|
| **滑动时 NSTimer 停止** | timer 默认加在 DefaultMode 上，滑动时 RunLoop 切换到 TrackingMode。解决：把 timer 加到 `NSRunLoopCommonModes` |
| **AutoreleasePool 的释放时机** | 主线程 RunLoop 注册了两个 Observer：`Entry` 时 push（优先级最高）；`BeforeWaiting` 时先 pop 再 push；`Exit` 时 pop（优先级最低）。所以 autorelease 对象**在 RunLoop 每次进入休眠前被释放** |
| **卡顿监控** | 给主线程 RunLoop 添加 Observer，在子线程用信号量加超时等待。如果主线程长时间停留在 `BeforeSources` 或 `AfterWaiting` 状态（例如连续几次超过 50ms），就判定为卡顿，并抓取主线程的堆栈 |
| **常驻线程** | 给子线程的 RunLoop 添加一个 port（Source1），再调用 `run`，线程就不会退出（AFNetworking 2.x 的做法） |
| **子线程 performSelector:afterDelay: 不执行** | 它依赖 Timer，而子线程默认没有运行 RunLoop |
| **UI 刷新时机** | 对 UI 的修改会先被标记，在 `BeforeWaiting` 时由 Core Animation 统一提交渲染 |
| **滑动时延迟加载图片** | 用 `performSelector:withObject:afterDelay:inModes:@[NSDefaultRunLoopMode]` 设置图片，滑动时就不会执行 |

**追问链**：RunLoop 是什么 → 和线程的关系 → Mode 的作用，为什么要切换 Mode → Source0 和 Source1 的区别 → 滑动时 NSTimer 为什么停止 → autorelease 对象什么时候释放 → 怎么用 RunLoop 监控卡顿 → 怎么实现常驻线程

---

## 17. GCD 与多线程

> **一句话回答**：GCD 的核心是"队列 + 任务"：sync 和 async 决定会不会开新线程，串行和并发决定任务能不能同时执行。**用 sync 往当前串行队列里提交任务一定会死锁。**

### 17.1 同步、异步与队列的组合
| | 串行队列 | 并发队列 | 主队列 |
|---|---|---|---|
| **sync** | 不开新线程，串行执行 | 不开新线程，串行执行 | **在主线程调用会死锁** |
| **async** | 开 **1 条**新线程，串行执行 | 开**多条**新线程，并发执行 | 不开新线程，在主线程串行执行 |

### 17.2 死锁
```objc
// 主线程执行：
dispatch_sync(dispatch_get_main_queue(), ^{ NSLog(@"1"); });  // 死锁
// 原因：sync 要等 block 执行完才返回；block 排在主队列里，要等当前任务执行完才能开始；
// 而当前任务又在等 sync 返回，于是互相等待。

dispatch_queue_t q = dispatch_queue_create("q", DISPATCH_QUEUE_SERIAL);
dispatch_async(q, ^{
    dispatch_sync(q, ^{ });   // 同样死锁：用 sync 往当前串行队列提交任务
});
```

### 17.3 常见的输出顺序题
```objc
NSLog(@"1");
dispatch_async(dispatch_get_main_queue(), ^{ NSLog(@"2"); });
NSLog(@"3");
// 输出 1 3 2：async 不等待，提交到主队列的任务要等当前任务执行完才会执行
```

### 17.4 常用 API
| API | 用途 |
|---|---|
| `dispatch_group`（enter / leave / notify） | 等待多个异步任务（比如多个网络请求）全部完成后，再统一处理 |
| `dispatch_semaphore` | 控制最大并发数；把异步操作变成同步（⚠️ 不要在主线程里 wait）；也可以当锁用 |
| `dispatch_barrier_async` | 实现多读单写。⚠️ **只对自定义的并发队列有效**，用在全局队列上相当于普通的 async |
| `dispatch_once` | 单例，保证只执行一次，线程安全 |
| `dispatch_after` | 延迟一段时间后**提交**任务（不是延迟执行，提交后还要排队） |
| `dispatch_apply` | 并发地执行一个循环 |

### 17.5 GCD 与 NSOperation 对比
| | GCD | NSOperation / NSOperationQueue |
|---|---|---|
| 层级 | C API，更底层、更轻量 | 基于 GCD 的面向对象封装 |
| 任务依赖 | 需要用 group 或 barrier 自己实现 | `addDependency:` 直接设置 |
| 取消 | 已经提交的 block 难以取消 | 可以 `cancel`（需要任务内部配合检查取消状态） |
| 最大并发数 | 需要用信号量自己控制 | `maxConcurrentOperationCount` |
| 状态 | — | 可以用 KVO 监听 isExecuting、isFinished 等状态 |

适用场景：简单的异步任务用 GCD；有依赖关系、需要取消、需要控制并发数的复杂任务（如下载队列）用 NSOperation。

### 17.6 锁的性能（大致从快到慢）
`os_unfair_lock` > `dispatch_semaphore` > `pthread_mutex` > `NSLock` > `NSCondition` > `pthread_mutex(recursive)` > `NSRecursiveLock` > `@synchronized`
- `OSSpinLock` 已经废弃，因为存在**优先级反转**问题：低优先级线程拿着锁，高优先级线程一直自旋等待并占用 CPU，低优先级线程得不到执行时间，锁就一直释放不了。iOS 10 起由 `os_unfair_lock` 替代。
- 递归锁（`NSRecursiveLock`）允许同一个线程重复加锁，适合递归调用的场景。
- `@synchronized` 内部是一个以对象为 key 的递归锁，使用最简单但最慢。

**追问链**：sync 和 async 的区别、串行和并发的区别 → 什么情况下会死锁 → 输出顺序题 → group 和 semaphore 的使用场景 → barrier 为什么不能用在全局队列上 → GCD 和 NSOperation 怎么选 → 锁的种类和性能 → 什么是优先级反转

---

## 18. Category、Extension 与关联对象

> **一句话回答**：Category 在运行时把方法合并到类中，可以添加方法、协议和属性声明，但不能添加成员变量；Extension 在编译期就是类的一部分，可以添加成员变量。分类中的同名方法会"覆盖"原方法，其实是因为分类的方法被插到了方法列表的前面。

### 18.1 Category 和 Extension 的区别
| | Category（分类） | Extension（类扩展） |
|---|---|---|
| 生效时机 | **运行时**合并到类中 | **编译期**就是类的一部分 |
| 能否添加成员变量 | ❌ | ✅ |
| 写 `@property` 时 | 只声明 getter 和 setter，**不生成成员变量和方法实现** | 生成成员变量和完整的 getter、setter |
| 是否需要类的源码 | 不需要（可以给系统类添加分类） | 需要（一般写在 .m 文件里，用来声明私有属性和方法） |

### 18.2 为什么分类不能添加成员变量
- 对象的内存布局（`instanceSize`）在**编译期就确定了**，存在只读的 `class_ro_t` 里；分类在运行时才合并进来，如果这时再添加成员变量，就会改变已经创建好的对象的内存布局。

### 18.3 分类中的方法为什么会"覆盖"原方法
- 运行时加载镜像时（通过 `attachCategories`），分类的方法会被**插到类的方法列表最前面**。消息查找时从前往后找，先找到分类的方法就返回了。**原方法其实还在**，可以通过遍历方法列表找到并调用。
- 多个分类都有同名方法时，**最后参与编译的分类生效**（可以在 Build Phases → Compile Sources 里调整顺序）。
- `+load` 例外：每个分类的 `+load` 都会被调用，它是直接通过函数指针调用的，不走消息机制。`+initialize` 走消息机制，所以会被分类覆盖。

### 18.4 关联对象
```objc
static const void *kNameKey = &kNameKey;   // 也可以用 @selector(name) 作为 key
- (void)setName:(NSString *)name {
    objc_setAssociatedObject(self, kNameKey, name, OBJC_ASSOCIATION_COPY_NONATOMIC);
}
- (NSString *)name {
    return objc_getAssociatedObject(self, kNameKey);
}
```
- **底层结构**（关联的值不存放在对象自己的内存里）：
  ```
  AssociationsManager（全局，带锁）
   └─ AssociationsHashMap：对象地址 → ObjectAssociationMap
         └─ ObjectAssociationMap：key → ObjcAssociation（policy + value）
  ```
- 对象释放时，如果 isa 中的 `has_assoc` 为真，就会自动移除它的所有关联对象（见第 13.2 节 dealloc 流程）。
- ⚠️ 关联策略**没有 weak**，只有 `ASSIGN`。用 ASSIGN 时，对象释放后会变成野指针。要实现弱引用的关联对象，可以先关联一个包装对象，在包装对象里用 weak 属性持有真正的对象。

**追问链**：Category 和 Extension 的区别 → 分类为什么不能加成员变量 → 分类的同名方法为什么会"覆盖"原方法，原方法去哪了 → 多个分类有同名方法时哪个生效 → 分类的 `+load` 和 `+initialize` 有什么区别 → 关联对象存在哪 → 关联对象怎么实现 weak

---

## 19. 一页速记

- **+load**：pre-main 阶段同步执行 → 删除、改到 `+initialize`、懒加载、延后执行、注册信息改成编译期写入。
- **copy vs strong**：有可变子类的值类型（NSString / NSArray / block）用 copy；视图用 strong，IBOutlet 用 weak；可变属性不能用 copy。
- **copy 的引用计数**：不可变对象 → 浅拷贝，原对象 +1；可变对象 → 生成新对象，计数为 1，原对象不变。copy 返回的对象已经是 +1，不需要再 retain。
- **atomic**：只保证单次读或写完整，不等于线程安全 → 统一用 nonatomic，业务层自己加锁；有并发写时，读也必须同步；多读单写用 barrier 或读写锁。
- **KVC 赋值顺序**：`setKey` → `_setKey` → `_key` → `_isKey` → `key` → `isKey` → `setValue:forUndefinedKey:`（崩溃）。
- **KVO**：第一次添加观察者时动态生成 `NSKVONotifying_X` 子类 → 修改实例的 isa → 重写 setter（will → super set → did → 回调）、`class`、`dealloc`；setter 和 KVC 会触发，直接改 ivar 不会（手动调 will/did 可以触发）。
- **Swift 派发**：静态（值类型 / final / 协议扩展）＞ vtable（class）≈ witness table（协议）＞ 消息派发（`@objc dynamic`）；vtable 和 witness table 是纯 Swift 的机制，不是 ObjC Runtime。
- **@objc vs dynamic**：@objc 只是暴露给 OC；dynamic 才会强制走 `objc_msgSend`（KVO / Swizzling 需要）。
- **lazy**：首次访问时初始化，只用于 var，非线程安全；`static let` 是线程安全的懒加载。
- **并发**：async/await 是语法，Task 是任务，actor 负责隔离（可重入！），@MainActor 用于 UI。
- **协议扩展陷阱**：协议扩展中、但没在协议里声明的方法是静态派发，按变量的声明类型调用，实现类型无法"重写"它。
- **weak 原理**：SideTable 的 weak 表以对象地址为 key，记录所有 weak 指针的地址 → 对象 dealloc 时（clearDeallocating）把它们全部置为 nil；引用计数先存在 isa 的 extra_rc，溢出后转到 SideTable。
- **循环引用**：block 用 weak-strong dance；NSTimer 用 block API 或 NSProxy（在 dealloc 里 invalidate 没用）；delegate 用 weak；动画 block 和 GCD block 不会造成循环引用。
- **Block**：本质是 OC 对象；全局、栈、堆三种类型；局部变量按值捕获，static 变量按指针捕获，全局变量不捕获；`__block` 把变量包装成结构体，copy 到堆上后通过 `__forwarding` 访问同一份数据。
- **RunLoop**：一个线程对应一个 RunLoop，有事件就处理、没事就休眠；滑动时 Timer 停止要用 CommonModes；autoreleasepool 在 BeforeWaiting 时 pop 再 push；卡顿监控是用 Observer 加信号量超时。
- **GCD**：用 sync 往当前串行队列提交任务会死锁；barrier 只对自定义并发队列有效；有依赖、需要取消、需要控制并发数时用 NSOperation；OSSpinLock 因为优先级反转被废弃。
- **Category**：在运行时合并，方法插到方法列表前面所以能"覆盖"原方法（原方法还在）；不能加成员变量，因为内存布局编译期就固定了；关联对象存在全局的 AssociationsHashMap 里，策略中没有 weak。

---

> 下一篇计划整理：Swift 进阶（Copy-on-Write、闭包、some 与 any）、性能优化（离屏渲染、事件响应链、崩溃监控）以及架构与网络。
