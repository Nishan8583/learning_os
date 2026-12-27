# Some notes on setting up windows lab.
- Download qemu from `https://qemu.weilnetz.de/w64/`.
- Add env in path.
- Open Terminal as admin and run `winget install -e --id NASM.NASM`. It will be in Program files, add to path.
- Compile the file [boot.s](./boot.s) 
```
nasm -f bin boot.S -o boot.bin

qemu-system-x86_64.exe -drive format=raw,file=boot.bin -nographic
```