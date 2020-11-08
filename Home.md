# beatoraja 구동하기

#### 1. 64-bit java 다운로드
- 비토라자는 32비트 java에서 잘 작동하지 않을 수 있습니다. 관련 [에러에 대한 설명](#2-invalid-maximum-heap-size--xmx4g)을 확인하세요.

#### 2. beatoraja 다운로드
- [Mocha Repository](https://mocha-repository.info/download.php)에서 비토라자 릴리즈를 다운로드해 주세요. Github의 소스코드 말구!
- beatoraja 폴더에 `beatoraja.jar` 파일이 없다면, 아마 프로그램 본체가 아니라 소스 코드를 다운로드한 걸 겁니다.

#### 3. beatoraja 실행
- _`beatoraja-config.bat`를 켜서 beatoraja를 실행하세요._ beatoraja.jar를 직접 실행하지 마시구요. 바로가기를 만들고 싶다면 `beatoraja-config.bat`를 가리키게 하세요.
- 맥/리눅스에서는 `beatoraja-config.command` 를 켜면 됩니다.

### 로케일 관련: 플레이 전에 반드시 읽어주세요
BMS 커뮤니티가 일본 중심인 관계로, 플레이 중에 인코딩/로케일 관련 문제가 발생할 수 있습니다. 미리 대처를 해 두는 것을 권장합니다.

# 로케일 문제 해결하기

### 로케일 관련 증상
알맞은 로케일을 쓰고 있지 않다면 beatoraja에서 문제가 발생할 수 있습니다. beatoraja가 갑자기 작동을 멈추는 경우 대개 로케일 문제입니다. 다행히도 쉽게 고칠 수 있습니다.

로케일 문제가 있는 경우에:
- 일어로 된 옵션명이 있는(LITONE5 등) 스킨의 경우 해당 옵션이 저장되지 않습니다. beatoraja를 닫으면 스킨 관련 설정이 기본값으로 돌아옵니다.
- 일어로 된 폴더명이 있는(LITONE5 등) 스킨의 경우 beatoraja가 해당 폴더 안의 데이터에 접근하지 못하기 때문에, 프로그램이 뻗을 수 있습니다.
- 파일명/폴더명이 일어로 된 bms파일 로드시에, bms의 특정 부분이 정상적으로 로드되지 않습니다. 해당 bms를 연속해서 플레이하면 프로그램이 뻗을 수 있습니다.


### 로케일 문제 해결법
Beatoraja의 로케일 문제는 두 가지 방법으로 해결할 수 있습니다. 상기 증상들은 모두 사라집니다.

- **방법 1:** PC의 로케일을 일본어로 바꾸기
- **방법 2:** UTF-8 인코딩으로 beatoraja 실행하기

### UTF-8 인코딩으로 beatoraja 실행하기

`beatoraja-config.bat`를 열고, (또는 평소에 beatoraja를 `beatoraja-config.command`로 실행한다면 이걸 열고,) `_JAVA_OPTIONS=` 가 있는 줄 맨 끝에 `-Dfile.encoding="UTF-8"`를 추가합니다.

이런 식으로 말이죠:
```
set _JAVA_OPTIONS='-Dsun.java2d.opengl=true -Dawt.useSystemAAFontSettings=on -Dswing.aatext=true -Dswing.defaultlaf=com.sun.java.swing.plaf.gtk.GTKLookAndFeel' -Dfile.encoding="UTF-8"
```

UTF-8로 변경한 직후에, 기본 인코딩으로 저장되어 있던 스킨 설정이 초기화될 수 있습니다. 귀찮더라도 한 번만 더 설정해 주세요.

UTF-8로 변경한 후 스킨 로딩 과정에서 게임이 뻗는다면, 기본 스킨으로 바꿨다가, 다시 쓰던 스킨으로 바꿔 보세요. 이렇게 하면 설정이 한 번 초기화되었다가 올바른 인코딩 방식으로 저장됩니다.

>역주: 기존에 일본어 로케일을 사용하다가 관두고 이 방식으로 전환하는 경우, beatoraja를 초기 상태부터 새로 세팅하는 것을 추천합니다. 플레이 기록은 Player폴더를 덮어씌워 이전 가능합니다.

이후로는 게임이 뻗는 등의 문제는 없을 겁니다.


# beatoraja 설정

게임을 처음 시작할 때, 가장 중요한 설정 사항들을 설명합니다. 설정 가능한 사항들에 대한 더 자세한 정보는 [beatoraja 설정하기](설정하기)를 참고해 주세요.

### 설정 메뉴 (게임 시작 전):

`Resources` 탭에서 곡 폴더를 추가하세요. (BMS Path 아래에 추가하세요. Table URL 말고!)
곡이나 패턴을 찾고 싶다면, [곡/패턴 다운받기](Downloading-Songs) 항목을 참고하세요.

[난이도표](Difficulty-Tables)를 추가하려면, Table URL에 주소를 추가한 후 `Load difficulty table` 을 눌러 로드하세요.

액시즈 입력 방식의 IIDX 컨트롤러를 사용할 경우 `Input` 탭의 `ANALOG SCRATCH`를 켜 주세요.

`Play Option`에 있는 것들은 대부분 게임 내에서 수정 가능합니다.

[LITONE5](https://desout2.000webhostapp.com/litone5-beatoraja/), LITONE6(WIP) 나 [Brook](https://twitter.com/isocosa/status/1084583459266412544)과 같은 스킨을 적용하는 것도 추천합니다. ~~기본 스킨은 좀 구리거든요.~~ 0.8.0에서 훌륭한 modernchic 스킨이 기본값이 되었습니다! `Skin` 탭에서 스킨을 고를 수 있습니다.
>역주: [LITONE5](https://desout2.000webhostapp.com/litone5-beatoraja/)를 사용하실 경우 95jack님의 [한글화 스킨](https://1drv.ms/u/s!AkXIRdDpcRM1wDAbZWdq95DotWPf)을 덮어씌울 수 있기 때문에 이쪽을 추천합니다.

2P에서 플레이할 경우(턴테이블이 우측) 스킨 세팅에서 2P로 변경 가능합니다.


### 인게임 (선곡창에서):

키보드 6을 눌러 키세팅을 여세요.

키세팅창에서 START와 SELECT 버튼의 매핑을 확인할 수 있습니다. (기본값은 키보드 Q와 W). START, SELECT 또는 START+SELECT를 누르고 있으면 3가지 플레이 옵션 창을 확인 가능한데요. 플레이 옵션은 웬만해선 여기서 만지면 됩니다.

F12를 눌러 인게임에서 스킨 설정을 열 수 있습니다.


### 인게임 (플레이 중에):

곡 시작 전에, 배속 관련 설정을 할 시간이 주어집니다.
- START를 두 번 눌러 SUDDEN+ 레인커버 켜기
- START를 누른 채로 턴테이블을 돌려 레인커버의 높이 조절 (흰색 숫자)
- SELECT를 누른 채로 턴테이블을 돌려 녹색 숫자 조절 (스크롤 속도 / 배속 조절과 연관)

설정 중에는 곡이 시작되지 않습니다.
sudden+, 스크롤 속도 및 녹색 숫자(녹숫)에 관한 자세한 설명은 [녹색 숫자](Green-Number)를 참고하세요.


# 메뉴 이동하기

턴테이블(윗방향 스크래치/아랫방향 스크래치)을 사용해서 메뉴 간 이동이 가능합니다.

표기: 왼쪽부터 순서대로 1번 키~7번 키 로 표기합니다. 1,3,5,7번 키가 흰색, 2,4,6번 키가 검은색입니다.

보통은 흰 버튼이 앞으로 가기, 검은 버튼이 뒤로 가기입니다.
비토라자에서는, 각 버튼마다 조금 다른 용도가 있습니다.

- 1번 키: 앞으로 가기 / 곡 시작
- 3번 키: 앞으로 가기 / 연습 모드에서 곡 시작
- 5번 키: 앞으로 가기 / 오토 플레이 시작
- 7번 키: 앞으로 가기 / 선택한 리플레이 재생
- 2,4번 키: 뒤로 가기 / 정렬 방식 변경(최상위 디렉토리에 있을 경우)
- 6번 키: 리플레이 선택


# 자주 묻는 질문


### beatoraja 시작이 안 돼요 - beatoraja-config.bat가 열리자마자 바로 꺼져요

.bat파일이 꺼지기 전에, 무엇이 문제인지 에러 메시지가 나옵니다. 읽기도 전에 꺼져 버려서 문제죠.

에러 메시지를 읽으려면 두 가지 방법이 있는데:
1. 명령 프롬프트에서 beatoraja 디렉토리로 가서, `beatoraja-config.bat`를 입력하여 beatoraja를 실행하세요. 명령 프롬프트는 자동으로 닫히지 않기 때문에, 메시지를 읽을 수 있습니다.
2. 메모장 같은 텍스트 에디터로 beatoraja-config.bat를 열고, 맨 마지막에 엔터 누르고 `pause`를 입력하세요. 이렇게 하면 창이 닫히기 이전에 "계속하려면 아무 키나 입력하세요" 를 띄웁니다. 에러를 해결한 후에는 pause를 도로 지워 주세요.

아래는 흔히 마주치는 에러입니다:

##### 1. java not found
- Java가 설치되지 않았거나, 설치되었지만 PATH 환경 변수에 추가되지 않은 경우입니다. 환경 변수에 java를 추가하는 방법을 모르겠다면, 자바를 재설치하면 자동으로 추가됩니다.

##### 2. Invalid maximum heap size: -Xmx4g
- 32비트 java를 쓰고 계시군요. Beatoraja에는 64비트 java를 권장합니다.
- 깔려있는 java가 몇 비트인지 확인하려면, 명령 프롬프트 (윈도우키+R, "cmd" 입력 후 엔터)를 켜서 `java -version`을 입력하세요. 64비트 java를 사용 중이라면 `64-Bit Server VM` 머시깽이가 나옵니다. 그렇지 않다면 32비트입니다.
- 32비트 java로도 beatoraja를 돌릴 수는 있는데요, beatoraja-config.bat에서 `-Xmx4g` 플래그를 지우면 됩니다. 단 이렇게 하면 beatoraja가 사용 가능한 메모리가 4GB가 아닌 기본치 1GB가 되기 때문에, 추천드리진 않습니다.

##### 3. beatoraja.jar is not found
- beatoraja-config.bat과 같은 폴더에 beatoraja.jar가 있어야 합니다. beatoraja.jar가 없다면, 아마 게임 본체가 아니라 소스 코드를 다운로드하신 걸 겁니다. beatoraja.jar가 게임 실행 파일이기 때문에, 반드시 필요합니다.


### 곡을 추가했는데, 게임을 켜도 폴더가 없어요

가능성이 몇 가지 있습니다.

#### 곡 추가 시에 에러가 난 경우
명령 프롬프트 창에서 에러가 마구 뜨고 곡 추가과정이 갑자기 중지된다면 이 경우일 겁니다.
- 이렇게 됐을 경우, 충돌의 원인이 되는 bms를 찾아내는 것이 급선무입니다.
-  만약 범인을 찾았다면, 개발자들에게 보고해서 문제를 식별하는 것을 도와주세요!

#### BMS 폴더가 곡 폴더와 같은 디렉토리에 있는 경우
선곡창에 곡만 몇 개 나오고 폴더가 보이지 않는다면 이 경우일 겁니다.
- BMS곡 폴더를 하위폴더 옆에 두지 마세요. 곡 폴더와 하위폴더를 구분하지 못할 수 있습니다.

    곡 폴더와 하위폴더를 함께 둔 모습입니다. 이렇게 하지 마세요.
    ```
    BMS
    |-> BOFU2016
    |-> song1
    '-> song2
    ```
    대신 이렇게 정리해 주세요:
    ```
    BMS
    |-> BOFU2016
    '-> Misc Songs
        |-> song1
        '-> song2
    ````