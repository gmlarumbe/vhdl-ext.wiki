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
$ test/scripts/install-ts-grammar.sh
```
Previous script will install `libtree-sitter-vhdl.so` at `$HOME/.emacs.d/tree-sitter`.

## Installation ##
`vhdl-ts-mode` will be automatically installed as it is a dependency of `vhdl-ext`.

If you only want to experiment with tree-sitter, without the rest of features provided by `vhdl-ext`,
`vhdl-ts-mode` is also available on MELPA as a separate package.

## Usage ##
Once Tree-sitter has been properly configured for Emacs 29 the following commands should return `t`:
```elisp
(treesit-available-p)
(treesit-language-available-p 'vhdl)
```

