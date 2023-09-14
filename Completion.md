# Configuration

This feature is only available with Tree-sitter and `vhdl-ts-mode`.
See this [link](https://github.com/gmlarumbe/vhdl-ts-mode) for setup.

First make sure that `capf` has been included in `vhdl-ext-feature-list` before running `vhdl-ext-mode-setup`.

Set the variable `vhdl-project-alist`:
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

Next visit one of the project files and gather tags through one of these methods:

   * `M-x vhdl-ext-tags-get RET`
   * `M-x vhdl-ext-tags-get-async RET`

A tag database will be created and cached for future sessions.

Finally run `completion-at-point`, or if you are using `company` add `company-capf` as a `company` backend.



