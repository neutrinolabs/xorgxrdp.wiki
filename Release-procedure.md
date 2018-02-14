This page should help us when doing a new release.

1. Bump version number in `configure.ac`, `module/rdp.h`, `README.md`, in devel branch. Make sure the old version is not left in any other file.
1. Update `NEWS.md` with the latest changes.
1. Review and update `README.md` as needed.
1. If its a major release (0.2, 0.3, ...) checkout devel branch into a new major version branch (for example, v0.3), if its just a minor version release (for example, 0.2.4), merge devel branch into the the major version branch which is already exists.
1. Merge version branch into master.
1. Create an annotated gpg-signed tag (`git tag -a --sign`) pointing to the version branch head
1. Make a clean checkout. Create the tarball (`./bootstrap && ./configure && make distcheck`).
1. gpg-sign the tarball (`gpg -u <IDENTITY> --armor --detach-sig --sign xrdp-*.tar.gz`)
1. Create a GitHub release draft choosing the annotated tag already created, upload tarballs and their signature there (`xorgxrdp-*.tar.gz`, `xorgxrdp-*.tar.gz.asc`).
1. Make the release draft final