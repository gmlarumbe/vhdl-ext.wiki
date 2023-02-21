## Navigate instances inside a module ##
The following functions are defined for instance navigation:
  * `vhdl-ext-find-entity-instance-fwd`: <kbd>C-M-d</kbd>
  * `vhdl-ext-find-entity-instance-bwd`: <kbd>C-M-u</kbd>

## Jump to definition/references of entity at point ##
If point is inside an entity instantiation, it is possible to navigate to its definition or references:
  * <kbd>C-c M-.</kbd> `vhdl-ext-jump-to-entity-at-point-def`
  * <kbd>C-c M-?</kbd> `vhdl-ext-jump-to-entity-at-point-ref`

This functionality requires setting up a backend for `xref` and add it to `xref-backend-functions`. This can be done in two ways: 
* Configuring LSP (see [link](https://github.com/gmlarumbe/vhdl-ext/wiki/Language-Server-Protocol))
* Configuring global and `ggtags-mode`
  * Requires installation of `global`, `ctags` (for definitions) and `python`/`pygments` (for references).
    ```shell
    # For Ubuntu/Debian systems
    sudo apt-get install global universal-ctags python3-pygments
    ```
  * Find complete installation and configuration information [here](https://github.com/leoliu/ggtags#install-global-and-plugins)


## Jump to parent entity ##
Running `vhdl-ext-jump-to-parent-entity` (<kbd>C-M-.</kbd>) will run `ag` or `ripgrep`, depending on the value of `vhdl-ext-jump-to-parent-module-engine`, and will try to find instantiations of current file entity definition on current project.

To install `ag` and `ripgrep`:
* For Ubuntu/Debian:
```shell
sudo apt-get install silversearcher-ag ripgrep
```
* Manually
  * [`ag`](https://github.com/ggreer/the_silver_searcher)
  * [`ripgrep`](https://github.com/BurntSushi/ripgrep)

