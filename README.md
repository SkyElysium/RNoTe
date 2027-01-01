# RNoTe

![Static Badge](https://img.shields.io/badge/Python-3.8.9-blue?logo=python&logoColor=white)
![Static Badge](https://img.shields.io/badge/Frame-tkiniter-coral?style=flat)

简体中文 | [English](README_EN.md)

&emsp;&emsp;一个轻量快捷的文本编辑器，软件界面设计整洁，适合沉浸式编辑文本和写笔记。

## 预览

![screenshot](screenshots/screenshot.png)

## 使用

稳定软件版本下载：

|下载|URL|
|---|---|
|Github Releases|https://github.com/SkyElysium/Releases|
|RNoTe Releases|https://skyelysium.pythonanywhere.com|

此项目存在如下依赖（requirements.txt）：
```
pip install chardet
```

打包按以下步骤（Pyinstaller 为例）：

1. 在项目根目录执行打包命令：

```
pyinstaller main.spec
```

2. 在 dist/main/_internal 目录下，将 data 和 lang 转移到 main 下

> [!NOTE]
> _internal 只存在于 Pyinstaller 6.0.0+

## 功能

- [x] 多编码检测
- [x] 多标签页（可移动）
- [x] 基础编辑功能

---

欢迎为此项目提出建议

> Bilibili：[SkyElysium](https://space.bilibili.com/1994381139?spm_id_from=333.1007.0.0) | Email：skyelysium@outlook.com
