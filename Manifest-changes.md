This page outlines how manifest entries change between two versions, organized by the file type of a given entry. An overview of the entry metadata fields is described at [[Manifest-metadata]].

# Files

| Case | From manifest | To Manifest |
| --- | --- | --- |
| New file | It doesn't exist | F...&nbsp;(new_file_hash)&nbsp;(to_version) |
| File not changed or renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_1)&nbsp;(version_1) |
| File not changed and renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d.r&nbsp;(file_hash_1)&nbsp;(to_version)<br>F..r&nbsp;(file_hash_1)&nbsp;(to_version) |
| File changed (minor) and delta renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d.r&nbsp;(file_hash_2)&nbsp;(to_version)<br>F..r&nbsp;(file_hash_2)&nbsp;(to_version) |
| File changed (major) and not renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(to_version)<br>F...&nbsp;(file_hash_2)&nbsp;(to_version) |
| File changed and not renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_2)&nbsp;(to_version) |
| File was already renamed | F..r&nbsp;(file_hash_1)&nbsp;(version_1) | F..r&nbsp;(file_hash_1)&nbsp;(version_1) |
| File deleted | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(to_version) |
| File was already deleted | .d..&nbsp;(0000000000)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(version_1) |
| File was already deleted and renamed | .d.r&nbsp;(file_hash_1)&nbsp;(version_1) | .d.r&nbsp;(file_hash_1)&nbsp;(version_1) |
| File has base or extended attributes changed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_2)&nbsp;(to_version) |
| File becomes a directory | F...&nbsp;(file_hash_1)&nbsp;(version_1) | D...&nbsp;(file_hash_2)&nbsp;(to_version) |
| File becomes a symbolic link | F...&nbsp;(file_hash_1)&nbsp;(version_1) | L...&nbsp;(file_hash_2)&nbsp;(to_version) |

# Directories

| Case | From manifest | To Manifest |
| --- | --- | --- |
| New directory | It doesn't exist | D...&nbsp;(new_file_hash)&nbsp;(to_version) |
| Directory not changed or renamed | D...&nbsp;(file_hash_1)&nbsp;(version_1) | D...&nbsp;(file_hash_1)&nbsp;(version_1) |
| Directory changed but not renamed | D...&nbsp;(file_hash_1)&nbsp;(version_1) | D...&nbsp;(file_hash_2)&nbsp;(to_version) |
| Directory deleted | D...&nbsp;(file_hash_1)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(to_version) |
| Directory was already deleted | .d..&nbsp;(0000000000)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(version_1) |
| Directory has base or extended attributes changed | D...&nbsp;(file_hash_1)&nbsp;(version_1) | D...&nbsp;(file_hash_2)&nbsp;(to_version) |

**Note:** It's currently not possible for directories to change to files or symbolic links. See https://github.com/clearlinux/swupd-server/issues/50.

**Note:** Because the rename detection excludes directories and peers that are directories, there is no rename case from/to a directory. This is why there is no 'D..r' entry in the table above.

# Symbolic Links

| Case | From manifest | To Manifest |
| --- | --- | --- |
| New symlink | It doesn't exist | L...&nbsp;(new_file_hash)&nbsp;(to_version) |
| Symlink not changed or renamed | L...&nbsp;(file_hash_1)&nbsp;(version_1) | L...&nbsp;(file_hash_1)&nbsp;(version_1) |
| Symlink changed but not renamed | L...&nbsp;(file_hash_1)&nbsp;(version_1) | L...&nbsp;(file_hash_2)&nbsp;(to_version) |
| Symlink deleted | L...&nbsp;(file_hash_1)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(to_version) |
| Symlink was already deleted | .d..&nbsp;(0000000000)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(version_1) |
| Symlink has base or extended attributes changed | L...&nbsp;(file_hash_1)&nbsp;(version_1) | L...&nbsp;(file_hash_2)&nbsp;(to_version) |
| Symlink becomes a file | L...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_2)&nbsp;(to_version) |
| Symlink becomes a directory | L...&nbsp;(file_hash_1)&nbsp;(version_1) | D...&nbsp;(file_hash_2)&nbsp;(to_version) |

**Note:** Because the rename detection excludes symlinks and peers that are symlinks, there is no rename case from/to a symlink. This is why there is no 'L..r' entry in the table above.