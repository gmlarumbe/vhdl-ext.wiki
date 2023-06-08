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

You can add extra directories and files to search for additional
entities through some of these variables. For example:

``` elisp
(setq vhdl-ext-flycheck-ghdl-include-path (list (file-name-concat (getenv "UVM_HOME") "src")))
(setq vhdl-ext-flycheck-ghdl-file-list (list (file-name-concat (getenv "UVM_HOME") "src/uvm_pkg.sv")))
```

By default GHDL will also look for entities in the list
of current open VHDL files and directories. To disable this
functionality:

``` elisp
(setq vhdl-ext-flycheck-use-open-buffers nil)
```

### vhdl_lang ###
This linter needs a config file named `vhdl_lang.toml` in the project
root, with information about the files and libraries that have to be
parsed.

### vhdl-tool ###
This linter requires first running a server:

``` shell
$ vhdl-tool server
```

Flycheck client will connect to it to retrieve the error messages of current project.


## Usage ##
* `vhdl-ext-flycheck-mode` is bound by default to <kbd>C-c C-f</kbd>.
* If run with `prefix-arg` <kbd>C-u C-c C-f</kbd> it allows selection of current active linter.




