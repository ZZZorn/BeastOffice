# 百兽职场 · Beast Office

在动物同事之间开启你的办公室生活。跟随莉可熟悉工位，接下任务，用手牌组合挑战目标分数。

![百兽职场标题画面](bo-v7_title-background.png)

**[在线试玩](https://zzzorn.github.io/BeastOffice/)** · [下载 macOS 版](https://github.com/ZZZorn/BeastOffice/releases/latest)

## 试玩说明

- 界面为中文。在设置里的「配音语言」可切换中文或日语引导语音。
- 网页版进度保存在当前浏览器。清除网站数据可能会丢失进度。
- Mac 版 1.0.8 面向 macOS 13 及以上，包含 Apple Silicon 和 Intel 两种架构。下载对应的发布压缩包后，请保留完整的「百兽职场.app」。

## 在本地预览网页

仓库根目录包含静态网页、游戏脚本、样式和音画资源。使用已安装 Python 3 的电脑，在仓库根目录运行以下命令。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

在浏览器中打开 [本地试玩页](http://127.0.0.1:8000/)。按 Ctrl+C 停止服务。

## 发布结构

GitHub Pages 可使用 main 分支的 根目录。Mac 应用压缩包单独作为 Release 附件分发。

此仓库提供从 macOS 1.0.8 应用提取并调整资源路径后的网页构建产物。原始开发工程和 Mac 启动器源码未包含在内。
