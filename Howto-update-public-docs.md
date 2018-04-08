To be done whenever GtkExtra Minor-version was changed.

## Create a doc-tarfile
```bash
$ cd $GTKSHEET/docs/reference
$ tar cfz /tmp/docs.tar.gz ./html

$ cd $GTKSHEET/docs/tutorial
$ tar cfz /tmp/tutorial.tar.gz ./html
```

## Checkout branch gh-pages
```bash
$ cd $GTKSHEET
$ git checkout gh-pages
```
## Unpack Documentation

```bash
$ cd $GTKSHEET
$ ls
default.css  images/  index.html  reference/  tutorial/

$ rm -rf reference
$ tar xf /tmp/docs.tar.gz
$ mv html reference

$ rm -rf tutorial
$ tar xf /tmp/tutorial.tar.gz
$ mv html tutorial
```
### Check in and push

```bash
$ git gui
```