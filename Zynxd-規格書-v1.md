# Zynxd 規格書 v1

## Maintenance-first Contract-aware Desktop Runtime

---

## 0. 文件目的

本文件定義 Zynxd 的定位、邊界、核心問題、設計原則、系統模型、MVP 範圍與長期規劃。

Zynxd 的目標不是製作一個完整 Personal OS，也不是取代 Hyprland、Quickshell、DBus、systemd、通知系統、自動化工具或任務管理系統。

Zynxd 的目標是解決 Linux rice / Personal OS / modular desktop 長期開發時最容易失控的問題：

```text
glue script 腐化
隱藏依賴
狀態來源混亂
事件名稱不可追蹤
UI 過肥
模組替換困難
debug 困難
長期維護成本過高
```

因此，Zynxd 的核心不是「讓模組可以通信」。

模組本來就可以直接通信。

Zynxd 的核心是：

```text
讓模組之間的通信、狀態、能力、命令與依賴關係
變成可註冊、可查詢、可驗證、可觀測、可替換、可維護的系統契約。
```

---

# 1. 一句話定位

Zynxd 是一個 maintenance-first、contract-aware 的 desktop runtime。

它讓 Linux rice / Personal OS 中的 UI、connector、plugin、driver、policy、automation 模組，透過被註冊的 State、Event、Command、Capability 合約互通，並提供 schema 驗證、依賴檢查、runtime introspection、trace 與 debug 能力。

更簡短地說：

```text
Zynxd 不是桌面後端。
Zynxd 是桌面模組的合約註冊、狀態託管、事件分發、能力發現與命令路由 runtime。
```

---

# 2. 核心價值

Zynxd 的價值不是讓桌面系統「功能更多」。

它的價值是讓桌面系統「不容易腐爛」。

## 2.1 取代不可維護的 glue script

傳統 rice 常見結構：

```text
Hyprland config
Quickshell callback
Waybar script
Rofi script
notification script
theme script
random bash
random Python
random jq
systemd user service
cron job
```

短期很快，長期會變成：

```text
不知道誰呼叫誰
不知道這個變數從哪裡來
不知道這個腳本能不能刪
不知道改一個通知規則會炸誰
不知道 UI 沒顯示是資料沒來還是 UI 壞了
```

Zynxd 要把這些隱藏關係收斂成明確合約。

---

## 2.2 讓依賴可見

沒有 Zynxd 時，模組可能直接互接：

```text
mode script -> notify script
mode script -> theme script
mode script -> Quickshell
Quickshell -> Hyprland IPC
Quickshell -> MPRIS
Quickshell -> LMS scraper
theme script -> mode script
```

Zynxd 希望改成：

```text
plugin 註冊自己提供什麼
plugin 註冊自己需要什麼
consumer 訂閱已註冊 contract
zynxd 提供依賴圖與 broken dependency check
```

目標是能回答：

```text
這個 state 是誰提供的？
誰正在訂閱它？
這個 command 由誰處理？
這個 plugin 拔掉會影響誰？
哪個 subscriber 訂閱了不存在的 event？
哪個 command 沒有 handler？
哪個 state 已經 stale？
```

---

## 2.3 降低長期維護成本

Zynxd 不一定降低第一天寫功能的成本。

它可能要求你多寫 manifest、schema、contract。

但它要降低的是：

```text
一個月後修改功能的成本
半年後 debug 的成本
一年後替換模組的成本
專案變大後理解依賴的成本
別人加入開發時理解架構的成本
```

Zynxd 的價值排序是：

```text
第一：可維護性
第二：可觀測性
第三：可驗證性
第四：可替換性
第五：可擴充性
第六：通信便利性
```

通信便利性不是核心。

---

# 3. 非目標

Zynxd 必須明確避免膨脹。

## 3.1 Zynxd 不是 Personal OS 本身

Zynxd 不決定：

```text
你現在該讀書
你該開勿擾
你該切哪個 workspace
你該做哪個作業
你該用什麼任務管理流程
```

這些屬於 policy / automation / user workflow。

---

## 3.2 Zynxd 不內建任何領域狀態

Zynxd core 不知道：

```text
workspace.current
task.today
notification.dnd
theme.accent
music.playing
calendar.current
focus.current_task
```

這些名稱不是 Zynxd 內建知識。

它們只有在 plugin / connector 註冊後才存在。

正確說法：

```text
zynxd-hypr 註冊 desktop.workspace.current
zynxd-lms 註冊 edu.task.today
zynxd-notify 註冊 desktop.notification.dnd
zynxd-theme 註冊 desktop.theme.accent
```

錯誤說法：

```text
Zynxd 管理 workspace
Zynxd 管理 task
Zynxd 管理 notification
Zynxd 知道目前 focus mode
```

Zynxd 只知道：

```text
有一個 state key
有一份 schema
有一個 owner
有若干 subscribers
有 updated_at
有 health / stale / error 狀態
```

---

## 3.3 Zynxd 不負責外部服務邏輯

Zynxd 不知道：

```text
Hyprland IPC 怎麼用
LMS 怎麼登入
Spotify API 怎麼呼叫
Notion database 怎麼查
Google Calendar 怎麼同步
```

這些屬於 connector。

---

## 3.4 Zynxd 不負責 UI

Zynxd 不畫：

```text
bar
dashboard
notification center
launcher
settings panel
```

這些屬於 frontend / consumer。

例如：

```text
Quickshell
GTK app
TUI
Web dashboard
CLI
```

---

## 3.5 Zynxd 不負責 workflow 編排

例如：

```text
進入 coding mode
-> 切 workspace
-> 開勿擾
-> 關 Discord
-> 開 terminal
```

這不應該寫進 Zynxd core。

這應該屬於：

```text
policy engine
automation engine
desktop mode engine
```

Zynxd 可以路由 command、記錄 trace、提供 state/event。

但不應該自己決定規則。

---

# 4. 核心問題定義

Zynxd 要解決的不是「如何做出更多桌面功能」，而是以下維護問題。

---

## 4.1 Glue Script 腐化

問題：

```text
一開始用幾個 script 很快
後來 script 互相呼叫
再後來沒人知道依賴關係
```

Zynxd 方案：

```text
所有 plugin 必須註冊 provides / requires
所有 state/event/command 必須有 schema
所有依賴都可被 inspect
所有 broken dependency 都可被檢查
```

---

## 4.2 狀態來源不可信

問題：

```text
UI 顯示 workspace = 3
但 Hyprland 其實還在 workspace = 2

UI 顯示 DND = true
但通知系統其實沒開

UI 顯示 task submitted
但 LMS 其實還沒繳交
```

Zynxd 方案：

```text
Owner Updates State
Command Does Not Equal State Change
State Reports Observed Reality
```

State 只能由 owner 更新。

其他模組只能 execute command，不能直接偽造外部世界 state。

---

## 4.3 Event / State / Command 混淆

問題：

```text
按下按鈕
-> 直接改 state
-> 假設外部世界成功
-> UI 顯示成功
```

這會造成假狀態。

Zynxd 方案：

```text
Command = 請求做某事
Event = 剛剛發生某事
State = 目前觀測到什麼
```

三者必須分離。

---

## 4.4 UI 過肥

問題：

Frontend 同時負責：

```text
畫 UI
接 Hyprland IPC
接 LMS
接 MPRIS
存 cache
解析資料
處理錯誤
執行命令
管理訂閱
```

Zynxd 方案：

```text
UI 只 query state
UI 只 subscribe event/state
UI 只 execute command
UI 不直接理解每個外部服務
```

---

## 4.5 模組替換困難

問題：

```text
Quickshell 直接依賴 Hyprland IPC
theme script 直接依賴 mode script
notify script 直接依賴某個自製 JSON
```

結果是：

```text
換一個 provider 要改很多 consumer
```

Zynxd 方案：

```text
consumer 依賴 capability / contract
不依賴具體 plugin 名稱
```

例如：

```text
quickshell-bar requires desktop.workspace@1
```

而不是：

```text
quickshell-bar depends on zynxd-hypr
```

---

## 4.6 Debug 困難

問題：

```text
桌面沒顯示功課
不知道是 LMS 壞了
不知道是 state 沒更新
不知道是 Quickshell 沒訂閱
不知道是 schema 改了
不知道是 connector 掛了
```

Zynxd 方案：

```text
zynxdctl state
zynxdctl events
zynxdctl schema
zynxdctl graph
zynxdctl broken
zynxdctl trace
zynxdctl who-provides
zynxdctl who-subscribes
```

Debug 工具不是附加功能，而是核心價值。

---

# 5. 核心模型

Zynxd core 只理解以下模型：

```text
Plugin
Contract
State
Event
Command
Capability
Schema
Owner
Subscription
Health
Trace
```

---

## 5.1 Plugin

Plugin 是接入 Zynxd 的執行單位。

例如：

```text
zynxd-hypr
zynxd-notify
zynxd-theme
zynxd-lms
zynxd-player
zynxd-policy
quickshell-bar
```

Plugin 可以是：

```text
provider
consumer
controller
policy
frontend
debug tool
```

同一個 plugin 可以同時扮演多種角色。

---

## 5.2 Contract

Contract 是被註冊的系統契約。

它描述：

```text
這個 plugin 提供什麼 state
這個 plugin 發布什麼 event
這個 plugin 處理什麼 command
這個 plugin 需要什麼 capability
schema 是什麼
版本是多少
```

Zynxd 的所有 runtime 行為都應該基於 contract。

---

## 5.3 State

State 描述「目前觀測到的狀態」。

例如某 plugin 可能註冊：

```text
desktop.workspace.current
desktop.window.active
desktop.notification.dnd
edu.task.today
media.player.playing
```

但這些不是 Zynxd 內建名稱。

State 必須有：

```text
key
owner
schema
value
updated_at
health
stale policy
```

State 原則：

```text
只有 owner 可以 update state
其他模組只能 query / subscribe
其他模組若想改變外部世界，必須 execute command
```

---

## 5.4 Event

Event 描述「剛剛發生了什麼」。

例如某 plugin 可能註冊：

```text
desktop.workspace.changed
desktop.window.focused
edu.task.deadline_changed
media.track_changed
```

Event 必須有：

```text
topic
source
schema
payload
timestamp
```

Event 不應被當成 state 的替代品。

Event 是瞬間訊號。

State 是目前結果。

---

## 5.5 Command

Command 描述「請求某個能力做某件事」。

例如某 plugin 可能註冊：

```text
desktop.workspace.switch
desktop.window.close
desktop.notification.dnd.set
desktop.theme.set
edu.task.focus
```

Command 必須有：

```text
name
handler
input schema
output schema
permission requirement
timeout
result
trace id
```

Command 不直接改 state。

Command 執行成功後，也不代表 state 必然已改變。

State 必須由 owner 觀測外部世界後回報。

---

## 5.6 Capability

Capability 描述抽象能力。

例如：

```text
desktop.workspace@1
desktop.window@1
desktop.notification@1
desktop.theme@1
media.player@1
edu.task_provider@1
```

Capability 不是 plugin 名稱。

錯誤：

```text
depends on zynxd-hypr
```

正確：

```text
requires desktop.workspace@1
```

Capability 讓 provider 可替換。

---

## 5.7 Schema

Schema 描述 state value、event payload、command input/output 的格式。

Zynxd 必須支援 schema validation。

沒有 schema 的 state/event/command 不能進入 stable contract。

Schema 的目的：

```text
防止自由命名造成混亂
防止 payload 格式暗藏在程式碼裡
讓 CLI 能顯示文件
讓 SDK 能產生型別
讓 broken dependency 能被檢查
```

---

## 5.8 Owner

Owner 是 state 的唯一可信更新者。

例如：

```text
desktop.workspace.current owner = zynxd-hypr
edu.task.today owner = zynxd-lms
desktop.notification.dnd owner = zynxd-notify
```

Zynxd 不判斷這些 state 的語意。

但 Zynxd 負責保證：

```text
只有 owner 可以更新該 state
```

---

## 5.9 Subscription

Subscription 描述誰在訂閱什麼。

Zynxd 必須記錄：

```text
subscriber
target state/event
schema version expectation
created_at
last_delivery
status
```

這是 dependency graph 的基礎。

---

## 5.10 Health

每個 plugin、state、command handler 都應該有 health 狀態。

例如：

```text
ok
stale
error
missing_provider
schema_mismatch
permission_denied
timeout
disconnected
```

Zynxd 不需要修好錯誤，但必須讓錯誤可見。

---

## 5.11 Trace

Trace 用來追蹤 command 與 event flow。

例如：

```text
quickshell-bar execute desktop.workspace.switch
-> zynxd route command
-> zynxd-hypr handle command
-> Hyprland IPC
-> Hyprland event
-> zynxd-hypr update desktop.workspace.current
-> subscribers notified
```

Trace 是長期 debug 的核心能力。

---

# 6. 系統架構

```text
Frontend / Consumer
  - Quickshell
  - CLI
  - TUI
  - Web dashboard
  - Settings UI
  - Debug UI

        ↓ query / subscribe / execute

Zynxd Core
  - Contract Registry
  - State Registry
  - State Store
  - Event Bus
  - Capability Registry
  - Command Router
  - Subscription System
  - Schema Validator
  - Dependency Graph
  - Trace / Inspect System

        ↑ register / update / publish / handle

Plugin / Connector / Engine
  - zynxd-hypr
  - zynxd-notify
  - zynxd-theme
  - zynxd-player
  - zynxd-lms
  - zynxd-policy
  - zynxd-mode
```

---

# 7. Manifest-first 設計

Zynxd 應採用 manifest-first。

每個 plugin 必須用 manifest 宣告自己提供與需要什麼。

範例：

```yaml
plugin: zynxd-hypr
version: 0.1.0

implements:
  - desktop.workspace@1
  - desktop.window@1

provides:
  states:
    desktop.workspace.current:
      type: integer
      owner: self

    desktop.window.active:
      type: object
      fields:
        class: string
        title: string

  events:
    desktop.workspace.changed:
      payload:
        old: integer
        new: integer

handles:
  commands:
    desktop.workspace.switch:
      input:
        workspace: integer
      output:
        accepted: boolean
```

Consumer 範例：

```yaml
plugin: quickshell-bar
version: 0.1.0

requires:
  capabilities:
    - desktop.workspace@1
    - desktop.window@1

subscribes:
  states:
    - desktop.workspace.current
    - desktop.window.active

executes:
  commands:
    - desktop.workspace.switch
```

這讓 Zynxd 能建立依賴圖。

---

# 8. 命名策略

Zynxd core 不內建名稱，但專案可以提供 recommended profiles。

## 8.1 Core 不內建領域名稱

Core 不應硬編碼：

```text
workspace
window
task
theme
notification
music
calendar
```

Core 只理解：

```text
state key
event topic
command name
capability id
schema
owner
version
```

---

## 8.2 Standard Profiles

為了避免完全自由造成混亂，Zynxd 可以提供官方標準 profile。

例如：

```text
desktop.workspace@1
desktop.window@1
desktop.monitor@1
desktop.notification@1
desktop.theme@1
desktop.mode@1
media.player@1
edu.task_provider@1
```

這些不是 core 內建邏輯。

它們是官方推薦合約。

Core 不需要知道 workspace 是什麼。

但 CLI / docs / SDK 可以提供 profile 文件。

---

## 8.3 Extension Namespace

個人或第三方可以自由擴充 namespace。

例如：

```text
kalir.mode.current
kalir.project.focus
school.course.current
factory.machine.status
```

但任何擴充都必須註冊 schema。

自由不是無規範。

自由是：

```text
你可以定義自己的 contract
但你必須讓 runtime 知道它的 schema、owner、版本與依賴
```

---

# 9. Runtime API Primitive

Zynxd 對外提供以下 primitive：

```text
register_plugin
register_contract
query_state
update_owned_state
publish_event
subscribe
execute_command
inspect
trace
validate
```

---

## 9.1 register_plugin

Plugin 啟動時註冊身份、版本、manifest。

---

## 9.2 register_contract

註冊 state/event/command/capability schema。

---

## 9.3 query_state

Consumer 查詢目前 state。

---

## 9.4 update_owned_state

Owner 更新自己擁有的 state。

非 owner 不得更新。

---

## 9.5 publish_event

Plugin 發布已註冊 event。

未註冊 event 預設應拒絕，或在 dev mode 中警告。

---

## 9.6 subscribe

Consumer 訂閱 state change 或 event topic。

Subscription 應被 Zynxd 記錄，作為 dependency graph 的資料來源。

---

## 9.7 execute_command

Consumer 請求執行 command。

Zynxd 根據 capability registry 找到 handler，進行 schema validation、permission check、routing、trace。

---

## 9.8 inspect

查詢目前 runtime 結構。

---

## 9.9 trace

追蹤 command / event / state update 流程。

---

## 9.10 validate

驗證 manifest、schema、dependency、version compatibility。

---

# 10. CLI 規格

zynxdctl 是 Zynxd 的核心產品，不是附屬工具。

因為 Zynxd 的價值是維護與 debug。

必要命令：

```bash
zynxdctl plugins
zynxdctl states
zynxdctl events
zynxdctl commands
zynxdctl capabilities
zynxdctl schema <name>
zynxdctl state <key>
zynxdctl watch <key>
zynxdctl who-provides <state|command|capability>
zynxdctl who-subscribes <state|event>
zynxdctl graph
zynxdctl broken
zynxdctl unused
zynxdctl stale
zynxdctl trace <trace_id>
zynxdctl command <command> --json <payload>
```

---

## 10.1 zynxdctl graph

顯示依賴圖。

範例：

```text
desktop.mode.current
  owner:
    zynxd-mode
  subscribers:
    zynxd-theme
    zynxd-notify
    quickshell-bar

desktop.theme.set
  handler:
    zynxd-theme
  callers:
    zynxd-policy
    zynxdctl
```

---

## 10.2 zynxdctl broken

顯示壞掉的 contract / dependency。

範例：

```text
Broken dependency:
  quickshell-bar requires desktop.workspace@1
  but no provider implements it.

Schema mismatch:
  zynxd-theme expects desktop.mode.current@1
  provider exports desktop.mode.current@2.

Missing command handler:
  desktop.notification.dnd.set has subscribers/callers
  but no handler is registered.
```

---

## 10.3 zynxdctl stale

顯示過期 state。

範例：

```text
edu.task.today
  owner: zynxd-lms
  last_update: 2026-06-14 23:10
  status: stale
  last_error: login expired
```

---

# 11. Error Model

Zynxd 應明確定義錯誤。

常見錯誤：

```text
UnknownState
UnknownEvent
UnknownCommand
UnknownCapability
MissingProvider
MissingHandler
NotOwner
SchemaMismatch
VersionMismatch
PermissionDenied
PluginDisconnected
StateStale
CommandTimeout
CommandRejected
InvalidPayload
```

錯誤必須可被 CLI、UI、policy 查詢。

錯誤不能只存在 log 裡。

---

# 12. 權限模型

Zynxd 初期可以簡化，但不能完全不設計。

至少要區分：

```text
誰可以 query state
誰可以 subscribe event
誰可以 execute command
誰可以 update state
誰可以 register contract
```

特別是 command 需要權限。

例如：

```text
desktop.window.close
desktop.notification.dnd.set
desktop.theme.set
system.power.suspend
browser.open_url
```

不同 command 風險不同。

MVP 可以先做：

```text
local user trusted mode
```

但架構上要保留 permission hook。

---

# 13. MVP 範圍

MVP 目標不是做完整 POS。

MVP 目標是驗證：

```text
Zynxd 是否真的能降低 rice / desktop module 的維護成本。
```

---

## 13.1 MVP 必做

```text
zynxd-core
  - plugin manifest loading
  - contract registry
  - state registry
  - state store
  - event registry
  - event bus
  - command registry
  - command router
  - capability registry
  - subscription registry
  - schema validation
  - dependency validation

zynxdctl
  - plugins
  - states
  - events
  - commands
  - capabilities
  - schema
  - state
  - watch
  - graph
  - broken
  - command

zynxd-hypr
  - registers desktop.workspace@1
  - registers desktop.window@1
  - owns workspace/window states
  - handles workspace switch command
  - publishes workspace/window events

demo consumer
  - Quickshell or TUI
  - consumes workspace/window states
  - executes workspace switch command
```

---

## 13.2 MVP 不做

```text
完整 Personal OS
完整 automation engine
完整 policy language
完整 LMS integration
完整 notification center
完整 theme engine
AI decision system
高階 context resolver
跨裝置同步
雲端服務
```

---

## 13.3 MVP 成功標準

MVP 成功不是畫面漂亮。

MVP 成功是：

```text
1. 所有 state/event/command 都能被 zynxdctl 列出
2. 每個 state 都有 owner
3. 每個 command 都有 handler
4. 每個 subscription 都能被追蹤
5. 拔掉 provider 後 zynxdctl broken 能指出誰壞
6. schema 改掉後能檢查出不相容
7. Quickshell 不直接依賴 Hyprland IPC
8. 新增 consumer 不需要重寫 provider
9. 新增 provider 不需要改 consumer，只要實作同一 capability
```

---

# 14. 長期規劃

## Phase 1：Contract Runtime

目標：

```text
先證明 contract-aware runtime 成立。
```

內容：

```text
manifest
registry
state/event/command
schema validation
dependency graph
zynxdctl inspect/debug
```

---

## Phase 2：Desktop Profiles

目標：

```text
建立可共用的 Linux desktop standard profiles。
```

內容：

```text
desktop.workspace@1
desktop.window@1
desktop.monitor@1
desktop.notification@1
desktop.theme@1
media.player@1
```

---

## Phase 3：SDK / Codegen

目標：

```text
降低 plugin 開發工作量。
```

內容：

```text
Rust SDK
Python SDK
TypeScript SDK
manifest validator
type generation
plugin template
quickshell binding
```

---

## Phase 4：Policy / Automation Layer

目標：

```text
讓個人規則建立在 Zynxd contract 上，而不是散落在 script 裡。
```

注意：

```text
Policy 是 Zynxd 生態的一層
不是 core 的責任
```

---

## Phase 5：Personal OS Layer

目標：

```text
在 Zynxd 上建立真正的 POS experience。
```

可能內容：

```text
desktop mode
focus session
task integration
calendar integration
notification rules
theme automation
workspace automation
```

但這些都不應污染 core。

---

# 15. 開發體驗要求

Zynxd 要成功，DX 必須比直接寫 glue script 更值得。

## 15.1 Manifest 寫一次，多處使用

Manifest 應能生成：

```text
CLI docs
schema validation
SDK type
dependency graph
runtime registration
debug output
```

---

## 15.2 Plugin init

應提供：

```bash
zynxdctl plugin init zynxd-theme --lang rust
zynxdctl plugin init zynxd-lms --lang python
```

生成：

```text
manifest template
SDK boilerplate
state update example
event publish example
command handler example
```

---

## 15.3 Dev mode

開發時應提供：

```bash
zynxdctl dev
```

功能：

```text
hot reload manifest
show contract changes
warn unknown event
warn schema mismatch
warn missing provider
print trace
```

---

# 16. 與直接互接的差異

直接互接適合小系統。

例如：

```text
Quickshell -> Hyprland IPC
```

很簡單。

Zynxd 適合以下情況：

```text
多個 consumer 需要同一份 state
多個 provider 可能替換
需要長期維護
需要 debug graph
需要 schema validation
需要多人寫 plugin
需要將 personal rice 變成可擴充系統
```

如果使用者只想做一個漂亮 bar，Zynxd 可能太重。

如果使用者想做一個長期演化的 modular rice / POS，Zynxd 才有價值。

---

# 17. 最重要的設計紅線

## 17.1 Core 不得內建領域邏輯

禁止：

```text
core 內建 workspace
core 內建 task
core 內建 notification
core 內建 focus mode
```

允許：

```text
官方 profile 定義 desktop.workspace@1
plugin 註冊並實作 desktop.workspace@1
core 託管該 contract
```

---

## 17.2 Core 不得成為規則垃圾桶

禁止把個人 workflow 寫進 core。

---

## 17.3 State 不得無 owner

任何 state 必須有 owner。

---

## 17.4 Event / Command / State 必須分離

Command 不是 state update。

Event 不是 state。

State 不是 event log。

---

## 17.5 Debug / Inspect 是核心功能

沒有 inspect 的 Zynxd 沒有存在價值。

---

# 18. 最終判斷

Zynxd 不會讓 Personal OS 變簡單。

Personal OS 本來就複雜。

Zynxd 的價值是承認這種複雜度，並提供一個能承載複雜度的 runtime 骨架。

它把原本散落在 dotfiles、scripts、UI callback、外部工具設定裡的隱藏依賴，收斂成：

```text
State
Event
Command
Capability
Schema
Owner
Subscription
Trace
```

Zynxd 的核心成功條件不是功能數量。

而是：

```text
能不能讓系統壞掉時更容易知道哪裡壞
能不能讓新模組接入時更容易知道該接什麼
能不能讓舊模組替換時更容易知道會影響誰
能不能讓半年後的自己仍然看得懂整套 rice
```

因此，Zynxd 的最終定位是：

```text
Maintenance-first Contract-aware Desktop Runtime
```

不是桌面後端。

不是 Personal OS。

不是 event bus。

不是 automation engine。

而是讓 modular desktop / Linux rice / Personal OS 可以長期維護的 runtime contract layer。
# 19. Ecosystem Layer

Zynxd 的長期目標不是只服務單一 POS，而是形成可安裝、可組合、可檢查的 desktop module ecosystem。

Plugin 應該像模組一樣安裝：
- 安裝後可被 zynxd 發現
- 啟動後自動註冊 contract
- 透過 capability 與其他模組自動接合
- 透過 zynxdctl 檢查健康狀態與依賴問題

Zynxd ecosystem 的基本單位不是 script，而是 plugin package。

每個 plugin package 至少包含：
- plugin manifest
- executable / service
- provided contracts
- required contracts
- schemas
- version
- health check
- documentation

生態中的模組分為：
- connector / driver
- engine
- frontend / consumer
- profile / contract package

Zynxd core 不內建領域邏輯，但官方可以維護 standard profiles，讓不同 plugin 有共同語言。
