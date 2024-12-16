<div align="right">
   <p>Select Language / English / <a href="https://github.com/takkii/neoruby-debugger/wiki/Japanese">Japanese</a></p>
</div>

### neoruby-debugger.

- [nvim-dap-go](https://github.com/leoluz/nvim-dap-go) / [nvim-dap-ruby](https://github.com/suketa/nvim-dap-ruby)

※ Created with reference to the above repository.

#### Install dependent libraries.

> gem install debug

> gem install readapt

#### readapt

- It works in a Sinatra/Rails environment.

Confirmed that it works with sinatra.

※ UNIX environment is recommended

#### Add help

> :h neoruby-debugger@ja

Japanese version help

> :h neoruby-debugger@en

English version help

※ The contents have been updated. History: 2023/12/22

#### Developments env.

```markdown
# Home Folder
cd $HOME
git clone git@github.com:takkii/neoruby-debugger.git

# init.vim
set runtimepath+=~/neoruby-debugger

# lua/neoruby-debugger.lua
96 lines  -- Settings for each environment with a different OS.
... Change the PATH of the Ruby version control used in each environment, such as rbenv and anyenv.

# Re-pasting the help PATH / in Neovim
:helptags ~/neoruby-debugger/doc
```

#### Added to init.vim.

```markdown
# Set before appearance etc.
lua require('neoruby-debugger').setup()

# Manually edit the settings for rdbg etc.
lua require('neoruby-debugger').setup {
  -- Example, rdbg configurations. The path is connected separately.
  rdbg = {
    initialize_timeout_sec = 20,
    port = "${port}",
    args = {},
    build_flags = "",
    detached = true,
    cwd = nil,
  },
  -- Use anyenv, Other Paths, / rails / bundle / readapt / rackup / rspec / rake / 
  rails = {
    home = os.getenv("HOME"),
    path = home .. '/.anyenv/envs/rbenv/shims/rails',
    -- rails = home .. '/.rbenv/shims/rails'
    -- rails = '/usr/local/bin/rails'
    -- rails = 'rails.bat'
    -- ... 
  },
}

lua require('dapui').setup()
```

#### After installing Rubygems/debug

```markdown
# Find the path of rdbg on the command line
echo -n $(which rdbg)
```

※ Run this if you don't know where rdbg is.

#### How to use

```markdown
# init.vim

" using vim-plug.
if filereadable(expand('~/.neovim/plugged/neoruby-debugger/plugins/command.vim'))
  source ~/.neovim/plugged/neoruby-debugger/plugins/command.vim
endif

" Added in vim-plug
Plug 'mfussenegger/nvim-dap'
Plug 'rcarriga/nvim-dap-ui'
Plug 'nvim-neotest/nvim-nio'
Plug 'takkii/neoruby-debugger'

" Execute when dependent libraries are not installed
Plug 'takkii/neoruby-debugger', { 'do': 'bundle update' }

The condition is that neoruby-debugger/command.vim is applied as source.

"Install the plugin with vim-plug
:PLI

" Update the plugin in vim-plug
:PLU

" Stop cursor at line, breakpoint
:BreakPoint

" start debug UI
:UIOpen

" Select 1 after starting debugging
:Debug

" UI hidden
:UIToggle

" Release debug UI
:UIClose

" No UI, interactive
:RPOpen
```

### Operation check

```markdown
・ 1. run current file ⭕
・ 2. run current file:use rdbg ⭕
・ 3. run rake ⭕ ※ Set the task to be the default.
・ 4. run current rspec file ⭕
・ 5. run current rspec file:current line ⭕
・ 6. run rspec ⭕
・ 7. run rails:use readapt ⭕
・ 8. run rails:use rdbg ⭕
・ 9. run sinatra ⭕
・ 10. run sinatra:use rdbg ⭕
・ 11. run sinatra:use readapt ⭕
・ 12. run sinatra:use readapt and rdbg ⭕
# On the WSL2 side run, RUBY_DEBUG_PORT=38698 RUBY_DEBUG_HOST=0.0.0.0 rdbg
・ 13. wsl2 run current file ⭕
```

※ The function to use the Docker environment has been removed.

> Search for error messages has been moved to error.rb

※ Update log : 2024/12/13

#### Change log

- Compatible with the latest UI.

```markdown
- Step with the third green button from the left.

- In Ubuntu22.04, when you build Neovim yourself, the button becomes an icon.

- In Windows Neovim (distributed version), it is displayed as a green or red button.

- Please make it possible to follow the fork from GitHub's fork button.
```

- lua/neoruby-debugger.lua

> 96 lines : -- Settings for each environment with a different OS.

```markdown
PATH is now automatically switched using conditional branching.
```

※ Since it is not compatible with all environments, 

please manually enter the PATH when it is malfunctioning.

∟ Added "Here for other PATH." in the source as a comment.

Please mark it as the destination to change the PATH.

#### How it works (Windows 11)

![neoruby-debugger_neovim-qt](https://github.com/takkii/photo/blob/main/images/neoruby-debugger.gif)

![neoruby-debugger_goneovim](https://github.com/takkii/neoruby-debugger/blob/main/image/goneovim_rubyfile_debug.gif)

#### How it works (Ubuntu 22.04)

![neoruby-debugger_linux](https://github.com/takkii/photo/blob/main/images/neoruby-debugger_linux.gif)

#### How it works (Intel Mac / MacOS Monterey)

![neoruby-debugger_mac](https://github.com/takkii/photo/blob/main/images/neoruby-debugger_mac.gif)

#### release date : 2023/05/27