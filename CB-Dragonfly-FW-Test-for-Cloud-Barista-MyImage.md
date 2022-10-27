#### [CB-Dragonfly 태그] https://github.com/cloud-barista/cb-dragonfly/releases/tag/v0.6.7

#### [CB-Dragonfly 테스트 환경]
- Goland 기반 바이너리 구동 환경

#### [테스트 연동 프레임워크]s
- CB-Spider [v0.6.13](https://github.com/cloud-barista/cb-spider/tree/v0.6.13)

#### [테스트 도구]
- __[Dragonfly API 문서 참고](https://documenter.getpostman.com/view/11342380/2s8YCjCrNP)__
- __[Spider Admin 웹도구 가이드 문서](https://github.com/cloud-barista/cb-spider/wiki/CB-Spider-AdminWeb-%EB%8F%84%EA%B5%AC-%EC%86%8C%EA%B0%9C-%EB%B0%8F-%ED%99%9C%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C(Korean))__

#### [테스트 방법]
1. CB-Spider Admin Web 기반 Azure 연동 및 VM 생성
2. CB-DF 기반 에이전트 생성
3. CB-Spider Admin Web 기반 My-Image 생성 후 VM 생성
4. Influx DB 수집 데이터 확인 및 Postman API 기반 기능 확인

#### [주안점]
| 번호  | 내용                                                                                  | 통과 여부                               |
|-----|-------------------------------------------------------------------------------------|-------------------------------------|
| 1   | 정상적으로 에이전트가 구동하는가?                                                                  | <span style="color:green">가능</span> |
| 2   | Kafka 메세지 큐로 수집된 모니터링 메트릭이 전달 되는가?                                                  | <span style="color:green">가능</span> |
| 3   | DF에서 두 에이전트를 구별 가능한가?                                                               | <span style="color:red">불가능</span>  |
| 4   | DF의 수집기(콜렉터)가 Kafka로부터 두 에이전트의 수집데이터를 구별 및 수집 가능한가?                                 | <span style="color:red">불가능</span>  |
| 6   | DF를 통해 새로 생성된 에이전트 삭제할 경우 정상 삭제가 가능한가?                                              | <span style="color:green">가능</span> |
| 5   | MY-Image 기반 VM 생성 후 기존 VM 삭제 시 모니터링 데이터 수집이 가능한가?                                   | <span style="color:green">가능</span> |
| 7   | MY-Image 기반 VM 생성 후 기존 VM 삭제 시 수집된 모니터링 데이터에서 MCIS, Namespace 등 정상적으로 에이전트가 구별 되는가? | <span style="color:red">불가능</span>  |






