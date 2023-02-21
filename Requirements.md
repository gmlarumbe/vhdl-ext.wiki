## Binaries ##

`vhdl-ext` makes use of several binaries as backend engines to support IDE-like functionality. 

List of required binaries:
- Definitions and references navigation: `global`, `gtags`, `universal-ctags`, `python`, `pygments`
- Jump to parent module: `ag`, `ripgrep`
- Linting: `ghdl`
- LSP: `vhdl-ls`, `ghdl-ls`, `vhdl-tool`, `hdl_checker`

For information on how to install/configure some of these binaries refer to the corresponding feature wiki page. 

You can also check Bash script `test/scripts/setup-env.sh` used in ERT regressions.

## Packages ##

These should be handled automatically by `straight` or `package.el`. 

If you want more information about these packages to change customization or extend functionality refer to their respective websites:

* [eglot](https://github.com/joaotavora/eglot): language server protocol client, bundled with Emacs 29
* [lsp-mode](https://github.com/emacs-lsp/lsp-mode): language server protocol client
* [ag](https://github.com/Wilfred/ag.el.git): frontend for the silversearcher, used to find parent module
* [ripgrep](https://github.com/nlamirault/ripgrep.el.git): frontend for ripgrep, used to find parent module
* [hydra](https://github.com/abo-abo/hydra.git): tie related commands into a family of short bindings with a common prefix, used for templates
* [flycheck](https://www.flycheck.org/en/latest/): syntax checker for linters


 