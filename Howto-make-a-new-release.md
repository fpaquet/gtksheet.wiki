This guideline describes how to create and publish a new GtkSheet release.

## Version Numbering
Be sure to read [[GtkSheet Version Numbering]] before going on.

## Update local repo
`git pull`

## Update Version-Number
Files to update:

1. ChangeLog

```
2018-04-06 Fredy Paquet
* updated gtksheet-3 version to 3.5.0, Libtool Revision 10.0.0
* published gtksheet-3 version 3.5.0
```

2. configure.ac
```
AC_INIT(gtksheet,3.5.0)
...
GTK_SHEET_MAJOR_VERSION=3
GTK_SHEET_MINOR_VERSION=5
GTK_SHEET_MICRO_VERSION=0
...
LT_CURRENT=10
LT_REVISION=0
LT_AGE=0
```

### Re-generate files
```bash
make distclean
autoreconf -f -i
./configure --enable-debug --enable-glade --enable-introspection --enable-gtk-doc --prefix=$OPTCASY_GTK

make -j
make -j install

pkg-config --modversion gtksheet-3.0
3.5.0
```

### Check-in, push and tag and push
Push your changes and add tag.

```bash
git gui
# commit and push

git tag V3.5.0
git push --tags
```

## Create GitHub Release

Navigate to the GitHub release page (https://github.com/fpaquet/gtksheet/releases)
Switch to the tags tab, find the tag V3.5.1 in the correct branch.
Klick on "Add release notes"

* Copy text of latest Release-Note
* Update Release-Note using the ChangeLog
* Save and publish the release

## Update public documentation
* To be done whenever GtkSheet Minor-version was changed.
* The procedure is documented here: [[Howto update public docs]]