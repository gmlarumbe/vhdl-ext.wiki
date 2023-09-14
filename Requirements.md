## Binaries ##

`vhdl-ext` makes use of several binaries as backend engines to support IDE-like functionality.

List of required binaries:
- Definitions and references navigation: `global`, `gtags`, `universal-ctags`, `python`, `pygments`
- Jump to parent entity: `ag`, `ripgrep`
- Linting: `ghdl`, `vhdl_lang`, `vhdl-tool`
- LSP: `vhdl_ls`, `ghdl-ls`, `vhdl-tool`, `hdl_checker`

For information on how to install/configure some of these binaries refer to the corresponding feature wiki page.

You can also check Bash script `test-hdl/vhdl/scripts/setup-env.sh` used in ERT regressions.

## vhdl-ts-mode ##

Installing `vhdl-ext` through `package.el` or `straight` will
install automatically `vhdl-ts-mode` since it is a dependency.

It will still be needed to install tree-sitter and VHDL grammar
to use tree-sitter as a backend for some `vhdl-ext` features.

`vhdl-ts-mode` has instructions about how to set up tree-sitter:
  * [Tree-sitter](https://github.com/gmlarumbe/vhdl-ts-mode#requirements)
  * [VHDL grammar](https://github.com/gmlarumbe/vhdl-ts-mode#tree-sitter-grammar)


## Packages ##

These should be handled automatically by `straight` or `package.el`.

If you want more information about these packages to change customization or extend functionality refer to their respective websites:

* [vhdl-ts-mode](https://github.com/gmlarumbe/vhdl-ts-mode): VHDL tree-sitter major-mode
* [eglot](https://github.com/joaotavora/eglot): language server protocol client, bundled with Emacs 29
* [lsp-mode](https://github.com/emacs-lsp/lsp-mode): language server protocol client
* [ag](https://github.com/Wilfred/ag.el.git): frontend for the silversearcher, used to find parent entity
* [ripgrep](https://github.com/nlamirault/ripgrep.el.git): frontend for ripgrep, used to find parent entity
* [hydra](https://github.com/abo-abo/hydra.git): tie related commands into a family of short bindings with a common prefix, used for templates
* [flycheck](https://www.flycheck.org/en/latest/): syntax checker for linters
* [outshine](https://github.com/alphapapa/outshine): extension of outline-minor-mode used to navigate design hierarchy
* [async](https://github.com/jwiegley/emacs-async): module for doing asynchronous processing in Emacs



