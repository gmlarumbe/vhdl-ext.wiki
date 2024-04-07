## Supported servers ##
- [rust_hdl](https://github.com/VHDL-LS/rust_hdl.git)
- [ghdl_language_server](https://github.com/ghdl/ghdl-language-server.git)
- [vhdl-tool](http://vhdltool.com)
- [hdl_checker](https://github.com/suoto/hdl_checker)

## Requirements ##
* Make sure that Language Server binary you are using is in the $PATH:
  ```shell
  $ which vhdl_ls
  /usr/local/bin/vhdl_ls
  ```
* Configure `vhdl-ext` to connect to that server:
  * Interactively:
    * For `lsp-bridge`: <kbd>M-x</kbd> `vhdl-ext-lsp-bridge-set-server`<kbd>RET</kbd> `ve-rust-hdl`
    * For `lsp-mode`: <kbd>M-x</kbd> `vhdl-ext-lsp-set-server`<kbd>RET</kbd> `ve-rust-hdl`
    * For `eglot`: <kbd>M-x</kbd> `vhdl-ext-eglot-set-server`<kbd>RET</kbd> `ve-rust-hdl`
    * For `lspce`: <kbd>M-x</kbd> `vhdl-ext-lspce-set-server`<kbd>RET</kbd> `ve-rust-hdl`
  * Programatically:
    ```elisp
    ;; For `lsp-bridge:
    (vhdl-ext-lsp-bridge-set-server 've-rust-hdl)
    ;; For `lsp-mode':
    (vhdl-ext-lsp-set-server 've-rust-hdl)
    ;; For `eglot':
    (vhdl-ext-eglot-set-server 've-rust-hdl)
    ;; For `lspce':
    (vhdl-ext-lspce-set-server 've-rust-hdl)
    ```

## Configuration ##
Depending on the Language Server you are using different configuration
methods exist, such as YAML, JSON or TOML files placed at the
project root. To know how to configure each Language Server refer to
their respective documentation.

