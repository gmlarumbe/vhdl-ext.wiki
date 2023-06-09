# Configuration

First make sure that `compilation` has been included in `vhdl-ext-feature-list` before running `vhdl-ext-mode-setup`.

## vhdl-ext-compile-ghdl-project

This function uses the contents of `vhdl-project-alist` to perform compilation of current project:
 - File list: must be ordered since it is how GHDL analysis expects it
 - Workdir: directory where work library will be compiled

## vhdl-ext-compile-ghdl

This function is used under the hood by `vhdl-ext-compile-ghdl-project`. It is not interactive
and is intended for more generic programatic uses. For example:

``` elisp
(vhdl-ext-compile-ghdl (concat "ghdl -s " buffer-file-name))
```

# Notes
If you want a colorized output with the jump to error feature for
other tools, such as Vivado, Quartus, Xcelium, QuestaSim, etc.., check
the [fpga](https://github.com/gmlarumbe/fpga) package, which provides
a similar functionality for major vendors.
