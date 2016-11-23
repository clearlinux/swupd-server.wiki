# Overview

This page documents a list of terms relating to swupd-server.

# Glossary

## delta

A file in the [[bsdiff|https://github.com/clearlinux/bsdiff]] format that represents the binary diff between two files. SWUPD uses both [manifest deltas](#manifest-delta) and [fullfile deltas](#fullfile-delta).

## fullfile

A regular file, directory, or symlink referenced by a bundle manifest. swupd-server creates compressed tarballs containing fullfiles via the swupd_make_fullfiles program, and they are published in the `files` directory within the [web directory](#web-directory).

## fullfile delta

A [delta](#delta) that can be applied to a [fullfile](#fullfile), turning it into a new fullfile. Generally, fullfile deltas are applied to files that changed between two builds when it is more efficient to download/apply the delta than to simply download and install the new fullfile. These deltas are created by swupd_make_pack, and they are published in the `delta` directory within in the [web directory](#web-directory).

## manifest

A structured text file that references [update content](#update-content)

## manifest delta

A [delta](#delta) that can be applied to a [manifest](#manifest), turning it into a new manifest. Manifest deltas are usually more efficient than downloading and installing the full copy of a new manifest, especially if a manifest changes little between builds. These deltas are created by swupd_make_pack, and they are published in the toplevel [web directory](#web-directory).

## state directory

The directory where all swupd-server input/output data is stored.

## update content

Any file(s) produced by swupd-server that reside in the web directory.

## web directory

The directory where most swupd-server output resides, which is typically published in the `www` directory within the [state directory](#state-directory).