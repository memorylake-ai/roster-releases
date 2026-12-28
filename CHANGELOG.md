# Changelog · 更新记录

Every release of the Roster desktop app, newest first. Installed apps update themselves; downloads are on the [README](README.md).
Roster 数字员工桌面客户端的历次更新，最新的在最上面。已安装的客户端会自动更新；下载见 [README](README.md)。

## 0.1.63 · 2026-12-29

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.63)

### 改进
- **自动任务最短可以每 1 分钟运行一次**：之前两次运行至少隔 10 分钟。现在自动任务的「频率」选「间隔」时最短可填 1 分钟，「自定义」的 cron 表达式也可以写到每分钟一次。同一个任务同时只运行一次，上一次没结束时，到点的会排队。每次运行都会调用一次大脑，间隔越短用量越多，请按需要设置。已有的任务不变。

---

### Improvements
- **Automated tasks can now run as often as every minute**: runs used to be at least 10 minutes apart. With Frequency set to Interval you can now enter as little as 1 minute, and a Custom cron expression can also run every minute. A task never overlaps itself: if a run is still going when the next one is due, the next one waits in line. Every run calls the brain once, so shorter intervals use more of your model quota. Existing tasks stay as they are.

## 0.1.62 · 2026-12-26

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.62)

### 改进
- **Claude Code 大脑可以选新一代模型**：员工设置的模型菜单里新增 claude-opus-5-6、claude-fable-5-2、claude-sonnet-5-6，「大脑」页「设置模型」的输入建议同步更新。已经选好的模型不会变。

---

### Improvements
- **Newer models for the Claude Code brain**: the model menu in an employee's settings now lists claude-opus-5-6, claude-fable-5-2 and claude-sonnet-5-6, and the suggestions in the model dialog on the Brains page are updated to match. Models you have already chosen stay as they are.

## 0.1.61 · 2026-12-25

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.61)

### 新功能
- **新增大脑：Google Antigravity**：可选的大脑从 6 种增加到 7 种。Antigravity 使用这台电脑上登录的 Google 账号（或 Gemini API key），每次工具调用都按权限策略逐条判定，命令在系统沙箱里执行。在「大脑」页可以看到它是否已安装、是否已登录，并给出安装命令；新建员工和员工设置里都能选它，模型留空即使用账号的默认模型。仅支持 macOS / Linux。

---

### New
- **New brain: Google Antigravity**: you can now choose from 7 brains instead of 6. Antigravity uses the Google account signed in on this computer (or a Gemini API key); every tool call is checked against the permission policy and commands run in the system sandbox. The Brains page shows whether it is installed and signed in, with the install commands; you can pick it when creating an employee or in an employee's settings, and leaving the model empty uses the account's default model. macOS / Linux only.

## 0.1.60 · 2026-12-17

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.60)

### 改进
- **新建的员工默认打开「全部放行」**：新建员工后，主管发起的对话和按主管交代运行的定时任务里，操作直接执行，不再逐条审批。同事发起的请求照旧需要审批；「包括所有人」仍须在权限页手动确认后才会打开。

### 升级须知
- **只影响这一版之后新建的员工**：已有员工的设置不变。希望新员工仍逐条审批的，创建后在该员工的「权限」页关掉「全部放行」。

---

### Improvements
- **New employees start with Allow everything turned on**: for a newly created employee, anything the manager asks for in chat or in scheduled tasks run on their behalf now runs directly, with no per-action approval. Requests from colleagues still need approval, and Include everyone still has to be confirmed by hand on the Permissions page.

### Before you update
- **Only employees created after this version are affected**: existing employees keep their current settings. If you want a new employee to keep asking for approval, turn Allow everything off on that employee's Permissions page after creating it.

## 0.1.59 · 2026-12-12

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.59)

### 改进
- **自动任务详情里「要做的事」收起时只显示一行**：一行放不下的提示词（有换行或较长）默认只露一行、末尾省略号，点「展开」看全文；短提示词照常完整显示，下面的「最近运行」不用再往下滚就能看到。

---

### Improvements
- **Instructions in automation details collapse to one line**: instructions that don't fit on one line (multi-line or long) now show a single line ending in an ellipsis by default; click Show all to read the full text. Short instructions still show in full, so Recent runs below is visible without scrolling.

## 0.1.58 · 2026-12-10

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.58)

### 新功能
- **大脑可以选用本机自己装的 OpenCode**：随客户端打包的 OpenCode 现在标「内置」；本机另外装了 OpenCode 时，「大脑」页会多一张「自行安装」的卡，显示版本、路径和选用方法。新建员工或在员工设置里选择大脑时，可以在「OpenCode 内置」和自己装的「OpenCode」之间选择，两者共用默认模型。
- **「有变化时」运行的自动任务可以不只读**：任务表单的「权限」一栏现在可选「只读」「可修改文件」或「与主管交代的任务相同」，默认仍是只读。选择非只读时会提示风险：提交说明和文件名由他人填写，请仅在信任能向该目录提交代码或放入文件的人时选择。在对话中创建的任务、「收到消息时」触发的任务仍以只读方式运行。

### 修复
- **自动任务模板跟随界面语言**：英文、繁体界面里「从模板填入」的模板名称与说明不再显示简体中文，选模板后填入的任务名称也跟随界面语言。
- **员工设置页的内置能力跟随界面语言**：英文、繁体界面里内置能力与审批配置项（如「汇报工作进度」「审批等待秒数」）的名称与说明不再显示简体中文。

---

### New
- **Use your own installed OpenCode as a brain**: the OpenCode bundled with the app is now labeled Built-in. If you have also installed OpenCode on this computer yourself, the Brains page shows an extra Self-installed card with its version, path and how to choose it. When creating an employee or changing the brain in an employee's settings, you can pick either the built-in OpenCode or your own; both share the same default model.
- **"On changes" automations no longer have to be read-only**: the Access field in the task form now offers Read-only, Can edit files, or Same as tasks the manager assigns; the default is still Read-only. Choosing anything other than Read-only shows a warning: commit messages and file names are written by other people, so only choose it if you trust everyone who can commit code or add files to that folder. Tasks created in chat and "On messages" tasks still run read-only.

### Fixes
- **Automation templates follow the interface language**: in the English and Traditional Chinese interfaces, template names and descriptions under "Fill from template" no longer appear in Simplified Chinese, and the task name filled in from a template follows the interface language too.
- **Built-in capabilities in employee settings follow the interface language**: in the English and Traditional Chinese interfaces, the names and descriptions of built-in capabilities and approval settings (such as reporting work progress or the approval wait time) no longer appear in Simplified Chinese.

## 0.1.57 · 2026-12-09

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.57)

### 改进
- **主管设定的自动任务可以按任务要求部署上线**：之前自动任务运行时一律不部署，任务说明里写明要上线的任务也只能汇报「待上线」。现在按主管交代运行的自动任务，在任务明确要求时会按任务写的步骤与检查完成部署，并在汇报里写清部署了什么、到哪个环境；任务没有要求的不会顺手部署。设为「只读」的任务照旧不部署，员工「权限」页的设置照旧生效。
- **侧栏「自动任务」后面显示任务数**：有任务正在运行时显示正在运行的个数，否则显示启用的任务总数；原来的失败数角标不再显示在侧栏。

### 修复
- **「正在盯着」现在能显示运行中**：0.1.56 里「有变化时」触发的任务正在运行时，「正在盯着」列表不显示运行中（任务本身照常运行），现已修复；状态文字过长时不再压到右侧的计数上。

---

### Improvements
- **Automated tasks set by the supervisor can deploy when the task asks for it**: automated tasks used to never deploy, so a task whose instructions included going live could only report "waiting to ship". Now a task that runs as the supervisor instructed will carry out a deployment when its instructions explicitly ask for one, following the steps and checks written in the task, and its report states what was deployed and to which environment. It will not deploy on its own initiative. Tasks set to Read-only still never deploy, and the employee's Permissions settings still apply.
- **The sidebar shows a count next to Automations**: the number of running tasks while any task is running, otherwise the number of enabled tasks. The failed-task badge no longer appears in the sidebar.

### Fixes
- **"Watching" now shows running tasks**: in 0.1.56 an "On changes" task that was running did not show as running in the Watching list (the task itself ran normally). This is fixed, and long status text no longer overlaps the count on the right.

## 0.1.56 · 2026-12-08

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.56)

### 新功能
- **自动任务可以在「有变化时」运行**：新建或编辑自动任务时，触发方式多了「有变化时」。员工按你设的间隔检查任务的工作目录，出现新的代码提交（可指定分支）或新文件（可按文件名筛选，如 *.pdf）时才运行；没有变化时不运行，也不消耗用量，短时间内的多个变化合并为一次运行。此类任务以只读方式运行，不修改文件，结论发送给「汇报给」中的对象。自动任务列表上方新增「正在盯着」，可以看到检查是否正常、上次检查时间和已处理的变化数，并随时暂停或恢复；恢复后会补上暂停期间的变化。也可以直接在对话里对员工说「帮我盯着这个目录，有变化就……」来建立。

---

### New
- **Automated tasks can run "On changes"**: when you create or edit an automated task there is a new trigger, "On changes". The employee checks the task's working directory at the interval you choose and runs only when there are new commits (optionally on a branch you name) or new files (optionally filtered by file name, e.g. *.pdf). Nothing runs and no usage is consumed when nothing changed, and changes close together are handled in one run. These tasks run read-only: they do not change files, and they send their conclusion to the recipient under Report to. A new "Watching" section above the task list shows whether each check is healthy, when it last ran and how many changes it has handled, and lets you pause or resume at any time; after resuming, changes from the paused period are picked up. You can also set one up in chat by asking the employee to keep an eye on a directory and do something when it changes.

## 0.1.55 · 2026-12-07

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.55)

### 新功能
- **换机迁移可以带走员工依赖的本机文件**：导出时多了「依赖的本机文件」一节，列出员工的定时任务、岗位说明、工作文件夹引用到的本机文件和文件夹。勾选的内容会放进迁移包，导入时放到新电脑上对应的位置；新电脑上已有的不会被覆盖。默认不勾选，隐藏目录、系统目录和应用数据目录不会列出。
- **主管交代的工作可以不受沙箱限制**：「设置 → 主管」里多了「主管的工作不受沙箱限制」开关。打开后，你交代的工作（你发的消息、按你的交代运行的任务）直接在这台电脑上运行，可以控制 Chrome 等其他应用、打开程序、读写任意文件、直连网络；其他人发起的对话与任务不受影响。开关默认关闭，仅在信任主管并且需要这些能力时开启；在 macOS 上生效。

### 改进
- **MemoryLake API Key 不再随迁移包带走**：换机迁移导出的包里不再包含 MemoryLake API Key，导入后请在新电脑上重新填入；之前导出的迁移包仍可正常导入。

### 修复
- **员工查看进程不再被误记为「权限拦下」**：员工运行 ps、top 这类命令失败时，之前会被记成权限被拦下，任务其余步骤都完成了也显示失败。现在不再这样记录，员工会改用其他方式查看进程和端口。

---

### New
- **Migration can carry the local files an employee depends on**: export now has a "Local files this employee depends on" section listing the local files and folders that the employee's scheduled tasks, role description and work folders refer to. Selected items are copied into the package and placed at the matching location on the new computer; anything that already exists there is not overwritten. Nothing is selected by default, and hidden, system and app data folders are not listed.
- **Work the manager asks for can run without the sandbox**: there is a new switch under Settings → Manager, "Run the manager's work without the sandbox". When it is on, work you ask for (your messages and the tasks that run on your instructions) runs directly on this computer: it can control other apps such as Chrome, open programs, read and write any file, and connect directly to the network. Conversations and tasks started by other people are not affected. The switch is off by default; turn it on only if you trust the manager and need these abilities. It takes effect on macOS.

### Improvements
- **The MemoryLake API key is no longer included in migration packages**: packages exported for moving to a new computer no longer contain the MemoryLake API key; enter it again on the new computer after importing. Packages exported earlier still import normally.

### Fixes
- **Checking processes is no longer recorded as "blocked by permissions"**: when an employee ran commands such as ps or top and they failed, the run used to be recorded as blocked and shown as failed even though every other step had finished. This is no longer recorded that way, and employees now use other ways to check processes and ports.

## 0.1.54 · 2026-12-04

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.54)

### 新功能
- **主管交代的工作可以直接连接数据库、Redis、SSH 等服务**：大脑为 Claude 的员工，在「设置 → 主管」里多了「允许主管的工作直连网络」开关。打开后，你交代的工作（你发的消息、按你的交代运行的任务）可以直接连接数据库、Redis、SSH 这类服务；未开启时这类连接会失败，只有网页请求可以正常发出。文件的读写范围不变，同事发起的工作不受影响。开关默认关闭，目前在 macOS 上生效。

### 改进
- **自动任务详情更好读、结果可一键复制**：「最近运行」展开后多了「复制结果」按钮，一键复制这次运行的产出；「要做的事」超过 6 行时默认收起，点标题右边的「展开」查看全文。

---

### New
- **Work the manager asks for can connect directly to databases, Redis, SSH and similar services**: employees using the Claude brain have a new switch under Settings → Manager, "Allow the manager's work to connect directly". When it is on, work you ask for (your messages and the tasks that run on your instructions) can connect directly to databases, Redis, SSH and similar services; when it is off, those connections fail and only web requests go through. File access stays the same, and work requested by colleagues is not affected. The switch is off by default and currently takes effect on macOS.

### Improvements
- **Scheduled task details are easier to read, and results copy in one click**: an expanded run under "Recent runs" now has a "Copy result" button that copies that run's output; "Instructions" longer than 6 lines are collapsed by default, with "Show all" next to the heading.

## 0.1.53 · 2026-12-03

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.53)

### 新功能
- **开了「全部放行」的员工，AI 工具能自己导入技能、接入外部服务**：在 Claude Code、Codex 等 AI 工具里用 Roster 时，AI 现在可以为开了「全部放行」的员工从技能库导入技能（压缩包、技能文件夹或推荐技能），接入并管理外部服务（推荐服务或自定义服务、确认工具档位、启停、移除），不用再交回给你在控制台里操作。只有填写凭据、在浏览器里登录授权，以及会影响到其他未开「全部放行」的员工正在用的技能或服务时，才需要你来做。

---

### New
- **AI tools can import skills and connect external services for employees with "Allow everything" on**: when you use Roster from Claude Code, Codex or another AI tool, the AI can now import skills from the skill library (a zip, a skill folder or a recommended skill) and connect and manage external services (recommended or custom, confirming tool tiers, turning them on or off, removing them) for employees that have "Allow everything" turned on, instead of handing it back to you in the app. You only step in to enter credentials, sign in through the browser, or when a change would affect skills or services used by other employees that don't have "Allow everything" on.

## 0.1.52 · 2026-12-03

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.52)

### 新功能
- **技能可以在你的电脑上直接运行**：技能库里的技能可以声明「在本机运行」，用来操作这台电脑上的程序（例如控制已登录的浏览器）。添加或更新这类技能时，审核面板会显示「在本机运行」，请确认脚本可信后再添加；它只在你交代的工作中可用，同事发起的不行。

### 改进
- **MCP 工具「以后放行」一次放开整个服务**：在员工「权限」页对被拦的 MCP 工具点「以后放行」，现在会放开这个服务下的全部工具（例如整个 Playwright 浏览器），不用再一个工具一个工具地放。已经放行过的单个工具不受影响。

---

### New
- **Skills can run directly on your computer**: skills in the skill library can now declare that they run on this computer, so they can operate programs here (for example, a signed-in browser). When you add or update such a skill, the review panel shows "Runs on this computer"; add it only if you trust the script. It is available only in work you assign, not in requests from colleagues.

### Improvements
- **"Always allow" on an MCP tool now covers the whole service**: on an employee's Permissions tab, choosing "Always allow" for a blocked MCP tool now allows every tool from that service (for example, the whole Playwright browser) instead of one tool at a time. Tools you already allowed individually are unaffected.

## 0.1.51 · 2026-12-03

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.51)

### 新功能
- **「全部放行」的员工能用你本机配置的 MCP 工具**：员工开了「全部放行」后，按你交代运行的对话和定时任务，现在也能用你在本机配置的 MCP 工具（例如 Playwright 浏览器），无人值守的定时任务也能操作浏览器。与员工已接入的同一服务照旧不让用；没开「全部放行」的员工不受影响。

### 修复
- **Windows 上同时修改两个自动任务时，其中一个可能被误判为损坏**：之前在 Windows 上同时修改两个自动任务，其中一个可能被当成损坏的文件隔离，随后报「不存在」。现在不会再误判，只有内容确实无法读取解析的任务才会被隔离。

---

### New
- **Employees with "Allow everything" can use the MCP tools configured on your computer**: when an employee has "Allow everything" on, conversations and scheduled tasks that run on your instructions can now use the MCP tools you have configured locally (for example, the Playwright browser), so unattended scheduled tasks can operate a browser too. A service the employee is already connected to is still blocked, and employees without "Allow everything" are unaffected.

### Fixes
- **On Windows, editing two automated tasks at the same time could mark one as broken**: previously, editing two automated tasks at once on Windows could set one of them aside as a broken file, after which it was reported as "not found". This no longer happens; only a task whose content genuinely cannot be parsed is set aside.

## 0.1.50 · 2026-12-02

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.50)

### 新功能
- **AI 工具能为员工登记工作文件夹**：员工开了「全部放行」后，AI 编程工具可以通过 rosterctl 查看并登记这名员工的工作文件夹，自动任务的工作文件夹也可以直接写路径。这样 AI 能从头到尾把一个定时任务搭好，不用你先去员工设置里登记文件夹。移除工作文件夹、更换默认文件夹仍需你在员工设置里操作；没开「全部放行」的员工不受影响。

---

### New
- **AI tools can register working folders for an employee**: when an employee has "Allow everything" on, an AI coding tool can now list and register that employee's working folders through rosterctl, and a scheduled task's working folder can be given as a path. This lets the AI set up a scheduled task end to end, without you registering the folder in the employee's settings first. Removing a working folder or changing the default folder is still done by you in the employee's settings. Employees without "Allow everything" are unaffected.

## 0.1.49 · 2026-12-02

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.49)

### 改进
- **新的 Roster 标志**：应用图标、托盘与菜单栏图标、启动页和控制台里的标志都换成了新的 Roster 标志；总览页的 Roster 小形象也一起换了新造型。
- **「全部放行」也对 AI 工具建的自动任务生效**：员工开了「全部放行」后，通过 rosterctl 让 AI 编程工具建的自动任务，也可以设置任务权限和工作目录，没指定权限时按主管交代运行，不再只能只读、动手就被拦。收到消息时触发的任务仍是只读；汇报对象和对外动作仍需你在界面里设置。没开「全部放行」的员工不受影响。

---

### Improvements
- **New Roster logo**: the app icon, tray and menu-bar icons, the loading screen and the logo in the console now use the new Roster logo, and the Roster character on the overview page has the matching new shape.
- **"Allow everything" now covers scheduled tasks created by AI tools**: when an employee has "Allow everything" on, scheduled tasks that an AI coding tool creates through rosterctl can now set their access and working directory, and run on the manager's behalf when no access is given — instead of always running read-only and getting blocked as soon as they try to act. Tasks triggered by incoming messages stay read-only, and who a task reports to and its outbound actions still have to be set by you in the app. Employees without "Allow everything" are unaffected.

## 0.1.48 · 2026-11-30

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.48)

### 修复
- **干完活后不再「没有回复」**：员工被点名做事、动手完成之后（尤其是开了后台任务的长任务），偶尔会以「无需回复」收尾，你什么结果都收不到。现在这种情况下员工会补发一段结果汇总：做成了什么、没做成什么、卡在哪里。

---

### Fixes
- **No more silence after the work is done**: when you asked an employee to do something and it finished the work (especially long tasks that run in the background), it could occasionally end the turn with "no reply needed" and you got no result at all. It now follows up with a summary of what was done, what wasn't, and where it got stuck.

## 0.1.47 · 2026-11-23

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.47)

### 新功能
- **岗位模板**：新建数字员工时可在确认页「选择岗位」，从 11 个岗位模板（产品经理、市场营销、SEO 优化、数据分析、客户支持、软件开发、设计、运营、财务、法务、人力资源）中挑一个，或「参照现有员工」沿用另一名员工的岗位说明与技能。使用后自动填入岗位说明、启用推荐技能，员工会在单聊里向你做自我介绍；卡片上可先看「详情」。已有员工也能在设置的「岗位说明」里「使用岗位模板」，改动保存后下一轮对话即生效，无需重启。

### 改进
- **推荐技能扩充**：「技能与服务」的推荐技能新增 63 项职能技能，并新增「法务与合规」「人事与招聘」两个分类。
- **自动安装命令行**：桌面端启动时自动安装 rosterctl 命令行，更新或移动应用后自动修正，不再需要在「在 AI 中使用 Roster」页手动安装。

### 修复
- **沙箱中的 OpenCode 员工**：开启沙箱后，员工调用 Roster、钉钉、MemoryLake 命令时报找不到地址的问题已修复。
- **OpenCode 员工少走弯路**：不再反复调用不存在的技能工具，发文件时直接存到工作目录，减少无效的失败步骤。
- **推荐技能安装**：推荐技能的「已安装」标记更准确；安装推荐技能不再覆盖你自己上传的同名技能；迁移到新电脑后也能正确识别。

---

### New
- **Role templates**: when you create a digital employee, use "Choose a role" on the confirmation step to pick one of 11 role templates (product manager, marketing, SEO, data analysis, customer support, software development, design, operations, finance, legal, HR), or "Based on an existing employee" to reuse another employee's job description and skills. The job description is filled in, recommended skills are enabled, and the employee introduces itself to you in a direct message; each card has "Details" to preview first. Existing employees can "Use a role template" from the job description in their settings; changes take effect from the next conversation turn after saving, no restart needed.

### Improvements
- **More recommended skills**: Skills & services adds 63 function-specific recommended skills, with two new categories: "Legal and compliance" and "People and hiring".
- **Command line installed automatically**: the desktop app now installs the rosterctl command line on startup and repairs it after an update or move, so you no longer need to install it manually from "Use Roster in AI tools".

### Fixes
- **OpenCode employees in a sandbox**: with the sandbox on, employees no longer fail to find the address when running Roster, DingTalk or MemoryLake commands.
- **Fewer wasted steps for OpenCode employees**: they no longer keep calling a skill tool that doesn't exist, and save files straight to the working folder when sending them.
- **Installing recommended skills**: the "Installed" mark for recommended skills is accurate; installing a recommended skill no longer overwrites a skill of the same name you uploaded; recommended skills are recognized after moving to a new computer.

## 0.1.46 · 2026-11-19

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.46)

### 新功能
- **MemoryLake：记忆与模型服务用同一个账号**：新建数字员工时，「使用 MemoryLake」一个开关同时开通长期记忆和模型服务（默认开启）；关掉则用 OpenCode 免费模型、不保存长期记忆。本机已连接 MemoryLake、且没有手动设过默认模型时，OpenCode、DeepSeek Harness、Hermes、Pi 默认使用 MemoryLake 的模型（Claude Code 与 Codex 仍用本机登录）。「大脑」页顶部新增 MemoryLake 卡片，可连接账号、查看还有几名员工没开通；「记忆与上下文」页可「全部开通」。

---

### New
- **MemoryLake: one account for memory and models**: when you create a digital employee, a single "Use MemoryLake" switch turns on both long-term memory and the model service (on by default); turn it off to use OpenCode's free models without long-term memory. If this computer is connected to MemoryLake and you haven't set default models yourself, OpenCode, DeepSeek Harness, Hermes and Pi now use MemoryLake models by default (Claude Code and Codex still use their own sign-in on this computer). A new MemoryLake card at the top of the Brains page lets you connect the account and shows how many employees aren't set up yet, and the Memory & context page has "Enable all".

## 0.1.45 · 2026-11-17

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.45)

### 新功能
- **本机数字员工协作（飞书）**：同一台电脑上、同一企业的数字员工可以在飞书「协作群」里互相 @ 提出请求、交付结果，往来人人可见，对外有影响的事仍由各自的主管审批。在新页面「团队协作」打开「本机数字员工协作」（默认关闭），再在员工的「群聊」设置里标出协作群即可；页面上有搭建引导、团队一览和最近 7 天的往来。同事超时没回复、或有人久未回答员工的提问，员工会在群里告知或提醒一次；新的自动任务预设「团队汇报」会在工作日 10 点、16 点向主管汇总团队协作的进展。
- **在 AI 中使用 Roster**：控制台侧栏新增「在 AI 中使用 Roster」，一键把命令行工具和 Roster 技能装进 Claude Code、Codex、OpenCode，之后在这些 AI 工具里用一句话就能搭建和管理员工，AI 会先给你看计划，确认后再动手；需要密钥、扫码、放开权限的事仍由你在桌面端完成。页面上能看到每个工具的安装状态、AI 工具做过的修改（「操作记录」），以及几句可直接复制的示例。

### 修复
- **开了 Clash fake-ip 模式的电脑上，主管以外的人找员工时员工连不上模型**：现在可以正常回复。

---

### New
- **Employee collaboration on this computer (Feishu)**: digital employees on the same computer and in the same organization can now @-mention each other in Feishu "collaboration groups" to make requests and hand over results, with every exchange visible in the group; anything with outside impact still goes to each employee's own manager for approval. Turn on "Employee collaboration on this computer" on the new Teamwork page (off by default), then mark collaboration groups in each employee's Group chat settings; the page also has a setup guide, a team overview and the last 7 days of exchanges. When a colleague doesn't reply in time, or a person hasn't answered an employee's question, the employee posts one notice or reminder in the group, and the new "Team report" scheduled-task preset sums up the team's progress for the manager at 10:00 and 16:00 on workdays.
- **Use Roster in AI tools**: a new "Use Roster in AI tools" page in the sidebar installs the command line tool and the Roster skill into Claude Code, Codex and OpenCode in one click, so you can set up and manage employees there with a single sentence — the AI shows you a plan first and acts only after you confirm; anything needing secrets, QR-code scans or extra permissions is still done by you in the desktop app. The page shows each tool's install status, the changes AI tools have made (Activity), and a few examples you can copy.

### Fixes
- **On computers using Clash in fake-ip mode, employees couldn't reach their model when someone other than their manager messaged them**: they now reply normally.

## 0.1.44 · 2026-11-16

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.44)

### 新功能
- **rosterctl 可以帮你改配置**：命令行工具 rosterctl 现在不止能查看，还能新建和修改员工、IM 接入、大脑、技能、群聊设置和自动任务，以及开通 MemoryLake，方便让 AI 编程工具代你操作。它默认只放行安全的操作：涉及密钥、彻底删除等需要你本人在控制台完成，命令行也不接受直接传入密钥；加 `--plan` 可以先预览、不做任何改动。由它创建或修改的自动任务，详情页会显示「AI 工具 创建于 …」。

### 修复
- **IM 接入页飞书、企业微信、钉钉图标不显示**：0.1.42 起控制台 IM 接入页的这三个图标显示不出来，现在恢复正常。
- **飞书群里别的机器人 @ 员工，员工会当成真人回复**：其他机器人（包括另一位飞书员工）在群里 @ 员工时，员工会把它当成真人消息回复，两个员工可能互相刷屏；群聊上下文里其他机器人说的话也会被当成员工自己说的。现在机器人发来的消息不再交给员工处理，上下文里会标注为「机器人」。
- **大脑页「测一下」要等 90 秒才报超时**：模型的 key 过期或没有权限时，「测一下」要等 90 秒才显示「命令超时」；现在会立即显示真正的原因，报错里也不再夹杂乱码。

---

### New
- **rosterctl can now change settings for you**: the rosterctl command line can now create and edit employees, IM connections, brains, skills, group chat settings and scheduled tasks, and set up MemoryLake — so an AI coding tool can do it on your behalf. Only safe operations are allowed by default: anything involving secrets or permanent deletion has to be done by you in the console, and secrets can't be passed on the command line. Add `--plan` to preview a change without applying it. Scheduled tasks created or edited this way show "Created by an AI tool on …" on their detail page.

### Fixes
- **Feishu, WeCom and DingTalk icons missing on the IM connections page**: since 0.1.42 these three icons didn't show in the console; they're back.
- **Employees answered other bots' @-mentions in Feishu groups as if from a person**: when another bot (including another Feishu employee) @-mentioned an employee in a group, the employee replied as if a person had asked, and two employees could keep replying to each other; other bots' messages in the group context were also attributed to the employee. Bot messages are no longer handed to the employee, and they're labelled "Bot" in the context.
- **"Test" on the Brain page took 90 seconds to time out**: when a model's key had expired or lacked permission, "Test" waited 90 seconds and then said the command timed out; it now shows the real reason right away, without garbled characters.

## 0.1.43 · 2026-11-12

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.43)

### 新功能
- **单聊设置：选择员工回复谁的单聊**：员工设置页「IM 账号」新增「单聊」，回复范围可选「所有人」「指定的人」或「不回复」。选「指定的人」时，主管始终在名单里；其他人可以从搜索结果里选，也可以输入姓名按姓名添加——对方第一次发来单聊时按姓名识别，之后按账号识别，改名也不受影响。名单外的人发来的单聊不会被处理，但员工正在等对方回答、或员工近 24 小时主动联系过的人照常回复。支持钉钉、飞书、企业微信和 Slack；原来钉钉的「所有单聊」开关和名单会自动沿用。接收单聊的范围变化后需要重启员工。

---

### New
- **Direct message settings: choose whose DMs an employee answers**: the employee's settings page has a new "Direct messages" row under IM accounts, with three reply scopes: "Everyone", "Specific people" or "No one". With "Specific people", the supervisor is always on the list; add others from search results or by typing a name — the person is matched by name on their first DM and by account after that, so a later name change doesn't matter. DMs from people outside the list are not handled, except from someone the employee is waiting on for an answer or has reached out to in the past 24 hours. Works on DingTalk, Feishu, WeCom and Slack; existing DingTalk "all DMs" and allowlist settings carry over automatically. Restart the employee after changing whether it receives DMs.

## 0.1.42 · 2026-11-10

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.42)

### 新功能
- **员工可以向你提问，回答后接着做**：遇到需要你拍板、又没法从消息、文件或记忆里推出来的事，数字员工会把问题连同 2–4 个选项（标出推荐）发到会话里，先把不依赖答案的部分做完。你回复序号、点按钮或直接写答案，回答会回到原来的会话，员工接着做完。群聊里只认提问人的回答；等待期间员工重启也不会丢。定时任务等没人能即时回答的场景不会发问，员工会按最合理的判断完成并写明假设。
- **自动任务新增「周历」视图**：「自动任务」页和员工页签可以在「列表」与「周历」之间切换。周历按时间格展示一周的任务：已过去的显示已完成、失败或未运行，未来的显示计划；高频和收到消息时运行的任务单独列在上方；同一员工的任务时间重叠会提示要排队；空闲时段自动收起，每天的完成、失败、计划次数一目了然。

### 改进
- **控制台更安全，并新增命令行工具 rosterctl**：桌面端每次启动会为控制台生成访问令牌，本机其他程序不能再直接调用控制台接口。新增命令行工具 rosterctl，可以查看版本与运行状态、做自检、打开控制台的某一页。

### 修复
- **记忆回忆的会话归属与文件导入**：员工检索记忆时留下的会话现在归到员工自己的对话项目，带钉盘文件的回忆不再报错；钉钉发来的文件默认导入员工的对话项目；主管交代的工作和自动任务里检索记忆不再被误拦成需要审批。「记忆」页的「会话」里，回忆会话会被正确认出并默认收起，不再和真实对话混在一起。
- **员工在沙箱里使用 gh 报「令牌无效」**：macOS 上本机已登录的员工，在沙箱中使用 gh 等命令行工具时会报证书校验失败或令牌无效，现在可以正常使用。

### 升级须知
- 如果你写过脚本直接调用本机控制台接口，升级后这些请求会被拒绝，请改用 rosterctl。

---

### New
- **Employees can ask you a question and continue once you answer**: when something needs your decision and can't be worked out from messages, files or memory, the digital employee sends the question to the conversation with 2–4 options (the recommended one marked) and finishes everything that doesn't depend on the answer first. Reply with a number, tap a button or just write your answer, and it goes back into the same conversation so the employee can finish. In group chats only the person asked can answer; a pending question survives an employee restart. Where nobody can answer right away, such as scheduled tasks, the employee doesn't ask, makes the most reasonable call and states its assumptions.
- **New "Week" view for automations**: the Automations page and the employee tab can switch between "List" and "Week". The week view lays out the week on a time grid: past runs show as done, failed or not run, upcoming ones as planned; frequent and on-message tasks have their own strip at the top; overlapping tasks of the same employee are flagged because they run one at a time; idle hours fold away, and each day shows its done, failed and planned counts.

### Improvements
- **A more secure console, plus the new rosterctl command line**: the desktop app now creates an access token for the console each time it starts, so other programs on the computer can no longer call the console directly. The new rosterctl command shows the version and status, runs a self-check and opens a given console page.

### Fixes
- **Memory recall conversations and file imports**: conversations left behind when employees search memory now belong to the employee's own conversation project, recall with DingTalk Drive files no longer fails, and files sent over DingTalk are imported into that project by default; searching memory in work the supervisor assigns and in automations is no longer mistakenly held for approval. Under "Conversations" on the Memory page, recall conversations are recognized and folded away instead of mixing with real conversations.
- **"Invalid token" when employees use gh in the sandbox**: on macOS, employees with a local sign-in got certificate errors or "invalid token" when using gh and similar command-line tools in the sandbox; these now work.

### Before you update
- If you wrote scripts that call the local console directly, those requests will be refused after the update; switch to rosterctl.

## 0.1.41 · 2026-11-06

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.41)

### 新功能
- **钉钉机器人员工可以用主管的钉钉账号办公**：在「IM 接入 → 钉钉机器人」详情里打开「以主管的钉钉账号办公」后，数字员工在主管本人交代的工作和自动任务中，以主管的钉钉账号处理钉盘、文档、日程、待办、AI 表格、审批与邮箱；其他成员提出的同类请求不会执行，员工发送消息仍使用机器人身份。需要主管在本机点「登录钉钉账号」完成授权，详情页会显示授权状态；登录失效时，被拒记录里可一键前往重新登录。默认关闭，开启后员工重启生效。

### 改进
- **员工代用钉钉命令行时更安全、可办的事更多**：员工通过钉钉命令行上传本机文件时，只能使用这一轮允许发送的文件；直接读写本机整个文件夹的操作一律拒绝。钉盘的改名、新建文件夹、复制、回收站、历史版本，以及钉钉文档的新建、更新、读取、搜索等操作现在都纳入权限管理，可以按规则放行。

### 修复
- **员工重启后派活任务一直停在「执行中」**：任务做到一半员工重启，任务记录会一直停在执行中，取消时提示没有可取消的任务，提出人也等不到结果；已批准还在排队的任务重启后会丢失。现在员工重启后会把没做完的任务标为失败并告知提出人，已批准未开始的任务会重新排队执行。

---

### New
- **DingTalk bot employees can work with the supervisor's DingTalk account**: turn on "Work with the supervisor's DingTalk account" in the DingTalk bot details under IM, and the digital employee uses the supervisor's DingTalk account for Drive, Docs, Calendar, To-dos, AI Tables, Approvals and Mail in work the supervisor assigns and in automations. Similar requests from other members are not carried out, and the employee still sends messages as the bot. The supervisor authorizes it by clicking "Sign in to DingTalk" on this computer; the details page shows the authorization status, and when the sign-in expires a denial record links straight to signing in again. Off by default; takes effect after the employee restarts.

### Improvements
- **Safer, broader use of the DingTalk command line**: when an employee uploads a local file through the DingTalk command line, it can only use files it is allowed to send in that turn, and operations that read or write a whole local folder are refused. Renaming, creating folders, copying, the recycle bin and version history in DingTalk Drive, plus creating, updating, reading and searching DingTalk Docs, are now covered by permissions and can be allowed by rule.

### Fixes
- **Assigned tasks stuck "in progress" after an employee restart**: if an employee restarted while working on a task, the task stayed in progress forever, cancelling it said there was nothing to cancel, and the requester never heard back; approved tasks still waiting in the queue were lost. Now, after a restart, unfinished tasks are marked failed and the requester is told, and approved tasks that hadn't started are queued again.

## 0.1.40 · 2026-11-05

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.40)

### 新功能
- **允许主管使用 Docker**：员工「设置 → 主管」新增「允许主管使用 Docker」开关（默认关闭）。开启后，主管交代的工作可以使用这台电脑上的 Docker，例如用容器运行测试数据库；只对主管本人交代的工作生效。容器可以读写这台电脑上的任意文件，请仅在信任主管时开启。操作因 Docker 被系统沙箱拦下时，权限页会直接给出「主管设置」入口。大脑为 Codex 时开关不生效，设置里会注明。
- **沙箱里也能开分支工作区、收掉自己起的进程**：开启系统沙箱的员工，现在可以在仓库旁新建、列出、删除工作区（git worktree）——即使仓库里带有沙箱禁止写入的配置目录；也能结束自己在前面步骤里启动的服务进程，定时任务每一轮结束时会自动收掉这一轮留下的进程，不再越积越多。员工的自动记忆改存到它自己的目录。
- **员工记得自己说过的话，重启后接着聊**：员工发出去的每条回复、群通知、私信和文件都会在本机留一份记录。单聊里，员工会带上自己最近 24 小时在这个会话里发过的内容——比如定时任务早上私信发了日报，你直接回「第三点展开说说」它也接得上；群聊里，员工能看到自己（包括定时任务）此前在群里说过的话。员工重启后会接着原来的对话继续，不再从头开始。

### 改进
- **审批放行后不重复操作**：主管放行后重新处理的消息，原来那一轮已经做成的对外操作（发消息、写入外部服务等）不会再做一遍。
- **诊断包更完整**：导出诊断包时，额外带上每名员工最近的被拒记录（令牌等敏感内容已抹去）、工作目录设置和定时任务设置（不含任务提示词正文），排查权限问题更快。
- **DeepSeek Harness 选阿里云 MaaS 时模型可下拉选择**：员工设置与模型页里的模型从文本框改为下拉列表；新增 deepseek-v4.1-flash，移除已下架的 deepseek-v3.2。
- **工作目录与发文件更灵活，沙箱更严**：隐藏文件夹（如 ~/.config 下的目录）和 Windows 数据盘的根目录现在可以设为工作目录（未开启系统沙箱的员工仍不可以）；带 opencode 配置的文件夹也能用。文件名里含 token、password、.key 等字样的普通文件（如 design-tokens.json、Keynote 文件）不再被误拦，改为按文件类型和内容判断。系统沙箱同时禁止写入会在沙箱外被执行的位置（git 配置、shell 启动脚本、SSH 配置、登录启动项等）。

### 修复
- **频繁误报「被沙箱拦下」并提示「添加工作目录」**：员工只是读取了记录着旧报错的日志、或命令行打印了后台任务降优先级的警告，也会被记成被拦，回复和权限页反复要求添加工作目录，定时任务被记成「部分完成」。现在只认真正被拦的操作；原因不是缺少工作目录时会直接说明，不再给出无效的「添加工作目录」按钮。
- **同事发起的对话能接触到员工的记忆**：同事单聊里的内容可能被记进员工的记忆、再带进别的同事的对话，同事的对话里也能查员工的记忆和聊天记录。现在员工自己的记忆只在主管的对话里使用，同事的对话不能查记忆与聊天记录。
- **员工的「回忆」无法使用**：自 0.1.36 起员工调用回忆会被拒绝，现已恢复。
- **钉钉网盘上传、下载找不到文件**：写工作目录里的完整路径会报错，写相对路径时文件下载到了别处。现在按员工当前所在的工作目录解析路径，下载完成后会说明文件存在哪里。
- **普通报错被当成「需要授权」**：员工遇到参数写错之类的普通报错时，会误以为被拦而回复「换个说法再试一次」，重发也卡在同一处。现在员工会先按报错自行改正再试一次，仍不成才说明情况，不再让你换个说法。
- **沙箱里 git 无法通过 SSH 连接（macOS，Claude 大脑）**：开启系统沙箱后，员工用 SSH 拉取、推送代码一律失败；带口令的私钥经 ssh-agent 也无法认证。现已修复。
- **升级后自装的 Python 包丢失；DeepSeek Harness 版本不兼容导致员工起不来**：客户端更新工具链后，你在内置 Python 里自己装的包会丢失，现在会在后台自动补装。DeepSeek Harness SDK 改为锁定兼容版本，大脑页检测到不兼容的版本时会提示并给出改装命令。

### 升级须知
- 用 DeepSeek Harness + 阿里云 MaaS 且选了 deepseek-v3.2 的员工，请改选其他模型（该模型已下架）。
- 大脑页提示「DeepSeek Harness SDK 版本不兼容」时，按提示改装即可。

---

### New
- **Allow the manager to use Docker**: a new "Allow the manager to use Docker" switch under an employee's Settings → Manager (off by default). When on, work the manager asks for can use Docker on this computer — for example, running a test database in a container; it applies only to work the manager asks for. Containers can read and write any file on this computer, so turn it on only if you trust the manager. When a step is blocked by the system sandbox because it needs Docker, the Permissions tab links straight to "Manager settings". The switch has no effect with the Codex brain, and Settings says so.
- **Worktrees and cleaning up processes inside the sandbox**: employees with the system sandbox on can now create, list and remove worktrees next to a repository — even when the repository contains configuration folders the sandbox won't let them write — and stop service processes they started in earlier steps. At the end of each scheduled-task run, processes left behind by that run are stopped automatically instead of piling up. The employee's auto-memory now lives in its own folder.
- **Employees remember what they said, and pick up after a restart**: every reply, group notice, direct message and file an employee sends is now recorded locally. In a direct chat, the employee brings along what it sent in that chat over the last 24 hours — so if a scheduled task DMs you a daily report in the morning, you can just reply "expand on point 3". In group chats, the employee can see what it (including its scheduled tasks) said in the group before. After a restart, the employee continues the same conversation instead of starting over.

### Improvements
- **No repeated actions after approval**: when a message is re-processed after the manager approves it, external actions already completed in the original run (sending messages, writing to outside services, etc.) are not done again.
- **More complete diagnostics bundle**: exporting diagnostics now also includes each employee's recent denial records (tokens and other secrets removed), working-directory settings and scheduled-task settings (without task prompts), so permission problems are faster to track down.
- **Model dropdown for DeepSeek Harness with Alibaba Cloud MaaS**: in employee Settings and the Models page, the model is now a dropdown instead of a text box; deepseek-v4.1-flash is added and the retired deepseek-v3.2 is removed.
- **More flexible working directories and file sending, stricter sandbox**: hidden folders (such as those under ~/.config) and the root of a Windows data drive can now be working directories (still not for employees without the system sandbox), and folders with an opencode configuration are accepted. Ordinary files whose names contain words like token, password or .key (such as design-tokens.json or Keynote files) are no longer blocked; files are judged by type and content instead. The system sandbox now also blocks writes to places that get executed outside it (git configuration, shell startup scripts, SSH configuration, login items, and so on).

### Fixes
- **Frequent false "blocked by the sandbox" with "add a working directory"**: an employee merely reading a log that contained old error lines, or a command printing a background-job priority warning, was recorded as blocked; replies and the Permissions tab kept asking you to add a working directory, and scheduled tasks were marked "partially completed". Now only actions that were really blocked count, and when the cause isn't a missing working directory it says so, without the useless "add working directory" button.
- **Coworker conversations could reach the employee's memory**: content from a coworker's direct chat could be saved to the employee's memory and carried into another coworker's conversation, and coworker conversations could search the employee's memory and chat history. The employee's own memory is now used only in the manager's conversations, and coworker conversations can't search memory or chat history.
- **Employee "recall" not working**: since 0.1.36 employees' recall requests were rejected; this is fixed.
- **DingTalk Drive uploads and downloads couldn't find files**: a full path inside the working directory returned an error, and a relative path downloaded the file somewhere else. Paths are now resolved against the employee's current working directory, and downloads say where the file was saved.
- **Ordinary errors treated as "needs authorization"**: on an ordinary error such as a wrong parameter, the employee could mistake it for being blocked and reply "try rephrasing and send again", then get stuck on the same error. Now it first corrects itself based on the error and tries again, explains only if that still fails, and no longer asks you to rephrase.
- **git over SSH failing inside the sandbox (macOS, Claude brain)**: with the system sandbox on, pulling and pushing over SSH always failed, and passphrase-protected keys couldn't authenticate through ssh-agent. Fixed.
- **Self-installed Python packages lost after an update; incompatible DeepSeek Harness stopping employees from starting**: after the client refreshed its toolchain, packages you had installed into the bundled Python were lost; they are now reinstalled automatically in the background. The DeepSeek Harness SDK is now pinned to a compatible version, and the Brains page warns about an incompatible version and shows the command to fix it.

### Before you update
- Employees using DeepSeek Harness with Alibaba Cloud MaaS and deepseek-v3.2 need to pick another model (it has been retired).
- If the Brains page says the DeepSeek Harness SDK version is incompatible, reinstall it as shown.

## 0.1.39 · 2026-11-04

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.39)

### 新功能
- **设置单次对话最长运行**：员工「设置」新增「对话」分组，可为「单次对话最长运行」选择默认（按所选大脑，30 分钟或 1 小时）、具体时长或「不限」。超过时长、或员工 10 分钟没有任何进展时，这一轮会停下并告诉提问人原因，不再悄悄重来；群里排队等到上限的消息也会当场说明前面的任务已经进行了多久。
- **汇报工作进度**：在员工「设置 → 对话」中打开「汇报工作进度」后，处理时间较长的请求会先说明计划，处理中显示任务清单与当前步骤——飞书、企业微信、Slack、Telegram 更新在原来那条状态消息里（Slack、Telegram 群里还带「停止」按钮），钉钉机器人用一张随进展更新的进度卡片。任务进行中发送「进度」可随时查看，员工详情里也能看到正在处理的请求（见下一条）；「停止」「进度」这类指令不会留下回执，也不会写进记忆。
- **查看员工「正在处理」的请求**：打开「汇报工作进度」的员工，详情的「运行」页签新增「正在处理」，列出提问人、单聊或群聊、正在做什么和已用时间，展开可看任务清单与执行步骤，也可以直接「停止」这项任务（员工会在会话中说明是主管停止的，已执行的操作不会撤销）。仍在时长内的长对话不再被误判为「卡住」。

### 改进
- **重启后接着做**：员工中途重启后，被打断的消息会带着上次做到哪继续处理，先核实再继续，不再从头重做。

### 修复
- **Hermes、Pi 大脑开启系统沙箱后无法启动**：使用 Hermes 的员工开启系统沙箱后打不开自己的数据、升级后第一次启动失败；使用 Pi 且开启系统证书的员工在沙箱里会直接崩溃。现在两者都能正常启动；万一升级收尾仍失败，员工会回复一句可以照着处理的说明。

---

### New
- **Max run time per conversation**: a new "Conversations" group in an employee's Settings lets you set "Max run time per conversation" to the default (based on the selected brain, 30 minutes or 1 hour), a specific duration, or "No limit". When a turn runs past the limit, or the employee makes no progress for 10 minutes, it stops and tells the requester why instead of quietly starting over; a message that waited in a group queue up to the limit is answered right away with how long the task ahead of it has been running.
- **Report work progress**: turn on "Report work progress" under Settings → Conversations, and long requests start with a plan, then show the task list and the current step while they run — in the existing status message on Feishu, WeCom, Slack and Telegram (with a "Stop" button in Slack and Telegram groups), and as a progress card that updates in place for DingTalk bots. Send "进度" or "/progress" at any time during a task to check on it, and see the request in the employee's details (next item); commands like "stop" and "progress" leave no receipt and aren't saved to memory.
- **See what an employee is working on**: for employees with "Report work progress" on, the "Run" tab now has an "In progress" section showing the requester, direct message or group chat, what the employee is doing and how long it has taken; expand it to see the task list and steps, or "Stop" the task (the employee tells the conversation the manager stopped it; actions already taken are not undone). Long conversations still within their limit are no longer flagged as stuck.

### Improvements
- **Picks up where it left off after a restart**: if an employee restarts mid-task, the interrupted message is resumed with what was already done, verified first, instead of starting from scratch.

### Fixes
- **Hermes and Pi brains failing to start under the system sandbox**: with the system sandbox on, employees using Hermes couldn't open their own data and failed on the first start after an upgrade, and employees using Pi with system certificates enabled crashed in the sandbox. Both now start normally; if finishing an upgrade still fails, the employee replies with steps you can follow.

## 0.1.38 · 2026-11-03

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.38)

### 新功能
- **把员工迁移到另一台电脑**：在员工卡片的「···」中选择「迁移到其他电脑」，设置密码后导出为加密的迁移包，可选导出后本机停止并移入回收站、或继续运行，并勾选要带走的凭据与文件；在新电脑的员工列表点「导入员工」，选包、输入密码，预检会列出兼容性、重名冲突和新电脑上不存在的文件夹（可逐个选本机位置），确认后导入。迁出的员工留在「系统 → 回收站」，确认新电脑运行正常后点「完成迁移」清理本机副本。支持 macOS 与 Windows 之间互迁，仅桌面客户端可用。

### 改进
- **自动任务新增「部分完成」**：自动任务有步骤被拦下、或需要授权才能继续时，运行记录不再显示为「完成」，而是黄色的「部分完成」并写明卡在哪一步，也不计入完成数；命令的错误被管道或脚本吞掉时，被拦下的步骤同样能被记录下来。

### 修复
- **开启系统沙箱后只读任务频繁失败**：使用 Claude 的员工在只读任务里创建临时文件、读取较长的命令输出时会失败，一些只读命令也会被当成修改操作拦下；现在这些操作可以正常进行，真正会对外修改的命令仍然拦截。
- **同事对话与只读任务受本机个人设置影响**：使用 Claude 的员工在隔离的对话里会读到这台电脑主人自己的 Claude 项目记忆，照着其中的习惯操作，导致连不上内网等问题；现在隔离的对话不再加载这份记忆。
- **两名员工端口相同时互相掉线**：两名员工设置了同一个 opencode 端口时，启动时会互相结束对方的进程、轮流掉线；现在会拒绝启动后一名并说明端口被谁占用。

---

### New
- **Move an employee to another computer**: choose "Move to another computer" from an employee's "···" menu, set a password and export an encrypted migration package — choose whether this computer stops the employee and moves it to the recycle bin or keeps it running, and pick which credentials and files to bring. On the new computer, click "Import employee" in the employee list, pick the package and enter the password; a pre-check lists compatibility, name conflicts and folders that don't exist on the new computer (you can pick a local folder for each), then import. The migrated-out employee stays in "System → Recycle bin"; once the new computer is running fine, click "Finish migration" to clean up the local copy. Works between macOS and Windows, desktop app only.

### Improvements
- **"Partially done" for automations**: when a step of an automation is blocked or needs permission to continue, the run is no longer shown as "Done"; it is marked "Partially done" in yellow with the step it got stuck on, and doesn't count as completed. Blocked steps are now recorded even when a pipe or script swallowed the command's error.

### Fixes
- **Read-only tasks failing under the system sandbox**: employees using Claude couldn't create temporary files or read long command output in read-only tasks, and some read-only commands were blocked as if they made changes; these now work, while commands that really change things outside are still blocked.
- **Colleague chats and read-only tasks affected by the computer owner's own settings**: in isolated conversations, employees using Claude loaded the computer owner's own Claude project memory and followed habits from it, which could break things such as reaching the internal network; isolated conversations no longer load it.
- **Two employees on the same port knocking each other offline**: when two employees were set to the same opencode port, each would stop the other's process at startup and they took turns going offline; the second one now refuses to start and says which employee holds the port.

## 0.1.37 · 2026-11-02

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.37)

### 修复
- **MemoryLake 报错看得懂了**：连接 MemoryLake、更换 key、为员工开通记忆或浏览记忆失败时，以前常常只显示半句英文和一串数据；现在会显示服务端给出的原因（附错误代码）。
- **长报错不再撑破窗口**：报错里夹着很长的地址、路径或数据时，对话框、侧栏、弹出提示会被撑出窗口；现在这些文字会自动换行。

---

### Fixes
- **Readable MemoryLake errors**: when connecting MemoryLake, changing the key, setting up memory for an employee, or browsing memory failed, the message often showed only half a sentence followed by raw data; it now shows the reason given by the server, with its error code.
- **Long errors no longer break out of the window**: long addresses, paths or data inside an error used to stretch dialogs, side panels and pop-up notices beyond the window; this text now wraps.

## 0.1.36 · 2026-10-30

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.36)

### 新功能
- **本机权限改为系统沙箱（macOS）**：员工执行本机命令不再逐条放行。每次处理消息时，按是谁交代的划定能读写的范围，范围内直接执行，越界由系统拦下；同事发起的对话连不到内网和本机服务；登录凭据不再交给模型的运行环境。员工「设置 → 主管」新增「主管可以使用这台电脑上的文件与本机登录」，开启时主管交代的工作可以读取这台电脑上的文件、使用已登录的命令行工具，写入仍只限工作目录。
- **接入私有化部署的 MemoryLake**：连接记忆服务时，除中国站与国际站外可选「私有化部署」，填写服务地址与 API key 即可。
- **视觉模型可选「Codex（本机）」**：大脑是 Codex 时，视觉模型可以直接选「Codex（本机）」来看图，不必另外配置。

### 改进
- **权限页更清楚地提示风险**：「包括所有人」成为「全部放行」的下一级，标有「高风险」并写明后果，打开前需要输入确认短语，开启后页面顶部常驻提示、可一键收回。被系统拦下的操作也会出现在被拒记录里，并分开说明是连网络被拦还是访问了允许范围外的目录。

### 修复
- **Claude 命令行登录失效时说不出原因**：以前员工只回一句通用的「暂时无法处理」；现在会直接告诉提问的人是 Claude 命令行登录已失效、该怎么重新登录，大脑页和安装检查也会标黄提示。

### 升级须知
- 「主管可以使用这台电脑上的文件与本机登录」默认开启，升级后已有员工同样生效。如果是替别人部署（主管不是这台电脑的主人），请到员工的「设置 → 主管」关闭。

---

### New
- **Local permissions now use the system sandbox (macOS)**: commands no longer need to be allowed one by one. Each time the employee handles a message, it gets a scope based on who asked; anything inside runs directly and anything outside is blocked by the system. Conversations started by colleagues cannot reach the local network or services on this computer, and sign-in credentials are no longer handed to the model's environment. A new setting under the employee's Settings → Manager, "The manager may use this computer's files and local sign-ins", lets work the manager asks for read files on this computer and use command-line tools already signed in here; writes stay limited to the working directory.
- **Private-deployment MemoryLake**: when connecting the memory service, you can now choose "Private deployment" in addition to the China and international sites, and enter the service address and API key.
- **"Codex (local)" as the vision model**: when the brain is Codex, you can pick "Codex (local)" as the vision model to read images, with no extra setup.

### Improvements
- **Clearer risk on the permissions page**: "Include everyone" is now a sub-option of "Allow everything", marked "High risk" with its consequences spelled out; turning it on requires typing a confirmation phrase, and while it is on a banner stays at the top of the page with a one-click "Turn off". Actions blocked by the system now appear in the denied list too, explaining whether a network connection was blocked or a directory outside the allowed scope was accessed.

### Fixes
- **No explanation when the Claude command line was signed out**: the employee used to reply only with a generic "unable to process"; it now tells the person asking that the Claude command-line sign-in has expired and how to sign in again, and the brain page and setup check flag it in yellow.

### Before you update
- "The manager may use this computer's files and local sign-ins" is on by default and applies to existing employees after the update. If you deploy for someone else (the manager is not the owner of this computer), turn it off under the employee's Settings → Manager.

## 0.1.35 · 2026-10-29

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.35)

### 新功能
- **Telegram 接入**：「IM 接入」与新建向导新增 Telegram。在 Telegram 的 @BotFather 建好机器人，粘贴令牌并扫码绑定主管即可使用；私聊只接主管和主管允许的人，别人拉进的群需要主管在 Telegram 里批准。支持论坛话题、停止按钮与快捷回复按钮，机器人详情页可管理可以使用的人和已加入的群。

### 改进
- **Slack 任务结束后撤掉「取消执行」**：派活任务完成后，Slack 消息上的「取消执行」按钮会被撤掉，不再出现点了却无事可取消的情况。
- **员工知道自己在哪个群、哪个话题**：在群聊和话题中，员工能看到所在的群名与话题名，更准确地理解「这个话题」指的是什么。

### 修复
- **排队中的请求取消不了**：还在排队或刚开始准备的请求现在也能取消，取消后不再收到「暂时无法处理」；群里只能取消自己发起的请求（主管除外）。
- **部分命令在 IM 里无法放行**：一些普通命令在 IM 里点「放行」「同意」都不生效，现在可以正常放行；放行单只显示点了能成功的按钮。
- **照抄名字确认对不上**：删除确认时，名字里的全角 / 半角括号、空格和大小写不再导致对不上；名字可以一键复制。

---

### New
- **Telegram**: Telegram is now available under IM accounts and in the new-employee wizard. Create a bot with @BotFather in Telegram, paste its token and scan a code to bind the manager. Only the manager and people the manager allows can message the employee privately, and groups added by others need the manager's approval in Telegram. Forum topics, a stop button and quick-reply buttons are supported; the bot's details page lets you manage who can use it and which groups it has joined.

### Improvements
- **"Cancel" removed when a Slack task ends**: when a delegated task finishes, its "Cancel" button is removed from the Slack message instead of lingering with nothing to cancel.
- **Employees know which group and topic they are in**: in group chats and topics, employees now see the group and topic names, so "this topic" is understood correctly.

### Fixes
- **Queued requests could not be cancelled**: requests that are still queued or being prepared can now be cancelled, and no "unable to process" reply follows; in groups, people can cancel only their own requests (the manager can cancel any).
- **Some commands could not be allowed from IM**: certain ordinary commands could not be allowed with "Allow" or "Approve" in IM; they now can, and permission requests only show buttons that will work.
- **Copy-the-name confirmation did not match**: delete confirmations no longer fail on full-width vs. half-width brackets, spaces or letter case, and the name can be copied with one click.

## 0.1.34 · 2026-10-28

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.34)

### 新功能
- **Slack 接入**：「IM 接入」与新建向导新增 Slack。起名后在 Slack 里发送一条命令、确认授权，再填回验证码，即可自动建好并安装应用（也可手动填写应用凭据）；员工在频道中被 @ 或私聊时回复，审批、放行和提问选项在 Slack 里显示为按钮，缺权限时可一键「更新 Slack 应用」。
- **回收站「彻底删除」**：「系统 → 回收站」中的员工可以彻底删除，删除其员工目录与默认工作目录，并吊销其独立的 MemoryLake 专属 key；你添加的工作目录、IM 平台中的应用和已记录的记忆不受影响。「···」菜单中不可用的操作会在下方写明原因。
- **MemoryLake 生图模型**：员工设置的「生图模型」新增 6 个 MemoryLake 模型服务的模型，使用员工自己的 MemoryLake 账号（国际站 / 中国站）出图；员工尚未开通时会提示。
- **全部放行「包括所有人」**：权限页的「全部放行」新增「包括所有人」，同事发起的对话、群里任何人触发的自动任务也直接执行（需二次确认）。任何人都能触发的自动任务被拦下时，权限页会说明原因并给出可行的处理方式。
- **钉钉数字员工：权限提示与交给主管**：本机钉钉账号没有新建数字员工的权限时，入口页直接说明并提供「已开通，重新检查」；主管是其他人时，可选择「新建并交给主管」，由主管在自己电脑上的 Roster 中接入。
- **查看更新内容**：新版本提示卡片和「系统」页的自动更新一行可直接打开对应版本的更新说明。

### 改进
- **群规则的默认规则固定在末尾**：每个群的规则表最后一条固定为「默认」规则，不可修改、删除或拖动；如需改变处理方式，在上方添加规则。已有设置自动转换，处理结果不变。
- **新建自动任务只保留「创建」**：确认页去掉「创建并试运行」；「立即运行一次」只对按时间或手动运行的任务显示。
- **权限配置异常时控制台提示**：员工的权限配置生成超时会自动重试；仍未成功时，员工状态中「权限配置」标红并写明原因，提供「重启」按钮并发送通知，不再让自动任务无声失败。

### 修复
- **飞书按群名查找群聊失败**：飞书员工按群名查找群聊时提示不可用的问题已修复。
- **国际站员工无法回忆记忆**：使用 MemoryLake 国际站的员工回忆记忆失败的问题已修复；回忆结果也不再夹带模型的思考过程。
- **OpenCode 免费用量用尽时长时间无回复**：现在会立即告知「OpenCode 免费模型的用量已达上限」，不再等待数分钟后回复通用提示；一条消息里同时带文字和附件时也不再额外等待说明，并且不再为非员工发起的会话推送通知。
- **Codex 生图误报「未登录」**：Codex 登录信息保存在系统钥匙串中时，生图模型不再显示未登录。
- **自动任务找不到工作目录**：未设置默认目录时，自动任务中的员工不再说「工作目录是空的」，可以使用全部已添加的目录。
- **Pi 大脑无法生图**：使用 Pi 大脑的员工现在可以正常生成图片，且不会因超时重复出图。
- **弹窗超出窗口**：窗口较矮时，弹窗高度不再超出屏幕，内容可单独滚动。

---

### New
- **Slack**: Slack is now available under IM accounts and in the new-employee wizard. Pick a name, send one command in Slack, approve, and enter the verification code — the app is created and installed for you (you can also enter app credentials manually). Employees reply when @-mentioned in a channel or in direct messages; approvals, permission requests and question options appear as buttons, and "Update Slack app" fixes missing permissions in one step.
- **Permanently delete from the Recycle Bin**: employees in System → Recycle Bin can now be permanently deleted, removing their employee folder and default working folder and revoking their dedicated MemoryLake key. Folders you added, apps on IM platforms and recorded memories are kept. Unavailable items in the "···" menu now show why.
- **MemoryLake image models**: the "Image model" setting adds 6 models from the MemoryLake model service, using the employee's own MemoryLake account (international or China site); you are told if the employee has not set it up yet.
- **"Include everyone" for Allow all**: the permissions page adds "Include everyone" under Allow all, so conversations started by colleagues and scheduled tasks anyone in a group can trigger also run without approval (requires confirmation). When such a task is blocked, the permissions page explains why and offers options that actually work.
- **DingTalk digital employees: permission notice and hand-off**: if the DingTalk accounts on this computer cannot create digital employees, the start page says so up front with "Enabled — check again"; when the supervisor is someone else, you can choose "Create and hand to supervisor" so they connect it in Roster on their own computer.
- **View what's new**: the update card and the auto-update row on the System page link directly to the release notes of that version.

### Improvements
- **Default group rule pinned to the end**: each group's rule list now ends with a fixed "Default" rule that cannot be edited, deleted or moved; add rules above it to change handling. Existing settings convert automatically with the same results.
- **New scheduled tasks: "Create" only**: the confirmation page no longer offers "Create and test run"; "Run once now" appears only for time-based or manual tasks.
- **Permission setup problems are shown in the console**: if generating an employee's permission settings times out it is retried; if it still fails, the "Permission settings" row turns red with the reason, a Restart button and a notification, instead of scheduled tasks failing silently.

### Fixes
- **Finding Feishu groups by name failed**: Feishu employees can look up group chats by name again.
- **Memory recall failed on the international site**: employees using the MemoryLake international site can recall memories again, and recall answers no longer include the model's reasoning.
- **Long silence when OpenCode free usage ran out**: the employee now says right away that the OpenCode free model usage limit has been reached instead of replying generically minutes later; messages that carry text and an attachment together no longer wait for a description, and conversations not started by the employee no longer trigger notifications.
- **Codex image generation reported "not signed in"**: no longer happens when Codex credentials are stored in the system keychain.
- **Scheduled tasks saw an empty working folder**: without a default folder, employees in scheduled tasks no longer say the working folder is empty and can use all added folders.
- **Pi brain could not generate images**: employees using the Pi brain can generate images again, without duplicate images after timeouts.
- **Dialogs taller than the window**: dialogs now stay within the window and their content scrolls.

## 0.1.33 · 2026-10-27

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.33)

### 新功能
- **新建 / 接入钉钉数字员工**：在「IM 接入 → 添加钉钉账号」里可以直接新建钉钉数字员工（几秒完成，不需要管理员后台，可指定主管），或接入企业里由你创建或负责的数字员工；账号卡片标出「钉钉数字员工 / 真人账号」，可在控制台删除数字员工、在钉钉中打开它，用它建员工时自动带出钉钉里的主管。
- **生图模型**：员工设置「视觉模型」下面新增「生图模型」，可选自动、Codex 自带生图、阿里云 MaaS 或不开；员工被要求画图、做海报时会出图并发给你，约一分钟一张，不开时会直接说明做不到。

### 改进
- **首字头像带平台品牌色**：没有头像照片的数字员工，首字头像改为所在 IM 平台的品牌渐变。
- **删除与退出登录即时反馈**：IM 接入页删除账号、退出登录时条目上显示进度，成功后立刻消失，不再等列表刷新；页面说明文字的排版也更松快。

### 修复
- **钉钉员工偶发长时间收不到消息**：同一台电脑上有多名钉钉员工时，偶尔会停在「接收端未运行」长达半小时；现在会很快自动恢复，长时间接不上时提醒并提供「重启」按钮。
- **自动更新被旧的下载挡住**：下载过某个版本但还没安装、期间又发布了新版时，现在会直接提示最新版。
- **新建钉钉多维表账本失败**：刚建好的表格偶尔读不到字段导致账本建不成，现在会稍等后自动重试。
- **记忆回忆失败被当成答案**：回忆服务出错时，员工不会再把错误信息当作事实记下。

---

### New
- **Create or connect DingTalk digital employees**: under IM accounts → Add DingTalk account you can now create a DingTalk digital employee directly (takes seconds, no admin console needed, supervisor selectable) or connect one in your organization that you created or are responsible for. Account cards show "DingTalk digital employee" or "Personal account"; digital employees can be deleted from the console and opened in DingTalk, and new employees created from them pick up their DingTalk supervisor automatically.
- **Image model**: a new "Image model" setting below "Vision model" in employee settings — Automatic, Codex built-in, Alibaba Cloud MaaS, or Off. When asked for a picture or poster, the employee generates the image and sends it to you (about a minute per image); when off, it says it cannot.

### Improvements
- **Platform-colored initial avatars**: employees without a photo now show their initial on the brand gradient of their IM platform.
- **Instant feedback when deleting or signing out**: on the IM accounts page, deleting an account or signing out shows progress on the item and removes it as soon as it succeeds, without waiting for the list to refresh; the page description is also better spaced.

### Fixes
- **DingTalk employees occasionally stopped receiving messages**: with several DingTalk employees on one computer, the receiver could stay "not running" for up to half an hour; it now recovers quickly, and shows a notice with a Restart button if it cannot reconnect.
- **Auto-update blocked by an older download**: if a version was downloaded but not installed and a newer one was released meanwhile, the newest version is now offered directly.
- **Creating a DingTalk AI table ledger failed**: a newly created table sometimes could not be read yet, so the ledger was not created; it now waits and retries.
- **Failed memory recall treated as an answer**: when the recall service fails, the employee no longer records the error text as a fact.

## 0.1.32 · 2026-10-23

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.32)

### 新功能
- macOS 版现在经过 Apple 签名与公证：首次打开不再被系统拦截，之后也能自动更新。
- 群聊可以按群设置：每个群一张消息规则表，按「谁发的、是否 @ 员工、关键词」决定回复、运行自动任务还是不处理；在员工设置「IM 账号 → 群聊」里编辑，支持拖动排序。
- 自动任务（原「定时任务」）可以在「收到消息时」运行（钉钉），条件与群聊规则共用一张表；汇报对象可以多选，除了主管还能发到指定的群。
- 钉钉员工可以实时收到所设群里的全部消息，自动任务也能定期读群消息并汇总。
- 员工权限页新增「全部放行」开关：打开后，主管发起的对话和按主管安排运行的任务不再逐条请求授权。
- 记忆空间可选、可切换：新建员工时可以用独立空间、本机共用空间或团队已有空间，之后也能在记忆页切换；同一空间里可以授权读取其他员工的项目。

### 改进
- 企业微信授权即将过期时，员工状态里会提示并可直接去续期。
- 记忆首页的员工卡片会标出与谁共享空间。
- 界面用词统一：「记忆」改为「记忆与上下文」，「工作区」统一为「空间」。

### 修复
- 自动任务运行时被拦下的操作，选择「以后放行」后对之后的自动任务也生效。
- 按路径运行的脚本按原样路径放行，不再放行范围过宽；读取群消息的权限收紧。

---

### New
- The macOS app is now signed and notarized by Apple: it opens without a Gatekeeper warning and can update itself.
- Per-group chat settings: each group has an ordered rule table — who sent it, whether the employee is @-mentioned, keywords — deciding whether to reply, run an automation, or ignore. Edit it under employee settings → IM accounts → Group chats, with drag-to-reorder.
- Automations (formerly "Scheduled tasks") can run when a message arrives (DingTalk), using the same rule table; reports can go to several recipients, including specific groups.
- DingTalk employees can receive every message in selected groups in real time, and automations can periodically read and summarize group messages.
- A new "Allow everything" switch on the employee permissions page: conversations you start, and tasks run on your behalf, no longer ask for each permission.
- Memory spaces are selectable and switchable: a new employee can use its own space, a space shared on this computer, or an existing team space, and can switch later from the memory page; employees in the same space can be granted read access to each other's projects.

### Improvements
- When WeCom authorization is about to expire, the employee status shows a notice with a link to renew.
- Employee cards on the memory home page show who they share a space with.
- Consistent wording: "Memory" is now "Memory & context", and "workspace" is now "space" throughout.

### Fixes
- Permissions granted with "Always allow" after an automation was blocked now apply to later automation runs.
- Scripts run by path are allowed by their exact path, no longer matching too broadly; reading group messages is more restricted.

## 0.1.31 · 2026-10-22

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.31)

### 新功能
- 定时任务可以设置「最长运行」时长：创建和编辑时都能改（也可选「不限」），修改后从下一次运行起生效；任务详情里会显示当前设置。

### 改进
- 定时任务一次运行的时长上限与聊天分开，默认放宽到 6 小时；需要长时间工作的任务不会再在约 30 分钟时被中途停止。
- 定时任务跑满时长被停止时记为超时，不再被误报为员工出错；长时间运行的任务完成后也不会再被记成失败。

---

### New
- Scheduled tasks now have a "Max run time" setting, editable when creating or editing a task (including "No limit"); changes apply from the next run, and the task details show the current value.

### Improvements
- A scheduled run's time limit is now separate from chat and defaults to 6 hours, so long-running tasks are no longer cut off after about 30 minutes.
- When a scheduled run hits its time limit it is recorded as a timeout instead of an employee error, and long runs that finish are no longer marked as failed.

## 0.1.30 · 2026-10-21

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.30)

### 新功能
- 员工页新增「技能与服务」页签：集中查看和增减这名员工的技能与外部服务，页头显示技能 / 外部服务个数，点击直达对应一组。
- 技能装好、外部服务接好后，可以直接选择交给哪些员工；详情里的「使用情况」改为每名员工一个开关。
- 还没有数字员工时，首页改为「待入职」空工牌和五步引导，一键开始招募第一位数字员工。

### 改进
- 员工设置页改版：统一为分组列表，IM 账号和主管以头像 + 名字显示，不再暴露配置键和账号标识；大脑与模型改为弹出菜单选择；去掉「能力」与「高级」两组。
- 文本、图片、文件、语音、审批等基本能力始终开启，不再提供可能误关的开关。
- 语音消息：本机转写默认关闭，关闭时会明确回复「暂不支持识别语音消息，请改用文字发送」，不再无声无息。
- 主管审批等待时长会自动保持在合理范围内，超时按未批准处理。
- 「技能与服务」页外部服务排在前面并默认展开。
- 工作目录的限制放宽：不再拦截程序所在目录的上级与下级（员工目录、系统目录等照旧受保护）。

### 修复
- 修复从旧版应用（改名前的安装包）升级后，已有员工仍在运行旧代码、或因旧包删除而无法启动的问题。
- 重新登录授权成功后，消息接收会立即恢复，不再需要手动重启员工。
- 文件没能发出去时，员工会在回复里如实说明；飞书中 SVG 等图片接口不支持的格式改为按文件发送。
- 修复部分外部服务工具被误拒、以及「以后放行」写出无效规则的问题。
- 创建目标账本等操作失败时，页面会显示真正的失败原因。

---

### New
- A new Skills & Services tab on each employee page shows and edits that employee's skills and external services; the header shows how many of each, and clicking jumps to that group.
- After installing a skill or connecting a service you can hand it straight to employees; the "Usage" section in details is now a per-employee toggle.
- With no digital employees yet, the overview shows an "Open position" badge and a five-step guide to recruit your first one.

### Improvements
- Redesigned employee settings: grouped lists, IM accounts and supervisors shown by avatar and name with no config keys or account IDs exposed, brain and model chosen from pop-up menus, and the "Capabilities" and "Advanced" groups removed.
- Core capabilities (text, images, files, voice, approvals) are always on, with no toggle that could break them.
- Voice messages: local transcription is off by default; when off, the employee replies that voice isn't supported and asks for text instead of staying silent.
- The supervisor approval wait is kept within a safe range automatically; no reply in time counts as not approved.
- External services are listed before skills on the Skills & Services page and open by default.
- Working-directory rules are relaxed: the app's own folder, its parents and children are no longer blocked (employee folders and system folders stay protected).

### Fixes
- Fixed existing employees still running old code after upgrading from a pre-rename install, or failing to start once the old app was deleted.
- After signing in again, message receiving resumes immediately without restarting the employee.
- When a file fails to send, the employee now says so in the reply; on Feishu, SVG and other formats the image API rejects are sent as files.
- Fixed some external-service tools being wrongly denied and "Always allow" writing rules that never match.
- When creating a goal ledger or similar fails, the page now shows the real reason.

## 0.1.29 · 2026-10-21

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.29)

### 新功能
- 新增「技能与服务」页（侧栏「资源」）：在一处管理已安装的技能和已接入的外部服务，并浏览推荐。
- 技能库：可从本机上传技能（文件夹、zip 或单个 SKILL.md），审核全部文件与所申请的权限后才入库；入库后被改动的技能会标为「内容已变更，待确认」，确认前不生效。
- 推荐技能扩到 37 个、随安装包提供，点开与安装不再需要联网，几乎即时完成。
- 外部服务（MCP）：推荐目录扩到 34 个，含多款常用国内服务；支持 OAuth 登录授权，GitHub 可用设备码登录；也可添加自定义服务（HTTP 地址或本机命令）。
- 每个外部服务的工具可分档：只读、可写、每次写入前确认、不启用；定时任务只能使用只读工具。
- 员工设置页新增技能与外部服务两组，增减即时写入，下一轮对话即生效。
- 可选：主管单聊交代的工作可以按这台电脑上的完整大脑配置运行（默认关闭；群聊与同事的请求仍隔离）。

### 改进
- 凭据不再进入员工大脑的运行环境：带凭据的操作统一经员工的本地网关代为执行，只注入所声明的键。
- 网络一律跟随这台电脑的系统代理。
- 大脑自检会直接显示模型服务返回的真实错误，便于排查。
- 技能 / 服务详情改为右侧抽屉，可按权限档筛选和搜索工具，并查看使用情况。
- 移除四个旧版内置岗位技能（日程协调、代码仓库与 CI、体验走查与回归、表格处理），由新的技能库与推荐技能替代。

### 修复
- 一批安全修复：主管身份按发送者严格识别；授权回调只接受 https 且核对来源；控制台只接受本机地址访问；定时任务推送不再带出凭据；凭据相关报错不再包含原文。
- 修复 Windows 上只读命令中的反斜杠路径被误判、改动过的技能未被识别、本机服务空闲后未及时回收的问题。
- 「改动待生效」提示不再误报。
- 修复若干控制台问题：粘贴 Windows 路径被拆坏、读取失败不重试、修改连接设置需多次保存。

---

### New
- A new Skills & Services page (under Resources in the sidebar) to manage installed skills and connected external services in one place, with recommendations.
- Skill library: upload skills from this computer (a folder, a zip, or a single SKILL.md). Every file and requested permission is reviewed before a skill is added; a skill changed afterwards is marked "Content changed, needs confirmation" and stays inactive until confirmed.
- 37 recommended skills now ship with the app, so opening and installing them needs no network and is near-instant.
- External services (MCP): the catalog grows to 34 services, including popular services in China; OAuth sign-in is supported, GitHub can sign in with a device code, and you can add custom services (an HTTP endpoint or a local command).
- Each service's tools can be set to read-only, write, confirm before every write, or off; scheduled tasks only get read-only tools.
- Employee settings now list skills and external services; adding or removing one is saved immediately and applies from the next turn.
- Optional: work the supervisor assigns in a direct chat can run with this computer's full brain configuration (off by default; group chats and teammates stay isolated).

### Improvements
- Credentials no longer enter an employee brain's environment: credentialed actions go through the employee's local gateway, which injects only the declared keys.
- Networking always follows this computer's system proxy.
- The brain self-check now shows the model service's actual error.
- Skill and service details open in a side drawer where you can filter tools by permission level, search them, and see usage.
- Four legacy built-in role skills (scheduling, code repository & CI, walkthrough & regression testing, spreadsheet handling) are removed in favor of the new skill library and recommended skills.

### Fixes
- Security fixes: the supervisor is identified strictly by sender; sign-in callbacks accept https only and verify their origin; the console accepts local addresses only; scheduled pushes no longer carry credentials; credential errors no longer include the raw value.
- On Windows, fixed backslash paths in read-only commands being misjudged, edited skills not being detected, and idle local services not being shut down promptly.
- "Changes pending" no longer shows up when nothing changed.
- Console fixes: pasted Windows paths no longer break, failed reads retry, and connection settings save in one go.

## 0.1.28 · 2026-10-20

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.28)

### 新功能
- 员工设置里可以选择大脑的思考程度，可选档位跟随所选模型；留空即使用模型默认。

### 改进
- 自动更新改从下载加速节点获取，国内外都更快更稳；加速节点不通时自动退回 GitHub。
- 识别不出你的系统语言时，界面一律显示英文；个别文案缺少译文时也先显示英文。

### 修复
- 修复部分员工新建后自检失败、收到消息却答不上的问题。
- 对带目录参数的 git 命令、带集群或命名空间参数的命令，权限页里的「放行」现在能真正生效，不再放行后照样被拒、反复请求。
- 被拦下的循环命令会按其中真正执行的命令记录，便于放行。

---

### New
- Choose how hard an employee's brain thinks in its settings; the available levels follow the selected model, and leaving it empty uses the model's default.

### Improvements
- Auto-updates now come from a download mirror that is faster and more reliable worldwide, falling back to GitHub when the mirror is unreachable.
- When your system language can't be detected, the interface now shows English; missing translations also fall back to English first.

### Fixes
- Fixed newly created employees sometimes failing their self-check and not replying to messages.
- Approving a command in Permissions now actually takes effect for git commands with a directory option and for commands with cluster or namespace options, instead of being denied again and asked for repeatedly.
- Commands blocked inside a loop are now recorded as the command actually being run, so they can be approved.

## 0.1.27 · 2026-10-20

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.27)

### 改进
- 员工重启后不再自动往聊天里发启动报告；需要的员工可以在「能力」里打开。
- 「保存并重启」时，如果后台守护还在跑旧版本，会连同守护一起换成新版本，客户端升级后的修复对长时间运行的员工也能立即生效。

### 修复
- 员工重启约半小时后，大脑状态不再错误地掉回「未验证」。
- 后台守护刚启动时收到重启请求，不再整个退出、导致员工下线。

---

### Improvements
- Employees no longer post a startup report to chat every time they restart; turn it back on per employee under Capabilities if you want it.
- Save and restart now also replaces the background supervisor when it is still running an older version, so fixes from an app update take effect right away for long-running employees.

### Fixes
- An employee's brain status no longer drops back to "Unverified" about half an hour after a restart.
- A restart request arriving just as the background supervisor starts no longer makes it exit and take the employees offline.

## 0.1.26 · 2026-10-19

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.26)

### 新功能
- 定时任务：控制台侧边栏新增「定时任务」页，员工页也有对应页签。用整页向导新建（选员工 → 写要做的事 → 确认），频率可选不重复、按间隔、每天、每周、每月或自定义规则，支持每 N 天/周、月末、第 N 个星期几、一天多个时刻、限定时段和结束条件；任务按主管的交代运行，结果汇报给主管，可以指定工作目录。
- 工作目录：员工可以在你添加的本机目录里干活。员工页头显示已添加的工作目录数量，设置页每个目录都能「打开目录」「设为默认」「移除」；主管提到还没添加的目录时，员工会直接提示去客户端添加，而不是去试。
- 有新版本时，侧边栏和托盘会提醒；点「下载更新」后按钮原地变成进度条（百分比、大小、速度），下完点「重启并更新」，失败可重试。发现新版本和下载完成时各发一次系统通知。
- 桌面客户端与控制台统一改名为 Roster；已有数据原样沿用，不需要迁移。

### 改进
- 整页加载换成骨架屏。
- 员工好几天没收到消息不再标黄：没人找员工不是故障，照常显示绿灯并写出最近一条消息的时间。
- 配置里只写了主管的情况下，也能正确显示主管名字，不再显示「未设置主管」。
- 员工回复里提到你的工作目录或主目录下的普通文件路径时，原样保留（工作目录里的路径显示为「目录名 + 相对路径」），不再被抹成「内部路径已省略」。
- 内置工具链按实际内容判断是否需要更新，升级客户端后会可靠地换上新版工具。
- 记忆页边距与其他列表页一致，「按用途的消耗」名字列加宽、数值列对齐。
- 侧边栏左上角的 Roster 品牌标识放大。

### 修复
- 定时任务：最短间隔调整为 10 分钟；表单校验的提示显示在对应字段下；连点「立即运行」不再叠加出多份；列表显示每个任务累计运行次数；修复界面卡死、未接到任务时的提示、头像与列宽等问题。
- 部分大脑在主管对话中会读取尚未添加的目录，现在一律拦下并提示去客户端添加。
- macOS 上后台服务指向的程序已不存在时，会改为直接在本机拉起服务，不再出现「重启后台服务」后员工全部停止。
- Windows：正确识别带盘符的路径。

---

### New
- Scheduled tasks: a new Scheduled tasks page in the console sidebar, plus a matching tab on each employee. Create tasks with a full-page wizard (pick the employee → describe the task → confirm). Frequency can be one-off, every N minutes/hours, daily, weekly, monthly or a custom rule, with support for every N days/weeks, month end, the Nth weekday, several times a day, time windows and end conditions. Tasks run on the supervisor's instructions, report back to the supervisor, and can be given a working directory.
- Working directories: employees can work inside local folders you add. The employee header shows how many working directories are added, and each one in settings can be opened, set as default or removed. If the supervisor mentions a folder that has not been added, the employee says to add it in the app instead of trying.
- When an update is available, the sidebar and tray let you know. Download Update turns into an in-place progress bar (percent, size, speed), then Restart to Update; failures offer Retry. You get one system notification when a new version is found and one when it has downloaded.
- The desktop app and console are now named Roster everywhere. Existing data is kept as-is; nothing to migrate.

### Improvements
- Full-page loading now shows skeleton screens.
- An employee that has not received messages for days is no longer flagged yellow: no one messaging it is not a fault, so it stays green and shows the time of the last message.
- The supervisor's name now shows correctly when only the supervisor's ID is configured, instead of "No supervisor set".
- File paths in replies that point into your working directories or ordinary folders in your home directory are kept (working-directory paths are shown as folder name + relative path) instead of being replaced with "internal path omitted".
- The bundled toolchain is now checked by its actual contents, so upgrading the app reliably brings the new tools with it.
- Memory pages use the same margins as other list pages; the usage-by-purpose table has a wider name column and aligned numbers.
- The Roster logo at the top of the sidebar is larger.

### Fixes
- Scheduled tasks: the minimum interval is now 10 minutes; validation messages show under the relevant field; clicking Run now repeatedly no longer queues duplicate runs; the list shows each task's total run count; fixed a UI freeze, the hint shown when an employee has not picked up a task, avatars and column widths.
- Some brains could read folders that had not been added during supervisor conversations; those reads are now blocked with a hint to add the folder in the app.
- On macOS, if the background service points at a program that no longer exists, the service is now started locally instead, so Restart background service no longer leaves all employees stopped.
- Windows: paths with drive letters are recognized correctly.

## 0.1.25 · 2026-10-16

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.25)

### 新功能
- 各个大脑（OpenCode、Claude Code、Codex、DeepSeek Harness、Hermes、Pi）都可以选「MemoryLake 模型服务」作为模型提供方：按量从 MemoryLake 余额扣费，每名员工使用开通记忆时发放的专属 key，不用另填。
- 大脑页与员工设置页新增「供应商」选择，选 MemoryLake 时模型从 MemoryLake 的模型清单中挑选。
- 选了 MemoryLake 模型服务但还没连接 MemoryLake 或员工还没开通记忆时，会就地提示并给出「连接 MemoryLake」「开通记忆」按钮；新建员工向导里选了这类大脑时，也会提示需要同时开通记忆并可一键打开。

### 改进
- 内置的 MemoryLake 命令行工具升级到最新版。

### 修复
- Pi 的徽标换成官方单色样式，并跟随应用的深浅主题切换。

---

### New
- Every brain (OpenCode, Claude Code, Codex, DeepSeek Harness, Hermes, Pi) can now use the MemoryLake model service as its model provider: usage is billed to your MemoryLake balance, and each employee uses the personal key issued when their memory is enabled, so there is nothing extra to enter.
- The Brains page and employee settings have a new Provider choice; with MemoryLake selected, models are picked from MemoryLake's model list.
- If MemoryLake is not connected yet, or the employee has no memory enabled, the app explains this in place and offers Connect MemoryLake / Enable memory buttons; the new-employee wizard also flags this for such brains and lets you turn memory on in one click.

### Improvements
- The bundled MemoryLake command-line tool is updated to the latest version.

### Fixes
- The Pi badge now uses the official single-color design and follows the app's light/dark theme.

## 0.1.24 · 2026-10-15

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.24)

### 新功能
- 大脑页为每个大脑显示响应速度：一行五格条加「通常多久」，优先用本机实测，样本不够时给出参考值，细节在悬浮提示里。
- Pi / Hermes 的模型改成下拉选择，选项来自 MemoryLake 实际可用的模型清单。
- 员工页头的平台、模型、主管标签可以点击，直接跳到设置页对应分组。
- 总览页右下角新增 Roster 形象：眼睛跟着指针转，闲置久了会打瞌睡，点一下就醒。

### 改进
- 权限页里已经设置过的被拒项会显示当前状态；放行范围较宽时改为确认后照常写入，不再直接拒绝。
- 添加 IM 渠道时钉钉数字员工排到最后，并提示需要企业先开通钉钉数字员工功能。

### 修复
- 放行目录中带通配符时，自动退到通配符之前的目录，不再报「path 要写成绝对目录」。
- 放行成功提示与「范围太宽」确认框现在按界面语言显示。
- 切换大脑后不再把上一个大脑用过的模型当成默认模型显示；没设模型且大脑还没运行过时显示「默认模型」。
- 大脑卡片上的响应速度统一贴底对齐。

---

### New
- The Brains page now shows response speed for each brain: a five-segment bar plus typical latency, based on local measurements when available and a reference value otherwise, with details on hover.
- Pi / Hermes models are now chosen from a dropdown listing the models actually available in MemoryLake.
- The platform, model and supervisor tags in an employee's header are clickable and jump to the matching settings section.
- A Roster character now sits at the bottom right of the Overview: its eyes follow your pointer, it dozes off when idle, and wakes up when clicked.

### Improvements
- On the Permissions tab, denied groups you have already configured show their current state; overly broad grants now ask for confirmation and are then saved instead of being rejected.
- When adding an IM channel, DingTalk digital employees are listed last, with a note that your organization must enable the feature first.

### Fixes
- Allowing a directory pattern that contains wildcards now falls back to the directory before the wildcard instead of failing with an "absolute directory" error.
- The success toast and the "too broad" confirmation now follow the interface language.
- After switching brains, the previous brain's model is no longer shown as the default; "Default model" is shown when no model is set and the brain has not run yet.
- Response speed on brain cards is consistently aligned to the bottom.

## 0.1.23 · 2026-10-14

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.23)

No release notes were written for this version. · 本版未写更新说明。

## 0.1.22 · 2026-10-14

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.22)

No release notes were written for this version. · 本版未写更新说明。

## 0.1.21 · 2026-10-14

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.21)

No release notes were written for this version. · 本版未写更新说明。

## 0.1.20 · 2026-10-14

[Release](https://github.com/memorylake-ai/roster-releases/releases/tag/v0.1.20)

No release notes were written for this version. · 本版未写更新说明。
