# Veil releases

Public distribution point for Veil, a macOS menu bar app that covers private details in screenshots before you share them.

This repository holds only the Sparkle appcast and the signed, notarized release files. The source code lives in a separate repository.

Each update archive is signed with an EdDSA key. Veil checks that signature before it installs anything, so it rejects a changed download, wherever it came from.

## Appcast

https://raw.githubusercontent.com/purabytes-hq/veil-releases/main/appcast.xml
