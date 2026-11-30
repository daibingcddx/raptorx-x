# raptorx-x

PC、App 和后端的总项目。三个目录分别连接独立 Git 仓库，使用 Git submodule 记录对应版本。

| 目录 | 组件 | Git 地址 |
| --- | --- | --- |
| `yudao-ui-admin-vben` | PC 前端 | https://github.com/daibingcddx/raptorx-pc.git |
| `yudao-ui-admin-uniapp` | App | https://github.com/daibingcddx/raptorx-app.git |
| `ruoyi-vue-pro` | Java 后端 | https://github.com/daibingcddx/raptorx-backend.git |

## 拉取完整项目

三个源码仓库为私有仓库，需要拥有对应访问权限。

```sh
git clone --recurse-submodules https://github.com/daibingcddx/raptorx-x.git
```

如果已经克隆总仓库：

```sh
git submodule update --init --recursive
```

## 提交代码

先在对应目录提交并推送，然后在总仓库更新子模块版本。例如：

```sh
git -C yudao-ui-admin-vben add <changed-files>
git -C yudao-ui-admin-vben commit -m "Describe the change"
git -C yudao-ui-admin-vben push origin HEAD:main
git add yudao-ui-admin-vben
git commit -m "Update PC version"
git push origin main
```

子模块新克隆后通常处于 detached HEAD；需要开发时先进入相应目录切换到 `main` 分支。各组件的运行说明见对应仓库。

本地部署归档、数据库备份、构建产物和历史 Git 备份不包含在总仓库中。
