# Nix Installation Suggestions

If you haven't installed [Nix](https://nixos.org/nix) and
are just about to, here's the suggestion:

The default Nix install script will _sudo_ create the folder
`/nix` then _chown_ to your os account, this is the `store`
Nix will populate all source/binary payloads into, be noted
that the folder `/nix` will easily go **30+ GB** as your go
with your daily development.

So if you have a tight root partition barely to hold all
that large data, you'd better allocate a separate
partition/volume and mount to `/nix` before actually
run Nix's installation script.

I do allocate one in APFS like this:

![NixPartitionInDiskUtils](https://user-images.githubusercontent.com/15646573/69213117-2911eb80-0b9e-11ea-8089-2b14e36692d4.png)

and _sudo_ create `/nix`, have it mounted automatically by
`sudo vifs` then add a line like:
```bash
LABEL=Nix /nix apfs rw,noatime
```
then _sudo_ `mount /nix` followed by `df -h /nix` to 
verify the mountpoint & capacity works as expected.

And for Linux it's better done by adding an LVM.

After done that, or not if you are not worrying about
your root partition, go https://nixos.org/nix/download.html
and use the one-liner installer there.
