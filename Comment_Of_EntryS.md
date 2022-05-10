# Comment_Of_Entry.S
Author: Jeon Yunseong  
Intra-process memory isolation의 Domain Change를 entry.S에 구현한것에 대한 설명이다.  

프로젝트에서는 domain_change를 빠르게 수행하기 위해 system call이 아닌 entry.S에 구현하게 되었다.  
실제로 SVC #1, #2를 통해서 domain change가 이뤄지게 된다.  
그것에 대한 설명이다.  

(정확히는 change domain의 코드가 trampoline page에 위치해 있어야 하지만 현재 kernel에 들어가 있다.  아래 내용은 kernel에 들어가 있는 내용이다.)

---

## change domain code
기존의 system call의 경우 SVC #0로 호출되며 아래의 절차(간략화 및 trampoline부분을 제외하고 적었다.) 로 진행된다.  
1. SVC #0 호출.
2. kernel의 exception vector로 진입.
3. register backup.
4. ESR_EC를 통해 SVC instruction인지 판단.
5. system call handler 진입 및 system call 실행.
6. register restore.
7. eret 호출.

만약 domain change를 일반적인 system call로 실행했다면 register backup/restore 과정을 거쳐야 하므로 속도가 매우 느릴것으로 판단되어 SVC #1, SVC #2를 실행 시 domain이 변경되도록 만들었다.  
따라서 SVC #1 및 SVC #2를 호출 시 아래의 절차로 진행된다.  
1. SVC #1 호출.
2. kernel의 exception vector로 진입.
3. ESR_EC를 통해 SVC #1 or SVC #2인지 판단.
4. domain change.
5. ERET 호출.

---

## exception vector table 수정.
64-bit user application에서 SVC를 실행 시 vbar로부터 0x400떨어진 지점의 entry가 실행이 된다.  
따라서 기존에는 해당 부분에 kernel_ventry로 되어있던 부분을 iso_kernel_ventry로 수정하고 기존의 kernel_ventry의 초입부에 iso_cxg_dom_code 부분으로의 branch를 추가하게 된다.  
즉 exception이 발생하면 바로 domain change code부분으로 jump를 하게 된다.  
그리고 SVC #1 or SVC #2가 아니라면 기존의 kernel_ventry의 작업을 수행하게 된다.  

---

## iso_cxg_dom_code  
실제로 SVC #1 or SVC #2를 통해 진입했는지 판단 후 맞다면 domain change를 수정하게 된다.  
1. SVC instruction인지 판단하기 위해 사용할 x0, x1 register를 stack에 backup.  
2. ESR_EL1을 읽고 SVC instuction인지 판단.  
아니라면 7번으로 이동.  
3. ESR_EL1을 읽고 SVC #1 instruction인지 판단.  
아니라면 5번으로 이동.  
4. (SVC #1 case)  
x2\~x7 register를 stack에 backup.  
arch_local_irq_save 함수의 assembly code를 그대로 이식해서 DAIF를 register에 backup하고 interrupt를 꺼버린다.  
iso_init에서 할당받은 iso meta data page에 현재 SP_EL0값을 0번 domain의 SP_EL0에 저장하고 바뀌고자 하는 domain의 TTBR0_EL1, ASID, SP_EL0값을 register에 가져온다.  
backup한 DAIF register값을 복원한다.  
x0~x7 registers를 restore한다.  
iso_cxg_dom_exit로 이동한다.  
5. ESR_EL1을 읽고 SVC #2 instruction인지 판단.  
아니라면 7번으로 이동.  
6. (SVC #2 case)  
x2\~x7 register를 stack에 backup.  
arch_local_irq_save 함수의 assembly code를 그대로 이식해서 DAIF를 register에 backup하고 interrupt를 꺼버린다.  
iso_init에서 할당받은 iso meta data page에서 0번 domain에 해당하는 TTBR0_EL1, ASID, SP_EL0값을 register에 가져온다.  
backup한 DAIF register값을 복원한다.  
x0~x7 registers를 restore한다.  
iso_cxg_dom_exit로 이동한다.  
7. backup한 x0~x1 registers를 restore한다.  
8. 기존의 exception vector table entry로 돌아간다.  

---

## iso_cxg_dom_exit  
domain change를 완료한 후 kernel을 나가는 부분의 코드로 기존의 kernel_exit함수의 마지막 부분을 가져왔다.  
ARM64_UNMAP_KERNEL_AT_EL0가 설정되어있다면 LR(x30)을 trampoline의 tramp_exit로 설정되지만 설정되어있지 않다면 ERET를 호출하게 된다.  