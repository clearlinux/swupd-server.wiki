The following describes the hierarchy of update artifacts created by swupd-server, as a hosted on a web server for a particular build version. An example of this layout can be found at https://download.clearlinux.org/update/11850/.

# Definitions

* VER: the version for which the artifact is created
* PREVVER: an arbitrary version, previous to VER

# Layout

| Artifact name | Description | Created by |
| --- | --- | --- |
| Manifest-MoM-delta-from-PREVVER | A manifest delta that applies to Manifest.MoM from PREVVER to create Manifest.MoM from VER | swupd_make_pack |

