# 心理咨询预约平台 · GitHub Pages 静态演示版

本项目是原 Vue 预约平台的独立静态演示分支。无需 Django、PostgreSQL、后端 API 或服务器。全部功能通过浏览器本地模拟接口运行。

**仅用于课程展示或功能体验，不得用于真实心理咨询服务或采集真实个人信息。** 演示账号和权限均为客户端模拟，不构成生产安全认证；数据保存在本浏览器本网站的 localStorage，不同设备和浏览器之间不会同步。清理浏览器数据、隐私模式或重置演示会清除数据。

## 体验方式

访问首页，点击对应角色即可登录；工作台右上角提供角色切换菜单。手动登录时三个账号的密码均为 `Demo123456`。

| 角色 | 用户名 | 可体验功能 |
|---|---|---|
| 来访者 | visitor | 填写最新预约问卷、上传虚构附件、查看预约和咨询师介绍、取消及基于旧资料重新提交、私信 |
| 工作人员 | staff | 原始资料、勾选四列脱敏草稿、保存和复制、定向发布、资格审核、预约匹配及确定时间、私信 |
| 咨询师 | consultant | 个人资料、资格材料、查看已定向发布的脱敏信息及报名、查看预约、私信 |

另外预置一个待审核咨询师 `consultant_pending`（相同演示密码）。每个新浏览器自动生成三个虚构病例，包括待处理、招募中、已匹配，可直接体验，也可新增报名。所有附件仅在本地保存，单文件上限 512 KB，浏览器存储总容量有限。退出登录后可以在首页点击“重置演示数据”。

## 直接部署成 GitHub Pages

如果使用预构建部署压缩包，无需执行任何 npm 指令。解压后将文件（index.html、assets 目录、login-background.jpg、.nojekyll、README.md）上传到一个新的 GitHub 仓库的根目录。不要上传 ZIP 本身或再套一层文件夹。

仓库 Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → Folder: /(root) → Save。
等待 GitHub 完成发布，访问 Pages 页面展示的网址。使用 hash 路由，支持项目仓库子路径和页面刷新。

## 修改源码

源码包提供完整 Vue/Vite 项目。安装 Node.js（推荐 22 LTS 或更新的受支持版本），在解压后的源码根目录执行：

```bash
npm ci
npm run dev
npm run build
```

构建完成后将 dist 目录中的文件上传至用于 GitHub Pages 的仓库根目录（而非上传整个 dist 文件夹）。确保包含 .nojekyll 文件（可用 `touch dist/.nojekyll` 创建，如使用 Windows 可创建同名空文件）。

问卷数据：src/demo/questionnaire.json；本地模拟接口及种子数据：src/demo/api.ts；路由使用 hash。登录背景替换 public/login-background.jpg 后重新构建；在预构建部署包中可直接替换根目录 login-background.jpg。

无需填写任何 API URL，不要将真实数据库、.env、账户或患者材料上传到 GitHub。
