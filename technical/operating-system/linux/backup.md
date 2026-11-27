# Backup
## Methods
- **Full**: backup all files on the system.
- **Incremental**: backup for all files that have changed since the last incremental or full backup.
- **Differential**: backup for all files that have changed since the last full backup.
- **Multiple level incremental**: backup for all files that changed since the previous backup at the same or a previous level.
- **User**: backup for user files.
## Utilities
- `cpio` and `tar`: create and extract archives of files.
- `gzip, bzip2 or xz`.
- `dd`: transfer raw data between media.
- `dump and restore`: ancient utilities.
- `mt`: used for querying and positioning tapes before performing backups and restores.
- `rsync`: remote sync - used to transfer files across a network.
## Programs
- Amanda (Advanced Maryland Automatic)
- Bacula
- Clonezilla
## Process
- The process of backup is followed:
	1. Archive
	2. Compress
	3. Backup
## Commands
### `tar`
- Stand for **T**ape **Ar**chive.
- Support archive and compress with or the tools like `gzip, bzip2, xz`.
```shell
# display content of a tar file
tar --list --file file.tar
tar -tf file.tar
tar tf file.tar

# archive a file
tar --create --file file.tar archive_file
# append to existing tar file
tar --append --file file.tar archive_file
# archive a folder
tar --create --file file.tar folder/

# extract to specific dir
tar --extract --file archive.tar --directory /tmp/
tar xf archive.tar -C /tmp/ # same as above

# compress with other compress tools
tar --create --[tool-name] file-name.tar.[tool-compressed-extension]
# tar can auto recognize tool that the file is compressed by, use --autocompress option
tar --create --autocompress --file archive.tar.gz file
tar caf archive.xz file # same as above
tar --extract --file archive.tar.gz # auto recognize the xz
tar xf archive.tar.gz file # same as above
```
### `gzip`
- Use `-k` option to prevent deletion.
- `gzip` cannot compress folder, but with the help of `tar` it can. This can apply for `bzip2` and `xz`.
```shell
# to compress file and delete original file
gzip file # result file.gz

# to decompress file and delete compressed file
gunzip file.gz
gzip --decompress file.gz

# compress with tar
tar --create --gzip --file archive.tar.gz file
tar czf archive.tar.gz file
```
### `bzip2`
- Use `-k` option to prevent deletion.
```shell
# to compress file and delete original file
bzip2 file # result file.bz2

# to decompress file and delete compressed file
bunzip2 file.bz2
bzip2 --decompress file.bz2

# compress folder with tar
tar --create --bzip2 --file archive.tar.bz2 file
tar cjf archive.tar.bz2 file
```
### `xz`
- Use `-k` option to prevent deletion.
```shell
# to compress file and delete original file
xz file # result file.xz

# to decompress file and delete compressed file
unxz file.xz
xz --decompress file.xz

# compress folder with tar
tar --create --xz --file archive.tar.xz file
tar cJf archive.tar.xz file
```
### `zip`
- Support compress file and folder.
```shell
zip -r archive.zip folder

unzip archive.zip
```
### `rsync`
- **R**emote **Syn**chronization
- Required remote server must have `ssh` daemon.
```shell
rsync -a source destination
# -a for archive mode (recursive, keep permissions, times, links, owner and group)
```
### `dd`
- A low level tool used to copy and convert data block-by-block, directly interacting with files and devices
```shell
sudo dd if=/dev/vda of=diskimage.raw bs=1M status=progress
# if is for disk partition path
# of is for output
# bs is for block size
# status is to tell dd show us the process

sudo dd if=diskimage.raw of=/dev/vda bs=1M status=progress # reverse disk imaging
```
