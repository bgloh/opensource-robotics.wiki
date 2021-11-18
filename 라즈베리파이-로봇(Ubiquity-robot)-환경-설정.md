#### 1. 로봇 엑세스 포인트(Access Point) 📶  연결방법
와이파이 리스트 중 __`ubiquityrobotxxxx`__ (xxxx는 모듈마다 다른 라즈베리파이 MAC 어드레스의 일부)를 선택하고 연결한다. 비밀번호는 __`robotseverywhere`__

#### 2. ssh
WIFI 📶  가 연결되면 <br>
`windows power shell`에서 아래 명령어를 실행하고 비밀번호 🔑  를 요청하면 **`ubuntu`** 를 입력한다.<br>
`ssh ubuntu@10.42.0.1` <br>

#### 3. WIFI 연결방법(인터넷)
- `pifi` [pifi 파이썬 모듈]( https://github.com/rohbotics/pifi)을 사용한다. <br>

``` bash  
sudo pifi add SSID PASSWORD 
sudo reboot now
```
라즈베리파이 재부팅이 될 때까지 기다린 후 아래 명령어를 이용해 접속한다. 비밀번호는 __`ubuntu`__ <br>
``` bash
ssh ubuntu@ubiquityrobot.local
```
- `pymata` 파이썬 모듈을 다운로드 받는다.
``` bash
pip install pymata
```
#### 4. WIFI 삭제 및 AP에 재연결
- 파이썬 모듈 다운로드가 끝났으면 아래 명령어를 이용하여 인터넷 연결을 제거하고 
```bash
sudo pifi remove SSID
sudo reboot now
```
**`1번 & 2번`** 방법에 따라 로봇 엑세스포인트(AP)에 연결한 후 **`ssh`** 를 이용하여 로봇에 다시 접속한다.

### FAQ
- `Host key verification failure` ==>  `$ ssh-keygen -R 10.42.0.1`




