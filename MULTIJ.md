# MultiJ

MultiJ is a community fork of the IntelliJ IDEA Community Edition source tree.

## Build installers

Open **Actions → MultiJ Build → Run workflow** to build the current source revision.

The workflow reuses the repository's existing IDE build pipeline. It builds the Linux and Windows distributions and the macOS disk image, then uploads the resulting packages as workflow artifacts.

You can also start a release build by pushing a tag that starts with `multij-`.

The first build uses the upstream IntelliJ IDEA Community Edition product definition. It does not yet change the installed application's product name or icons.

## Language support direction

MultiJ will use the Language Server Protocol (LSP) as its general integration layer. An LSP client can connect language servers for languages that do not have a native IDE integration.

LSP support is an implementation goal, not a completed feature in this initial fork. The repository contains LSP-related UI and playground modules, but this change does not add a complete language-server manager or claim support for every language.

A language server must still be installed and configured. LSP alone does not provide a compiler, debugger, formatter, package manager, or runtime for every language.

## Source and licensing

MultiJ is based on the open-source IntelliJ IDEA Community Edition code. See [LICENSE.txt](LICENSE.txt) and [NOTICE.txt](NOTICE.txt) for the applicable terms and notices.
