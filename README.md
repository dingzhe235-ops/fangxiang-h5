# 坊巷随行｜H5 部署与使用

## 本地体验
完整解压后双击 index.html（Chrome / Edge），不要单独移动 index.html，assets 必须保留在同一目录。也可直接打开另附的单文件版 HTML，其图片和 MP3 已内嵌。电脑可用 Python 在项目目录运行 `python -m http.server 8000`，访问 `http://localhost:8000`。移动端建议使用部署后的 HTTPS 链接。

## GitHub Pages（公开链接尚未生成）
1. 登录 https://github.com/new ，创建 Public 仓库，例如 fangxiang-h5，初始化 README 可选。
2. 在仓库 Code 页选择 Add file → Upload files，把本项目中的 index.html 和 assets 文件夹上传到仓库根目录，提交到 main。不要上传整个压缩包，也不要把 index.html 放在额外的外层文件夹。
3. Settings → Pages → Build and deployment → Source 选择 Deploy from a branch，Branch 选择 main / (root)，保存。
4. 部署成功后，在 Settings → Pages 查看 GitHub 给出的实际网址。用手机浏览器打开，测试路线、音频、收藏、刷新保留和分享。
5. 将真实网址填写到 Word 作业文档的「H5 广告链接」栏，再导出 PDF。没有部署前不要提交虚构地址。

## 功能与验证
- SVG 热点、路线切换（3条）、地图与地点按钮、6段本地合成语音、暂停及进度控制、收藏与移除、localStorage、返回首页与分享。
- Playwright Chromium 使用 set_content 加载内嵌版同一网页（本环境禁止普通 URL 和 file URL 导航），390×844 与 1440×900 宽度检测通过，热点切换、路线切换、跳转地标、MP3播放及暂停、收藏添加和移除通过，未捕获 JS 异常。
- 普通 URL 导航受限，因此真实域名下 localStorage 跨刷新、HTTPS 分享与公开访问尚未验证；代码已实现，部署后检查。截图为真实浏览器操作截图，并非效果图。
- 视觉调整：初稿移动端与桌面截图检查；修正移动端标题和 CTA 定位及桌面画面构图；再压缩路线区域和隐藏非活动提示，最终重新截图验证。后两项在同一轮重新渲染，未完成三次独立视觉复检。
- 示意图不是实时地图，游览时间为概念估计，图片是原海报的概念插画，不是地标真实照片。
