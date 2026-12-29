# Changelog

## 0.3.3 (2026-12-29)

**0.4.0-rc.1 认证闸声明面更新（`<0.5.0-0`）。**

- `engines.dsh`、`dsh.plugin.json` 与 `@deepseek-ai/dsh-client-locale` peer 上界从 `<0.4.0-0` 抬到 `<0.5.0-0`；无业务代码改动。

## 0.3.2 (2026-12-13)

**三个 0.3 换血面全清，声明抬到 0.3.0-rc.1。**

- 三问实测：无 useAnchoredPosition 命中、无包根 / /client 导入、无 Session 构造 / exec.parent / sessionActivities 命中。
- engines.dsh、client-locale 等 peer 与 dsh.plugin.json 各 1 处抬到 <0.4.0-0。

## 0.3.1

- 设置面新增 star 快车道行（单源 _tools/star-row 生成，10 语；GitHub 单色图标 + 仓库直达链接 + 一句工程话术，整行可点，无弹窗无打断）。
- 发布后顺带修正 latest 线标签滞留（0.2.0→本版）。

## 2026-10-01 — ⛔ 停维（最终交付）

### Deprecated

- **项目停止维护**：DSH 宿主较新版本已内置 office 演示文稿的侧栏预览，本插件不再单独维护、不再发版（含 npm），不参与后续宿主版本线适配。已发布版本仍可安装使用；0.1.x 宿主请使用冻结分支 `compat/0.1.7` / `compat/0.1.5` 的对应版本。

### Added

- i18n 收尾（最终交付）：运行时词典补齐至 9 语言（新增 fr/de/it/ru/es/ja/ko，共 zh/en/ja/ko/fr/de/it/ru/es），词典注册加 try/catch 硬化；`lib/` 产物同步重建。
- 新增 `locale/*.json` 九语言插件元数据（`meta.title` / `meta.description`），`package.json` 增加 `./locale/*.json` exports 与 `locale` files 声明。

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] — 2026-09-29

### Changed

- **Host line retargeted to DSH 0.2.0** (`main`, promoted from `compat/0.2.0`): `engines.dsh` and the
  `@deepseek-ai/dsh-client-locale` peer move from `>=0.1.5-rc.1 <0.2.0-0` to
  `>=0.2.0-rc.1 <0.2.1-0` (rc-window pinning; 0.2.1+ needs re-evaluation). Metadata-only
  adaptation — the plugin's consumption surface is pure `ctx.get(...)` calls with local
  interface definitions, and 0.2.0-rc.1 keeps the 0.1.7 plugin API intact, so zero code
  changes. The 0.1.x lines (0.1.5 / 0.1.7) remain served by the frozen branches
  `compat/0.1.7` / `compat/0.1.5` (≤0.2.0).
- Dependency tree refreshed on the new line; lockfile regenerated. `dsh.plugin.json`
  version/engines synced with `package.json`.

### Documentation (2026-09-29 — no republish)

- Branch restructure: `main` is now the 0.2.0 line (promoted from `compat/0.2.0`); the
  0.1.x host lines are served by the frozen branches `compat/0.1.7` / `compat/0.1.5`.
  npm mapping unchanged: `dsh-0.2.0` → this line, `dsh-0.1.7` / `dsh-0.1.5` → the 0.1.x line.
- Install (this line): `dsh plugin --profile <profile> add dsh-pptx-sidebar@dsh-0.2.0`.
- README gained a five-language quick reference (Deutsch / Français / Русский / Español / Italiano).

## [0.2.0] — 2026-09-23

Width adaptation: the reading view scales with the sidebar pane, within bounds.

### Added

- **Width-adaptive scale** (`src/client/scale.ts` + `useReaderScale.ts`): a
  width-derived factor is written to the `--reader-scale` custom property, the
  root font-size becomes `13px × scale`, and the slide content is expressed in
  `em` so it follows. At the base width of **360 px the factor is exactly 1**, so
  the layout is unchanged at the usual pane width; the floor is **0.9** and the
  ceiling **1.15**.
- **Only the document scales.** Titles, bullets, paragraphs, notes, tables and
  image captions follow the factor; the header strip, the slide strip, the
  breaker banner and the loading/empty states keep their fixed size. Chrome that
  resizes while you drag a divider reads as a glitch, not as responsiveness.
- **Quantised to two decimals**, so dragging a divider re-lays-out on 0.01 steps
  instead of on every pixel.
- **Unmeasurable widths fall back to 1** — 0, negative, NaN or Infinity (first
  frame, broken report) render the shipped layout rather than an extreme of the
  range, which would flash tiny type on open.
- **Bullet indent in `em`** (`INDENT_EM = 1.08em`), which is the 14 px it used to
  be at scale 1.
- **Table cell cap 320 px → 24.6em**, so cells narrow with the pane instead of
  forcing a horizontal scrollbar.

### Changed

- Pictures still render at the size the shape transform states, capped only by
  the pane: magnifying a bitmap past its natural size to match the text scale
  would make it softer, not more faithful.

### Tests

- 5 new checks (24 total), covering: the factor being exactly 1 at the base
  width, both bounds, monotonicity, the unmeasurable-width fallback, two-decimal
  quantisation, and the indent matching 14 px at scale 1.

### Packaging

- **First npm release**: `dsh-pptx-sidebar@0.2.0`, dist-tags `latest` + `dsh-0.1.5`; 39 files / 83.1 kB, tarball shasum `e6faf24a4e1c8e32a561ecb8693c828759626e96`.
- The published package declares **`repository`**, pointing back at
  `drscrewdriver/dsh-pptx-sidebar`. The awesome list links an npm package to a
  repository only when the published package points back at it.

## [0.1.0] — 2026-09-22

First release. Reads `.pptx` / `.pptm` as a structured reading view in the DSH
right sidebar.

### Added

- File previewer registration for `.pptx` and `.pptm` (`priority: 50`,
  `fetchStrategy: 'custom'`), pulling bytes through better-sidebar's
  `/sidebar/file` route so the workspace path fence stays on the host side.
- Slide list whose order comes **only** from `p:sldIdLst` resolved through
  presentation relationships — never from sorting part filenames. Absolute and
  `../`-relative relationship targets both resolve; External targets are ignored.
- Shape-tree walking (`p:sp`, `p:pic`, `p:graphicFrame`, `p:grpSp`) with a single
  depth counter, so grouped shapes contribute their text exactly once.
- Text extraction with per-paragraph bullet levels (`a:pPr@lvl`, 0-based → 1-based)
  and bold / italic runs.
- Title detection from placeholder **type** (`title` / `ctrTitle`), not from
  position or font size.
- Speaker notes from `notesSlide` parts, skipping the slide-image placeholder. A
  slide with no notes produces no block, no warning and no error.
- Inline pictures: `a:blip@r:embed` → relationship → archive bytes → blob URL,
  with EMU→px sizing. Unrenderable formats (EMF/WMF) become labelled
  placeholders instead of silent gaps.
- Real tables from `a:tbl` graphic frames.
- Seven circuit-breaker ceilings (archive / total inflate / single part / slides /
  slide text / images / single image), with **one warning per dimension**.
- zh and en dictionaries, including a template for every breaker reason.
- Build with a real load gate: the client bundle is evaluated in a `node:vm`
  sandbox and the factory's export is asserted to carry `apply` and `inject`.
- `npm test` — 19 checks against a hostile fixture built in-process.
- Publishing and profile-migration scripts (`-DryRun` by default), including a
  preflight that refuses a spec which does not yet resolve.

### Deliberately not included

- Placeholder inheritance from layouts and masters: v1 reads only the slide's own
  part. See the README section of the same name for the reasoning.
- Visual layout fidelity, theme fonts, animation, editing, `.ppt` support.
