링크 스크립트 테스트
gcc test.c -o test
gcc -T simple_linker.ld test.o test
objdump -t test
