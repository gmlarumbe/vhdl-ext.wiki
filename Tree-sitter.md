## `vhdl-ts-mode` requirements ##
* Emacs 29: makes use of native `treesit` API
* Installation of `tree-sitter`
* Installation of VHDL grammar

To install `tree-sitter` there are different options:

* Via [npm](https://www.npmjs.com/package/tree-sitter)
* Manually:
```shell
$ git clone https://github.com/tree-sitter/tree-sitter.git
$ cd tree-sitter
$ make && sudo make install
```

Installation of grammar can be automated through the script:
```shell
$ .github/scripts/install-ts-grammar.sh
```
Previous script will install `libtree-sitter-vhdl.so` at `$HOME/.emacs.d/tree-sitter`.

## Installation ##
`vhdl-ts-mode` is still not available on MELPA archive.

In case you want to try it or contribute it is needed to download it
manually or use `straight` with the following recipe:

```elisp
(use-package vhdl-ext
  :straight (:host github :repo "gmlarumbe/vhdl-ext"
             :files (:defaults "snippets" "ts-mode/*.el"))
```

## Usage ##
Once Tree-sitter has been properly configured for Emacs 29 the following commands should return `t`:
```elisp
(treesit-available-p)
(treesit-language-available-p 'vhdl)
```

And the following snippet could be used as an example configuration to open VHDL files with `vhdl-ts-mode`:
```elisp
(use-package vhdl-ext
  :straight (:host github :repo "gmlarumbe/vhdl-ext")
  :after vhdl-mode
  :demand
  :mode (("\\.vhd\\'"  . vhdl-ts-mode)
         ("\\.vhdl\\'" . vhdl-ts-mode))
  :hook ((vhdl-mode . vhdl-ext-mode))
  :config
  (vhdl-ext-mode-setup))
```

