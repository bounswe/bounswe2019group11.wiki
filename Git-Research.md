Git is a version control system.
### Why we need a version control system?
With the help of the version control system, we can compare changes between two different state of the same file.We can revert back the previous state of the file, and in this way, if our work in the file gets worse, we can always go back to the known previous safe state.Also, we can collaborate with other developers and keep our code database tidy.
### General Information
Git is created by Linux community and Linus Torvalds the guy who created Linux kernel and it is a distributed version control system.It means there is no dependency for a central server.Also, every clone of the repository contains a full history of files, not just the final state of files.So every clone is also a backup of the repository.Git stores files as snapshots, doesn't store differences between files as some version control systems do.It also doesn't store if a file is unchanged, it just refers to the previous identical state.
Almost every operation in Git(except clone, push etc.) is a local operation.This causes great speed and no dependency for another server.Git stores everything by their hash value.It uses the SHA-1 hash algorithm and hash values consist of 40 hexadecimal characters.
Basically, there are 3 sections in Git:
* Working Directory
* Staging Area
* Repository(.git directory)

In the **working directory**, there is one version of a project and there is probably development in progress.**Staging area** contains changes you want to be part of your next commit.So, it is just information about what will go into your next commit.The **git repositor**y contains history and metadata of the project.In the same manner, there are 3 stages of files:
* Modified: File is changed but not committed yet.
* Staged: File is selected for the next commit.
* Committed: File is committed to the repository.