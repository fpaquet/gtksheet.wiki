This guideline describes how to create and publish a new GtkSheet release.

## Version Numbering
Be sure to read [[GtkSheet Version Numbering]] before going on.

## Update local repo
`git pull`

## Update Version-Number
Files to update:

1. ChangeLog

```
2018-04-28 Fredy Paquet
* updated gtksheet-4 version to 4.3.1, Libtool Revision 4.1.3
* published gtksheet-4 version 4.3.1
```

2. configure.ac
```
AC_INIT(gtksheet,4.3.1)
...
GTK_SHEET_MAJOR_VERSION=4
GTK_SHEET_MINOR_VERSION=3
GTK_SHEET_MICRO_VERSION=1
...
LT_CURRENT=4
LT_REVISION=1
LT_AGE=3
```
2. meson.build
```
project('GtkSheet', 'c', version: '4.3.1')
...
lt_current = '1'
lt_revision = '1'
lt_age = '3'
```

### Re-generate files
```bash
make distclean
setenv ACLOCAL "aclocal -I $OPTCASY_GTK/share/aclocal"
autoreconf -f -i
./configure --enable-debug --enable-glade --enable-introspection --enable-gtk-doc --prefix=$OPTCASY_GTK

make -j
make -j install

pkg-config --modversion gtksheet-4.0
4.1.2
```

### Check-in, push and tag and push
Push your changes and add tag.

```bash
git gui
# commit and push

git tag V4.1.2
git push --tags
```

## Create GitHub Release

Navigate to the GitHub release page (https://github.com/fpaquet/gtksheet/releases)
Switch to the tags tab, find the tag V4.1.2 in the correct branch.
Klick on "Add release notes"

* Copy text of latest Release-Note
* Update Release-Note using the ChangeLog
* Save and publish the release

## Update public documentation
* To be done whenever GtkSheet Minor-version was changed.
* The procedure is documented here: [[Howto update public docs]]