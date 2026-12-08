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
- 入口 `index.html` 设 no-cache，哈希资源长缓存

## 6. 待办 / 已知问题
1. WeCom 扫码登录（方案已确认，未实现，见 §8）
2. 裸域名 `ozranger.top` 无 A 记录，目前只有 `www.ozranger.top` 可用
3. 行程单重构版式需在真实打印机验证（拼接/不拼接两种）
4. 历史遗留账号的 `must_change_password=1` 会显示「需改密」，可逐个协助改密或批量清 0
5. 同事服务器曾因"只更前端未重启后端"导致 `/api/admin/users` 404——更新务必重启 Node

## 7. 常见坑
- `node:sqlite` 是实验特性，需 Node ≥ 22.5；启动的 ExperimentalWarning 忽略即可
- `.env` / `data/app.db` / `src/dist` / `node_modules` / `src.zip` 都不入库
- PowerShell 管道给 ssh 会弄坏引号/换行：远程执行改用 base64 传输脚本
- 本机到 GitHub/该域名的连接偶发 reset，重试或改用服务器侧验证
- 前端更新后让用户 Ctrl+Shift+R（`index.html` 已 no-cache）

## 8. WeCom 扫码登录（已确认的需求，待实现）
- 形态：企业微信扫码登录（wwlogin），桌面 Chrome/Edge 使用（因为 File System Access API）
- 三分支：
  - ① `identities` 已绑定 → 直接签发 JWT
  - ② 手机号命中已有账号 → 确认页「是否绑定到 XXX」→ 确认即绑定（方案 A，无需输入原密码）
  - ③ 都未命中 → 静默建档（仅企微可登录，`password_hash` 随机，`phone` 用 `wecom:<userid>` 占位）→ 直接登录
  - ④ 手机号已被其他企微绑定 → 提示联系管理员解绑
- 同一账号只允许绑定 1 个企微身份；保留手机号+密码登录作兜底
- 手机号来源优先级：CSV 名单(`wecom_userid`→phone) → 通讯录 API `user/get` → 无(走③)
- 新表：
  ```sql
  identities(id, user_id, provider, external_id, display_name, created_at,
             UNIQUE(provider, external_id), UNIQUE(user_id, provider))
  wecom_roster(wecom_userid PK, name, phone, updated_at)
  ```
- 名单导入：管理员页面上传 CSV（浏览器 FileReader 解析 → POST JSON），表头 `wecom_userid,name,phone`
- 接口规划：`GET /api/auth/wecom/config`、`POST /api/auth/wecom/callback`、`POST /api/auth/wecom/bind`；管理员名单 CRUD
- 前置：企微后台自建应用（CorpID/AgentId/Secret）、可信域名 `www.ozranger.top`、`WW_verify_*.txt` 放 `src/public`、扫码回调域、通讯录权限（可选）
- Secret 只存服务器 `.env`，永不下发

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
- 下一步优先级：先做 WeCom 扫码登录，还是先修 §6 的遗留项
- 若做 WeCom：先要 CorpID/AgentId/Secret + 校验文件名 + 首版 CSV 名单