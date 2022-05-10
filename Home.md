한양대학교 컴퓨터소프트웨어학부 졸업작품  
지도교수: 조영필  
학부생: 이경훈, 전윤성  

그뒤 커널(fvp terminal_0)에서 다음과 같이 입력한다

 

dmesg | grep 9p 

 

하면 9p와 관련된 요소가 설치되는중이라고 나타날 것이다. 

 

마운트를 해준다. 

 

mount -t 9p -o trans=virtio,version=9p2000.L FM /mnt

 

그 뒤 ls -l /mnt check