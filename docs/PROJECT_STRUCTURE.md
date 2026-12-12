# DragonBonesJS 项目结构与 TypeScript 升级说明

本文记录 2026-12-12 在 `master`（5.7.0）上做的第一阶段整理：统一 TypeScript 版本和编译配置，
为后续把 `6.0.2` 分支的新功能逐个移植到主分支铺路。本阶段**不合并 6.0.2、不删除任何引擎目录、
不移动文件、不改 `out/` 编译产物**。

## 当前结构的问题

- **多引擎目录平铺**：`DragonBones/`（核心）、`Pixi/{4.x,5.x,8.x}`、`Cocos/1.x`、`Egret/4.x`、
  `Phaser/{2.x,3.x}`、`Hilo/1.x`、`ThreeJS/Current` 并列在根目录，每个 runtime 又各带
  `package.json`、`tsconfig.json`、`tslint.json`、`libs/`、`out/`、`Demos/`，改一处配置要改十几处。
- **TypeScript 版本不一致**：核心和多数 runtime 是 `^2.4.2`，Pixi 5.x 是 `^3.3.4000`，
  只有 Pixi 8.x 是 `^5.8.3`；Demos 全部停在 2.x，装出来的 2.9.2 已解析不了现在的
  `@types/node` 等新版 `.d.ts`。
- **tsconfig 大量重复**：17 份 tsconfig 各抄一份 strict 相关选项，`lib` 还不一致。
  已知坑：`target: es6` 但 `lib` 只有 `es5` 时，`for...of` 数组会报
  `TS2488: Type 'X[]' must have a '[Symbol.iterator]()' method`（6.0.2 的 Pixi 7.x 就有 175 个这种错误）。
- **`files` 列表手工维护**：每个 runtime 的 tsconfig 用 `files` 逐个列核心源文件，
  核心新增文件（例如 6.0.2 的 `ShapeData.ts`）时，每个 runtime 都要手工补一行，漏补就编译缺类。
- **`out/` 编译产物入库**：`out/dragonBones.js`、`.d.ts`、`.min.js` 都提交在仓库里，
  合并时必然冲突（master 与 6.0.2 试合并有 105 个冲突，大半是产物和目录改名）。
  产物应该由构建生成，源码才是唯一事实来源。
- **`libs/` vendored `.d.ts`**：Pixi/Phaser 等引擎类型定义整份拷进仓库
  （`Phaser/3.x/types/phaser.d.ts` 约 4 MB），且 Pixi 4.x、Egret 4.x、Phaser 2.x、Hilo 1.x 的
  `libs/` 里只有 `.gitkeep`，tsconfig 的 `files` 却引用了不存在的 `libs/*.d.ts`，
  这几个 runtime 在干净检出下根本编译不了（见下方验证表），要靠 `builds/` 旧工具链先下载补齐。
- **Demos 资源与代码混杂**：Cocos Demos 的 assets 约 19 MB；各 Demos 靠 `copyfiles`
  把 runtime 的 `out/` 拷进 `libs/dragonBones/` 才能编译，顺序错了就满屏
  `Cannot find namespace 'dragonBones'`。Demos 应该依赖已构建的 runtime 包，而不是拷贝产物。
- **`builds/` 旧工具链**：根目录 `builds/*.js` 是早年的构建/下载脚本，依赖
  `lodash@4.17.4`、`async@2.6.0`、`download@6.2.5` 等老版本，和各子项目的 npm scripts 功能重叠。
- **build 脚本用单个 `&`**：`tsc & uglifyjs ...` 在 Unix 下是后台并行，
  uglify 可能在 tsc 写完之前就读 `out/dragonBones.js`，结果不确定；Windows cmd 下语义又不同。

## 本次已做的整理（chore/typescript-upgrade）

1. **统一 TypeScript 到 `^5.8.3`**：所有 `package.json`（含根目录和全部 Demos），
   与 6.0.2 分支和现有 Pixi 8.x 一致。`@types/three` 等其他依赖未动。
2. **build 脚本 `&` 改 `&&`**：保证 tsc 成功后才跑 uglify / modify / copyfiles，顺序确定，
   Windows 与 Unix 语义一致。`start` 脚本最后的 `anywhere` 静态服务器仍在最后一步阻塞运行，行为不变。
3. **新增根目录 `tsconfig.base.json`**，抽取重复的 compilerOptions：
   `target: es5`、`lib: [es5, dom, es2015.promise, es2015.iterable]`（补齐 iterable，
   修 `for...of` 的 TS2488）、`declaration`、`stripInternal`、`alwaysStrict`、
   `noImplicitAny`、`noImplicitThis`、`noUnusedLocals`、`noUnusedParameters`、
   `strictNullChecks`、`experimentalDecorators`、`allowSyntheticDefaultImports`、
   `forceConsistentCasingInFileNames`，以及新增的：
   - `skipLibCheck: true`：vendored 的老 `.d.ts`（Pixi、Phaser、Cocos creator 等）
     不应因为新版 TS 更严格的 lib 检查而挡住业务代码编译；代价是 `.d.ts` 本身的错误不再报告，
     这是当前阶段的合理取舍，物理迁移到 npm 类型包后再评估关闭。
   - `types: []`：禁止自动引入 `node_modules/@types/*`。Demos 升级 TS 后，
     传递依赖带进来的新版 `@types/node` 会污染全局类型并让旧 TS 直接语法报错；
     本仓库代码是浏览器/引擎全局命名空间风格，不依赖 Node 类型。
     ThreeJS 的 `@types/three` 是在 `files` 里显式引用的，不受影响。
4. **17 份子 tsconfig 改为 `extends` 根 base**（按目录深度算相对路径），
   只保留各自差异：`target`（Pixi 8.x/Demos 8.x 为 es6）、`module`、`lib` 差异、
   `outFile`/`outDir`、`sourceMap`、`declaration: false`（Demos），
   以及原配置里本来就关掉的严格选项（例如 Phaser 3.x 的 `noImplicitAny: false`、
   各 Demos 的 `strictNullChecks: false`）——保持原有严格程度，不借升级偷偷改语义。
   已删除过时的 `"watch": false`。
5. **根 `package.json` 增加统一 scripts**（在根目录 `npm install` 后可用）：
   `build:core`、`build:pixi8`、`build:pixi5`、`build:pixi4`、`build:cocos`、`build:egret`、
   `build:phaser`（3.x）、`build:phaser2`、`build:hilo`、`build:three`，均为
   `npm --prefix <dir> run build`；`typecheck` 用 `npx tsc -p <dir> --noEmit` 检查已验证通过的子集；
   `build:all` 只包含 2026-12-12 实测能编译的子集：core、pixi8、pixi5、cocos、three。
   pixi4/egret/phaser/hilo 因既有问题（见验证表）未纳入，修好后再加回。
6. **未引入 npm workspaces**：当前各子项目有同名包（两个 `dragonbones-pixi`、
   两个 `dragonbones-phaser`、多个 demos 同名），且依赖各自 `node_modules` 里的
   `@types/three` 等，workspaces 的 hoisting 会改变解析结果、可能直接破坏现有安装。
   等物理迁移到 `packages/` 并改唯一包名时再引入。
7. **`.gitignore` 只新增**：`.DS_Store`、`.idea/`、`.vscode/`、`*.tsbuildinfo`、`coverage/`、`.npm/`
   （`node_modules/` 原本已有）。

## 验证结果（TypeScript 5.8.3，产物写 /tmp，未改 out/）

| Runtime | 结果 | 说明 |
|---|---|---|
| DragonBones（核心） | ✅ 0 错误 | |
| Pixi/8.x | ✅ 0 错误 | |
| Pixi/5.x | ✅ 0 错误 | |
| Cocos/1.x | ✅ 0 错误 | |
| ThreeJS/Current | ✅ 0 错误 | 需先在该目录 `npm install` 装 `@types/three`（tsconfig 的 files 引用它） |
| Pixi/4.x | ❌ 1 错误 | `libs/pixi.js.d.ts` 不存在（libs 只有 .gitkeep），master 既有问题，非本次引入 |
| Egret/4.x | ❌ 1 错误 | `libs/egret.d.ts` 不存在，同上 |
| Phaser/2.x | ❌ 1 错误 | `libs/phaser.d.ts` 不存在，同上 |
| Hilo/1.x | ❌ 1 错误 | `libs/hilo.d.ts` 不存在，同上 |
| Phaser/3.x | ❌ 24 错误 | 17 个 TS2339（`Scene.dragonbone`、`setDisplayOrigin` 等）+ 7 个 TS2304（`XHRSettingsObject`）；master 原配置 + TS5 是 26 个，本次 lib 补齐还修掉了 2 个，其余是 vendored phaser.d.ts 与源码不一致的既有问题 |

Demos（`tsc --noEmit`）：Cocos/Demos ✅；其余 Demos 均有既有错误，
主要是 `libs/dragonBones/` 里没有拷贝进来的 `.d.ts`（Pixi Demos 4.x 245 个、Hilo Demos 69 个、
Egret Demos 324 个 `Cannot find name 'egret'` 等）、Pixi Demos 8.x 的
`PixiArmatureDisplay` 类型缺 `x/y/on`（170 个）、ThreeJS Demos 缺 `THREE` 全局类型（23 个）、
Phaser Demos 的 `Scene.dragonbone`（9 个）。这些都不是 TS 升级引入的，
而是 Demos 依赖拷贝产物和全局类型、且长期没人跑通的现状；本次只保证 Demos 的 TS 版本和配置跟上，
不再被 `@types/node` 污染挡住。

## 建议的目标结构（后续阶段，不在本次做）

```text
packages/
  core/            # 原 DragonBones/，唯一核心，包名 dragonbones-core
  pixi/            # 按 Pixi 大版本分入口或子包 pixi7 / pixi8
  cocos/
  egret/
  phaser/
  hilo/
  three/
examples/          # 原各 Demos，依赖 packages 的构建产物，不再 copyfiles
tools/             # 原 builds/，或直接删除、由根 scripts + CI 取代
docs/
tsconfig.base.json
package.json       # workspaces: ["packages/*", "examples/*"]
```

配套原则：

- 每个包唯一包名，引入 npm workspaces，根目录一份 lockfile、一份 TypeScript。
- `out/` 改为 `dist/` 且不入库，发布时由 CI 构建；`.d.ts` 由 tsc 生成，不再手工拷贝。
- 引擎类型改用 npm 包（`pixi.js`、`phaser`、`@types/three` 等），删掉 vendored `libs/*.d.ts`；
  没有 npm 类型的引擎（Egret、Hilo、Cocos 1.x）在包内保留一份并注明来源版本。
- 核心源文件清单改用 `include: ["src"]` + 入口 `index.ts` 的模块化导出，
  逐步告别全局命名空间 + `outFile` + 手工 `files` 列表；这一步要和 6.0.2 功能移植配合，
  避免两次大改同一批文件。
- `tslint.json` 已过时（TSLint 早已停止维护），迁移时换 ESLint 或先只保留 tsc 检查。

## 分阶段迁移路线

1. **阶段一（本次）**：配置统一——TS 版本、tsconfig.base、根 scripts、本文档。不动目录、不动源码。
2. **阶段二**：修既有编译问题——补齐或正式放弃 Pixi 4.x / Egret / Phaser 2.x / Hilo 的
   `libs/*.d.ts`，修 Phaser 3.x 的 24 个类型错误，让 `build:all` 能覆盖全部保留的 runtime；
   同时决定每个引擎的去留（6.0.2 已只保留 Pixi，master 的多引擎是否继续维护需要产品决策）。
3. **阶段三**：物理迁移到 `packages/` + workspaces + `dist/` 不入库。这一步涉及大量文件移动和删除，
   需要能完整 push 的通道（本地 git push），不要用只支持新增/修改的 snapshot 推送硬做。
4. **阶段四**：把 6.0.2 新功能逐个移植到主分支，每个功能一个 PR、带验证：
   独立时间轴循环/缩放/偏移 → Shape 显示与动画 → Path 约束与动画 →
   Transform 约束 → Physics 约束（含风扰动、重力）→ Mask 方向与更新顺序 →
   固定频率心跳、`fadeIn` 的 `resetToPose` 行为。
   注意：6.0 核心在 `Slot` 上新增了抽象方法 `_updateShape`、`_updateMask`，
   `Slot.init` 也多了 `shapeDisplay` 参数；只有 6.0.2 的 Pixi 7.x/8.x 实现了这些。
   每移植一个涉及 Shape/Mask 的功能，每个保留的引擎 runtime 都要同步适配这两个方法，
   否则该引擎编译不过——这也是 6.0.2 删掉其他引擎的根本原因，移植前先确认各引擎是否还要。
