# 河北科技大学 · 三维校园漫游

[**打开校园**](https://layprogrammer.github.io/chenzhuo/)　·　[手机轻量版](https://layprogrammer.github.io/chenzhuo/lite.html)　·　[自由探索](https://layprogrammer.github.io/chenzhuo/#play)　·　[三维漫游](https://layprogrammer.github.io/chenzhuo/#tour)　·　[宣传片《科大，见一面》](https://layprogrammer.github.io/chenzhuo/film/)　·　[环校图鉴](https://layprogrammer.github.io/chenzhuo/guide/)

[![从北门出发，第一次来，或是想回来。](film/poster.jpg)](https://layprogrammer.github.io/chenzhuo/)

第一次来科大，可以先去[公教楼](https://layprogrammer.github.io/chenzhuo/#tour/1100759795)认认门，找找食堂和宿舍区。想回学校看看，可以从[北门](https://layprogrammer.github.io/chenzhuo/#play)骑车出发，到[牧星湖](https://layprogrammer.github.io/chenzhuo/#play/470198282)找江晚，听她聊聊湖名的来历。

第三版加入自由探索、七种交通工具、48 位虚拟讲解员和九条校园故事路线。直接打开网址即可体验，无需安装或登录。首页不预载宣传片。放映页提供 8 个可跳转章节，片长 2 分 32 秒。

## 手机访问与分享 · [v3.0.1](https://github.com/LayProgrammer/chenzhuo/releases/tag/v3.0.1)

[保存入口二维码](https://github.com/LayProgrammer/chenzhuo/releases/download/v3.0.1/chenzhuo-qr.png)　·　[下载分享海报](https://github.com/LayProgrammer/chenzhuo/releases/download/v3.0.1/chenzhuo-poster-v3.0.1.jpg)　·　[下载静态部署包](https://github.com/LayProgrammer/chenzhuo/releases/download/v3.0.1/chenzhuo-pages-v3.0.1.zip)

原海报上的二维码仍可使用。新版将三维程序的压缩下载量从 4.95 MB 降到约 0.57 MB。下载中断时，页面会尝试自动切换到轻量入口。

手机默认使用「流畅」画质。打开首页就能看光追全景、实景对照、四季短片和环校图鉴。进入漫游或自由探索时才加载实时三维场景。想看更细的材质，可以在漫游界面点「景」，把画质切换到「高清」或「原画」。

如果微信里加载中断，可以用[轻量入口](https://layprogrammer.github.io/chenzhuo/lite.html)，也可直达[轻量漫游](https://layprogrammer.github.io/chenzhuo/lite.html#tour)和[轻量探索](https://layprogrammer.github.io/chenzhuo/lite.html#play)。轻量入口把三维程序放在同一页内，降低阴影分辨率并关闭实时水面倒影。实时三维仍需 WebGL 2。若浏览器不支持，请点微信右上角「…」选择「在浏览器打开」，或留在首页浏览全景。

## 第一次上手

| 想做什么 | 怎么操作 |
| --- | --- |
| 到校门或某栋楼 | 在漫游中打开「建筑索引」，或进入自由探索，按 T 搜地名，选好后再按一次 T 瞬移。 |
| 骑车、开车 | 按 M 打开地图找车，靠近车辆按 F 上下车。WASD 移动，Shift 冲刺，空格刹车，Esc 打开设置。 |
| 听校史故事 | 到讲解员身边按 E，或点「听讲解」。故事卡可查看出处，也能在同一地点切换漫游和自由探索。 |
| 收集明信片 | 在「校园故事」选择「那年迎新」，从东门校名石走到时间广场、公教楼和风雨操场，听完四站可保存明信片。 |
| 看校园四季 | 从首页进入「四季校园」或「四季短片」，也可打开七处光追全景，滑动环顾四周。 |
| 拍照 | 探索时按 P 取景、Enter 拍照，在漫游里用「保存 4K」。 |

触屏可用屏幕上的摇杆和按钮。推荐使用开启图形加速的新版 Chrome 或 Edge。三维场景需要 WebGL 2。设备无法运行三维时，可看图鉴、宣传片、全景和实景对照。进度保存在当前浏览器，中文朗读取决于设备提供的语音。

[校园故事与出处](校园故事与出处.md)　·　[四季漫游短片](media/seasons.mp4)　·　[光追图集](高清渲染/光追渲染一览.jpg)　·　[公开发行包](https://github.com/LayProgrammer/chenzhuo/releases)

## 数据与署名

个人独立创作，人物及对话情境为虚构。场地高差、部分楼栋细节和树位根据影像推估。建议用来熟悉校园大致布局。报到地点、宿舍安排、路线和校门通行请以学校通知及现场标识为准。

- 宣传片使用本项目的实机画面和渲染镜头。普通话配音由 Qwen3-TTS 生成。原创配乐使用 VSCO 2 社区版 CC0 乐器采样。字幕与片名采用 Noto Sans SC、Ma Shan Zheng。
- [全校模型 GLB](模型/河北科技大学-全校区.glb) · [建筑资料](建筑信息数据库.json) · [校门图集](高清渲染/校门一览.jpg)
- 地图数据 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 使用。
- 摄影者云在动，见 [Commons 原图清单](references/commons.json)。实拍缩放、裁切、转码以及东门题字纹理的改编保留 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。[题字原图](https://commons.wikimedia.org/?curid=114933038)
- 通用材质与环境光来自 [Poly Haven](https://polyhaven.com/license)。网页使用 [Three.js](three-license.txt)。
- [建模资料、适用范围与许可说明](资料来源索引.md)列出了原始资料以及有待核实的部分。
