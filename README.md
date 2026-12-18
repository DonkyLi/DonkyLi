# 你好，我是 donky 👋

我给独立游戏开发者和像素画师做小工具。我的爱发电主页是 **[donky · 像素动画工具和独立游戏素材](https://afdian.com/a/donky)**，欢迎来聊聊你想做的道具。

## LootTurn · 像素道具动画工坊

想让背包里的金币转一圈，不用逐帧重画。把一张透明 PNG 拖进 LootTurn，调好厚度、转速和高光，就能看到道具转起来的样子。

![由 LootTurn 生成的红心、金币和宝石旋转动画](https://raw.githubusercontent.com/DonkyLi/DonkyLi/main/assets/lootturn-preview.gif)

**[下载免费试用版 · ZIP · 44 KB](https://github.com/DonkyLi/DonkyLi/releases/download/lootturn-demo-v1.0/LootTurn-1.0-Demo.zip)**  ·  [版本说明](https://github.com/DonkyLi/DonkyLi/releases/tag/lootturn-demo-v1.0)  ·  [我的爱发电主页](https://afdian.com/a/donky)

解压后，用桌面版 Chrome 或 Edge 打开 `LootTurn-Demo.html`。支持中文和英文，断网也能用，图片只在本机处理。

- 用自己的 PNG 预览横转、纵转或平转，暂停后可以逐帧检查。
- 用内置金币、红心和宝石免费导出透明 PNG 图集。试用版仅预览自定义素材，完整版支持批量导出、GIF、独立帧和计时 JSON。
- 想直接在游戏里试？把随包附带的 `Sun-crest.png` 切成一行 24 格，每格 48 × 48 像素。打开最近邻采样，按每秒 16 帧循环播放，刚好 1.5 秒转一圈。

### 我是怎么做这个效果的

工具根据图标的透明边界生成有厚度的模型，再从不同角度渲染。所有帧共用同一缩放比例，避免旋转时道具忽大忽小。正反面互为镜像，带字的图案转到背面时文字也会反过来。

示例动画可用于个人和商业游戏，具体许可见试用包中的 `LICENSE.txt`。代码、示例图形和文案在生成式 AI 辅助下完成，动画运行时无需调用 AI 服务。

---

**LootTurn** turns a transparent PNG into a spinning pixel-art pickup. [Download the offline demo](https://github.com/DonkyLi/DonkyLi/releases/download/lootturn-demo-v1.0/LootTurn-1.0-Demo.zip), extract the ZIP and open `LootTurn-Demo.html` in a desktop Chromium browser. Preview your own artwork or export the three bundled examples as transparent sprite sheets.
