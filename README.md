# 🦊 glab.nvim 🦊
GitLab merge requests in Neovim.

Browse the open merge requests of the current project with Telescope, open one in a dedicated buffer with its description, details and discussion threads, and jump to its diff with diffview.nvim. Think of it as a small [octo.nvim](https://github.com/pwntester/octo.nvim) for GitLab.

> **Status:** early-stage and read-only. Listing, previewing and reading MRs works. Commenting, replying and resolving threads are on the [roadmap](#-roadmap).

## 🤩 Features

- Telescope picker of the project's open merge requests, with a preview pane
- Merge request buffer showing title, author, branches, labels, state, description and discussion threads
- Open the merge request diff (merge base → source branch) with [diffview.nvim](https://github.com/sindrets/diffview.nvim)
- Project is detected automatically from the `origin` remote, no configuration needed
- All data fetched through the official [glab](https://gitlab.com/gitlab-org/cli) CLI, so your existing `glab auth login` is reused

## 🦒 Requirements

- Nvim >= 0.5
- [glab](https://gitlab.com/gitlab-org/cli) installed and authenticated (`glab auth login`)
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
- (optional) [diffview.nvim](https://github.com/sindrets/diffview.nvim), for opening MR diffs

## 🏠 Installation

With your plugin manager of choice:

vim-plug:
```vim
Plug 'nvim-telescope/telescope.nvim'
Plug 'sindrets/diffview.nvim'
Plug 'thibthib18/glab.nvim'
```
Packer:
```lua
use {
  'thibthib18/glab.nvim',
  requires = { 'nvim-telescope/telescope.nvim', 'sindrets/diffview.nvim' },
  config = function()
    require('glab-nvim').setup({ username = 'your-gitlab-username' })
  end
}
```
lazy.nvim:
```lua
{
  'thibthib18/glab.nvim',
  dependencies = { 'nvim-telescope/telescope.nvim', 'sindrets/diffview.nvim' },
  opts = { username = 'your-gitlab-username' },
  config = function(_, opts) require('glab-nvim').setup(opts) end,
}
```

## ⚙️  Setup

```lua
require('glab-nvim').setup({
  username = 'your-gitlab-username', -- used to highlight your own notes
})
```

The GitLab project is read from `git config --get remote.origin.url`. SSH remotes work for any GitLab host; HTTPS remotes are currently limited to `gitlab.com`.

## 🚀 Usage

From a buffer inside a GitLab project:

```lua
-- Pick an open merge request
require('glab-nvim').pick_merge_requests()

-- From an MR buffer: open its diff in diffview.nvim
require('glab-nvim.merge-request.merge_request_buffer').open_diff()
```

Example mappings:

```lua
vim.keymap.set('n', '<leader>gm', require('glab-nvim').pick_merge_requests, { desc = 'GitLab: merge requests' })
vim.keymap.set('n', '<leader>gd', require('glab-nvim.merge-request.merge_request_buffer').open_diff, { desc = 'GitLab: MR diff' })
```

Selecting an entry in the picker opens a `glab_nvim://MR_<iid>` buffer rendered with the MR's metadata, description, and discussions.

## 🗺 Roadmap

- [x] Telescope picker for merge requests
- [x] Merge request buffer with details, description and discussions
- [x] Open the MR diff with diffview.nvim
- [ ] Add comments and reply to threads
- [ ] Resolve / reopen threads
- [ ] Show comment signs in diffview and comment on a visual selection
- [ ] Change reviewer / assignee
- [ ] Refresh MR data in place

## 🙏 Credits

The buffer rendering, colours and GraphQL helpers are adapted from [octo.nvim](https://github.com/pwntester/octo.nvim) by pwntester (MIT).

## 📄 License

[MIT](LICENSE)
