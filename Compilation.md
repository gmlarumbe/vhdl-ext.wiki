# Configuration

First make sure that `compilation` has been included in `vhdl-ext-feature-list` before running `vhdl-ext-mode-setup`.

Then, it is needed to set [workspace](https://github.com/gmlarumbe/vhdl-ext/#workspace) variables for file parsing.

## Compilation with syntax highligting and jump to error

### Example usage

First you need to set the variable `vhdl-ext-workspace-compile-cmd` to an appropriate value.

``` elisp
(setq vhdl-ext-workspace-compile-cmd "verilator --lint-only -f commands.f")
```

In this case, `commands.f` is a command file placed at the workspace
root which might contain a file list or extra arguments for the
command.

And then run <kbd>C-c \<f5\></kbd> or `M-x vhdl-ext-workspace-compile-cmd RET`.

### Notes

The supported binaries with regexps are the ones supported by `vhdl-ext-flycheck`:
  * `verilator`
  * `ivhdl`
  * `verible-vhdl-lint`
  * `slang`
  * `svlint`
  * `surelog`

If you use a different command, it will work but the output will not be highlighted and
it will not support jumping to error files.

If you want a colorized output with the jump to error feature for
other tools, such as Vivado, Quartus, Xcelium, QuestaSim, etc.., check
the [fpga](https://github.com/gmlarumbe/fpga) package, which provides
a similar functionality for major vendors.
