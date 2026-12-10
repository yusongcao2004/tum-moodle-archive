# tum-moodle-archive

[English](README.md) · 简体中文 · [Deutsch](README.de.md)

一个 Chrome/Edge 扩展（Manifest V3），扫描你自己的 TUM Moodle 课程，并把文件按学期、课程和类别保存到本地文件夹。

我做它是因为一门一门点进课程、逐个下载讲义、习题和答案太繁琐，而且我想要一份干净的本地学习资料副本，结构和 Moodle 上的一致。

## 工作原理

扩展在你已经登录的浏览器会话里运行。它像 Moodle 网页界面一样读取课程列表和文件列表，然后通过浏览器正常的下载机制下载文件。

- **使用你现有的会话。** 它从不询问你的密码，也从不碰双重认证。你登录了 Moodle，它就能用；没登录，就不能用。
- **不上传任何东西。** 所有文件直接进入你本地的 `Downloads` 文件夹。没有服务器，没有账号，没有遥测。
- **增量下载。** 它会记录已经下载过的文件，所以再次运行只会获取新文件。
- **类别筛选。** 可以包含或跳过 Lectures、Exercises、Solutions、Exams、Formula Sheets、Scripts 和 Others 等类别。
- **双语界面。** 中文和英文。
- **识别德语命名。** 文件分类能识别德语课程资料的命名（Klausur、Übung、Lösung、Formelsammlung、Skript），让文件归到正确的类别。

## 输出结构

文件的组织方式让本地副本与课程结构一致：

```
Downloads/TUM_Archive/<Semester>/<Course>/<Category>/<file>
```

## 安装

这是一个未打包的扩展（不在 Chrome Web Store 上）。

1. 克隆或下载这个仓库。
2. 打开 `chrome://extensions`（或 `edge://extensions`）。
3. 开启 **Developer mode**。
4. 点击 **Load unpacked**，选择项目文件夹。
5. 登录 TUM Moodle，打开扩展，开始扫描。

## 局限

- 它只能看到你的账号本来就能访问的内容；不会授予任何额外权限。
- Moodle 的页面结构会随时间变化。如果课程页面的布局变了，扫描功能可能需要更新。
- 它是为 TUM 的 Moodle 实例及其课程布局设计的，不适用于一般的 Moodle。

## 免责声明

这是一个个人的非官方工具，用来归档你**自己的**课程资料。它与慕尼黑工业大学（Technical University of Munich）没有隶属、背书或任何关联。请尊重你下载的资料的版权以及你所在机构的使用条款。

## 许可

MIT，见 [LICENSE](LICENSE)。
