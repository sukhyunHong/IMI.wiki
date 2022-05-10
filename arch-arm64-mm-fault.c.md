linux에서는 EL1t를 사용하지 않기 때문에 EL1t던 El1h던 exception level이 1이면 전부 다 kernel로 간주한다.  
하지만 현재 프로젝트에서는 EL1t는 Application으로, EL1h는 kernel로 구분해서 사용하기 때문에 fault발생 시 fault의 발생 원인이 kernel인지 application인지 구분하는 코드를 수정했다.  

is_el1_permission_fault => is_el1h_permission_fault  
내부에서 el1이 아닌 el1h의 permission fault일때만 true를 반환하도록 했다.  
(호출하는 부분 또한 is_el1_permission_fault가 아닌 is_el1h_permission_fault를 호출하도록 변경했다.)  

is_el0_instruction_abort => is_el0_or_iso_el1t_instruction_abort  
el0뿐만이 아니라 el1t도 조건에 포함되도록 수정했다.  
(호출하는 부분 또한 is_el0_instruction_abort대신 is_el0_or_iso_el1t_instruction_abort를 호출하도록 변경했다.)  

**svc 구현이 아닌 hvc를 위해 el1으로 동작할 때의 구현이기 때문에 위의 설명은 신경쓸 필요가 없다.**
