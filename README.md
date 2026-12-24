# Eliza on Vibestack

本工作区在 Vibestack 上规范（specify）Eliza v4：内核（kernel）、智能体宿主（agent host）、设备镜像、云服务与 assistant 插件。智能体运行在设备上；云端提供身份、计费与模型访问。规范覆盖需求、Quint 模型，以及面向 VibeLang 与 Effect 实现的生成契约。

从[包规范](https://github.com/elizaOS/eliza/blob/develop/spec/index.md)、[智能体流程](https://github.com/elizaOS/eliza/blob/develop/AGENTS.md)与[规范参考](https://github.com/elizaOS/eliza/blob/develop/SPEC.md)开始。

内置（vendored）的 Vibestack 工具链已并入截至 [VibeStack 0.4.6](https://github.com/SlopDotCash/vibestack/releases/tag/v0.4.6) 的上游变更。Eliza 保留其[仓库 lint 与验证策略](https://github.com/elizaOS/eliza/blob/develop/CONTRIBUTING.md)。

## 环境准备与验证

使用 Node 26、pnpm 10.24.0 与 Dafny 4.11。

```sh
pnpm install --frozen-lockfile
pnpm gen
pnpm check
pnpm verify
```

`pnpm check` 会生成契约、检查模型 trace 与回放、证明安全义务、运行可用的 journey，并列出待评审的变更。`pnpm accept` 记录用户的评审结果。每个包的 shell 都依据其被接受的规范实现。

### 针对共享网站孪生（twins）的浏览器走查

使用一份可信的 [vibestack-emulators](https://github.com/SlopDotCash/vibestack-emulators) 检出。先在那里运行 `pnpm install --frozen-lockfile` 与 `pnpm start`。然后，在与服务器同一台机器上的 Eliza 检出中运行

```sh
export VIBESTACK_EMULATORS_DIR=/absolute/path/to/vibestack-emulators
pnpm -s --filter @elizaos/os qa:twins gmail gcal --run eliza-demo --json
pnpm --filter @elizaos/os qa:twins --browse
pnpm --filter @elizaos/os test test/walkthrough-engine.test.ts -t 'shared website twins'
```

把返回的 `sites[].url` 与对应的 `tasks[].prompt` 交给浏览器智能体。省略站点 ID 会列出整个目录。该命令从可信检出中导入 QA 驱动。使用 `--url` 或 `VIBESTACK_TWINS_URL` 选择另一个本地回环源，默认为 `http://127.0.0.1:4319`。

使用 `--browse` 时，驱动会为每个站点准备一个独立的合成会话。Eliza 的 Chromium 页面读取器、规划器接口与走查引擎用确定性规划器处理搜索。QA 宿主只批准那个精确的本地搜索表单，并在重置会话前，将可见报价与隔离的 API 状态比对。所请求的运行不会被改动。无需外部账号或模型密钥。

要在浏览器智能体里试用同样的网站，在本地测试浏览器中打开 `http://127.0.0.1:4319/?run=eliza-demo` 并选择一个站点。使用页面上的演示登录与二次验证。把审批与私密入口提示留给人工。为并发会话选择各不相同的运行名。

### Android 密码恢复夹具

Passwords instrumentation 使用 Android Keystore 和一个一次性的 PGlite Cloud Worker。请使用已解锁、带屏幕锁的 Android 15 或更高版本的测试模拟器，并从 portable 模块安装测试 APK：

```sh
ANDROID_SERIAL=emulator-5554 gradle -p packages/os/android/passwords/test/fixture \
  -PcapacitorAndroidDir=/path/to/installed/@capacitor/android \
  :elizaos-capacitor-passwords:installDebugAndroidTest
```

在 `pnpm gen --owner cloud` 之后，从 Eliza 根目录运行该聚焦 journey：

```sh
PASSWORD_ANDROID_FIXTURE=emulator-5554 pnpm --filter @elizaos/cloud-worker exec \
  vitest run test/password-backup.test.vibe -t 'Android cold start'
```

要恢复到第二个 Android Keystore，请按上述步骤准备两台独立创建的模拟器。在同一条命令中设置 `PASSWORD_ANDROID_FIXTURE=emulator-5554,emulator-5556`。第一台设备保存 vault，第二台登记一个全新的设备授权并恢复到其空 vault。单个序列号会在该模拟器上以两个独立进程依次演练这两个阶段。

每个阶段都会在其选定的模拟器上使用一个临时的 HTTPS 反向映射，并在阶段结束时移除它。测试进程仅为其一次性的证书信任这些调用。夹具浏览器会通过与生产应用相同的 Worker 路由，批准一个合成账号。

[Vibestack 工具链指南](https://github.com/elizaOS/eliza/blob/develop/vibestack/README.md)解释了 Studio、命令、示例与生成文件。MIT 许可证见 [LICENSE](https://github.com/elizaOS/eliza/blob/develop/LICENSE)。

## 贡献

默认分支是 `develop`。请针对 `develop` 发起贡献 pull request。通过应用正常的入口点验证顶层 stories、规则与 Quint 模型已被完整实现并集成，每处改动都必须严格遵循它们。运行完整的 `pnpm verify` 套件，并确认所有检查都通过，包括 Quint、Dafny、Bombadil 以及其余仓库测试。

在 PR 描述中，为代码改动展示可复现的前后对比结果，为 UI 改动附上相同流程与状态的前后对比截图。通过删除不必要的文件以及死代码、冗余或已被取代的代码来保持 diff 整洁。禁止在代码中写散文式注释。每个 PR 在合并前都必须满足 Vibestack 要求与 TypeScript 约定。

[贡献指南](https://github.com/elizaOS/eliza/blob/develop/CONTRIBUTING.md#pull-requests) · [智能体流程](https://github.com/elizaOS/eliza/blob/develop/AGENTS.md#pull-requests)
