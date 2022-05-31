## 프로젝트 컴파일 및 설치  
#### 라즈비안 설치.  
1. 공식홈페이지에서 raspberry pi imager와 raspios를 다운로드.  
(raspbian os에서 raspi os로 이름이 변경됨.)  
raspios의 경우 아래의 버전을 다운받는것을 추천.  
이 프로젝트에서는 linux kernel 5.4.0을 사용하고 있고 아래 버전의 경우 linux kernel 5.4를 사용하고 있으므로 가장 비슷한 버전을 사용한다고 볼 수 있음.  
**2021-05-07-raspios-buster-arm64-lite.img**
2. raspberry pi imagere를 통해서 SD카드에 raspios를 설치.  
3. 라즈베리파이4에 연결해서 부팅을 시켜볼 것.  

#### 리눅스 커널 컴파일  
```
cd (IMI)/linux-5.4
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image modules dtbs -j 8
cp ./arch/arm64/boot/Image (raspberrypi SD boot)/kernel8.img
```
1. bcm2711_defconfig 를 기반으로 기본적인 .config 를 생성.  
2. menuconfig를 통해 추가적인 .config를 수정해야 함.  
2-1. kernel features에서 VA/PA size가 48bits로 설정되었는지 확인하자.  
2-2. kernel features의 v8.1의 상세 설정에서 PAN 기능이 켜져 있는지 확인하자.(선택)  
2-3. unmap_kernel_at_el0 기능이 켜져있는 것을 확인하자.(trampoline page table 관련하여 필수)
3. kernel Image와 moduels, dtbs를 생성.  
4. 컴파일한 커널 이미지를 라즈베리파이 boot 파티션에 복사.  
라즈베리파이의 boot에는 여러 img가 존재할 수 있지만 arm64를 사용하는 raspberry pi 4의 경우 kernel8.img를 사용해서 부팅함.  
modules와 dtbs는 raspios를 위에 설명한 버전을 사용 시 굳이 옮기지 않아도 됨.  

#### fvp 파일 공유
진행한 뒤 실행을 위한 쉘 스크립트 파일내부에 model과 disk의 경로를 내가 갖고있는 위치로 수정한다
그뒤 커널(fvp terminal_0)에서 다음과 같이 입력한다

dmesg | grep 9p 


하면 9p와 관련된 요소가 설치되는중이라고 나타날 것이다. 


마운트를 해준다. 


mount -t 9p -o trans=virtio,version=9p2000.L FM /mnt

 
그 뒤 ls -l /mnt 를 해주면 


내 호스트와 guest가 성공적으로 연결된걸 확인 할 수 있다. 

### iso 파일 및 크로스 컴파일
aarch64-linux-gnu-gcc svc_change_ttbr.c -o ./svc/test
폴더 하나 생성 후에 
dd if=./test of=./svc/test.iso
