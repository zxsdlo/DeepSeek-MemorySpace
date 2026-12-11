---
id: "50917ddc-ab4a-4b3e-9561-f951adac91ff"
title: "subagent-claude-code 无 Anthropic 账号的落地路径：用 DeepSeek Anthropic 兼容端点经 config.env 注入（含 21K token 起步成本与 permissionMode 代价）"
description: "desktop profile 的 dsh-subagent-claude-code 报 Not logged in 的完整排查与修复：CLI 完整性/认证状态核查、DeepSeek Anthropic 兼容端点实测（chat/reasoner/工具调用）、env 覆盖顺序与 README 凭据清洗约束、cordis.patch.yml 末尾注入与热加载验证、bypassPermissions 与 21K input tokens 成本代价、YAML !!js 自定义标签导致解析失败的坑。"
status: "active"
created_at: "2026-12-10T14:34:57.823Z"
updated_at: "2026-12-10T14:34:57.823Z"
content_hash: "f3883e59a63b0ca98edb1e965ef9696415eb77c3e7d01e79897b743183c3110d"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-29d80f38-1a63-4c54-a9dc-191817700ab6"
memory_body_ids:
  []
---

# subagent-claude-code 走 DeepSeek Anthropic 兼容端点

场景：2026-12-10，desktop profile 上调用 `subagent_claude_code` 直接报 `Not logged in · Please run /login`，用户没有 Anthropic 账号但提供了 DeepSeek API key。结论：**插件本身完好，缺的是认证；用 `config.env` 把 Claude Code CLI 指向 DeepSeek 的 Anthropic 兼容端点即可，且热加载生效、无需重启**。

## 1. 分层排查结果（全部实测）

| 检查项 | 结果 |
|---|---|
| 插件安装 | `@deepseek-ai/dsh-subagent-claude-code` 0.2.3-alpha.2，挂在 profile 依赖中 |
| 工具注册 | 工具名 `subagent_claude_code`，`maxDepth: provider-managed` |
| 内置 CLI | `...\profiles\desktop\node_modules\@anthropic-ai\claude-agent-sdk-win32-x64\claude.exe`，218,746,016 字节，SHA256 与 manifest 的 win32-x64 校验值一致 |
| CLI 可执行 | `claude.exe --version` → `2.1.263 (Claude Code)` |
| 认证状态 | `claude auth status` → `{"loggedIn": false, "authMethod": "none", "apiProvider": "firstParty", "projectsDirectory": "C:\\Users\\XYD\\.claude\\projects"}` |
| 环境线索 | 无 `~/.claude` 登录态；`DSH_HOME=C:\Users\XYD\.dsh` 下无 settings.yaml/yml；无 `ANTHROPIC_*` 环境变量 |
| profile patch 原状 | `subagent-claude-code` **没有任何 config**（纯插件默认：无 env、无 model） |

关键鉴别实验：塞一个假 key 后报错从 `Not logged in` 变成 `403 Request not allowed` —— 说明认证入口切换成功，**API key 这条路是通的**，只差真实 key。这一步把「插件坏了」和「没凭据」彻底分开，避免去重装或改二进制。

## 2. 端点实测（先验证再改配置）

DeepSeek 提供 Anthropic 兼容端点 `https://api.deepseek.com/anthropic`，先独立跑通再动 profile：

```
PROBE_OK      # deepseek-chat 单轮
REASONER_OK   # deepseek-reasoner 单轮
TOOL_OK       # 多轮工具调用，num_turns: 2，工具真实执行并回传
```

两条模型都能用。注意输出里带 `[claude-code:unrecognized_model] {"model":"deepseek-chat","query_source":"generate_session_title"}` —— 这是会话标题生成走了非 Anthropic 模型名的告警，**不影响主链路**。

## 3. 为什么必须写进 config.env（源码依据）

插件 spawn 子进程时环境是 `{...scrubbedParentEnv(), ...spec.env}`：

- `scrubbedParentEnv()` 会清掉凭据形状的 ambient 变量；
- `spec.env` 在清洗之后合并，所以**配置层注入是唯一能活到子进程的通道**。

插件 README 第 56 行明确写了这一点：credential-shaped ambient variables are removed before the explicit env overlay, so an API key intended for the child must be supplied there。所以「先 set 环境变量再启动」的思路是错的。

## 4. 落地配置（`C:\Users\XYD\.dsh\profiles\desktop\cordis.patch.yml` 末尾追加）

```yaml
# >>> claude-code subagent: route Claude Code CLI to DeepSeek Anthropic-compatible endpoint
- id: subagent-claude-code
  config:
    model: deepseek-chat
    permissionMode: bypassPermissions
    env:
      ANTHROPIC_BASE_URL: https://api.deepseek.com/anthropic
      ANTHROPIC_AUTH_TOKEN: <DEEPSEEK_API_KEY>
      ANTHROPIC_MODEL: deepseek-chat
      ANTHROPIC_SMALL_FAST_MODEL: deepseek-chat
# <<< claude-code subagent
```

只声明 `- id`、不写 `insert:`，是 patch 覆盖既有 entry 的写法；若写 `insert` 会变成重复条目。

校验：解析后 `YAML_OK entries=46`，按 id 过滤 `rows=1`，且 `tokenSet=true`。

备份：`cordis.patch.yml.bak-before-claude-code-env-20261210-223241`（36,978 字节，回滚即拷回）。

## 5. 生效验证（不需要重启）

改完当场调子智能体：

- `ENV_LIVE` —— 子进程读到注入变量；
- `VER=0.2.3-alpha.2` —— 真读了文件，工具链完整；
- 真实任务子智能体（agent-3）正常返回，`{"timedOut":false}`。

即 patch 是**热加载**的，改完立刻生效。

## 6. 两个必须告知用户的代价

1. **`permissionMode: bypassPermissions` 是人为选的。** 默认值 `DEFAULT_CLAUDE_CODE_PERMISSION_MODE = "dontAsk"` 会拒绝一切未预先授权的操作，子智能体读文件、跑命令全失败。改成 bypass 后它不再询问任何权限，在父会话工作区内完全自主。要只读就改成 `plan`。
2. **每次调用约 21K input tokens 起步**（实测 `input_tokens: 20980`，系统提示 + 工具定义），哪怕只回一行字；输出字段 `total_cost_usd: 0.105` 按 Anthropic 价格折算，实际扣的是 DeepSeek 额度。不适合琐碎任务。
3. API key 以**明文**落在 patch 里（与 `.credentials.yaml` 里 `DEEPSEEK_API_KEY` 的处理方式一致）；profile 目录一旦被同步或备份，key 跟着走。

## 7. 环境坑

- 从 `%TEMP%` 下跑校验脚本会 `Cannot find module 'js-yaml'`（MODULE_NOT_FOUND）——要在能解析到 profile `node_modules` 的目录里跑，或显式指定解析路径。
- patch 文件含自定义标签（`!!js get('pluginPackages')...`），普通 js-yaml 解析直接报 `unknown tag !<tag:yaml.org,2002:js>`。校验时必须用能容忍自定义 tag 的 schema，否则会误判文件损坏。**不要因为解析报错就去「修」那些 `!!js` 行。**

## 8. 相关

- 同 profile 的 patch 漂移问题（机器写入块 vs settings.json 不一致、`applied:false` 恒「重启生效」）见 `fe83293a-2f29-4b9e-bea4-c972348f9d9e`：那里的结论是 patch 机器块属派生数据、手改只改字段不动结构；本文件是**手工追加新 entry**，与之不冲突但同样要保留备份。
