# crag.nvim

Neovim integration for [**crag**](https://crag.sh) — the reliability layer for AI coding agents. Drive crag's governance workflows without leaving your editor: one `governance.md` compiles to 23 AI tool configs, and (opt-in) verified memory distills into enforced rules.

## Features

- `:CragAnalyze`, `:CragCompile`, `:CragAudit`, `:CragDiff`, `:CragDoctor`, `:CragHookInstall`
- Auto-compile on `.claude/governance.md` save
- Statusline summary based on `crag audit --json`
- Native `vim.diagnostic` integration
- Windows-friendly CLI execution via argv lists instead of shell strings
- `:checkhealth crag` support

## Requirements

- Neovim 0.9+
- `crag` installed globally, or available via `npx`

## Installation

### lazy.nvim

```lua
{
  'WhitehatD/crag.nvim',
  config = function()
    require('crag').setup()
  end,
}
```

### packer.nvim

```lua
use({
  'WhitehatD/crag.nvim',
  config = function()
    require('crag').setup()
  end,
})
```

## Configuration

```lua
require('crag').setup({
  auto_compile = true,
  status_line = true,
  diagnostics = true,
  cli_path = nil,
})
```

## Commands

- `:CragAnalyze`
- `:CragCompile [target]`
- `:CragAudit`
- `:CragDiff`
- `:CragDoctor`
- `:CragHookInstall`
- `:CragRefresh`

## Statusline

```lua
require('lualine').setup({
  sections = {
    lualine_x = { function() return require('crag').status() end },
  },
})
```

---

## The crag ecosystem

crag is the reliability layer for AI coding agents. The deterministic compiler ([**crag**](https://github.com/WhitehatD/crag)) turns one `governance.md` into 23 tool configs with no LLM and no network. On top of it, an opt-in verified-memory loop ([**crag-engine**](https://github.com/WhitehatD/crag-engine)) grounds an agent's learned claims against reality and distills the verified ones into enforced governance rules. crag.nvim is the Neovim front-end to those workflows; [crag-audit-action](https://github.com/WhitehatD/crag-audit-action) runs the same audit in CI; [app.crag.sh](https://app.crag.sh) is the cloud console.

[**crag.sh**](https://crag.sh) &middot; [Docs](https://crag.sh/docs) &middot; [GitHub](https://github.com/WhitehatD/crag) &middot; [crag-engine](https://github.com/WhitehatD/crag-engine) &middot; [npm](https://www.npmjs.com/package/@whitehatd/crag) &middot; [Dashboard](https://app.crag.sh) &middot; [VS Code](https://marketplace.visualstudio.com/items?itemName=whitehatd.vscode-crag) &middot; [Status](https://crag.sh/status)

---

Apache-2.0 &middot; [Alexandru Cioc (WhitehatD)](https://github.com/WhitehatD)
