/arch/arm64/include/asm/processor.h  
iso_start_thread: start_thread함수에서 프로그램을 실행할 때 EL0t가 아니라 EL1t로 실행하도록 pstate를 설정하는 부분만 변경해서 만들었다.  

/fs/binfmt_elf.c  
프로그램의 가장 마지막 4글자가 ".iso"일 경우 EL1t로 실행하기 위해 start_thread_iso를 호출하도록 조건을 추가했다.  

/arch/arm64/include/asm/ptrace.h  
linux에선 EL1t를 사용하진 않지만 이 프로젝트에선 EL1t를 application에서 수행하므로 user_mode(regs)라는 macro에서 EL1t가 user mode로 판별되도록 수정했다.  

/arch/arm64/include/asm/pgtable-hwdef.h  
여기서 PTE_PXN을 (_AT(pteval_t, 1) << 53)에서 0으로 변경한 이유는 EL1t에서 application의 stack뿐만 아니라 heap등을 건드려서 문제가 될 까 싶어서 0으로 변경했다.  
따라서 추가 test가 요구된다.  

**svc 구현이 아닌 hvc를 위해 el1으로 동작할 때의 구현이기 때문에 위의 설명은 신경쓸 필요가 없다.**