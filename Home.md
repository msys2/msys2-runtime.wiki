This repo is the source of the following MSYS2 package: https://github.com/msys2/MSYS2-packages/tree/master/msys2-runtime

While we haven't put much work into it recently, our long term goal is to reduce the diff to cygwin and use cygwin as is (with some default config tweaks) in MSYS2.

Forking strategy:

* [`cygwin/master`](https://github.com/msys2/msys2-runtime/tree/cygwin/master) auto-syncs with cygwin upstream
* For every cygwin release we have a branch named `msys2-X.Y.Z` which starts at the upstream release `cygwin-X.Y.Z` with our patches on top + some backports if needed

Branches:

* The current default branch is the one used for creating the pacman package and the main development happens there. Available in MSYS2 as [msys2-runtime](https://packages.msys2.org/base/msys2-runtime).
* [`msys2-3.4.10`](https://github.com/msys2/msys2-runtime/tree/msys2-3.4.10) is the last branch supporting Windows 7, Windows 8, Server 2008 R2 and Server 2012 (see [details](https://cygwin.com/pipermail/cygwin-announce/2024-February/011524.html)). This branch is semi-supported.  Available in MSYS2 as [msys2-runtime-3.4](https://packages.msys2.org/base/msys2-runtime-3.4).
* [`msys2-3_3_6-release`](https://github.com/msys2/msys2-runtime/tree/msys2-3_3_6-release) is the last branch supporting Windows Vista, Windows Server 2008 and 32 bit (see [details](https://cygwin.com/pipermail/cygwin-announce/2021-October/010271.html)). This branch is semi-supported, for users that still require 32bit support.  Available in MSYS2 as [msys2-runtime-3.3](https://packages.msys2.org/base/msys2-runtime-3.3).

## New changes to an existing release

* Commit to the current default branch
* Follow the instructions in the msys2-runtime packages to update the PKGBUILD etc.

## Rebase on top of a new cygwin release

* Checkout out the upstream release tag `git checkout cygwin-X.Y.Z`
* Create a new branch `git checkout -b msys2-X.Y.Z` and push it
* Create a new branch `git checkout -b tentative/msys2-X.Y.Z`
* Cherry pick the patches from the old release branch over `git cherry-pick cygwin-A.B.C..msys2-A.B.C`
* Try to clean up the history, merge patches etc to make the history clean and linear (makes future updates easier)
* Create a new PR for merging `tentative/msys2-X.Y.Z` into `msys2-X.Y.Z`
   * Include a range-diff in the PR description: 
      ````
      git range-diff cygwin-A.B.C..msys2-A.B.C msys2-X.Y.Z..tentative/msys2-X.Y.Z | sed -e '/^    /,/^ \{0,3\}\([^ ]\|$\)/ {
      s/^    /   /;T2;H;${z;b2};d};b3;:2;x;s/^\n//;i\
         ```diff
      p;z;x;i\
         ```
      :3;/^ \{0,3\}\(-\|[1-9][0-9]*\):/s/ */* /
      ````
   * example script using gh cli
      ```bash
      #!/bin/bash -ex
      
      set -o pipefail
      
      if [ "$#" -eq 3 ]; then
        prnum="$1"
        shift
      fi
      
      if [ "$#" -ne 2 ]; then
        echo "Usage: $0 [existing pr number] oldversion newversion" >&2
        exit 1
      fi
      oldver="$1"
      newver="$2"
      
      git push upstream msys2-${newver} +tentative/msys2-${newver}
      
      rangediffcmd="git range-diff --creation-factor=80 cygwin-${oldver}..msys2-${oldver} msys2-${newver}..tentative/msys2-${newver}"
      
      $rangediffcmd | sed -e '1i\
      context: https://github.com/msys2/msys2-runtime/compare/cygwin-'"${oldver}...cygwin-${newver}"'\
      \
      <details><summary>'"${rangediffcmd}"'</summary>\
      
      /^    /,/^ \{0,3\}\([^ ]\|$\)/ {
      s/^    /   /;T2;H;${z;b2};d};b3;:2;x;s/^\n//;i\
         ```diff
      p;z;x;i\
         ```
      :3;/^ \{0,3\}\(-\|[1-9][0-9]*\):/s/ */* /;$a\
      </details>' | if [ -n "$prnum" ]; then
        gh pr edit "$prnum" -F -
      else
        gh pr create --title "Rebase to Cygwin v${newver}" -B msys2-${newver} -H tentative/msys2-${newver} -F -
      fi
      ```
* Merge the PR
* Make the new branch `msys2-X.Y.Z` the default branch
* Follow the instructions in the msys2-runtime packages to update the PKGBUILD etc.