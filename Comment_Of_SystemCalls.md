# Comment_Of_SystemCalls  
Author: Jeon Yunseong  
Intra-process memory isolation의 system call을 구현한 코드에 대한 전반적인 설명이다.  

현재 프로젝트에서는 4개의 API를 제공하게 된다.  
우선 4개의 API와 관련해서 추가한 함수들을 순서대로 작성하였다.   

---

## iso_init(void)  
IMI 기능을 사용하고자 하는 process라면 process 시작 시 이 함수를 먼저 실행해야만 한다.  
/linux-5.4/kernel/fork.c에 구현이 되어있다.  
1. PCB(process control block, task_struct)에서 IMI와 관련된 변수들을 초기화 한다.
2. domain 관련 정보들이 저장될 주소공간을 할당받는다.  
정확히는 mmap의 내부함수를 호출하는데 크기는 2MB이며 주소는 user application의 특정 주소를 할당받는다.  
주소를 특정짓는 이유는 /linux-5.4/arch/arm64/kernel/entry.S에 있는 change domain부분에서 argument없이 mmap로 할당받은 특정 주소에 바로 접근하기 위해서이다.  
만약 2MB를 할당받지 못하거나 해당 특정 주소로 할당받을 수 없다면 에러를 반환하게 된다.  
(여기서 할당받지 못한다면 kernel image를 compile할 때 menuconfig에서 VA/PA size를 확인해볼것을 추천한다. 아마 39bits가 할당되어있을 수 있다.)  
3. 0번 domain에 기존 application의 ASID와 ttbr0_el1을 저장하게 된다.  
4. user application에서 cycle 측정을 위해서 CNTKCTL_EL1의 EL0PCTEN을 켜준다.  

---

## iso_create_domain(void)
내부적으로 make_domain_test함수를 호출하게 된다.  
해당 함수에서 새로운 domain을 정상적으로 생성하지 못했다면 NULL을 반환하므로 종료하고 정상적으로 생성했다면 PCB의 dom_cnt 변수를 증가시키고 해당 값을 반환한다.  
해당 dom_cnt값이 새로 생성된 domain의 번호이다.  

### make_domain_test(void)
우선 기본적으로 dup_mmap 함수를 가져왔으며 필요없는 부분들을 버리고 memory할당부분을 변경하였다.  
(dup_mmap에서 호출하는 모든 함수를 정확히 알고있지 못하기 때문에 어떤것을 왜 제외했는지에 대해서는 적지 않음. 만약 아래 적혀있더라도 해당 내용이 정확한것은 아님. 작성자의 주관적인 판단이 많이 들어있음을 감안할 것.)

1. PCB의 iso_meta_data를 확인해서 iso_init이 호출되었는지 파악함.  
2. domain의 mm_struct에 메모리를 할당받고 초기화 함.
3. 하나의 process안에 domain은 여러개가 생성될 수 있음.
현재는 linked list의 형태로 관리하고있음.  
따라서 linked list에 연결해야 함.  
이때 linked list에 들어갈 node를 초기화.  
4. Domain마다 개별의 stack이 필요함.  
Stack의 경우 mmap의 내부함수를 사용하는데 2MB의 stack 공간과 64KB의 barrier 공간을 할당받고 2MB의 stack 공간에만 Read/Rwite 권한을 설정해주게 된다.  
이때 Stack은 아래로 자라는것을 가정하므로 User application에서 Stack이 자라다가 Barrier 공간을 침범하면 stack overflow가 되는 방식이다.  
자세한 부분은 glibc v1.1의 pthread_create부분을 보면 된다.  
5. 2번에서 할당받은 mm_struct는 기본초기화만 되어있는 상태이다.  
기존의 process의 mm_struct와 같은 상태로 만들어 주기 위해 **iso_dup_mmap**를 호출하게 된다.  
5. 4번에서 생성한 stack이 domain의 page table에는 mapping되어 있지 않기 때문에 해당 부분을 연결시켜줘야 한다.  
해당 함수는 **iso_copy_address**로 아래에 따로 기술했다.
6. domain meta data page (iso_init에서 생성한 2MB page)에 2,4번에서 생성한 page table과 stack pointer address를 기록한다.  
또한 새로운 ASID를 할당받아서 기록하게 된다.  
이때 **iso_alloc_new_asid**에서 ASID를 할당받으려 아래에 따로 기술했다.  
7. 실질적인 change domain의 코드가 있는 주소또한 2번에서 생성한 page table에 mapping시켜준다.  
8. 3번에서 초기화한 node를 domain mm linked list 자료구조에 추가해준다.  

위의 과정들에서 중간중간에 실패할 경우 **NULL**을 반환하게 된다.  

### iso_dup_mmap  
이 함수또한 dup_mmap함수를 수정한 부분으로 dup_mmap의 상단부분만을 가져온 함수이다.  
차이점으로는 argument로 stack_addr을 받아서 new mm_struct의 stack_vm부분을 기존의 old mm_struct의 것이 아닌 argument의 stack_addr로 저장한다는 것이다.

### iso_copy_address  
이 함수 또한 dup_mmap함수를 수정한 부분으로 argument의 새로운 mm에 addr에 해당하는 주소부터 size에 해당하는 크기만큼 연결해주게 된다.  
다시말해서 page table에 일정영역의 주소를 mapping하는 함수가 된다.  

아래에는 dup_mmap과의 차이점을 중심으로 기술해놨다.  
1. 기존의 dup_mmap의 경우 oldmm의 모든 vma (virtual memory area)를 검색 후 newmm에 복사하는 방식이라면 여기서는 argument로 들어온 addr의 vma를 oldmm으로부터 검색한 후 해당 vma를 newmm에 복사하는 방식이다.  
물론 복사하고자 하는 영역이 단일 vma가 아닌 여러 vma일 수 있으므로 반복문으로 vma의 next를 읽어가며 복사하게 된다.  
2. VM_WIPEONFORK와 관련된 코드를 주석처리했다.  
이 프로젝트에서는 FORK를 가져다가 변형했을 뿐 실제 FORK가 아니므로 필요가 없다고 판단했기 때문이다.  
3. vm_file에 관한 부분도 주석처리했다.  
복사하고자 하는 Address가 file인것을 상정하지 않았기 때문이다.  
iso_find_vma_links와 iso_copy_page_range의 경우 아래에 기술했다.  

### iso_find_vma_links  
(IMI)/linux-5.4/mm/mmap.c  
find_vma_links와 내용이 같다.  

### iso_copy_page_range  
(IMI)/linux-5.4/mm/memory.c  
copy_page_range로부터 복사한 함수이다.  
기존의 copy_page_range의 경우 argument로 들어온 vma 전체를 복사했다면 이 함수는 주어진 address로부터 size만큼을 복사하도록 수정했다.  
따라서 내부에서 호출되는 copy_p4d_range, copy_pud_range, copy_pmd_range, copy_pte_range를 똑같이 복사해서 iso_copy_XXX_range로 복사 및 붙여넣기 했다.  
copy_one_pte의 경우 iso_copy_one_pte로 복사 및 붙여넣기 했다.  
이렇게 복사 및 붙여넣기를 한 이유는 아래와 같다.  
1. copy_page_range에서 실제로 address로부터 size만 copy하도록 변경하기 위해서.  
2. 기존의 copy_one_pte는 fork로부터 호출되므로 COW(copy on write)가 적용이 되어있지만 프로젝트에서는 COW가 아닌 완전한 복사를 원하므로 COW부분을 copy_one_pte함수에서 주석처리했다.  

### iso_alloc_new_asid  
(IMI)/linux-5.4/arch/arm64/mm/context.c  
새로운 asid를 할당받아 반환하는 함수이다.  
동일 파일 내 check_and_switch_context를 변형하였다.  
**실행 시 smp_processor관련 warn이 뜨는것을 볼 수 있었다. 추후 수정이 필요해 보인다.** 

---

## iso_assign_memory(int dom_num, uint64_t addr, uint64_t size)
dom_num에 해당하는 domain에 reference page table로부터 주소를 연결해주는 방식이다.  
1. domain linked list로부터 해당하는 domain의 mm_struct를 가져온다.  
2. 해당 mm_struct를 가지고 iso_copy_address를 호출한다.  