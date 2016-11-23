This page outlines how manifest entries change between two versions, organized by the file type of a given entry.

# Files

| Case | From manifest | To Manifest |
| --- | --- | --- |
| New file | It doesn't exist | F... (new_file_hash) (to_version) |
| File not changed or renamed | F...&nbsp;(file_hash_1)&nbsp;(version_1) | F...&nbsp;(file_hash_1)&nbsp;(version_1) |
| File not changed and renamed | F... (file_hash_1) (version_1) | .d.r (file_hash_1) (to_version)<br>F..r (file_hash_1) (to_version) |
