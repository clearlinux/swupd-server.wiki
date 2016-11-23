This page outlines how manifest entries change between two versions, organized by the file type of a given entry. An overview of the entry metadata fields is described at [[Manifest-metadata]].

# Files

| Case | From manifest | To Manifest |
| --- | --- | --- |
| New file | It doesn't exist | F...&nbsp;(new_file_hash)&nbsp;(to_version) |
| File not changed or renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_1)&nbsp;(version_1) |
| File not changed and renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d.r&nbsp;(file_hash_1)&nbsp;(to_version)<br>F..r&nbsp;(file_hash_1)&nbsp;(to_version) |
| File changed (minor) and delta renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d.r&nbsp;(file_hash_2)&nbsp;(to_version)<br>F..r&nbsp;(file_hash_2)&nbsp;(to_version) |
| File changed (major) and not renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | .d..&nbsp;(0000000000)&nbsp;(to_version)<br>F...&nbsp;(file_hash_2)&nbsp;(to_version) |