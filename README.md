# FANDOM OS 26 · GitHub Pages 部署包

这是已经构建好的静态网站，包含当前GSAP暂停切幕修复。无需在GitHub上运行npm构建。

## 上传与发布

1. 创建或打开GitHub仓库，将本文件夹**里面的所有文件与子文件夹**上传到main分支。仓库根目录应直接看到 `index.html`、`assets/`、`licenses/` 和 `.nojekyll`。
2. 打开仓库 **Settings → Pages**。
3. 在Build and deployment中选择 **Deploy from a branch**，分支选择 **main**，目录选择 **/(root)**，然后Save。
4. 发布完成后，访问GitHub Pages给出的站点地址。此版本使用相对资源路径和Hash路由，可用于项目仓库子路径。

ZIP只是传输包，请先解压再上传内容；不要只把ZIP文件提交到仓库。不要把外层目录再嵌套到仓库根目录之下。保留 `.nojekyll` 及许可目录。

[GitHub官方发布说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 数据与后续更新

用户资料、上传图片保存在访问者浏览器的IndexedDB中，不包含在本部署包中，也不会随本文件夹上传。线上站点不会自动读取localhost的记录；如有本地记录，请先在原站点保留JSON备份。

此包不包含node_modules、浏览器测试配置、测试导出图片/视频、设计预览工作台或本机字体扫描清单。完整开发源码仍保留在原项目目录；后续修改后重新构建，再更新本部署包。
