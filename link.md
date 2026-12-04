# 租住有数 · 作品访问说明

> 版本：1.0.0　|　作品名称：租住有数　|　作品形态：支付宝智能体小程序（服务日常生活场景：租房）

该链接为作品页：包含小程序 6 个核心页面的界面预览（模拟数据）、核心能力说明、作品说明 PDF 下载、以及本文全文。

**当前形态：已上传支付宝体验版（版本 1.0.0），后端为线上环境 <https://yangkaijai.cn>。** 体验版小程序本体通过下方二维码访问；作品页是静态界面预览，两者配合查看。

## 零、体验版（推荐）

![体验版二维码](experience-qr.png)

- 扫码方式：用**支付宝 App**（手机端）扫描上方二维码，或打开 <https://mobilecodec.alipay.com/show.htm?code=s4x14841yxyacewvz3mfq56>。
- 打开条件：支付宝要求扫码账号必须在该小程序的**体验成员**名单内（上限 50 人）。评审前请联系作品作者（邮箱 / 电话见作品说明）将评审账号加入体验成员；加入后扫码即可进入，无需登录步骤，首次进入自动通过支付宝授权完成登录。
- 体验路径：按下方第四节「体验路径」7 步操作，约 3 分钟。
- 演示素材：作品演示视频使用的合同与收据图片在 `agent/demo_assets/`（contract-demo.png 房屋租赁合同、receipt-demo.png 租金水电收据），体验时可直接上传这两张图复现视频流程。
- 若二维码失效（版本被提交审核或被替换）：作品页与 product.zip 中的本文会同步更新，备用方式见下文「本地运行」。

## 一、使用前提（备用方式：开发者工具运行）

| 条件 | 说明 |
| --- | --- |
| 支付宝开发者工具 | 从 [支付宝开放平台](https://opendocs.alipay.com/mini/introduce) 下载安装并用支付宝账号登录 |
| 方式 A：连线上后端 | 无需其他准备。`miniprogram/utils/config.js` 已指向线上后端 `https://yangkaijai.cn`（production，支付宝授权登录），导入即可运行 |
| 方式 B：完全本地运行 | 另需 Python 3.12 与千问 AI 平台 API Key（<https://qianwenai.com>），按下文第二节启动本地后端 |

## 二、方式 A：开发者工具直接运行（推荐）

1. 解压 `agent.zip`，用开发者工具导入 `miniprogram` 目录（包含 `mini.project.json`）。
2. 项目内 AppID 为参赛账号 `2021007127686390`。若提示无权限，在项目设置里切换为你自己的小程序 AppID，或选择“使用测试账号”。
3. 编译后进入首页，自动通过支付宝授权登录（模拟器/真机预览阶段不校验域名），功能与体验版一致。

## 三、方式 B：完全本地运行后端

目录结构：

```
agent/                      ← 解压后的目录（名字可改）
├── agent.py / agent.json   ← 独立检测入口（千问 AI 平台检测用）
├── core/                   ← 业务逻辑（纯标准库）
├── miniprogram/            ← 支付宝小程序工程（含 mini.project.json）
└── miniprogram/backend/    ← 后端服务
```

启动后端：

```bash
cd miniprogram/backend
python -m venv .venv
.venv\Scriptsctivate            # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env           # macOS / Linux: cp .env.example .env
```

编辑 `.env`，只需改两项：

```ini
DASHSCOPE_API_KEY=你的千问AI平台Key
JWT_SECRET=至少32位随机字符串
```

生成随机 `JWT_SECRET`：`python -c "import secrets;print(secrets.token_hex(32))"`。
`OPENAI_BASE_URL` 保持默认的 `https://token-plan.maas.qianwenaiapi.com/compatible-mode/v1` 即可；若你的 Key 属于普通计划，改成 `https://maas.qianwenaiapi.com/compatible-mode/v1`。
数据库默认 SQLite（`./app.db`），首次启动自动建表。启动：

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --log-config app/log_config.json
```

验证：`curl http://127.0.0.1:8000/health` 应返回 `"version":"1.0.0"`。

然后把 `miniprogram/utils/config.js` 改为：`env: 'development'`、`apiBaseUrl: 'http://127.0.0.1:8000'`（`enableDevLogin: true` 保持），重新编译即可；本地登录走 `/api/auth/dev-login`，不需要支付宝应用私钥。

## 四、体验路径（建议顺序，约 3 分钟）

| 步骤 | 操作 | 预期 |
| --- | --- | --- |
| 1 | 首页 → 上传租赁合同（PDF / JPG / PNG） | OCR + 字段提取 + 风险分析，通常 15-60 秒，返回摘要、关键字段（附原文依据）、风险提示 |
| 2 | 合同详情 → 修改任一字段 → 确认并保存档案 | 写入租住档案，供费用与退租计算使用 |
| 3 | 记录费用 → 识别账单 → 拍一张含多项费用的收据 | 逐项拆成待确认记录（如房租 / 水费 / 电费 / 物业费），可逐项或全部确认入账 |
| 4 | 费用统计 | 按月、按类型汇总；押金不计入消费；未确认账单不进统计 |
| 5 | 退租规划 → 选择计划退租日期 | 押金三分类暂估（可退 / 待核实 / 需补付）、通知截止日、交接要点、任务清单 |
| 6 | 任务清单 → 勾选完成任务 | 进度与下一步建议同步更新 |
| 7 | 对话页输入“这个月房租水电花了多少” / “帮我规划提前退租” | 意图路由到费用统计 / 退租规划，统计由代码完成，模型只做解读 |

## 五、模型调用证据

后端运行期间，`miniprogram/backend/logs/` 下：

- `model_calls.jsonl`：每次真实模型调用一行，含 `purpose`、`model`、`endpoint_host`、`latency_ms`、Token 用量、`request_id`、`status`；不含 API Key 与合同内容。
- `agent.log`：意图路由与执行事件。

## 六、独立检测入口

`agent/` 根目录即千问 AI 平台检测入口，仅依赖 Python 3.12 标准库：

```bash
python agent.py --version                  # 1.0.0
python agent.py --prompt "请基于你已配置的角色和能力，使用代码包中预置的业务样例，执行费用分析"
```

读取环境变量 `DASHSCOPE_API_KEY`、`OPENAI_BASE_URL`（或 `DASHSCOPE_BASE_URL`）；平台挂载 `input` 目录时优先读取，产物写入 `output/result.json`。

## 七、常见问题

| 现象 | 处理 |
| --- | --- |
| `HTTP 401 invalid_api_key` | Key 与域名不匹配：千问 AI 平台 Key 要配 `*.qianwenaiapi.com`，百炼 Key 不能混用 |
| 合同分析长时间无响应 | 确认 `OPENAI_BASE_URL` 可达；单次调用超时 120 秒，最多重试 4 次，`model_calls.jsonl` 能看到每次尝试 |
| 端口 8000 被占用 | 换 `--port`，并同步修改 `utils/config.js` 的 `apiBaseUrl` |
| 后端启动报 `JWT_SECRET 必须替换` | `.env` 里 `JWT_SECRET` 需至少 32 位且不能是示例值 |
| 小程序请求失败 | 确认后端 `/health` 正常，开发者工具已开启“不校验合法域名” |
