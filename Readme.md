# EN7516 Bootloader

This is a bootloader for EN7516 devices, it comes from a Zyxel device.

EcoNet bootloaders are divided into two parts (which I call stage 1 and stage 2).
Stage 2 is LZMA compressed and begins at offset 65537 (not 65536). Stage 1 is the
early bootloader code needed to start the processor and decompress the LZMA.

## Unlocking

By default, Zyxel bootloaders are "locked" such that you cannot install an
operating system from the bootloader. To unlock them, you need a command `ATEN`
with a password. This repository has a bootloader version where the password
check has been inverted (i.e. any password works except the right one).

**WARNING**: This has not been successfully tested on a device yet, if you need
to unlock a device, use [ATENv3](https://github.com/cjdelisle/ATENv3) descrambler
instead.

## Files
* `bootloader.bin` - Exactly what was read from flash
* `stage1.bin` - The early bootloader code taken from `bootloader.bin`
* `stage2.lzma` - The second stage taken from `bootloader.bin`
* `stage2.bin` - The decompressed `stage2.lzma`
* `stage2_patched.bin` - The patched version of stage2 with the branch instruction
inverted
* `stage2_patched.lzma` - Re-compressed `stage2_patched.bin`
* `bootloader_patched.bin` - The bootloader with `stage2_patched.lzma` added
	**NOT YET VERIFIED TO WORK**

## The patching technique

The important part of the code where the comparison is done looks like the following.
It is obvious because the else branch prints a string which says "password is incorrect".

```c
        if (cVar6 == cVar2) {
          [...]
        } else {
          printf(s_password_is_incorrect_83fdf20c);
          ret = 0xffffffff;
        }
```

The equivilent assembly is as follows:

```asm
        83fcc5a0 10 a0 00 05     beq        a1,zero,LAB_83fcc5b8
        83fcc5a4 3c 04 83 fe     _lui       a0,0x83fe
```

So we need only look for the bytes `10 a0 00 05 3c 04 83 fe` in the stage2 binary.

```sh
$ xxd ./stage2.bin| grep '10a0 0005 3c04 83fe'
0001c5a0: 10a0 0005 3c04 83fe 0cfe e432 2484 f20c  ....<......2$...
```

Now having the index of the branch, we need to convert the beq into a bne (branch if not
equal). This is a single bit flip that will turn the "correct password check" into an
"incorrect password check".

```sh
cp ./stage2.bin ./stage2_patched.bin
echo -n -e '\x14' | dd if=/dev/stdin of=./stage2_patched.bin bs=1 seek=$((0x1c5a0)) count=1 conv=notrunc
```

Now the LZMA of stage2 needs to be re-incorporated into the bootloader. Unfortunately
The `lzma` version in `xz` uses a streaming form of LZMA compression and the original
stage2 was compressed using a "known length" version. To compress again with a known
length, you need to use `lzma-utils` version of `lzma`.

```sh
lzma -k ./stage2_patched.bin
mv ./stage2_patched.bin.lzma ./stage2_patched.lzma
```

Confirm that the compression matches:

```sh
$ lzmainfo ./stage2_patched.lzma 

./stage2_patched.lzma
Uncompressed size:             0 MB (250544 bytes)
Dictionary size:               8 MB (2^23 bytes)
Literal context bits (lc):     3
Literal pos bits (lp):         0
Number of pos bits (pb):       2

$ lzmainfo ./stage2.lzma 

./stage2.lzma
Uncompressed size:             0 MB (250544 bytes)
Dictionary size:               8 MB (2^23 bytes)
Literal context bits (lc):     3
Literal pos bits (lp):         0
Number of pos bits (pb):       2
```

To re-insert the patched LZMA into the bootloader:

```sh
cp ./bootloader.bin ./bootloader_patched.bin
dd if=./stage2_patched.bin.lzma of=./bootloader_patched.bin bs=1 seek=65536 conv=notrunc
```

And finally, flash it to a device.

**NOTE**: This last step has not been confirmed working. The device I flashed to
then refused to power on at all. I'm fairly confident this is not a problem with
the LZMA because if it was, I would expect to see a few things on the console
before it fails as it tries to load stage 2. Consider this as research material only.