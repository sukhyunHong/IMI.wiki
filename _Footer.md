 aarch64-linux-gnu-gcc -T ld_deafult.ld linker_2.c -o ./linker
dd if=./linker of=./default.iso
cp default.iso /mnt/test_page.iso