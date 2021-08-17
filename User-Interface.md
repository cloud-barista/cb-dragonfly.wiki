- ### CB-Dragonfly User Interface 종류

  - *CB-Dragonfly Window Installer*
    - AdminWeb Tool은 웹 기반 자원 관리 및 Spider와 CSP 사이의 자원 맵핑 관리 등을 제공하는 GUI 도구이다.
    - AdminWeb Tool은 자원 생성 시 기본 입력 값을 제공함으로써 처음 사용자에게 편의성을 제공한다. 

  - *CB-Dragonfly CLI Tool*
    - CB-Spider는 터미널 환경 사용자를 위한 CLI 도구인 spctl을 제공한다. 
    - spctl은 yaml 또는 json 형식의 입출력을 선택적으로 활용이 가능하다.

  - *CB-Dragonfly REST API* 
    - CB-Spider는 REST(Representational State Transfer) 환경 개발자를 위한 REST API를 제공한다. 
    - REST API를 위한 별도 라이브러리를 제공하지 않으며, 개발 언어별 REST 표준 라이브러리를 활용할 수 있다.

  - *CB-Dragonfly GRPC API*
    - CB-Spider는 Go 언어 개발자를 위한 Go API를 제공하며, 전용 클라이언트 라이브러리를 제공한다. 
    - Go API는 gRPC(google RPC) 기반으로 개발되었으며, 통신 속도가 빠르고 개발 언어 확장이 가능하다. 