# 手机快传

局域网内把手机照片/视频增量备份到电脑。手机和电脑连同一个 Wi-Fi，不经过外网、不上传云端。

## 功能

- 手机浏览器打开电脑地址即可传，免装 App；支持「添加到主屏幕」
- 内容指纹去重，只传新增文件；大文件分片、断点续传
- 照片/视频按 年/月/日 归档，电脑端可预览、按天筛选、定位原文件
- Windows 桌面版：原生窗口（WebView2）+ 托盘常驻 + 开机自启
- 多用户：管理员在桌面端添加家人账号，各自用手机号+密码登录
- 自带 ffmpeg（视频缩略图）与 Python 运行环境，打包成 exe 可直接发给别人

## 下载

安装包在 [Releases](https://github.com/LOUDOU-OtervretO/shouji-kuaichuan/releases) 或 `v1.6.1/` 目录。

解压后双击 `ShouJiKuaiChuan.exe`。第一次运行会生成通用管理员账号并写入 `首次登录.txt`（手机号 `13800138000` + 随机 6 位密码），不包含任何个人账号。

## 从源码运行

```
python server.py            # 只跑服务，浏览器打开 http://127.0.0.1:8899
python desktop.py           # 桌面窗口（需要 pywebview / WebView2）
```

依赖：`pywebview`、`infi.systray`、`pythonnet`；打包用 PyInstaller，配置见 `packaging/`。

## 说明

- 默认备份目录：`图片\手机快传备份`，可在 `config.json` 或桌面端设置里改。
- 服务优先监听 80（手机免输端口号），被占用时自动退到 8899。
- 仓库内的安装包附带 ffmpeg（GPL），其许可证见 ffmpeg 官方文档。
