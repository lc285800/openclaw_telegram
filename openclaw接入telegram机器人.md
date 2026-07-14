# OpenClaw 接入 Telegram 机器人

本文记录一次把 Telegram Bot 接入当前这台 MacBook 上的 OpenClaw，并把私聊策略改成可直接使用的完整过程。

适合场景：

- 你已经在 Telegram 里用 BotFather 创建好了 bot
- 你已经拿到了 bot token
- 你希望当前这台机器上的 OpenClaw 直接通过 Telegram 收消息
- 你不想每次都先做 pairing 才能私聊 bot

## 目标

完成后，你应该能做到：

- OpenClaw 成功加载 Telegram channel
- Telegram bot 正常连接到当前机器上的 OpenClaw
- 你可以直接私聊机器人，不再先走 pairing code
- OpenClaw Gateway 维持正常运行

## 一、你需要准备什么

至少准备这两项：

- Telegram 机器人用户名，例如：`@chuan123_bot`
- Telegram bot token

bot token 通常来自 BotFather，格式类似：

```text
1234567890:AA......
```

## 二、把 Telegram bot 加到 OpenClaw

在终端执行：

```sh
openclaw channels add --channel telegram --name chuan123_bot --token '你的bot token'
```

说明：

- `--channel telegram`：表示新增的是 Telegram 消息入口
- `--name chuan123_bot`：只是本地配置里显示的名字
- `--token`：Telegram bot token

正常会看到类似：

```text
Added Telegram account "default".
```

这表示 OpenClaw 已经把 Telegram 账号配置写入本地配置文件。

## 三、把 Telegram 私聊策略改成直接可用

默认情况下，OpenClaw 的 Telegram 私聊策略可能是：

```text
dmPolicy: pairing
```

这意味着你第一次私聊 bot 时，会收到 pairing code，然后还要在电脑上再执行一次批准命令。

如果你希望当前这台机器作为唯一运行节点，并且你自己私聊 bot 时可以直接用，最简单的做法是把它改成：

```sh
openclaw config set channels.telegram.dmPolicy open
```

注意这里必须是：

```text
open
```

不是 `allow`。本次实际排查时，`allow` 会触发配置校验失败，因为合法值只有：

```text
pairing
allowlist
open
disabled
```

## 四、重启 Gateway 让配置生效

执行：

```sh
openclaw gateway restart
```

正常会看到类似：

```text
Restarted LaunchAgent: gui/501/ai.openclaw.gateway
```

如果你的 Gateway 还没有安装成服务，可以先参考安装文档中的 Gateway 小节。

## 五、检查配置是否已经生效

执行：

```sh
openclaw config get channels.telegram
```

正常应看到类似：

```json
{
  "name": "chuan123_bot",
  "enabled": true,
  "botToken": "__OPENCLAW_REDACTED__",
  "dmPolicy": "open",
  "groupPolicy": "allowlist"
}
```

重点看：

```json
"enabled": true
"dmPolicy": "open"
```

这表示：

- Telegram channel 已经启用
- 私聊消息可以直接进入 OpenClaw

## 六、检查 Gateway 是否正常

执行：

```sh
openclaw gateway health
openclaw gateway status
```

正常结果应包含类似：

```text
Gateway Health
OK
```

以及：

```text
Runtime: running
RPC probe: ok
Listening: 127.0.0.1:18789
```

## 七、检查 Telegram bot 本身是否可用

如果你想确认 bot token 本身没问题，可以直接调用 Telegram Bot API：

```sh
curl -sS 'https://api.telegram.org/bot你的bot token/getMe'
```

正常结果会返回 bot 身份信息，例如：

```json
{
  "ok": true,
  "result": {
    "id": 1234567890,
    "is_bot": true,
    "username": "chuan123_bot"
  }
}
```

这一步主要用于区分：

- 是 OpenClaw 配置问题
- 还是 Telegram token 本身就无效

## 八、最终验收

打开 Telegram，找到你的机器人，例如：

```text
@chuan123_bot
```

直接给它发一条普通消息，例如：

```text
你好
```

或者：

```text
你能收到我这条消息吗？
```

如果机器人已经正常回复，就说明接入成功。

本次实际结果是：

- Telegram bot 已成功接入当前这台 MacBook 上的 OpenClaw
- `dmPolicy` 已改为 `open`
- Gateway 健康检查返回 `OK`
- Telegram 私聊已能正常收到和回复消息

## 九、为什么之前会出现 pairing code

因为默认配置里：

```json
"dmPolicy": "pairing"
```

这会导致你第一次私聊 bot 时，OpenClaw 返回类似：

```text
OpenClaw: access not configured.
Pairing code: XXXXXXXX
```

并提示你执行：

```sh
openclaw pairing approve telegram <配对码>
```

这不是报错，而是默认安全策略。

如果当前 bot 只由你自己使用，并且只跑在当前这台机器上，把它改成 `open` 往往更省事。

## 十、常见问题

### 1. `dmPolicy` 设成 `allow` 失败

说明这个字段不接受 `allow`。

正确命令是：

```sh
openclaw config set channels.telegram.dmPolicy open
```

### 2. Gateway 重启后暂时显示 probe failed

刚重启完的几秒内，Gateway 可能还在 warm-up。

稍等几秒再执行：

```sh
openclaw gateway health
openclaw gateway status
```

### 3. Telegram 里发消息没有回复

依次检查：

```sh
openclaw config get channels.telegram
openclaw gateway health
openclaw gateway status
```

再检查 bot token 本身：

```sh
curl -sS 'https://api.telegram.org/bot你的bot token/getMe'
```

### 4. 机器人能启动，但群里不能直接用

因为当前配置通常还是：

```json
"groupPolicy": "allowlist"
```

这表示群组不是默认全开放，要额外做 allowlist 管理。

## 十一、本次机器上的实际状态

本次接入完成后，当前机器上的实际状态是：

```text
Telegram channel: enabled
Bot name: chuan123_bot
dmPolicy: open
groupPolicy: allowlist
Gateway Health: OK
Gateway: running
Telegram 私聊收发: 正常
```

到这里，OpenClaw 通过 Telegram 机器人接收消息的链路已经跑通。

## 十二、2026-04-26 故障修复记录

### 现象

Telegram 私聊机器人时出现过以下几类回复：

```text
You are not authorized to use this command.
ACP error (ACP_TURN_FAILED): Internal error
Background task failed: notion-like-notebook-build
```

本次排查确认，Telegram bot token 本身没有失效，问题分成两层：

- 私聊策略配置不完整：`dmPolicy` 已经是 `open`，但缺少 `allowFrom: ["*"]`，安全审计提示 `"open" requires channels.telegram.allowFrom to include "*"`。
- OpenClaw 版本和插件运行时缓存不稳定：旧版 `2026.4.15` 的 ACP/插件运行时在处理 Telegram 转发任务时失败，升级后又残留了旧的 `plugin-runtime-deps` 缓存，导致 Telegram runtime 找不到 `plugin-sdk/text-runtime.js`。

### 修复动作

补齐 Telegram 私聊开放配置：

```sh
openclaw config set channels.telegram.allowFrom '["*"]' --strict-json
openclaw config validate
```

升级 OpenClaw：

```sh
openclaw update --yes
```

本次从：

```text
2026.4.15
```

升级到：

```text
2026.4.24
```

升级后出现 Bonjour/mDNS 广播异常：

```text
CIAO ANNOUNCEMENT CANCELLED
```

因为当前机器只需要本机 Gateway 和 Telegram bot，不依赖局域网自动发现，所以禁用 Bonjour：

```sh
openclaw config set plugins.entries.bonjour.enabled false --strict-json
openclaw config validate
```

清理升级后残留的插件运行时缓存，并重启 LaunchAgent，让新版重新生成依赖：

```sh
launchctl bootout gui/$(id -u)/ai.openclaw.gateway 2>/dev/null || true
rm -rf ~/.openclaw/plugin-runtime-deps
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist
launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway
```

注意：`plugin-runtime-deps` 是 OpenClaw 生成的插件依赖缓存，不是用户数据。清理后第一次启动会比较慢，因为 Gateway 会重新安装插件 runtime 依赖。

### 验收结果

最终检查结果：

```text
OpenClaw 版本: 2026.4.24
Gateway Health: OK
Telegram: ok (@chuan123_bot)
Telegram channel: running, connected, mode: polling
Agent 健康检查: OK
```

当前 Telegram 配置重点字段：

```json
{
  "enabled": true,
  "dmPolicy": "open",
  "allowFrom": ["*"],
  "groupPolicy": "allowlist"
}
```

如果后续再次出现 `ACP_TURN_FAILED` 或 `Internal error`，优先检查：

```sh
openclaw gateway health
openclaw channels status
openclaw tasks list --status failed --json
tail -120 /tmp/openclaw/openclaw-$(date +%F).log
```

## 十三、2026-05-07 openai-codex 登录失效修复记录

### 现象

Telegram 私聊机器人时，机器人返回：

```text
Model login failed on the gateway for openai-codex. Please try again.
If this keeps happening, re-auth with openclaw models auth login --provider openai-codex.
```

Gateway 本身仍在运行，`openclaw gateway health` 可以返回 `OK`，但模型调用失败。

### 根因

查看 Gateway 错误日志：

```sh
tail -n 120 ~/.openclaw/logs/gateway.err.log
```

看到 `openai-codex` token 刷新失败：

```text
[openai-codex] Token refresh failed: 401
code: refresh_token_reused
message: Your refresh token has already been used to generate a new access token. Please try signing in again.
```

这说明旧的 OpenAI Codex OAuth refresh token 已失效，需要重新登录。

### 修复动作

重新登录 `openai-codex`：

```sh
openclaw models auth login --provider openai-codex
```

按提示在浏览器完成 OpenAI 登录。如果浏览器回调没有自动完成，按终端提示粘贴 redirect URL 或授权 code。

本次登录后新增的有效 profile 是：

```text
openai-codex:chuanliu0817@gmail.com
```

因为旧的 `openai-codex:default` 仍然留在 auth store 中且已经过期，为避免 Gateway 再选到旧 profile，显式设置当前 agent 的授权顺序：

```sh
openclaw models auth order set --provider openai-codex 'openai-codex:chuanliu0817@gmail.com'
```

然后重启 Gateway：

```sh
openclaw gateway restart
```

### 验收结果

检查模型状态：

```sh
openclaw models status
```

关键结果：

```text
Default       : openai-codex/gpt-5.4
Providers w/ OAuth/tokens (1): openai-codex (2)
openai-codex:chuanliu0817@gmail.com ok expires in 10d
openai-codex:default expired
```

检查 Gateway 和 Telegram：

```sh
openclaw gateway health
```

结果：

```text
Gateway Health
OK
Telegram: ok (@chuan123_bot)
```

再跑一次最小 agent 验证：

```sh
openclaw agent --agent main --message '请只回复 OK，用来验证 openai-codex 登录是否可用。' --timeout 120 --json
```

关键结果：

```text
status: ok
provider: openai-codex
model: gpt-5.4
finalAssistantVisibleText: OK
```

说明 `openai-codex` 登录已经恢复。

### 开机自启动确认

本次同时确认 OpenClaw Gateway 已配置为当前用户登录后自启动。

检查命令：

```sh
launchctl print gui/$(id -u)/ai.openclaw.gateway
launchctl print-disabled gui/$(id -u) | rg 'ai.openclaw.gateway'
plutil -p ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

关键结果：

```text
path = /Users/evanliu/Library/LaunchAgents/ai.openclaw.gateway.plist
state = running
job state = running
properties = ... keepalive | runatload ...
"ai.openclaw.gateway" => enabled
```

plist 中也包含：

```text
RunAtLoad: true
KeepAlive: true
```

因此当前机器上的 OpenClaw Gateway 是通过 `~/Library/LaunchAgents/ai.openclaw.gateway.plist` 管理的用户级 LaunchAgent，会在用户登录时自动启动，并在退出后由 launchd 拉起。

## 十四、2026-05-25 Telegram 收发断连与代理修复记录

### 现象

MacBook 重启后，OpenClaw Gateway 看起来已经启动，但 Telegram 机器人收不到响应。日志里能看到 Telegram provider 启动过，随后 health-monitor 判定断连：

```text
[telegram] [default] starting provider
[health-monitor] [telegram:default] health-monitor: restarting (reason: disconnected)
[telegram] [default] released stopped Telegram polling lease
```

同时 Gateway 错误日志里反复出现访问 Telegram API 超时：

```text
fetch timeout after 10000ms operation=fetchWithTimeout url=https://api.telegram.org/.../getMe
telegram deleteWebhook failed: Network request for 'deleteWebhook' failed!
telegram setMyCommands failed: Network request for 'setMyCommands' failed!
```

### 根因

自启动没有被取消。实际状态是：

```sh
launchctl list | rg -i 'openclaw|telegram|claw'
```

可以看到：

```text
ai.openclaw.gateway
ai.openclaw.keepawake
```

Gateway 进程和 `18789` 端口也都在：

```sh
ps aux | rg -i '[o]penclaw'
lsof -nP -iTCP:18789 -sTCP:LISTEN
```

问题在网络链路：命令行 `curl` 通过 Clash Verge 的 `127.0.0.1:7897` 代理可以访问 Telegram Bot API，但 OpenClaw 的 Node/Telegram 通道没有稳定走到这个代理，导致 `getMe`、`deleteWebhook`、`setMyCommands` 等请求超时。

### 修复动作

确认 Clash Verge 代理端口存在：

```sh
lsof -nP -iTCP:7897 -sTCP:LISTEN
scutil --proxy
```

用 Telegram bot token 验证代理链路：

```sh
TOKEN=$(plutil -extract channels.telegram.botToken raw -o - ~/.openclaw/openclaw.json)
curl -fsS --proxy http://127.0.0.1:7897 \
  "https://api.telegram.org/bot${TOKEN}/getMe"
```

正常应返回：

```json
{
  "ok": true,
  "result": {
    "username": "chuan123_bot"
  }
}
```

把 OpenClaw Gateway 和 Telegram 通道都显式配置为走 Clash Verge HTTP 代理：

```sh
openclaw config patch --stdin <<'JSON'
{
  "proxy": {
    "enabled": true,
    "proxyUrl": "http://127.0.0.1:7897",
    "loopbackMode": "gateway-only"
  },
  "channels": {
    "telegram": {
      "proxy": "http://127.0.0.1:7897",
      "timeoutSeconds": 30,
      "network": {
        "autoSelectFamily": false,
        "dnsResultOrder": "ipv4first"
      }
    }
  }
}
JSON
```

重启 Gateway：

```sh
launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway
```

如果担心开机时 OpenClaw 比 Clash Verge 先启动，可以在 Gateway 的启动环境里加入代理地址：

```sh
rg OPENCLAW_PROXY_URL ~/.openclaw/service-env/ai.openclaw.gateway.env
```

应包含：

```sh
export OPENCLAW_PROXY_URL='http://127.0.0.1:7897'
```

并让 wrapper 在启动 Gateway 前等待代理端口：

```sh
sed -n '1,80p' ~/.openclaw/service-env/ai.openclaw.gateway-env-wrapper.sh
```

关键逻辑：

```sh
if [ "${OPENCLAW_PROXY_URL:-}" = "http://127.0.0.1:7897" ]; then
  tries=0
  while ! /usr/bin/nc -G 1 -z 127.0.0.1 7897 >/dev/null 2>&1; do
    tries=$((tries + 1))
    if [ "$tries" -ge 90 ]; then
      break
    fi
    sleep 2
  done
fi
```

### 验收步骤

检查 Telegram 通道：

```sh
openclaw channels status
```

通过结果：

```text
Telegram default (chuan123_bot): enabled, configured, running, connected, mode:polling
```

检查 Gateway 健康：

```sh
openclaw health
```

通过结果：

```text
Telegram: configured
Gateway event loop: ok
```

主动发送一条 Telegram 测试消息：

```sh
openclaw message send \
  --channel telegram \
  --target 你的Telegram数字用户ID \
  --message 'OpenClaw Telegram 验收测试：gateway 已重启并通过代理连接成功。请回复“收到”确认收发双向正常。' \
  --json
```

通过结果：

```json
{
  "action": "send",
  "channel": "telegram",
  "dryRun": false,
  "payload": {
    "ok": true,
    "messageId": "319"
  }
}
```

再等待一轮 health-monitor，约 5 分钟：

```sh
sleep 310
openclaw channels status
openclaw health
tail -120 ~/Library/Logs/openclaw/gateway.log | rg 'health-monitor|telegram|proxy|ready|outbound|Inbound'
```

通过结果：

```text
Telegram default (chuan123_bot): enabled, configured, running, connected, mode:polling
Gateway event loop: ok
```

日志中不应再出现新的：

```text
health-monitor: restarting (reason: disconnected)
```

### 本次最终状态

```text
OpenClaw Gateway: running
Telegram channel: running, connected, mode: polling
Telegram 入站消息: 正常
Telegram 出站消息: 正常
Gateway 进程代理: http://127.0.0.1:7897
Clash Verge 代理端口: 127.0.0.1:7897
5 分钟 health-monitor 复查: 通过
```

## 十五、2026-07-14 代理恢复后 Telegram 轮询仍停止的修复记录

### 现象

给 `@chuan123_bot` 发消息后没有回复。Gateway 本身仍在运行，健康检查也能返回 `OK`，但 Telegram 通道状态是：

```text
Telegram default (chuan123_bot): enabled, configured, stopped, connected,
mode:polling, health:not-running
```

当日日志中反复出现：

```text
fetch timeout reached; aborting operation
url=https://api.telegram.org/.../getMe
health-monitor: restarting (reason: stopped)
```

### 根因

OpenClaw 和 Telegram 通道都已正确配置为通过 Clash Verge 的 `127.0.0.1:7897` 访问外网，Bot Token 也没有失效。但代理线路曾经超时，导致 Telegram polling 停止；线路后来恢复后，该轮询实例仍处于卡死状态，health-monitor 的自动重启没有将它真正拉起。

因此，`Gateway Health: OK` 不代表 Telegram 消息入口一定正常，还必须检查 `openclaw channels status`。

### 诊断方法

先分别检查 Gateway 和 Telegram 通道：

```sh
openclaw gateway health
openclaw gateway status --deep
openclaw channels status
```

检查 Clash Verge 代理端口：

```sh
lsof -nP -iTCP:7897 -sTCP:LISTEN
```

先用不含 Token 的请求检查代理能否到达 Telegram：

```sh
curl --proxy http://127.0.0.1:7897 \
  --connect-timeout 8 --max-time 15 \
  -o /dev/null -w 'http=%{http_code} total=%{time_total}\n' \
  https://api.telegram.org/
```

再验证 Bot Token。不要把 Token 直接写入文档或日志：

```sh
TOKEN=$(node -p \
  'require(process.env.HOME+"/.openclaw/openclaw.json").channels.telegram.botToken')
curl --proxy http://127.0.0.1:7897 \
  --connect-timeout 10 --max-time 35 \
  "https://api.telegram.org/bot${TOKEN}/getMe"
unset TOKEN
```

正常情况下会返回 `"ok":true` 和机器人用户名。如果这一步成功，而通道仍是 `stopped` 或 `health:not-running`，基本可以确认是轮询状态卡死，而不是 Token 或当前代理配置错误。

查看当日关键日志：

```sh
LOG=/tmp/openclaw/openclaw-$(date +%F).log
tail -n 240 "$LOG" | \
  rg -i 'telegram|timeout|health-monitor|starting provider|Inbound|outbound'
```

### 修复动作

确认代理和 `getMe` 已经恢复后，重启 Gateway：

```sh
openclaw gateway restart
```

本次重启时 OpenClaw 检测并清理了一个卡死的旧 Gateway 进程：

```text
[restart] killing 1 stale gateway process(es) before restart
Restarted LaunchAgent: gui/501/ai.openclaw.gateway
```

如果命令行找不到 `openclaw`，可以使用当前机器的完整路径：

```sh
~/.local/bin/openclaw gateway restart
```

### 验收结果

重启后检查：

```sh
openclaw gateway health
openclaw channels status
```

通道应先恢复为 `running`，并在建立 polling 后显示 `connected`：

```text
Telegram default (chuan123_bot): enabled, configured, running, connected,
mode:polling
```

本次日志已确认入站消息被重新收到：

```text
Inbound message telegram:... -> @chuan123_bot (direct, 3 chars)
```

模型处理完成后，出站回复也发送成功：

```text
telegram outbound send ok operation=sendMessage deliveryKind=text
```

最终状态：

```text
Gateway: running, health OK
Telegram channel: running, connected, mode: polling
Telegram 入站消息: 正常
Telegram 出站回复: 正常
Bot Token: 有效
Clash Verge 代理: 可用
```
