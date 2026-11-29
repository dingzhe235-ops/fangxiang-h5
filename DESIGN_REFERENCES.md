# 坊巷随行｜网页设计参考报告

调研日期：2026-11-29。原始视觉来源：用户提供《智联万象无界_三坊七巷平面广告(1).pdf》第1页。PDF 内嵌的无文案纸雕插画直接提取为 poster.jpg；品牌文字与核心文案重新排版，印章标识、地图和控件为本项目原创。地标图像采用原插画局部，明确标为概念插画，非地标实景。

## 访问方式与限制
已通过网页检索工具实际读取 Apple、故宫、Travel Japan 的页面内容及 Awwwards 获奖条目 / 项目团队公开案例。容器的外部 DNS 与浏览器导航受到限制，无法在浏览器中执行第三方网站动画或截取原站页面。以下链接指向实际读取的页面；含官方展示图的案例可打开查看其发布的图片。没有伪造参考截图，也没有声称逐帧复刻。项目自身的真实浏览器截图位于 screenshots/。

|参考来源及状态|观察到的设计或内容组织|对应实现与原创改造|
|---|---|---|
|[Apple iPhone](https://www.apple.com.cn/iphone/)：已读取|大标题、核心卖点、重复的主视觉与明确行动入口；滚动视差是本作自主实现，不宣称已验证 Apple 动画|第一幕大标题和全屏主视觉；第二幕滚动视差；移动端将产品换为纸雕建筑，以朱红按钮替代品牌原组件|
|[故宫博物院](https://www.dpm.org.cn/)：已读取|导览、建筑、文化专题等分层内容；东方视觉方向来自用户原图与项目主题，未获得原站视觉截图|第二幕建筑细节、第四幕文化解说；原创宋体排版、米白底与朱红印章|
|[全景故宫](https://pano.dpm.org.cn/)：已访问，返回需要 JavaScript 的提示|未能读取实际热点和漫游画面；按用户指定的空间探索方法自主实现|第二幕三个可点击建筑热点、第三幕地图地标；不是360度实景漫游|
|[Travel Japan](https://www.japan.travel/en/)：已读取|按目的地、旅游主题组织内容，图片与旅行信息结合|第三幕三类主题路线、时长和推荐地点；原创街区示意地图，不提供实时导航|
|[Awwwards 首页](https://www.awwwards.com/)：访问超时|首页未能查看；部分获奖条目可读取，其余由制作团队和行业案例交叉补充|下列四个获奖作品用作设计方法参考，不复制代码或品牌资产|

## Awwwards 获奖项目研究

1. **The Museum of the World** — 2015-12-25 Site of the Day。已访问 [Awwwards 获奖记录（含三张项目图）](https://www.awwwards.com/sites/the-museum-of-the-world)；[项目原网址](https://britishmuseum.withgoogle.com/)（未验证原站可用性）。获奖记录描述以时间和文化藏品构成交互探索。本作以南后街为轴、序号热点串联地点；用平面 SVG 替代其复杂交互时间轴。地图颜色和信息内容均为本作自主设计。
2. **MoMA Magritte** — Site of the Day。已访问 [Hello Monday 制作案例（含项目图）](https://hellomonday.com/work/moma-magritte)。制作团队说明使用分层叙事、旁白、音乐及超现实转场。本作借鉴声音与视觉并行的叙事结构，在第四幕使用本地普通话合成音频及真实播放进度，转场改为克制的淡入和位移。奖项页候选 URL 访问失败，未直接验证原展站。
3. **Foam** — Site of the Day。已访问 [Dutch Digital Design 公开案例（含项目图）](https://dutchdigital.design/cases/foam-org)，[原网站](https://www.foam.org/)（未实际加载）。案例明确描述水平浏览、滚动动效、细线和箭头、内容随浏览切换。本作改为手机竖向叙事，以细线分隔、章节编号和可点击收藏清单呈现展览式节奏。不复制 Foam 的照片、商标或源码。Awwwards 候选条目访问失败。
4. **UNESCO Virtual Museum** — Site of the Day。已访问 [Press Play On Tape 项目案例（含项目图）](https://pressplayontape.studio/case-studies/unesco)，[项目原网址](https://museum.unesco.org/)（未验证）。案例描述随展品与区域变化的声音体验。本作在用户主动选定景点后切换讲解音轨，不自动播放，也未实现自适应背景乐。

## 设计映射
- 第一幕：Apple 大标题与 CTA + 原海报画面；无第三方素材。
- 第二幕：故宫的建筑文化主题、全景故宫的指定探索方向、MoMA 的分层叙事；采用三处热点与滚动视差。
- 第三幕：Travel Japan 的主题分流、Museum of the World 的文化探索序号；采用原创 SVG 示意地图、三色路线和动态时长。
- 第四幕：MoMA 与 UNESCO 案例的声音叙事；六段本地 MP3，播放、暂停、拖动进度，切换地标。
- 第五幕：Foam 的自由浏览思路；改造成 localStorage 旅行清单与收藏反馈。
- 第六幕：Apple 的品牌回收与原海报结尾；回到首页、收藏、分享链接。

## 内容资料
- 福州市人民政府：https://www.fuzhou.gov.cn/zgfzzt/zjrc/mdfc/lswh/200903/t20090320_129333.htm
- 景区官方站：https://fzsfqx.com.cn/
- 福州市鼓楼区政府：https://www.gl.gov.cn/xjwz/rw/mdgl/gjms/202408/t20240812_4874520.htm
- 福州市人民政府：https://www.fuzhou.gov.cn/zwgk/gzdt/rcyw/202510/t20251010_5095796.htm

导览文案为根据上述资料重新撰写的短介绍；推荐游览时间为设计估计，不是官方承诺。音频由 eSpeak 离线普通话合成，音质偏机械，非真人录音。无外部脚本、字体或第三方图片依赖。
