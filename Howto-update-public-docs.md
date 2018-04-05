**Beware: this instruction is out of date and needs to be updated for GitHub**

To be done whenever GtkExtra Minor-version was changed

## Create a doc-tarfile
```bash
$ cd $GTKEXTRA/docs/reference
$ tar cfz /tmp/docs.tar.gz ./html
```

## Create a login shell
```bash
$ ssh -t fpaquet,gtkextra@shell.sourceforge.net create
Requesting a new shell for "fpaquet" and waiting for it to start.
queued... creating... starting...

This is an interactive shell created for user fpaquet,gtkextra.
Use the "timeleft" command to see how much time remains before shutdown.
Use the "shutdown" command to destroy the shell before the time limit.
For path information and login help, type "sf-help".

[fpaquet@shell-22006 ~]$ sf-help
...
For direct access to this shell, use shell4.sourceforge.net on port 24001:
    ssh -p 24001 fpaquet@shell4.sourceforge.net
...
```

## Upload Documentation

```bash
$ sftp -oPort=24001 fpaquet@shell4.sourceforge.net
Connecting to shell4.sourceforge.net...
The authenticity of host '[shell4.sourceforge.net]:24001 ([216.34.181.116]:24001)' can't be established.
RSA key fingerprint is 45:fe:c0:d5:73:0a:ac:a6:c3:5d:95:2a:cc:b6:71:95.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[shell4.sourceforge.net]:24001,[216.34.181.116]:24001' (RSA) to the list of known hosts.

sftp> pwd
Remote working directory: /home/users/f/fp/fpaquet
sftp> cd /home/project-web/gtkextra/htdocs/docs
lsftp> ls
reference  tutorial   
sftp> put docs.tar.gz
```

## Unpack Documentation

```bash
[fpaquet@shell-22006 ~]$ cd  /home/project-web/gtkextra/htdocs/docs
[fpaquet@shell-22006 docs]$ ls
docs.tar.gz  reference  tutorial
[fpaquet@shell-22006 docs]$ ls reference
gtkextra-2  gtkextra-3.0.1  gtkextra-3.0.2
[fpaquet@shell-22006 docs]$ tar xf docs.tar.gz
[fpaquet@shell-22006 docs]$ ls
docs.tar.gz  html  reference  tutorial
[fpaquet@shell-22006 docs]$ mv html gtkextra-3.0.3
[fpaquet@shell-22006 docs]$ ls
docs.tar.gz  gtkextra-3.0.3  reference  tutorial
[fpaquet@shell-22006 docs]$ mv gtkextra-3.0.3 reference
[fpaquet@shell-22006 docs]$ rm docs.tar.gz
[fpaquet@shell-22006 docs]$ cd reference
[fpaquet@shell-22006 reference]$ ls
gtkextra-2  gtkextra-3.0.1  gtkextra-3.0.2  gtkextra-3.0.3
[fpaquet@shell-22006 reference]$ rm -rf gtkextra-3.0.1
[fpaquet@shell-22006 reference]$ ls
gtkextra-2  gtkextra-3.0.2  gtkextra-3.0.3
```

## Update CMS documentation links
* Update Reference Manual Page
* Update Reference Manual Menu