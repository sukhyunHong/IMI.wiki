# Comment_Of_Other_Codes  
Author: Jeon Yunseong, Lee ky  
Intra-process memory isolation이 작동하기 위해 구현한 코드에 대한 전반적인 설명이다.  

API로 제공하는 System call에 대한 부분은 이 [link](Comment_Of_SystemCalls) 를 클릭하면 된다.  
현재 프로젝트에서는 4개의 API를 제공하게 된다.  
이 문서는 API자체가 아닌 IMI module이 작동하기 위해 추가한 부분들을 작성하였다.  

## save_domain_context  
(IMI)/linux-5.4/arch/arm64/include/asm/mmu_context.h  
domain switching을 하게되면 PCB에 기록된 ASID, page table과 cpu의 register에 있는 ASID, page table이 다르게 된다.  
따라서 context out 되었을 때 cpu의 register에 있는 ASID, page table을 따로 저장하고 나중에 context in 되었을 때 IMI module을 사용한다면 미리 백업한 ASID, page table로 복원해야만 한다.  
해당 함수는 context out 되었을 때 저장하는 함수이다.  

동일 파일 내 **context_switch** 함수에서 호출하게 된다.  

---
## load_domain_context  
(IMI)/linux-5.4/arch/arm64/include/asm/mmu_context.h  
이 함수는 context in 되었을 때 저장된 ASID, TTBR을 복원하는 함수이다.  

동일 파일 내 **switch_mm** 함수에서 호출하게 된다.  

---

## \#define PTE_PXN  
(IMI)/linux-5.4/arch/arm64/include/asm/pgtable-hwdef.h  
PTE의 설정비트 중에 PXN(privileged Execute Never)비트를 설정하는 부분으로 0으로 변경하였다.  
프로젝트 초기에는 0으로 변경해야만 할 것 같았지만 굳이 필요없지 않을까 싶다.  
실험이 필요하다.  

---

## memory fault handler 내부
page fault는 현재 사용중인 domain의 page table에서 발생하게 되지만, fault handler 내부에선 default domain의 VMA을 기준으로 fault handler가 동작하게 된다.   
만약 이미 default domain에 해당 PTE가 valid로 되어 있다면, 이미 mapping 단계에서 PTE가 copy가 되기 때문에 page fault가 발생하지 않는다. 단, PTE가 swap entry와 관련된 구현은 하지 않았기 때무에 해당 케이스의 경우 page fault가 발생하고 처리가 따로 되지 않기 때문에 무한 루프로 동작할 가능성이 존재한다. 
page fault 내부에서 PTE 관련 page fault를 해결하기 위해 **handle_pte_fault** 라는 함수를 호출하게 되고, 내부에서  **do_anonymous_page**,  **do_fault** 와 같은 handler 들을 호출하게 된다. 이때 swap과 numa 관련 handler를 제외한 곳에서 **set_pte_at**을 호출하는 곳이 있으면 **update_domain_pte** 를 호출하여 handler에서 할당 받은 메모리의 물리 주소에 맞게 다른 domain의 page table을 동기화 시킨다. 


---
## update_domain_pte 
(IMI)/linux-5.4/memory/memory.c  
하나의 프로세스에 여러개의 페이지 테이블을 생성함으로써 생기는 동기화 문제를 해결하기 위한 함수이다.  
domain 끼리 같은 가상주소에 대해서는 같은 물리주소의 값을 PTE entry로 가지고 있어야 한다.  하지만 맵핑한 메모리 영역을  default domain의 페이지 테이블에서 복사를 해올 때 동기화 문제가 발생한다.    
가상 메모리 영역에 대한 모든 정보만 VMA에 저장을 하고 실제 필요한 메모리들은 on demand로 fault handler를 통해 들고 오기 때문에 default domain에도 모든 PTE entry 값에 물리 주소가 포함되어 있지 않다.   
따라서 domain 에서 page fault가 발생할 때마다 domain 끼리 같은 주소에 대한 물리주소가 달라지는 문제가 발생할 수 있다. 이를 해결 하기 위해 fault_handler 내부에서 **set_pte_at**을 호출하는 곳에서 해당 함수를 호출하게 하여 다음과 같은 작업을 진행한다. 

1. 현재 domain 뿐만 아니라, 모든 domain에 대해서 VMA를 탐색을 하며 해당 page fault가 발생한 주소를 가지고 있으면 해당 domain page table에 fault handler에서 구해온 물리주소로 PTE entry를 전부 업데이트 한다.   
2. 이때 protection에 대한 정보도 해당 domain의 VMA에 맞게 PTE entry를 변경해준다.      
3.  **flush_tlb_page** 함수를 호출하여 PTE가 변경된 domain의 asid와 virtual address에 대해 TLB를 flush 시킨다. (ARM64 에서 **update_mmu_cache**함수는 비어있다)  



---

# Raspberry pi 4에서 IMI project를 테스트하기 위해 설정해야 하는 부분  
Raspberry pi 4는 Cortex-A72 CPU를 사용한다.  
하지만 Cortex-A72는 Meltdown / Spectre 보안 취약점이 없다.  
따라서 기존의 linux kernel에서는 Cortex-A72와 같이 Trampoline page가 필요없는 CPU는 KPTI를 적용하지 않도록 하기 위해 따로 필터링을 하게 된다.  
해당 부분이 **(IMI)/linux-5.4/arch/arm64/kernel/cpufeature.c**에 있는 **unmap_kernel_at_el0** 함수이다.    
해당 부분에서 MIDR_ALL_VERSIONS(MIDR_CORTEX_A72)부분을 주석처리해주어야 Trampoline page를 사용할 수 있다.  