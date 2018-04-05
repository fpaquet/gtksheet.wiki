This guideline describes how to create and publish a new GtkExtra release.

## Version Numbering
Be sure to read [[GtkSheet Version Numbering]] before going on.

## Update your local repo
`git pull`

## Update Version-Number
Files to update:

1. ChangeLog

```
2013-03-23 Fredy Paquet
* updated gtkextra-3 version to 3.1.0, Libtool Revision 7.0.0
* published gtkextra-3 version 3.1.0
```

2. configure.ac
```
AC_INIT(gtkextra,3.1.0)
...
GTK_EXTRA_MAJOR_VERSION=3
GTK_EXTRA_MINOR_VERSION=1
GTK_EXTRA_MICRO_VERSION=0
...
LT_CURRENT=7
LT_REVISION=0
LT_AGE=0
```

### Re-generate files
```bash
make distclean
autoreconf -f
./configure ...
make -j
make -j install

pkg-config --modversion gtkextra-3.0
```

### Check-in, tag and push
```bash
git gui
```

Add a TAG and push it to the repo

```bash
git tag V3.1.0
git push --tags
```

## Create and Upload Release-Files

```bash
make distclean

./configure --enable-introspection --enable-debug --enable-glade --enable-gtk-doc --prefix=$OPTCASY_GTK

make -j
make -j install

make dist-gzip
ls *.tar.gz
```

* Upload the file via GitHub project admin page.
* Mark release-file as default for all operating systems

## Create and publish a News-Article

* Login via Web-Frontend, go to admin page -> Content/Article Manager -> Choose Category 'News'
* Duplicate latest Release-Note
* Update Release-Note using the ChangeLog
* Save and publish the article

## Update public documentation
* To be done whenever GtkExtra Minor-version was changed.
* The procedure is documented here: Howto update public docs

