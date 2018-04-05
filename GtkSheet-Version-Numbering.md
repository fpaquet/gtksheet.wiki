# Read the Autotools Tutorial
There's an excellent tutorial about the GNU Autotools suite, located at

http://www.lrde.epita.fr/~adl/dl/autotools.pdf

Specially interesting are pages 463-467 about Libtool Versioning.

# Major, Minor and Micro Version Numbers

1. Maintaining backwards compatibility is a very important thing. It should only be broken if we have a very good reason to do so. Typically this will coincide with a bump in the major version number: so the next time that breaking backwards compatibility would be acceptable is when we release the next major version of GtkSheet. This means that until we reach the next major version, we would **not remove or change existing function prototypes**. In your particular case, where you modified an existing function that extends the functionality, I strongly recommend in future situations you define a new one, e.g. gtk_sheet_get_pixel_info_with_option(…). I have no problem if some of the functions would be declared as obsolete though, just as long as they remain within the package until the major version number is increased.

2. Adding new functionality is thus perfectly acceptable because it will not break backwards compatibility. I recommend that any release that **adds new functionality**, will correspond to an increase in GTK_EXTRA_MINOR_VERSION and set GTK_SHEET_MICRO_VERSION to zero. Releases that merely consist of bug fixes and therefore **do not change the exposed GtkSheet API** (so no new additions to the visible API, but internally new static functions are fine) will only receive a bump in GTK_SHEET_MICRO_VERSION.

3. In order to adapt our workflow to the preceding two points, I recommend we create two branches into our git repo: one called "bugfixes" and one called "development" or something like that. The former would then lead to releases that change the GTK_SHEET_MICRO_VERSION and the latter to releases that change GTK_SHEET_MINOR_VERSION and possibly GTK_SHEET_MAJOR_VERSION. Any commits that are made on the bug fixes branch should be pulled into the development branch obviously. Before any release is made, the relevant branch should be pulled into master.

# Libtool Version Numbers
This is an extract of pages 466-467 from the autotools.pdf tutorial.

Versioning Libtool Libraries: Version Triplets

> **CURRENT** - The latest interface implemented.

> **REVISION** - The implementation number of CURRENT (read: number of bugs ﬁxed...)

> **AGE** - The number of interfaces implemented, minus one.

The library supports all interfaces between **CURRENT** − **AGE** and **CURRENT**.

## Versioning Libtool Libraries: Bumping Versions

Remember to bump library versions before a release.
Suppose the old version was **CURRENT : REVISION : AGE**.

|If you have	|bump the version to  |
|--|--|
|not changed the interface (bug ﬁxes)	|**CURRENT : REVISION+1 : AGE**  |
|augmented the interface (new functions)	|**CURRENT+1 : 0 : AGE+1**  |
|broken old interface (e.g. removed functions)	|**CURRENT+1 : 0 : 0**  |


_State of this document: reworked 2018-04-05. based on Autotools tutorial 2010-05-16_