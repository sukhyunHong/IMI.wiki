## Introduction  
이 프로젝트의 기술적인 부분중 domain change와 관련된 부분을 다시 적어본다.  
우선 ARM64의 경우 meltdown/spectre 보안패치중 하나로 user application이 실행될 때는 TTBR1_EL1에 kernel page table이 아닌 trampoline page table이 올라가도록 보안패치가 이루어졌다.  
우린 보안향상을 위해서 user page table인 TTBR0_EL1을 domain page table로 변경하고 싶은데 그걸 축약된 system call인 (기존의 system call의 경우 모든 general purpose registers의 backup과 kernel의 여러 과정을 거쳐야 해서 느리다.) SVC #1, SVC #2를 호출 시 domain change code부분을 실행하도록 만들려고 한다.  
그리고 user application에서 change_domain을 호출 시 TTBR1_EL1에는 trampoline page table이 들어가 있으므로 kernel page table로 교체하지 않고 trampoline page table에서 change domain이 실행되도록 change domain code가 trampoline page에 위치했으면 한다.  

1. domain change code를 작성한다.  
2. domain change code / domain meta data가 들어갈 공간을 만든다.  
3. domain change code / domain meta data를 trampoline page table에 연결한다. / domain meta data를 kernel page table에 연결한다.

## domain change code를 작성한다.  
path1: linux-5.4/arch/arm64/kernel/entry.S  
path2: linux-5.4/arch/arm64/kernel/asm-offsets.c
기존의 trampoline의 exception vector table에는 EL0에서 exception이 발생 시 모두 tramp_ventry macro가 들어가도록 되어있는데 SVC #1, SVC #2가 호출되면 이동하는 지점의 Lower EL using AArch64 Synchronous (0x400) 부분에서 우리가 추가한 기능인 SVC #1, SVC #2인지 아니면 기존의 커널을 사용하는 부분인지 판단하는 iso_cxg_dom_code로 jump하는 iso_tramp_ventry macro를 사용하도록 한다.  
위에서 호출하는 iso_tramp_ventry macro의 경우 trampoline 관련 코드 section인 .pushsection \".entry.tramp.text\", \"ax\" 부분 위에 새로운 section으로 .iso_change_code.text을 생성하고 해당 section 내부에 코드를 작성했다.  
iso_cxg_dom_code설명은 아래와 같다.
1. 우선 내부 코드에서 x19 to x29를 사용하는 이유는 callee saved registers로 SVC #1 호출 이전의 change domain wrapper function에서 backup을 하고 SVC #2를 호출 한 이후 restore를 하면 되기 때문에 사용했다.  
iso_cxg_dom_code 내부에서 registers를 backup, restore하는것은 매우 귀찮고 어려운 작업이다.  
2. 기존의 x19 register에 있는 값을 tpidrro_el0에 backup한다. (기존의 trmapoline code내부에서 tpidrro_el0를 backup용으로 사용해서 똑같이 사용하도록 했다.)  
3. x19에 esr_el1값을 가져와서 SVC #1, SVC #2가 아니라면 x19를 tpidrro_el0로부터 restore해서 기존의 trampoline code를 이어가도록 한다.  
4. SVC #1, #2로 판별되었다면 우선 interrupt를 disable한다.  
5. domain meta page의 위치 (ISO_CODE_VALIAS 즉 iso change code page의 바로 이전 page가 domain meta page이다.)를 찾고 거기서 domain 0번의 stack pointer 메모리에 현재 sp_el0값을 저장한다. (나중에 복구시켜야 하기 때문이다.)  
6. domain meta page에서 읽어야 할 domain의 meta data 위치를 계산한다.  
7. 6번에서 읽은 TTBR0_EL1, SP_EL0, ASID를 가지고 TTBR0_EL1, SP_EL0, TTBR1_EL1을 수정하게 된다.
8. disable한 interrupt를 backup한 DAIF를 통해 restore한다.  
9. eret를 통해 user application으로 복귀한다.  
#### SVC #2의 경우 5번을 실행하지 않고 6번의 경우 0번 domain의 내용을 복구한다.  
우선 위 방식을 통해 change domain code를 작성하는데는 성공했다.  

path2에 ISO_CODE_VALIAS를 추가해줌으로써 entry.S에서 iso_cxg_dom의 시작위치를 알 수 있도록 해준다.  

## domain change code / domain meta data가 들어갈 공간을 만든다. 
path1: linux-5.4/arch/arm64/kernel/vmlinux.lds.S  
path2: linux-5.4/arch/arm64/include/asm/fixmap.h  
path3: linux-5.4/arch/arm64/include/asm/mmu.h  
path4: linux-5.4/arch/arm64/include/asm/sections.h  
vmlinux.lds.S의 경우 linux kernel의 sections를 관리하게 되는데 기존의 __entry_tramp_text_start 앞에 __entry_iso_change_code_start가 위치하도록 추가해준다.  
fixmap.h의 경우 arm64 address layout (https://www.kernel.org/doc/html/latest/arm64/memory.html 참조)을 보면 fixed mappings가 있는데 top-down 형식으로 이루어져 있다. 즉 파일에서 위에 위치해 있을수록 (먼저 위치해 있을수록) 높은 주소값을 갖게 된다.  
trampoline 관련 코드에서 trampoline code뒤에 trampoline data를 +PAGE_SIZE 만큼 해서 접근하는 코드가 있기 때문에 해당 순서는 변경하지 말아야 하며 뒤에 FIX_ENTRY_ISO_CHANGE_CODE와 FIX_ISO_META_DATA1을 넣어서 각각 fixed memory에 1 PAGE_SIZE만큼 할당하게 한다.  
mmu.h의 경우 기존에 mmu.c에 static function으로 존재하던 부분을 일반 function으로 설정하고 선언을 추가해주었다. 추후에 iso_init에서 해당 함수들을 통해서 trampoline page에 iso meta data page를 연결할 수 있도록 해주었다.  
sections.h의 경우 vmlinux.lds.S에서 생성한 sections를 extern으로 불러서 다른 kernel source code에서 해당 위치를 참조할 수 있도록 해주게 된다.  해당 부분에 vmlinux.lds.S에서 추가한 section을 추가해주었다.  

정리하면 section을 추가하고 추가한 section을 기존의 kernel source code에서 참조할 수 있도록 알려주고 기존의 trampoline code가 위치한 fixed address 앞부분에 change domain code와 iso meta data가 들어갈 2 PAGE_SIZE만큼의 공간을 미리 할당해놓았다.  

## domain change code / domain meta data를 trampoline page table에 연결한다. / domain meta data를 kernel page table에 연결한다.  
path1: linux-5.4/arch/arm64/mm/mmu.c  
__create_pgd_mapping: pgd에 PA, VA변환을 SIZE만큼의 pte를 작성해준다.  
__set_fixmap: 현재 pgd에 (해당 상태에선 kernel의 page table임.) 입력받은 PA와 VA에 대한 (정확히는 입력으로 받은 fixed address VA임.)변환을 작성한다.  
tramp_pg_dir: trampoline의 pgd이다.  
swapper_pgd_dir: kernel의 pgd로 판단된다. (이건 정확하게 확신할 순 없다. 내가 그렇게 추측해서 해봤더니 kernel의 pgd에 추가되더라.)  
mmu.c 파일의 __init map_entry_trampoline 함수에서 trampoline page table에 trampoline code등을 연결해 주게 되는데 여기에 기존의 trampoline code를 추가하듯이 iso change code와 iso meta data를 연결해주게 된다.  
그리고 원래는 iso_init에서 trampoline에 iso meta data page를 생성하고 연결해줘야 하지만 구현의 편의성을 위해 여기서는 trampoline page table이 생성될 때 그냥 한꺼번에 생성하기로 해서 여기서 작성했다. (추후에 iso_init에서 kmalloc하고 __create_pgd_mapping을 하는것은 선택으로 남겨둔다.)  