# in-plain-sight

VeraCrypt + split: scripts in `bin/` (`vc-pack`, `vc-unpack`).

Store a VeraCrypt container in git as fixed-size chunks. Editing files inside the volume only changes the chunks holding those sectors, so each commit stores only those chunks.

## Setup

```bash
# 1. Create a volume (GUI or CLI). For all-or-nothing, use a password plus
#    several keyfiles kept on different devices: every one is required to mount.
#    (Untested sketch: flags differ between versions, check `veracrypt --text --help`.)
veracrypt --text --create vault.hc --size 500M --encryption AES --hash sha-512 \
  --filesystem ext4 --keyfiles ~/usb1/k1,~/usb2/k2 --random-source /dev/urandom

# 2. Keep vault.hc OUTSIDE the repo, then pack it in
vc-pack -c ~/vault.hc ~/my-repo/vault
git -C ~/my-repo push
```

## Daily use

```bash
veracrypt -d ~/vault.hc               # dismount first (vc-pack refuses a mounted volume)
vc-pack -c ~/vault.hc ~/my-repo/vault # rewrites only changed chunks, commits
git -C ~/my-repo push
```

## Restore on another machine

```bash
git clone <remote> my-repo            # or: git clone --depth 1 to skip the history
vc-unpack my-repo/vault ~/vault.hc    # checks size + sha256, writes nothing on mismatch
veracrypt ~/vault.hc /mnt/vault
```

## Repo layout

```
vault/MANIFEST          format, chunk size, total size, sha256 of the container
vault/chunks/000000…    raw 1 MB slices of the encrypted container
```

`MANIFEST` only contains a checksum of the ciphertext and the container size. VeraCrypt volumes are fixed-size, so the size reveals nothing more.

## Options

- `vc-pack -s 4M …` sets the chunk size on the **first** pack, and it's fixed after that. Smaller chunks mean less history growth per edit but more files. 1M is a reasonable default.
- `vc-unpack -f …` overwrites an existing container.

## Caveats

- **Always dismount before packing.** A mounted volume can be mid-write and pack as a corrupted filesystem. The script checks `veracrypt --list` and loop devices, but don't rely on that alone.
- **History shows which chunks changed and when.** The contents stay protected, but this breaks VeraCrypt **hidden volumes'** deniability. Don't use hidden volumes with this.
- **History only grows.** To shrink it, rewrite history (`git filter-repo`, or squash to one commit and force-push).
- **Host limits.** GitHub suggests repos under 1–5 GB. Keep the container size plus expected churn under that.
- **Lose one keyfile and the volume is unrecoverable.** Back up each keyfile separately, and never commit them.
