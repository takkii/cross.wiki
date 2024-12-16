<div align="right">
   <p>言語を選択 / <a href="https://github.com/takkii/neoruby-debugger/wiki/manual">英語</a> / 日本語</p>
</div>

### ネオルビーデバッガー

- [nvim-dap-go](https://github.com/leoluz/nvim-dap-go) / [nvim-dap-ruby](https://github.com/suketa/nvim-dap-ruby)

※ 上記リポジトリを参考に作成しています。

#### 依存ライブラリをインストールします。

> gem install debug

> gem install readapt

#### readapt

- Sinatra / Rails環境で動作します。

Sinatraで動作を確認しました。

※ UNIX環境を推奨します。

#### ヘルプを追加

> :h neoruby-debugger@ja

日本語版ヘルプ

> :h neoruby-debugger@ja

英語版ヘルプ

※内容を更新しました。 履歴：2023/12/22

#### 開発環境

```markdown
# ホームフォルダ
cd $HOME
git clone git@github.com:takkii/neoruby-debugger.git

# init.vim
set runtimepath+=~/neoruby-debugger

# lua/neoruby-debugger.lua
96 行 -- OS が異なる環境ごとの設定。
... rbenvやanyenvなど、各環境で使用するRubyのバージョン管理のPATHを変更します。

# Neovim でヘルプタグを貼り直します。
:helptags ~/neoruby-debugger/doc
```

#### init.vim に追加

```markdown
# 外観の前に設定
lua require('neoruby-debugger').setup()

# rdbgなどの設定を手動で編集します

lua require('neoruby-debugger').setup {
  -- 例えば、rdbgの設定。パスは別で接続しています。
  rdbg = {
    initialize_timeout_sec = 20,
    port = "${port}",
    args = {},
    build_flags = "",
    detached = true,
    cwd = nil,
  },
  -- 初期値でanyenvを利用。その他のパスをつなぐ例を記載。
  -- ※ / rails / bundle / readapt / rackup / rspec / rake / が対象
  rails = {
    home = os.getenv("HOME"),
    path = home .. '/.anyenv/envs/rbenv/shims/rails',
    -- rails = home .. '/.rbenv/shims/rails'
    -- rails = '/usr/local/bin/rails'
    -- rails = 'rails.bat'
    -- ... 
}

lua require('dapui').setup()
```

#### Rubygems/debugをインストール後

```markdown
# コマンドラインでrdbgのpathを探す
echo -n $(which rdbg)
```

※ rdbgの場所がわからないとき、実行します。

#### 使い方

```markdown
# init.vim

" vim-plugを使用中。
if filereadable(expand('~/.neovim/plugged/neoruby-debugger/plugins/command.vim'))
  source ~/.neovim/plugged/neoruby-debugger/plugins/command.vim
endif

" vim-plugに追加
Plug 'mfussenegger/nvim-dap'
Plug 'rcarriga/nvim-dap-ui'
Plug 'nvim-neotest/nvim-nio'
Plug 'takkii/neoruby-debugger'

" 依存ライブラリがインストールされていない場合に実行
Plug 'takkii/neoruby-debugger', { 'do': 'bundle update' }

※ neoruby-debugger/command.vimをsourceで適用していることが条件です。

"vim-plugでプラグインをインストール
:PLI

" vim-plug内プラグインを更新
:PLU

" 行にカーソルを停止、ブレークポイント
:BreakPoint

" デバッグUI起動
:UIOpen

" デバッグ起動後、1を選ぶ
:Debug

" UI 非表示
:UIToggle

" デバッグUI解除
:UIClose

" UIなし、インタラクティブ
:RPOpen
```

### 動作確認

```markdown
・ 1. run current file ⭕
・ 2. run current file:use rdbg ⭕
・ 3. run rake ⭕ ※ タスクをdefaultに設定します。
・ 4. run current rspec file ⭕
・ 5. run current rspec file:current line ⭕
・ 6. run rspec ⭕
・ 7. run rails:use readapt ⭕
・ 8. run rails:use rdbg ⭕
・ 9. run sinatra ⭕
・ 10. run sinatra:use rdbg ⭕
・ 11. run sinatra:use readapt ⭕
・ 12. run sinatra:use readapt and rdbg ⭕
# WSL2側で実行, RUBY_DEBUG_PORT=38698 RUBY_DEBUG_HOST=0.0.0.0 rdbg
・ 13. wsl2 run current file ⭕
```

※ Docker環境を利用する機能は削除しました。

> エラーメッセージの検索はerror.rb に移動しました。

※ 更新履歴 : 2024/12/13

#### 変更ログ

・最新のUIに対応しました。

```markdown
- 左から 3 番目の緑色のボタンを押します。

- Ubuntu22.04では、Neovimを自分でビルドするとボタンがアイコンになります。

- Windows Neovim (配布版) では、緑色または赤色のボタンとして表示されます。

- GitHubのフォークボタンからフォークを辿れるようにしてください。
```

- lua/neoruby-debugger.lua

> 96 行 : -- OS が異なる環境ごとの設定。

```markdown
条件分岐によりPATHが自動で切り替わるようになりました。
```

※ 全ての環境に対応しているわけではないので、

正常に動作していない場合は、PATHを手動で入力してください。

∟「Here for other PATH.」を追加しました。 ソース内にコメントとして記載されています。

手動でPATHを変更する先として参照してください。

#### 動作の様子 (Windows 11)

![neoruby-debugger_neovim-qt](https://github.com/takkii/photo/blob/main/images/neoruby-debugger.gif)

![neoruby-debugger_goneovim](https://github.com/takkii/neoruby-debugger/blob/main/image/goneovim_rubyfile_debug.gif)

#### 動作の様子 (Ubuntu 22.04)

![neoruby-debugger_linux](https://github.com/takkii/photo/blob/main/images/neoruby-debugger_linux.gif)

#### 動作の様子 (Intel Mac / MacOS Monterey)

![neoruby-debugger_mac](https://github.com/takkii/photo/blob/main/images/neoruby-debugger_mac.gif)


#### ネオルビーデバッガーの公開日 : 2023/05/27