# When your `/tmp` is not large enough

Nix can demand **10+ GB** during building, to create
its temporary sandboxes, and the default is under
`/tmp`.

When your build fails because of `out of disk space`,
just prepend `TMPDIR=/nix/var ` before commands like
`nix-env -i`, `nix-build` etc.

Of cause you'd make sure your `/nix` has enough free
space left for that.
