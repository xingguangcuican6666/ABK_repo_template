# ABK 模块目录模板

使用 **Use this template** 创建公开仓库，在 main 根目录维护 abk-modules.json。默认条目指向可用的示例模块。将顶层 name 改成目录名，再把 modules 数组中每项的 repoUrl、author、id、名称、描述和版本替换为实际信息。

在 ABK 的构建模块仓库管理中添加这个目录仓库的 GitHub 地址并刷新，应看到 Example Build Note。选择模块后由构建端读取对应模块仓库。请使用严格 JSON，删除或归档的条目移到索引之外。

## English · Module catalog

Select **Use this template** and create a public repository. Keep abk-modules.json at the root of main. The initial entry points to the working example module. Customize the catalog name, then update repoUrl, author, ID, name, description and version for each module.

Add this catalog's GitHub URL in ABK's build module repository manager. Refresh and look for Example Build Note. The builder fetches the selected module from repoUrl. Keep strict JSON and move retired entries outside the index.

[ABK](https://github.com/xingguangcuican6666/ABK) · [开发指南](https://github.com/xingguangcuican6666/ABK/blob/dev/docs/templates.md)
