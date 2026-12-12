# Computer Use 与 Playwright：以 Mac 微信小程序为例

同样是“点开这件商品”，Codex Computer Use 可以看微信窗口截图，从商品卡片内选一个点，再向窗口发送点击。Playwright 操作网页时，可以按商品名找到页面元素，再让浏览器点击。两者都能完成界面操作，差别主要在于**用什么信息找到目标，以及界面变化后还能不能找到它**。

## Mac 上的应用为什么可以被操作

macOS 允许获得相应权限的工具观察窗口、读取应用提供的辅助功能信息，以及发送鼠标和键盘输入。辅助功能信息可能包含窗口标题、菜单、按钮名称等。应用对外提供的信息越完整，工具就越容易按名称找到控件。苹果提供了对应的系统能力。[辅助功能 AXUIElement](https://developer.apple.com/documentation/applicationservices/axuielement) · [窗口捕获 ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) · [输入事件 CGEvent](https://developer.apple.com/documentation/coregraphics/cgevent)

这次操作「锦慕测试助手」时，Codex 能从辅助功能信息中读到微信窗口标题和菜单，商品卡片则只出现在截图里。Codex 根据画面选择点击位置，工具向微信窗口发出点击，小程序处理该位置对应的商品跳转。这里的 Codex Skill 保存了执行用例和截图取证的步骤，实际点击由 Computer Use 工具 `mcp__cua_repl.js` 执行。前提是当前微信账号已经能打开该体验版。

## 一次实际点击，从截图到详情页

在积分商城搜索“茶”后，微信窗口显示了「茶马世家金丝皇菊冷泡菊茶20g」。下面是点击前保存的原图，大小为 414 × 780。坐标原点在**窗口截图左上角**，`x` 向右增加，`y` 向下增加。

![微信搜索结果原图，左侧商品卡片包含菊茶图片、名称、价格和兑换按钮](https://image.233377.xyz/2026/wechat-search-ui.jpg)

下面按顺序摘录了当时几个独立工具调用中的代码。`getAXStateAndScreenshot()` 同时返回辅助功能信息和窗口截图。**在读到搜索结果截图之后，Codex 才选出 `(85, 399)`**。这个点落在商品名第一行，和右下角红色的“兑”按钮有明显距离。微信收到的是这次位置输入，调用参数里没有商品 ID。

```javascript
// 连接 Mac 微信。进入体验版并搜索“茶”后，观察结果页
let wechat = await cua.getApp('com.tencent.xinWeChat');
let resultView = await wechat.getAXStateAndScreenshot({disableDiffing:true});

// 下一次调用。保存点击前的原图，点击商品名称，观察页面变化
let resultPNG = await wechat.getScreenshot({emit:false});
await wechat.click([85,399]);
await wechat.getAXStateAndScreenshot();
```

| 操作 | 实际观察 | 验收结果 |
| --- | --- | --- |
| 首次点 `(85, 399)`，落在商品名称上 | 进入了 `prodId=4467` 的详情页，但商品名和主图未加载 | 跳转成功，详情展示未通过。[首次详情截图](wechat-detail-ui.jpg) |
| 返回列表，重新观察后执行 `await wechat.click([74,288])`，落在同一商品的图片上 | 详情页显示主图、完整商品名以及「500 积分 + 11.80 元」，与列表一致 | 重试通过。[重试详情截图](wechat-detail-success.jpg) |

这两个点都触发了商品跳转。仅凭第二次成功，无法把首次加载异常归因于点了文字。下次执行用例时，应按当前画面重新找商品，并以商品名和价格实际出现作为通过条件。

## ✨和 Playwright 对照

| 问题 | Computer Use 操作 Mac 微信体验版 | Playwright 操作普通网页 |
| --- | --- | --- |
| 工具能看到什么？ | 微信窗口的辅助功能信息，以及用户能看到的窗口画面 | 浏览器里的页面元素（DOM）、文字、角色和测试标识等 |
| 怎么指定同一件商品？ | 从截图认出商品，选择卡片内的点，调用 `wechat.click([85,399])` | 网页示例为 `await page.getByText('茶马世家金丝皇菊冷泡菊茶20g', {exact:true}).click()`，前提是该文字唯一匹配且所在位置可点击 |
| 商品换位置怎么办？ | 重新截图并定位。窗口缩放、列表重排或弹窗都可能改变原坐标的含义 | 点击前重新查找当前匹配的元素。只要匹配条件仍有效，元素换位置通常无需改用例 |
| 怎么知道可以点击？ | 根据当前画面确认目标出现、没有遮挡，再选点 | `locator.click()` 默认等待目标唯一匹配、可见、稳定、启用且能接收点击 |
| 怎么知道业务成功？ | 再看详情截图，核对商品名、图片和价格。本例首次只完成了跳转 | 在详情区域断言预期商品名和价格可见。点击和业务断言是两步 |

做普通网页的重复回归，Playwright 的定位器和自动等待通常更容易维护。CSS 选择器只是定位方式之一，按角色、文字或测试标识也能找到元素。要验收用户在 Mac 微信里实际打开的体验版，Computer Use 可以直接操作那个窗口，再用截图核对最终展示。[Playwright 定位器](https://playwright.dev/docs/locators) · [自动等待与断言](https://playwright.dev/docs/actionability)
