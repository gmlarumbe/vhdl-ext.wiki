## Navigate instances inside an entity ##
The following functions are defined for instance navigation:
  * `vhdl-ext-find-entity-instance-fwd`: <kbd>C-M-d</kbd>
  * `vhdl-ext-find-entity-instance-bwd`: <kbd>C-M-u</kbd>

## Jump to definition/references of entity at point ##
If point is inside an entity instantiation, it is possible to navigate to its definition or references:
  * <kbd>C-c M-.</kbd> `vhdl-ext-jump-to-entity-at-point-def`
  * <kbd>C-c M-?</kbd> `vhdl-ext-jump-to-entity-at-point-ref`

This functionality requires setting up a backend for `xref` and add it to `xref-backend-functions`. This can be done in three ways:
* Configuring builtin/tree-sitter `xref` backend (see [link](https://github.com/gmlarumbe/vhdl-ext/wiki/Xref))
* Configuring LSP (see [link](https://github.com/gmlarumbe/vhdl-ext/wiki/Language-Server-Protocol))
* Configuring global and `ggtags-mode`
  * Requires installation of `global`, `ctags` (for definitions) and `python`/`pygments` (for references).
    ```shell
    # For Ubuntu/Debian systems
    sudo apt-get install global universal-ctags python3-pygments
    ```
  * Find complete installation and configuration information [here](https://github.com/leoliu/ggtags#install-global-and-plugins)


## Jump to parent entity ##
Running `vhdl-ext-jump-to-parent-entity` (<kbd>C-M-.</kbd>) will run
`ag` or `ripgrep`, depending on the value of
`vhdl-ext-jump-to-parent-entity-engine`, and will try to find
instantiations of current file entity definition on current project.

To install `ag`:
* For Ubuntu/Debian:
```shell
sudo apt-get install silversearcher-ag
```
* [Manually](https://github.com/ggreer/the_silver_searcher)

For `ripgrep` you need to install a version that supports PCRE2:
* For [Ubuntu/Debian](https://github.com/BurntSushi/ripgrep#installation) the one available via `apt-get` on default PPAs might not have PCRE2 enabled.
Therefore the command below is recommended:
```shell
$ curl -LO https://github.com/BurntSushi/ripgrep/releases/download/13.0.0/ripgrep_13.0.0_amd64.deb
$ sudo dpkg -i ripgrep_13.0.0_amd64.deb
```
* [Manually](https://github.com/BurntSushi/ripgrep)
