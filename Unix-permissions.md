![](https://pics.me.me/me-actually-understanding-unix-permissions-chmod-rtnm-just-work-already-42783781.png)

Understanding how Unix permissions work is really very easy, and it allows us to be safe while being flexible on what we share (and what we don't share) with different users who can access the same server.
So let's go.


### tl;dr

This post is the tl;dr version of Unix permissions! Go read `info coreutils 'chmod invocation'` if you don't believe me.


***


Unix file and directory permission is in the form of a 3×3 structure: Three types of permissions (**r**ead, **w**rite and e**x**ecute) available for three types of users (owner, groups and others).

|         | Directories                                  | Files                             |
|---------|----------------------------------------------|-----------------------------------|
| Read    | List files and folders in directory          | Read contents of file             |
| Write   | Create files and subdirectories in directory | Write/modify contents of file     |
| Execute | Enter the directory                          | Execute file as program or script |