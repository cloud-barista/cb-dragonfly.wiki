
gRPC 서버 및 사용법
--
* CB-Dragonfly FW는 REST API 서버, gRPC 서버를 지원 (구동 시 두 개의 서버가 모두 구동)
* REST API 서버 기본 포트 `9090`, gRPC 서버 기본 포트 `9999`
* cb-dragonfly FW에서 `grpc_conf.yaml` 파일을 수정해 gRPC 서버 정보 설정

* grpc_config.yaml
```#### gRPC Config for cb-dragonfly ####
grpcServer:
  ip: 0.0.0.0
  port: 9999
```

CBMON CLI 사용 예제
--
* cbmon get config
* 예제 결과값
```
{
  "common": {
    "agent_interval": 2,
    "collector_interval": 10,
    "max_host_count": 5,
    "monitoring_policy": "agentCount"
  }
}
```

gRPC 서버 제공 기능
--
CB-Dragonfly FW 모니터링 정책 설정 및 조회 기능 제공
수집된 모니터링 메트릭 조회 기능 제공 (지원 모니터링 메트릭: VM 모니터링, 온디멘드 모니터링, MCIS 모니터링)

|Resource | Command|
|:--------|:--------|
|  |  version |
| [resource]  |  help |
| config | get / set / reset |
| metric | get |
| ondemand-metric | get |
| mcis-metric | get |
