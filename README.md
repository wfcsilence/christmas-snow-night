# 圣诞雪夜

[![圣诞夜的纸艺小镇，圣诞老人驾雪橇经过木屋，前景有小狗和松鼠](docs/snowy-village.png)](https://wfcsilence.github.io/christmas-snow-night/)

**[在线试玩](https://wfcsilence.github.io/christmas-snow-night/)** · [离线下载](https://github.com/wfcsilence/christmas-snow-night/releases/download/v1.0.1/christmas-snow-night.html) · [查看源码](index.html) · [反馈问题](https://github.com/wfcsilence/christmas-snow-night/issues/new/choose)

《圣诞雪夜》是一段约一分钟的互动纸艺故事。圣诞老人沿着雪路给四户人家送礼，前方的木屋、树和桥依次从纸面翻起，雪橇离开后再折回雪地。镜头在靠近门口时推近，远景和前景逐渐虚化。

## 跟着雪橇逛小镇

- 点击播放键可暂停或继续，拖动进度条可回看，点进度条下方的菱形可跳到指定站点。
- 右上角可开关飘雪和铃声。用「＋」「−」、滚轮或双指手势缩放，点百分比可恢复默认缩放。
- 松枝小屋附近有小狗和松鼠，红莓邮局附近有狐狸和知更鸟，铃铛面包房有兔子，星灯小屋有小鹿。

[![星灯小屋前的雪橇与小鹿](docs/starlight-cottage.png)](docs/starlight-cottage.png)

## 离线使用

下载发行页中的 `christmas-snow-night.html` 后，用支持 WebGL 的浏览器双击打开。样式、脚本和画面资源均内嵌在 HTML 文件中。GitHub Pages 从 `main` 根目录发布同一份内容。[查看发行版本](https://github.com/wfcsilence/christmas-snow-night/releases/tag/v1.0.1)

## 项目贡献与致谢

- @wfcsilence 提出创作方向、提供视觉参考，并逐轮试玩和反馈。
- @codex 参与纸艺场景、动画与互动的实现、测试和发布。
- 感谢 @xikhar 创作 Papercraft 技能。折起纸景与纸偶关节参考了该技能的设计方法。微缩景深使用按当前 WebGL 渲染流程改写的 PaperPost 散焦计算与深度感知圆盘采样。[Papercraft 技能源码](https://github.com/xikhar/papercraft)

页面内嵌 Three.js，版权与 MIT 许可文本随 `index.html` 保留。[Three.js 项目](https://github.com/mrdoob/three.js)


