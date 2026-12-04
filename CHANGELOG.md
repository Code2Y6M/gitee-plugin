# Changelog

All notable changes to the Gitee plugin. Versions follow [Semantic Versioning](https://semver.org/):
a new feature bumps the minor version, a fix the patch version.

## 1.1.3

### Changed

- `engines.openidea = "^1.21"`: clone sources shipped in plugin API 1.21, so the
  requirement moves from the 1.15 draft this was written against. The wasm still
  targets API 1.14 (the point needs no host function); on a 1.20 IDE the plugin
  installs and the source is skipped with a warning.

## 1.1.2

### Changed

- The clone source uses the plugin's own logo (`icon = "icon.svg"`) instead of a
  generic IDE icon, now that `[[contributes.cloneSources]]` accepts a package SVG.
  Needs a build with that support; 1.1.1 used `branch`.

## 1.1.1

### Fixed

- **The clone pane's failure state.** Without a token (the first thing a new
  install shows) and after a network error, the search box and the HTTPS/SSH
  switch stayed enabled and the placeholder fell back to English: the labels
  now ride along with failures too, and the controls that cannot do anything
  are disabled instead of looking ready.
- The private badge sits next to the repository name rather than at the far
  edge of the row, and the refresh button is a vector icon.

## 1.1.0

### Added

- **Gitee in the Clone Repository dialog.** `[[contributes.cloneSources]]`
  (plugin API 1.15) adds a **Gitee** entry to **Get from VCS**: its pane lists
  the token's repositories with a search box, switches between HTTPS and SSH
  clone URLs, and a click fills the dialog's URL field — git still runs only on
  Close/Clone. Without a token or on a network failure the pane says what to do
  instead of showing an empty list.
- The page is one file (`clone/index.html`) on the sandboxed frame API: no
  network, no storage, `postMessage` to the plugin and nothing else.

### Changed

- `engines.openidea` is `^1.15` for this version. **1.0.3 stays the version for
  IDEs with plugin API 1.14 and earlier**, so the registry lists both.

## Unreleased

### Fixed

- `homepage` points at the project repository (`github.com/Code2Y6M/gitee-plugin`)
  instead of gitee.com, which is the service the plugin talks to rather than its
  own page. Not released on its own; it ships with the next version.

## 1.0.3

### Fixed

- **Cloning from the panel works again.** The toolbar's Clone button and
  double-clicking a repository passed the key without its `repo:` prefix to a
  function that required it, so the clone never started (and the error was
  dropped). Both paths now hand over the node's own key, report failures, and
  `clone-item` also accepts a bare `owner/repo`. Regression tests cover the
  button and the double-click.
- **Boolean and number settings are read correctly.** `host::setting_string`
  only unwraps JSON strings, so a `true` setting (`requireIssueInCommit`) and
  numbers (`defaultPageSize`, `refreshSeconds`) silently fell back to their
  defaults; the plugin now uses `host::setting_bool` / `host::setting_number`.
  A test drives the commit check through a JSON boolean.

## 1.0.2

### Fixed

- The **command picker** is one line per entry. 1.0.1 removed the second line
  from the file and label pickers but missed this one, so the command id still
  overlapped its label in OpenIDEA 0.1.50. A test now fails if any picker item
  carries a description.

## 1.0.1

### Fixed

- The command picker and the changed-files picker show one line per entry.
  OpenIDEA 0.1.50 renders a picker item's `description` into a row that is
  still one line high, so the two texts overlapped; the label now carries the
  information instead.
- The panel names the current project ("当前项目 · owner/repo") instead of
  showing a bare `owner/repo` next to "My repositories".

### Changed

- Shorter command labels in the picker ("列出 PR", "合并 PR…").

## 1.0.0

The first release meant for daily use: the plugin now covers reading, writing and
handing Gitee to the IDE's agent.

### Added

- **Gitee tool window** (`工具 › Gitee: 打开仓库面板`, the status bar item, the
  command palette): notifications, the project's pull requests and issues, and
  every repository the token can see.
- **Notifications inbox**: unread first, selecting one marks it read
  (`PATCH /notifications/threads/{id}`), plus "mark all read".
- **Pull request details** as a read-only tab: state, author, branches, dates,
  description, changed files, commits, comments.
- **Changed files**: pick a file and read its patch with the IDE's diff syntax
  highlighting (Gitee returns up to 300 diffs; large files have none).
- **Issue details**: description, labels, dates and comments.
- **Writing**: create a pull request from the current branch, comment, approve,
  merge (merge / squash / rebase, optional source-branch deletion and related
  issue closing), create an issue with labels, close/reopen/mark an issue.
- **Commit message toolbar**: put an issue reference (`#12`) into the commit
  being prepared, without overwriting text typed meanwhile.
- **Commit check**: optionally warn when a commit message names no issue.
- **Search Everywhere category** (`Gitee`) over the loaded repositories, pull
  requests and issues.
- **MCP tools** for the AI agent: `gitee_list_prs`, `gitee_pr_detail`,
  `gitee_list_issues`, `gitee_create_issue` (marked destructive).
- **Status bar menu** (plugin API 1.14): open the panel, notifications, create a
  pull request, all commands, refresh.
- **All commands picker**: one place listing every Gitee command.
- **Settings**: items per page, cache lifetime, preferred remote, confirm before
  writing, require an issue in commit messages.

### Changed

- The plugin's HTTP layer is split per resource, with an error taxonomy
  (unauthorized / forbidden / not found / conflict / rate limited / server /
  network) whose messages carry the fix ("add a token in Settings › …").
- Lists are cached (30 s by default) so re-rendering the panel costs no requests;
  every list is paged, up to Gitee's 100-per-page limit.
- Responses are parsed leniently: issue numbers may be strings (`ICK440`),
  counts may be strings, labels may be strings or objects, a file patch is
  `{"diff": …}`.
- `engines.openidea` is `^1.14` (the status bar menu and hover APIs need it).

### Fixed

- **Issue numbers are strings**: a repository whose issues are numbered
  `ICK440` no longer fails to list ("invalid type: string, expected u64").
- The status bar no longer counts merged pull requests as open.

## 0.2.0

- Gitee tool window with the project's pull requests and issues, and every
  repository of the token; double-click a repository to clone it.
- Tools menu entry, status bar item, interactive clone flow.

## 0.1.1

- Interactive clone: pick a repository (or enter a URL), choose a folder, clone
  and open the project.
- Issue numbers are deserialized as strings (regression test included).

## 0.1.0

- First version: list pull requests and issues, create a repository, clone and
  push, status bar item, personal token and OAuth2 bearer authentication.
