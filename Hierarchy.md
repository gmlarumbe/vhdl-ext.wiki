# Configuration

First make sure that `hierarchy` has been included in `vhdl-ext-feature-list` before running `vhdl-ext-mode-setup`.

`vhdl-ext` supports three different backends to extract the hierarchy
(`builtin`, `tree-sitter` and `ghdl`) and two different frontends to display it
(`hierarchy.el` and `outshine`).

By default the `builtin` backend with the `hierarchy.el` frontend will be chosen.

Example usage:

- First setup the variable `vhdl-project-alist`:
  ``` elisp
  (setq vhdl-project-alist
        `((;; Name
           "axi_if_converter"
           ;; Title
           "AXI Interface Converter"
           ;; Default directory
           "/home/gonz/Repos/larumbe/axi_if_converter/"
           ;; Sources
           ;; INFO: If using GHDL backend set them in order!
           ("library/" ; Unisims
            "src/top/rtl/global_pkg.vhd"
            "src/misc/clk_div.vhd"
            "src/misc/clk_sync.vhd"
            "src/pattern_counter/rtl/pattern_counter.vhd"
            "src/input_buffer/rtl/input_buffer_pkg.vhd"
            "src/input_buffer/rtl/input_buffer.vhd"
            "src/core_fsm/rtl/core_fsm.vhd"
            "src/axi_lite_regs/rtl/axi_lite_regs.vhd"
            "src/axi_lite_master/rtl/axi_lite_master.vhd"
            "src/core_conv/rtl/core_converter.vhd"
            "src/top/rtl/axi_if_converter.vhd")
           ;; Exclude regexp
           ""
           ;; Compile options
           nil
           ;; Compile directory
           "./"
           ;; Library name
           "xil_defaultlib"
           ;; Library directory
           "library/xil_defaultlib/"
           ;; Makefile name
           ""
           ;; Description
           "")))
  ```

- Second, analyze the hierarchy of your project visiting top file entity buffer and running one of these two commands:

   * `M-x vhdl-ext-hierarchy-builtin-parse RET`
   * `M-x vhdl-ext-hierarchy-builtin-parse-async RET`

- And finally extract it by running:

    * <kbd>C-c C-v</kbd> `vhdl-ext-hierarchy-current-buffer`

# Backends

## Builtin
Uses internal Emacs Lisp VHDL parser to generate a database of current project entities to extract the hierarchy.
This is the default backend unless `ghdl` binary is in the $PATH.

To configure it explicitly:

``` elisp
(setq vhdl-ext-hierarchy-backend 'builtin)
```

It is also needed to set the variable `vhdl-project-alist` for file parsing and analyze project entities through one of these methods:

   * `M-x vhdl-ext-hierarchy-builtin-parse RET`
   * `M-x vhdl-ext-hierarchy-builtin-parse-async RET`

A hierarchy database will be created and cached so that it is kept for future sessions.

- Pros:
  - Easy to setup

- Cons:
  - Slower for large projects
  - Does not perform elaboration (e.g will not expand generate blocks)


## Tree-sitter
Uses Tree-sitter parser to generate a database of current project in `vhdl-project-alist` to extract the hierarchy.

- Pros:
  - Much faster than `builtin`

- Cons:
  - Requires [setting up `tree-sitter`](https://github.com/gmlarumbe/vhdl-ext/wiki/Tree-sitter)
  - Does not perform elaboration (e.g will not expand generate blocks)

``` elisp
(setq vhdl-ext-hierarchy-backend 'tree-sitter)
```


## GHDL
[GHDL](https://github.com/ghdl/ghdl) is the open-source analyzer, compiler, simulator and (experimental) synthesizer for VHDL.
It can be used to elaborate the design and extract the hierarchy.

### Installation:

Since a recent version of GHDL is needed (at least 3.0), it is
recommended to download a precompiled image or installing from
sources: https://github.com/ghdl/ghdl#getting-ghdl

Using package managers is another alternative, but beware that these
might provide older versions that could not work properly.

   * For Ubuntu/Debian:
   ```shell
   sudo apt-get install ghdl
   ```

### Pros and cons:

   - Pros:
     - Elaborates the design
     - Faster and more reliable

   - Cons:
     - Requires external tool
     - Harder to configure


### Configuration

To configure it explicitly:

``` elisp
(setq vhdl-ext-hierarchy-backend 'ghdl)
```

GHDL backend requires the sources in the alist `vhdl-project-alist` to be
in order, as they are passed as command line arguments to the GHDL process.

`vhdl-ext` will automatically detect which project of `vhdl-project-alist`
your current buffer belongs to and will extract the hierarchy for the
buffer entity. If there are any compilation errors these will be shown in the buffer
`*ghdl-hier-errors*`.

Once it has been analyzed, hierarchy data will be cached and can be further
used to instantly retrieve the hierarchy for entities down in the hierarchy.

For example, if you run `vhdl-ext-hierarchy-current-buffer` on the top entity
you will be able to get the hierarchy of any of the entities in the project.
However, if you run the command for a subblock, the database will hold data
for that subblock and not for the top entity of the project.

To force refreshing of the database simply run the command with the prefix arg:

  * <kbd>C-u C-c C-v</kbd> or <kbd>C-u</kbd> `vhdl-ext-hierarchy-current-buffer` <kbd>RET</kbd>


# Frontends

## hierarchy.el
The [hierarchy](https://github.com/DamienCassou/hierarchy) package is integrated into Emacs core since 28.1.

`vhdl-ext` provides the major mode `vhdl-ext-hierarchy-twidget-nav-mode` to navigate the hierarchy with the following keybindings:

   * <kbd>SPC</kbd> `widget-button-press`
   * <kbd>C-n</kbd> `widget-forward`
   * <kbd>n</kbd>   `widget-forward`
   * <kbd>j</kbd>   `widget-forward`
   * <kbd>C-p</kbd> `widget-backward`
   * <kbd>p</kbd>   `widget-backward`
   * <kbd>k</kbd>   `widget-backward`
   * <kbd>o</kbd>   `vhdl-ext-hierarchy-twidget-nav-open-other-window`
   * <kbd>C-o</kbd> `vhdl-ext-hierarchy-twidget-nav-open-other-window`
   * <kbd>C-j</kbd> `vhdl-ext-hierarchy-twidget-nav-open`

## Outshine
The [outshine](https://github.com/alphapapa/outshine) package brings the look and feel of Org Mode to other major modes.

`vhdl-ext` provides the major mode `vhdl-ext-hierarchy-outshine-nav-mode` to navigate the hierarchy with the following keybindings:

* Hide/Show
  * <kbd>a</kbd>       `outline-show-all`
  * <kbd>i</kbd>       `outline-show-children`
  * <kbd>h</kbd>       `outline-show-children`
  * <kbd>l</kbd>       `vhdl-ext-hierarchy-outshine-nav-hide-sublevels`
  * <kbd>I</kbd>       `outline-show-branches`
  * <kbd>;</kbd>       `outline-hide-other`
* Movement
  * <kbd>u</kbd>       `vhdl-ext-hierarchy-outshine-nav-up-heading`
  * <kbd>C-c C-u</kbd> `vhdl-ext-hierarchy-outshine-nav-up-heading`
  * <kbd>n</kbd>       `vhdl-ext-hierarchy-outshine-nav-next-visible-heading`
  * <kbd>j</kbd>       `vhdl-ext-hierarchy-outshine-nav-next-visible-heading`
  * <kbd>p</kbd>       `vhdl-ext-hierarchy-outshine-nav-previous-visible-heading`
  * <kbd>k</kbd>       `vhdl-ext-hierarchy-outshine-nav-previous-visible-heading`
  * <kbd>C-c C-n</kbd> `vhdl-ext-hierarchy-outshine-nav-forward-same-level`
  * <kbd>C-c C-p</kbd> `vhdl-ext-hierarchy-outshine-nav-backward-same-level`
* Jump
  * <kbd>o</kbd>       `vhdl-ext-hierarchy-outshine-jump-to-file-other-window`
  * <kbd>C-o</kbd>     `vhdl-ext-hierarchy-outshine-jump-to-file-other-window`
  * <kbd>RET</kbd>     `vhdl-ext-hierarchy-outshine-jump-to-file`
  * <kbd>C-j</kbd>     `vhdl-ext-hierarchy-outshine-jump-to-file`
