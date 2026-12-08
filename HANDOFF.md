# 报销助手 · 个人版 Handoff

## 0. 一分钟速览
- 产品：出差报销辅助工具（Vue3 SPA + Node/Express + SQLite 多用户版）
- 个人版仓库：https://github.com/charliefuchongguang/reimbursement-tool-personal（private）
- 本地目录：`D:\AI\0、公司内部项目\自动报销工具-个人版`
- 分裂起点：旧仓 `charliefuchongguang/reimbursement-tool` 的 `8952e74`（个人版是它的完整克隆）
- 个人版线上：https://www.ozranger.top （服务器 `8.147.234.131`）
- 公司版：继续用旧仓 `reimbursement-tool`，部署在同事服务器（`baoxiao.bjzcc.cn:60443`）
- 两版今后独立演进，不再互相自动同步

## 1. 技术栈 / 目录
- 前端：Vue 3 + Vite 8 + Element Plus 2.14 + Pinia 3
- 后端：Node ≥22.5 + Express 4 + `node:sqlite`（实验特性，启动有 ExperimentalWarning，正常）
- PDF：pdfjs-dist 5.7（读）+ pdf-lib 1.17（写）；Excel：ExcelJS 4.4
- 目录：
  - `src/` 前端（`public/template.xlsx` 是报销单模板；`src/dist` 是构建产物，gitignore）
  - `server/` 后端（routes: auth/tasks/projects/admin/ai；`data/app.db` 是运行库，gitignore；`.env` 不入库）
  - `deploy/` 部署脚本与文档（DEPLOY.md、finalize-https.sh、provision-alinux.sh 等）
  - `PRDS/` 产品文档

## 2. 本地运行
```bash
cd server && npm install && npm run dev     # :3000，需 server/.env
cd src && npm install && npm run dev        # :5173，vite 代理 /api -> :3000
# 或：npm --prefix src run build && cd server && npm start   # 单端口 3000
```
- 校验命令：`npm --prefix src run build`（仓库没有单测/lint）
- `server/.env` 必填：`PORT`、`JWT_SECRET`、`ADMIN_PHONE`；可选 `ADMIN_PASSWORD`/`ADMIN_NICKNAME`/`DB_PATH`/`DEFAULT_LLM_*`

## 3. 生产部署（个人服务器 8.147.234.131）
- OS：Alibaba Cloud Linux 3.2104，Node v22.23.3，Nginx 1.26.1（宝塔，prefix `/www/server/nginx`）
- 应用目录：`/opt/reimbursement-helper`；systemd 服务名 `reimbursement`（enabled+active）
- 端口：Nginx 80/443 → 反代 `127.0.0.1:3000`
- 证书：Let's Encrypt `www.ozranger.top`，certbot 自动续期
- 站点配置：`/www/server/panel/vhost/nginx/ozranger.top.conf`（80 跳 443 + ACME + 反代）
- 更新流程：`git pull` → `npm --prefix src run build` → `systemctl restart reimbursement`
- ⚠️ 个人服务器当前 remote 仍指向旧仓，需切换到新仓（见 §9）

## 4. 数据库（SQLite, `server/data/app.db`）
- `users(id, phone UNIQUE NOT NULL, nickname, password_hash, role, must_change_password, department, reimburser, created_at)`
- `settings(key,value)`：`llm_api_key` / `llm_model` / `llm_base_url`
- `tasks(id, user_id, data JSON, generated_at, created_at, updated_at)`
- `projects(id, user_id, code, use_count, updated_at, UNIQUE(user_id,code))`
- 管理员：由 `.env` 的 `ADMIN_PHONE` 在启动时播种；存在则只提升 role，不改密码

## 5. 已实现功能（截至 8952e74）
- 多用户：注册（昵称+手机号+自定义密码+确认）/ 登录 JWT / 改密 / 个人资料
- 统一大模型 Key：管理员在「设置」配置，后端 `/api/ai/chat` 代理，Key 不下发前端
- 任务记录服务端化，按用户隔离
- 项目简写历史联想（自动完成，含历史任务合并）
- 扫描/解压/识别期间禁用下一步与操作按钮（`session.busy`）
- 打车行程单重构：解析滴滴/高德 → canvas 重绘横版 → 按金额配对，每张打车发票后紧跟其行程单；不拼接=210×140mm 单页(3mm 边距)，拼接=A4 两联；其他票据合并剔除打车行程单
- 报销单打印靠上对齐（`verticalCentered=false`，小边距）
- 管理员「账号管理」标签页：账号列表 + 任务数 + 协助改密
- 首页（第一步引导页）用 `CatFollow.vue` 鼠标跟随小猫替代静态文件夹图标（240 帧雪碧图 `src/src/assets/cat-atlas.webp`，约 1.9MB，import 进 bundle 走哈希长缓存）
- 入口 `index.html` 设 no-cache，哈希资源长缓存

## 6. 待办 / 已知问题
1. 裸域名 `ozranger.top` 无 A 记录，目前只有 `www.ozranger.top` 可用
2. 行程单重构版式需在真实打印机验证（拼接/不拼接两种）
3. 历史遗留账号的 `must_change_password=1` 会显示「需改密」，可逐个协助改密或批量清 0
4. 同事服务器曾因"只更前端未重启后端"导致 `/api/admin/users` 404——更新务必重启 Node

## 7. 常见坑
- `node:sqlite` 是实验特性，需 Node ≥ 22.5；启动的 ExperimentalWarning 忽略即可
- `.env` / `data/app.db` / `src/dist` / `node_modules` / `src.zip` 都不入库
- PowerShell 管道给 ssh 会弄坏引号/换行：远程执行改用 base64 传输脚本
- 本机到 GitHub/该域名的连接偶发 reset，重试或改用服务器侧验证
- 前端更新后让用户 Ctrl+Shift+R（`index.html` 已 no-cache）

## 8. 企微扫码登录：个人版不做
- 已明确放弃，本版只保留「手机号 + 密码」登录，后续不要再提这个需求
- 原方案的完整设计（identities / wecom_roster 表、三分支绑定、CSV 名单）仅在公司版可能用到

## 9. 个人服务器切换到新仓（待做）
```bash
# 1) 把服务器已有公钥 /root/.ssh/github_deploy.pub 加到新仓 Deploy keys（只读）
cd /opt/reimbursement-helper
git remote set-url origin git@github.com:charliefuchongguang/reimbursement-tool-personal.git
git fetch origin
git status          # 确保无本地改动
git checkout -B main origin/main
systemctl restart reimbursement
# 2) 以后更新：git pull && npm --prefix src run build && systemctl restart reimbursement
```

## 10. 新对话建议先确认
- 当前两版是否已彻底独立（个人服务器已切到新仓？公司服务器仍在旧仓？）
- 下一步优先级：先修 §6 的遗留项，还是做新功能
- 企微扫码登录已确认不做（§8），不要重复提议