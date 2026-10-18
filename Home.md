# Async Lab 中文指南

Async Lab 是一个可以动手操作的 JavaScript 异步教程。通过代码高亮、函数卡移动和输出日志，观察 `async / await` 如何暂停、让出执行权并恢复运行。

**[打开在线演示](https://l-x-r.github.io/async-await-lab/)** · **[查看源码](https://github.com/l-x-r/async-await-lab)** · **[发布记录](https://github.com/l-x-r/async-await-lab/actions/workflows/pages.yml)**

![执行现场预览](https://raw.githubusercontent.com/l-x-r/async-await-lab/main/docs/preview.png)

## 从哪里开始

1. 阅读页面顶部的「理论导读」，理解 Promise、async、await 和微任务。
2. 在「执行实验室」选择「基础 await」，点击「下一步」，观察函数卡的位置。
3. 重点对比函数暂停前后：`run()` 在等待时，外层脚本仍能输出 `C`。
4. 切换到「微任务顺序」和「错误处理」，观察不同的恢复路径。
5. 调整并发对比中的耗时滑块，最后完成输出顺序小测验。

## 如何看懂执行现场

同一张函数卡会移动，表示当前 async 函数所处的状态。正在执行的代码、外部计时器和等待恢复的函数分别显示。

| 区域 | 含义 | 观察重点 |
| --- | --- | --- |
| 正在执行（绿色） | 当前调用栈中的代码正在运行 | await 暂停函数后，外层 `script` 可以接着执行 |
| 外部等待 | 已注册的计时器等待到期 | 计时器到期不等于回调立即执行，仍需要调度 |
| 函数已暂停（橙色） | async 函数等待的结果尚未就绪 | 记录暂停位置，函数此时不占用调用栈 |
| 等待恢复（紫色） | 后续执行已进入微任务队列 | 已排队不等于正在运行，须等当前同步代码结束 |
| 输出日志 | 已执行的输出，按发生顺序排列 | 新结果从右侧加入，旧结果保留 |

代码区会同时标出**当前执行行**和**await 暂停位置**。手机上优先展示执行现场与本步代码，完整代码位于下方。

> 「暂停区」是教学状态示意，并非 JavaScript 引擎中的独立队列。演示步骤使用确定性的模型，动画播放时间不代表实际代码耗时。

### 播放控制

- **自动播放 / 暂停**：连续推进或暂停后续步骤。
- **下一步 / 上一步**：逐步查看，或回看状态与输出。
- **重置**：清空本场景的演示进度。
- **播放速度**：调整教学步骤的间隔，不改变示例中的计时器时长。

## 核心知识

### Promise：表示最终结果

Promise 可能处于 `pending`（等待）、`fulfilled`（成功）或 `rejected`（失败）状态。一旦成功或失败，状态就不会再改变。

Promise 本身不是结果值，也不代表一个新线程。可以使用 `.then()`、`.catch()` 处理结果，或在 async 函数中使用 await。

### async：函数返回 Promise

```js
async function answer() {
  return 42;
}

const result = answer(); // Promise，不是数字 42
result.then(value => console.log(value)); // 42
```

返回普通值时，Promise 以该值兑现；返回另一个 Promise 时，会跟随它的结果。函数中未捕获的异常会让返回的 Promise 拒绝。

**async 函数在第一次 await 之前仍同步执行。** 添加 async 不会把耗时计算转移到其他线程。

### await：暂停当前函数

await 先求值右侧表达式，再暂停当前 async 函数。调用者可以继续执行；等待的结果就绪后，后续代码通过微任务恢复。

即使右侧是普通值或已经兑现的 Promise，await 后面的部分也会异步执行。await 通常写在 async 函数中，也可以用于 JavaScript 模块顶层。

### 执行顺序：先同步，再处理已排队的微任务

当前任务的同步代码完成后，处理微任务队列，包括已就绪的 await 后续操作；之后才有机会执行下一个任务，例如计时器回调。

**未完成的 Promise 不会让函数的后续代码立即入队。** 需要等它的结果就绪。微任务处理过程中新增的微任务，也会在该次微任务检查点继续处理。

## 三个演示场景

### 1. 基础 await

```js
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));

async function run() {
  console.log('A');
  await delay(1000);
  console.log('B');
}

run();
console.log('C');
```

输出：`A → C → B`。

`A` 同步输出，await 暂停 `run()`；外层先输出 `C`。计时器回调解决 Promise 后，微任务恢复函数，输出 `B`。

### 2. 微任务顺序

```js
console.log('1');
setTimeout(() => console.log('2'), 0);

async function run() {
  console.log('3');
  await Promise.resolve();
  console.log('4');
}

run();
queueMicrotask(() => console.log('5'));
console.log('6');
```

输出：`1 → 3 → 6 → 4 → 5 → 2`。

`run()` 的恢复操作先入微任务队列，输出 `5` 的回调随后入队。同步代码结束后依次处理它们，再执行计时器任务。`0ms` 不表示立即执行。

### 3. 错误处理

```js
async function load() {
  try {
    console.log('start');
    await Promise.reject('请求失败');
    console.log('success');
  } catch (error) {
    console.log(error);
  } finally {
    console.log('cleanup');
  }
}

load();
console.log('outside');
```

输出：`start → outside → 请求失败 → cleanup`。

await 在恢复时抛出拒绝原因，跳过 `success` 并进入 catch。随后执行 finally。这里错误已被处理且没有再次抛出，所以 `load()` 返回的 Promise 最终兑现。

## 串行与并发

对于两项互不依赖的异步任务：

```js
// 串行：A 完成后才启动 B
await taskA();
await taskB();

// 并发：先启动两项操作，再等待全部结果
await Promise.all([taskA(), taskB()]);
```

如果 A 耗时 2 秒、B 耗时 3 秒，在不计调度开销的理想模型中，串行约 5 秒，并发约 3 秒。

- 并发是让异步等待时间重叠，不代表创建了两个 JavaScript 线程。
- 任务之间有依赖时，应按依赖关系执行。
- Promise.all 中一项拒绝，会使组合 Promise 拒绝，但不会自动取消其他已启动任务。
- 如果需要收集每一项的成功或失败结果，可使用 Promise.allSettled。

## 本地运行与修改

克隆仓库后，直接打开 `index.html` 即可，无需安装依赖。

```sh
git clone https://github.com/l-x-r/async-await-lab.git
cd async-await-lab
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。页面内容、样式和交互都保存在 `index.html` 中。

## GitHub Pages 发布与维护

推送到 `main` 分支后，`.github/workflows/pages.yml` 自动发布页面，也支持在 Actions 页面手动运行。

| 配置 | 当前方式 |
| --- | --- |
| 发布来源 | GitHub Actions |
| 系统环境 | 固定为 `ubuntu-24.04` |
| 官方组件 | 固定到已验证版本的提交；上传组件支持 Node.js 24 |
| 发布内容 | `index.html`、`.nojekyll`、`docs/` |
| 在线地址 | https://l-x-r.github.io/async-await-lab/ |

修改后建议检查三个场景的输出顺序、前进/回退/重置、自动播放以及手机布局。部署成功后，再确认线上页面包含最新内容。

如果更新没有出现，先查看最新 workflow 的执行结果，再刷新浏览器。历史运行的 warnings 和 notices 不会因后续修复而被删除，应以新运行的结果为准。

## 反馈

发现错误或希望增加示例，可以[提交 Issue](https://github.com/l-x-r/async-await-lab/issues)。请附上所选场景、操作步骤、预期结果和实际表现。
