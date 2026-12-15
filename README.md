# Nick · 个人空间

**[访问主页](https://yuxiyan886.github.io/)** · [关于我](https://yuxiyan886.github.io/#about) · [兴趣索引](https://yuxiyan886.github.io/#likes) · [联系我](https://yuxiyan886.github.io/#contact)

你好，我是 Nick。我的歌单里有后朋克，也有粤语老歌。小时候爱玩《王国保卫战》，后来迷上了策略游戏。因为太喜欢《搏击俱乐部》，我还专门给它剪过一支视频。

最近我在学编程，也在试着用 AI 做些自己喜欢的东西。这个和 ChatGPT 一起做的个人主页，就是其中一个小项目。

## 从兴趣逛起

| 站内直达 | 这里有什么 |
| --- | --- |
| [听音乐](https://yuxiyan886.github.io/#interest0) | Beyond 的《秘密警察》和我的日常歌单 |
| [玩游戏](https://yuxiyan886.github.io/#interest1) | 童年的塔防游戏，还有《文明 VI》和 P 社的策略游戏 |
| [看影视剧](https://yuxiyan886.github.io/#interest2) | 喜欢的经典电影、诺兰的作品和布拉德·皮特 |
| [剪视频](https://yuxiyan886.github.io/#interest3) | 换一种方式重看喜欢的电影 |
| [捣鼓 AI](https://yuxiyan886.github.io/#interest4) | 从 DeepSeek 到 ChatGPT 的使用经历 |
| [计算机](https://yuxiyan886.github.io/#interest5) | 学习编程，从动手做这个网站开始 |

首屏可以手动切换或暂停轮播。点开封面或照片，用左右方向键或在手机上左右滑动就能换图，按 `Esc` 退出预览。开启系统的「减少动态效果」后，首屏默认不自动播放，滚动视差也会关闭。

## 在本地打开

下载仓库并解压，双击 [`index.html`](./index.html) 即可。页面用原生 HTML、CSS 和 JavaScript 编写，样式、脚本、SVG 和图片都内嵌在这一个文件里，无需安装依赖或运行构建命令。离线也能浏览页面，访问外部链接时需要联网。

如果想通过本地网址预览，可在装有 Python 3 的电脑上进入仓库根目录，运行以下命令。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

打开 [本地预览](http://127.0.0.1:8000/)，修改文件后刷新页面。按 `Ctrl+C` 停止服务。

## 更新与发布

1. 在 `index.html` 中搜索 `id="about"`、`id="likes"` 或 `id="contact"`，定位自我介绍、兴趣卡片或联系方式。编辑器开启自动换行后，内嵌图片可能占据很多行，修改文字时可以先关闭自动换行。
2. 新增兴趣卡片时，为 `<article>` 设置唯一的 `id`，同步更新 `.jump` 下的导航链接和上方的兴趣表。替换图片时，一并检查 `alt`、按钮的 `aria-label` 和对应的来源链接。
3. 在手机和桌面宽度下检查菜单跳转、轮播和图片预览。将改动提交到 `main` 后，可在 [Actions](https://github.com/yuxiyan886/yuxiyan886.github.io/actions) 查看 GitHub Pages 的部署进度，完成后打开[线上主页](https://yuxiyan886.github.io/)核对。

## 素材与反馈

站内展示的[《秘密警察》专辑封面](https://music.apple.com/us/album/1443305875)、[《王国保卫战》游戏图片](https://store.steampowered.com/app/246420/)和[《搏击俱乐部》海报](https://en.wikipedia.org/wiki/File:Fight_Club_poster.jpg)等第三方素材归各自权利人所有。复用页面时，请替换为自己有权使用的素材。

发现链接失效或页面显示异常，欢迎[提交 Issue](https://github.com/yuxiyan886/yuxiyan886.github.io/issues)，附上设备、浏览器和复现步骤。也可以在 [GitHub 上找到我](https://github.com/yuxiyan886)。
