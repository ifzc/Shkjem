# Shkjem · 科健工程管理企业官网

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

基于 Vue 2 和 Element UI 的企业官网，包含访客页面和内容管理后台。首页用 Swiper 做整屏切换，图片按需加载，视频由 vue-video-player 播放。

[新版后端 KeJian.Core.Api](https://github.com/ifzc/KeJian.Core.Api) · [页面路由](./src/router.js) · [历史版本](https://github.com/ifzc/Shkjem/releases)

| 入口 | 能看到什么 |
| --- | --- |
| `/#/` | 企业首页、轮播与导航 |
| `/#/news`、`/#/case` | 新闻、工程案例与详情 |
| `/#/goin`、`/#/download` | 公司介绍、资料下载 |
| `/#/login`、`/#/admin` | 登录与内容管理，需要配套后端和账号 |

## 本地启动

### 1. 安装依赖

项目使用 Vue CLI 3，锁文件中包含旧淘宝镜像地址。以下命令已在 Node.js 24 和 npm 环境验证，跳过旧锁文件，从 npm 官方源按 `package.json` 解析版本。实际安装版本可能与历史构建不同。

```sh
npm install --package-lock=false --ignore-scripts --registry=https://registry.npmjs.org
```

### 2. 指向自己的后端

启动前修改 [src/main.js](./src/main.js) 的两个地址。以下示例使用新版后端的本地端口，图片根地址请按实际文件服务调整。

```js
axios.defaults.baseURL = 'http://localhost:5001/api/'
Vue.prototype.imgserver = 'http://localhost:5001/'
```

**接入新版接口时**，请对照 [KeJian.Core.Api](https://github.com/ifzc/KeJian.Core.Api) 的 Swagger 核对请求和响应。部分页面保留了早期接口约定，修改全局地址后还要检查以下位置。

- [新闻列表](./src/views/News.vue) 使用 `News?type=…&num=6`。新版按类型和数量查询的接口是 `GET /Search`，参数为 `type` 和 `count`。
- [后台组件](./src/views/Admin) 中的 Cases、Enterprise、Honor、News 和 Team 单独设置了上传 `action`。上传前请将旧地址替换为自己的服务，核对新版 `FileController` 的字段与响应格式。

### 3. 启动开发服务器

```sh
npm run serve
```

打开终端输出的 Local 地址，通常是 [localhost:8080](http://localhost:8080)。若能打开首页但没有新闻，先检查浏览器网络面板中请求的地址、状态码和响应内容。

## 构建与部署

```sh
npm run build
```

产物位于 `dist/`，可以交由静态服务器托管。[nginx.conf](./nginx.conf) 提供了页面回退示例。仓库中的 [Dockerfile](./Dockerfile) 仍使用旧镜像源，构建镜像前请同步调整安装命令和站点域名。

若旧版 webpack 报 `ERR_OSSL_EVP_UNSUPPORTED`，可在临时 PowerShell 会话执行 `$env:NODE_OPTIONS = "--openssl-legacy-provider"` 后重试，完成后关闭该会话。公开部署前建议升级旧依赖。

## 参与贡献

页面位于 [src/views](./src/views)，复用组件位于 [src/components](./src/components)。提交页面修改时请附路由、浏览器版本和前后截图。`npm run lint` 可能自动修复文件，提交前请检查差异并运行 `npm run build`。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。复用站点时，请将企业标识、文案、照片和视频替换为自己有权使用的素材。
