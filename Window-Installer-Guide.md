- Window OS 환경의 VM을 모니터링 하기 위한 Installer 이며 Cappuccino 버전까지만 활용 가능하다.
- Window Agent Monitoring Installer 설치 방법은 다음과 같다.
  - Window Power Shell을 구동 후 Installer 설치 API 요청
    ```
    curl http://{{server ip}}:9090/dragonfly/installer/cbinstaller.zip
    ```
  - 입력 예시
    ![Picture1](https://user-images.githubusercontent.com/51115778/130013883-008105a9-0583-4003-afb7-5b8d49eed4d0.png)
- Window Installer 는 Monitoring Agent 설치 후 Window Service 등록 및 Agent 구동까지 지원한다.
  ![Picture2](https://user-images.githubusercontent.com/51115778/130020118-dca95f02-0e9b-4a1b-ae84-e9e271a2992e.png)