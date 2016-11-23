The following describes the hierarchy of update artifacts created by swupd-server, as a hosted on a web server for a particular build version. An example of this layout can be found at https://download.clearlinux.org/update/11850/.

# Definitions

* VER: the version for which the artifact is created
* PREVVER: an arbitrary version, previous to VER
* BUNDLE: an arbitrary bundle name

# Layout

| Artifact name | Description | Created by |
| --- | --- | --- |
| Manifest-MoM-delta-from-PREVVER | A manifest delta that applies to Manifest.MoM from PREVVER to create Manifest.MoM from VER | swupd_make_pack |
| Manifest-BUNDLE-delta-from-PREVVER | A manifest delta that applies to Manifest.BUNDLE from PREVVER to create Manifest.BUNDLE from VER | swupd_make_pack |
| Manifest.MoM | The toplevel manifest created for build VER that lists all bundle manifests referenced by VER | swupd_create_update |
| Manifest.MoM.sig | A detached PKCS7 signature for the Manifest.MoM | n/a |
| Manifest.MoM.tar | A compressed tarball containing the Manifest.MoM | swupd_create_update |
| Manifest.full | A special manifest that is the union of all bundle manifests | swupd_create_update |


