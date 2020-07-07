While we usually want that the files and directories in our home directory remain private, sometimes it is useful to have a folder that other people can access.
Here we'll go through the basics of creating a shared folder in our home directory that other users can read (and possibly write to), while maintaining the privacy of our home directory.

First we'll go through a short, step-by-step guide on how to achieve our immediate goal, but in the end there is a small primer on Unix file and directory permission which I strongly suggest your read. 

1. We first create a Public directory in our home directory with
```bash
mkdir ~/Public
```
Remember that `~` is a shorthand for our home directory (it usually stands for `/home/<user>` in Linux and for `/Users/<user>` in macOS).
Of course, we could've named this directory with any other name.

2. Now we need to check directory permissions.
```
$ ls -l
total 4
drwxr-xr-x. 3 acarril acarril   26 Dec 12  2019 ado
drwxrwxr-x. 3 acarril acarril   99 Jul  6 17:07 bin
drwxrwxr-x. 3 acarril acarril   44 Jul  6 17:15 GDrive
drwxrwxr-x. 2 acarril acarril   10 Jul  7 15:26 Public
drwxrwxr-x. 3 acarril acarril   53 Sep 12  2019 R
drwxrwxr-x. 3 acarril acarril   44 Jul  5 16:25 Repos
drwxrwxr-x. 3 acarril acarril   25 Sep 12  2019 rpm
-rw-rw-r--. 1 acarril acarril 3019 Dec 12  2019 termite.terminfo
```


