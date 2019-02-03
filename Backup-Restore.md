### Topics:

* [Create Archived Folders](#create-archived-folders)
* [Restore Archived Folders](#restore-archived-folders)

### Create Archived Folders

Archived (and compressed) folders can be created with the purpose of backing up data and restoring it later. The archived folder's contents should be relative to `/data`.

The following command creates an archived folder for `/data/etc` and places in `/boot`, assuming that (1) *boot* partition is mounted read-write and (2) the archived contents are small enough to fit into the remaining space of the *boot* partition:

    tar -acf /boot/backup-etc.tar.gz -C /data etc

### Restore Archived Folders

