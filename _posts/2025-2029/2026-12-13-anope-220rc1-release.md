---
layout: post
title: Anope 2.2.0-rc1 Release
author: Sadie
category: 2026
---

Anope 2.2.0-rc1 has been released. This is the first release candidate for the new 2.2 branch.

The most notable changes are:

### Security Changes

* Fixed a crash caused by an iterator invalidation in the line wrapping code. Thank you to Weicheng Lin for reporting this issue.

### General Changes

* Fixed not setting the account registration time when upgrading a database from 2.0.

* Fixed skipping characters from a line wrapped message when the new line starts with wrapped formatting characters.

* Silenced a harmless compiler warning about uninitialised variables in `socket.cpp`.

* Updated the vendored libraries.

---

The full change log can be found on [GitHub](https://github.com/anope/anope/compare/2.1.29...2.2.0-rc1).

Users who want to test out the upcoming stable branch are encouraged to upgrade. Before upgrading you may wish to take a backup of your databases and read the [upgrading guide](/upgrading.html). If you encounter any incompatibilities that aren't mentioned on this page then [please open an issue](https://github.com/anope/website/issues/new).

SHA256 Sum: `783989e22b907c7f3f1a0a75120768a24742f195d9d9d4c962b81526c10e82e4` [anope-2.2.0-rc1.tar.gz](https://github.com/anope/anope/archive/refs/tags/2.2.0-rc1.tar.gz)
\
SHA256 Sum: `f68caa291377ef48cfe33d6254013215883c20db235d4aba06ec671ccb6c89b8` [anope-2.2.0-rc1.exe](https://github.com/anope/anope/releases/download/2.2.0-rc1/anope-2.2.0-rc1.exe)
