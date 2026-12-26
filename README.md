# Molikailoveu

在 DeepSeek Harness（DSH）上构建实用的多 Agent 工具与自动化插件。

## 开源项目

### [xianyu-im-assistant](https://github.com/Molikailoveu/xianyu-im-assistant)

[![CI](https://github.com/Molikailoveu/xianyu-im-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/Molikailoveu/xianyu-im-assistant/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Molikailoveu/xianyu-im-assistant?display_name=tag&sort=semver)](https://github.com/Molikailoveu/xianyu-im-assistant/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Molikailoveu/xianyu-im-assistant/blob/main/LICENSE)

闲鱼私信助手：DSH 插件配合本地 Chrome Worker，读取买家私信，按商品资料与 DSH 模型生成回复草稿，人工确认后才发送。不自动发送，也不自动上架。

技术要点：Python Worker 通过 Chrome DevTools Protocol 操作本机 Chrome；插件 Host 负责轮询、草稿状态与确认发送前的校验。

### [dsh-collab-board](https://github.com/Molikailoveu/dsh-collab-board)

[![CI](https://github.com/Molikailoveu/dsh-collab-board/actions/workflows/ci.yml/badge.svg)](https://github.com/Molikailoveu/dsh-collab-board/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Molikailoveu/dsh-collab-board?display_name=tag&sort=semver)](https://github.com/Molikailoveu/dsh-collab-board/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Molikailoveu/dsh-collab-board/blob/main/LICENSE)

父子 Agent 协作看板：DSH 右侧边栏中的只读看板，展示需求与验收、版本同步、子 Agent 的状态、耗时、用量和阻塞。父 Agent 通过 `collab_board` 工具维护看板，数据来自会话记录。

技术要点：Host 注册 Session 投影与 `collab_board` 工具，Client 只读渲染当前会话；看板可从会话日志恢复。

### [dsh-delegation-guard](https://github.com/Molikailoveu/dsh-delegation-guard)

[![CI](https://github.com/Molikailoveu/dsh-delegation-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Molikailoveu/dsh-delegation-guard/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Molikailoveu/dsh-delegation-guard?display_name=tag&sort=semver)](https://github.com/Molikailoveu/dsh-delegation-guard/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Molikailoveu/dsh-delegation-guard/blob/main/LICENSE)

父子 Agent 强制协作：DSH 插件，在工具边界强制父 Agent 只做只读研究、协调与委派，由子 Agent 执行且不能再次派发。派发子 Agent 时必须显式提供 `provider`、`model` 和非 `off` 的 `reasoning_effort`。

技术要点：纯 JavaScript 策略在每次工具调用时判定角色与计划模式，无第三方运行时依赖。

### [snail-chase-runner](https://github.com/Molikailoveu/snail-chase-runner)

[![CI](https://github.com/Molikailoveu/snail-chase-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/Molikailoveu/snail-chase-runner/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Molikailoveu/snail-chase-runner?display_name=tag&sort=semver)](https://github.com/Molikailoveu/snail-chase-runner/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Molikailoveu/snail-chase-runner/blob/main/LICENSE)

蜗牛追逐：桌面浏览器上的横板无尽追逐跑酷，主角自动向右奔跑，玩家只用跳跃与下蹲躲避障碍并摆脱不断变大的死亡蜗牛。

技术要点：TypeScript + Vite 构建，规则核心 `GameSession` 为确定性固定步模拟；Canvas 2D 与 Web Audio 程序化生成画面和声音，Vitest 覆盖现行规则。

## 技术栈 / 关注方向

- **DSH**：多 Agent 协作、本地插件、工具权限边界、Session 投影和侧边栏扩展。
- **JavaScript / Node.js**：插件以 JavaScript 实现；Node.js 用于测试与 CI 工具链。
- **Python**：本机 Chrome Worker。
- **Chrome DevTools Protocol**：本机 Chrome 的页面自动化。
- **GitHub Actions**：持续集成与检查。

## 构建与发布

日常在 DSH 中构建多 Agent 工具与插件，完成的成果会陆续发布在这里。
