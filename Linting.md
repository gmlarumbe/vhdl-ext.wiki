## Requirements ##
Any of the following linters:
  * [GHDL](https://github.com/ghdl/ghdl)
  * [vhdl_lang](https://github.com/VHDL-LS/rust_hdl)
  * [vhdl-tool](http://vhdltool.com)

After installing, make sure that it is available on the $PATH. E.g for `ghdl`:
```shell
$ which ghdl
/usr/bin/ghdl
```

## Configuration ##
The simplest way to configure different linters is through `M-x customize-group RET vhdl-ext-flycheck`.

### GHDL ###

You can add extra directories to search for additional
entities through some of these variables. For example:

``` elisp
(setq vhdl-ext-flycheck-ghdl-include-path '("/opt/ghdl_Xilinx_lib"))
```

By default GHDL will also look for entities in the list
of current open VHDL files and directories. To disable this
functionality:

``` elisp
(setq vhdl-ext-flycheck-use-open-buffers nil)
```

Finally, you can add extra arguments to the VHDL linting command
through the variable `vhdl-ext-flycheck-ghdl-extra-args`. E.g:

``` elisp
;; Warns if a design unit replaces another design unit with the same name
(setq vhdl-ext-flycheck-ghdl-extra-args '("-Wno-library"))
```


### vhdl_lang ###
This linter needs a config file named `vhdl_lang.toml` in the project
root, with information about the files and libraries that have to be
parsed.

It will parse all the files found according to the `vhdl_lang.toml` config
file and show the errors of current buffer, if it has any.


### vhdl-tool ###
This linter requires no additional config.

Under the hood it runs a server for current project that parses
all the found files. Client will connect automatically on buffers
with `flycheck` enabled to retrieve the list of errors.


## Usage ##
* `vhdl-ext-flycheck-mode` is bound by default to <kbd>C-c C-f</kbd>.
* If run with `prefix-arg` <kbd>C-u C-c C-f</kbd> it allows selection of current active linter.




