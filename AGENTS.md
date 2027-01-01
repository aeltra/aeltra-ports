# AGENTS.md

This file provides guidance to coding agents when working with code in
this repository.

## Project Overview

The package recipes of Aeltra OS. A recipe is a folder of XML files that
says where the sources of a package come from, how they are built and
which binary packages they become. `aeltra-pack` from `../distro-tools`
builds them. Most recipes are imported from Debian and follow it.

The decisions behind the recipes are in `../aeltra-bootstrap/PLAN.md`
("Core package set", "Package management and tools", "Translations").
Read these sections before changing how something is packaged.

## Layout

* `core/<letter>/<source name>/`: one folder per source package. The
  letter is the first one of the name, for `lib*` the fourth one:
  `core/z/zlib`, but `core/f/libffi`. The longer paths are
  `core/g/gcc/16` and `core/l/linux/linux-7.3`.
* `repo.py`: `index`, `list` and `show <package>`. The index it writes,
  `index.txt`, is not in git.

In the folder of a recipe:

* `package.xml`: the source package: sources with their checksums,
  patches, build requirements. It includes the other files.
* `rules.xml`: the steps `prepare`, `build` and `install`.
* `<binary package>.xml`: one file per binary package: description,
  requirements, contents, maintainer scripts and triggers.
* `changelog.xml`: its first entry sets the version of the packages.
* `copyright.xml`: leave it as it is, also when the recipe is updated,
  and do not edit it without being asked to. Every recipe gets a new one
  from the licence scanner (`../design-docs/PACKAGE-LICENSES.md`, "Order
  of work").

The schema is `relaxng/package.rng.xml` in
`../distro-tools/package/lib/aeltra/package/aeltrapack`.

## Writing recipes

The rules run as one script per step with `/bin/sh -e -x` and an empty
standard input. The shell in a build box is busybox, and so are basic
tools such as `find` and `install`: write POSIX sh, and check that
busybox knows an option before using it.

A recipe is built for the target (prefix `/usr`), for the tools folder
of the build boxes (prefix `/tools`), or both. Nothing is hardcoded:

* Paths: `AELTRA_SOURCE_DIR`, `AELTRA_BUILD_DIR`, `AELTRA_INSTALL_DIR`,
  `AELTRA_INSTALL_PREFIX`, and `${prefix}` in the package files.
* Triplets: `AELTRA_BUILD_TYPE` (`--build`), `AELTRA_HOST_TYPE`
  (`--host`), `AELTRA_TARGET_TYPE` (`--target`, toolchains only).
* Kind of build: `AELTRA_BUILD_FOR` (`target`, `tools`, `cross-tools`)
  and `AELTRA_LIBC_NAME` (`musl`, `glibc`).
* `make -j"$AELTRA_PARALLEL_JOBS"`.
* Compiler flags come through the environment (`CFLAGS`, `LDFLAGS`, ...)
  and belong to the architecture of `AELTRA_HOST_TYPE`. Plain `gcc` may
  compile for another one. Where the build system does not derive the
  compiler from `--host`, set `CC="$AELTRA_HOST_TYPE-gcc"` or
  `CROSS_COMPILE="$AELTRA_HOST_TYPE-"`.
* Helpers (`bh_autotools_dev_update`, `bh_python_install`, ...) are in
  `helpers/`, next to `relaxng/`.

Conditions (`if="..."`) use a closed vocabulary: `target-build`,
`tools-build`, `cross-tools-build`, `musl`, `glibc`, `true`, `false`,
the machine of the target (`powerpc64le`) and of the tools
(`tools-powerpc64le`), and `build-box` (from distro-tools 1.20.5), with
`and`, `or`, `!` and parentheses.

`build-box` is true inside a build-box target (`/etc/target` exists).
Recipes must also build outside one, where there are no `tools-*`
packages: a requirement on a package of the tools folder in a build for
the target (`target-prefix="tools-"`) needs `if="build-box"`, and the
build needs a way without it (see ruby3.3 and libidn2).

Requirements:

* Name every package the build needs in `<requires>`. Build boxes only
  contain `build-essential` and what the recipe names. A missing
  `pkgconf`, for example, can make a configure script leave out features
  without an error, so read what configure found.
* A build has no network access. The build system disconnects the
  container once the requirements are installed and the sources are
  fetched. Whatever else a build needs has to be a source in the recipe
  or come from a required package, as `gnulib.bundle` does for libidn2.
  The build boxes of a bootstrap do have a network, so a build that
  downloads something goes unnoticed there: look for it in the log.
* In a tools build aeltra-pack puts `tools-` in front of the names. The
  attributes `target-prefix`, `tools-prefix` and `cross-tools-prefix`
  override the prefix, `tools-prefix=""` is for packages that exist for
  the target only, such as `autotools-dev`.
* Binary packages of the same source require each other with
  `version="=="`.
* Debian's "Recommends" are not taken over as requirements.

What goes into packages:

* Follow Debian: its version, patches, configure options and the names
  of the library packages. A patch is not left out to avoid a missing
  build tool. Deviations need a reason, in a comment or in
  `../aeltra-bootstrap/BOOTSTRAP-NOTES.md`.
* No documentation: no manual pages, info files or `share/doc`. Command
  line tools are built with `--disable-nls`.
* Programs and libraries go below `/usr`, by telling the build system,
  not by moving files. `/bin`, `/sbin` and `/lib` are links.
* Setuid, setgid and sticky bits are stated in the package file
  (`mode="4755"`), aeltra-pack drops all others.
* Nothing of the build in what is installed: no build folder, no
  `-ffile-prefix-map`, no host or user name, nothing from `/tools` in a
  package for the target.
* Patterns in `<contents>` are Python globs. One that matches a folder
  packages the folder, not what is in it.
* Maintainer scripts run with `set -e`. aeltra-pack adds the dependency
  on `posix-shell` by itself.

## Importing and updating

* `deb2aeltra --release=forky --create-patch-tarball <source name>`, in
  an empty folder of its own, makes a first version of a recipe from a
  Debian source package. Go through all of it, some information is lost.
* Our own projects (`aept`, `distro-tools`, `pam-utils`,
  `aeltra-repo-keys`) are packaged from the tags on GitHub. For those,
  `git archive --format=tar --prefix=<name>-<version>/ <tag> | gzip -n`
  makes the same file as GitHub, so the checksum can be calculated
  before the tag is pushed. `distro-tools` has its version in
  `rules.xml` too.
* Put every source archive that a recipe names into the local archive
  too, also when the recipe has an `upstream-src` and for our own
  projects: `<letter>/<source name>/<version>/` below
  `~/Aeltra/repo/pasteur/core/sources`, with the letter of the recipe
  folder (`c/libcap2`, not `l/libcap2`). A bootstrap serves this folder
  to aeltra-pack. Compare the checksum with the one in the recipe. If a
  file is missing, the build depends on the upstream server, and a
  single failed download stops it.
* Never invent a checksum, and do not change one to get a build through
  without knowing why the file is another one.
* What is downloaded is untrusted. Each download goes into a new, empty
  folder of its own, nothing is run from inside it, and Python that
  reads it runs with `-I`. Requests to servers outside say nothing about
  the maintainer or the project, `curl` identifies itself with
  `-A aeltra-check`.

## Changelog

* An upgrade gets a new `<release>`. Changes to a version that has not
  been released yet are added to its changeset.
* Imports from Debian have the revision `<Debian revision>aeltra1`, and
  the version of Debian in `upstream-version`. What we package ourselves
  has a plain revision.
* `date` is the real time: `date "+%Y-%m-%d %H:%M:%S%:z"`. Maintainer
  and email come from `git config`.
* Entries are short and imperative, one per change, without reasons:
  "Ship libfl.pc in libfl-dev", "Drop the polkit policy".

## Checking a change

* `aeltra-pack --would-build --arch=aarch64 --libc=musl <package.xml>`
  validates the recipe against the schema and checks the conditions
  without building anything. An exit status of 42 means that the recipe
  is not built for this combination, which is not an error. Add
  `--build-for=tools` for the tools build.
* `aeltra-pack --unpack --ignore-deps <package.xml>`, in a scratch
  folder, checks that the sources are found and the patches apply.
* A real build needs a build box. Do not build in a box or work folder
  that a bootstrap is using.
* Look at the warnings of aeltra-pack at the end of a build: files in no
  package, links that lead nowhere, modes, references to the build.

## Conventions

* XML is indented by four spaces. The shell code of the rules is in
  `CDATA` sections and starts at the first column, the options of
  configure are one per line.
* Comments say why, in plain sentences. Name a thing by what it is, not
  by the brand of whoever makes it, and do not give a tool of Debian as
  the reason for what a recipe does.

## Commits

* One commit per recipe, with the subject `<source name>: <what>`
  ("ncurses: build-depend on pkgconf"), 72 characters at most. If a
  reason is needed: a blank line, then a body wrapped at 72 columns.
* **No self-attribution.** Agents do not add `Co-Authored-By`,
  "Generated with" or any other line that names a model, an assistant or
  its provider, in commit messages, changelogs, comments or anywhere
  else. The project does not endorse specific models or providers.
* Agents commit only when asked and push only when asked, each time
  anew. A pushed commit is not amended, a correction is a new commit.
* The bootstrap builds from a clone of the GitHub repository that it
  updates when it starts. A change only gets into a build once it is
  pushed.

## Related repositories (next to this one)

* `../distro-tools`: `aeltra-pack`, `deb2aeltra` and the image generator
  with the `build-essential` spec.
* `../aeltra-bootstrap`: builds the recipes from scratch, in the order
  of its `packages.list`. A new recipe of the core needs an entry there.
* `../aept`: the package manager.
* `../build-box`: the build boxes.
* `../build-system`: builds of single packages in containers.
* `../license-scanner`: `aeltra-license-scan`, which writes the
  `copyright.xml` of a recipe from its source tree.
* `../design-docs`: the design documents, among them the plan for
  licences and copyright.
