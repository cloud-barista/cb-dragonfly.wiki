
## CB-Dragonfly 연동 클라우드 현황 및 시험 정보 (v0.3.11)
- v0.4.0 릴리스 타겟: AWS, Azure, GCP, Alibaba, Cloudit

## CB-Dragonfly FW 의존성 및 버전
- CB-Spider: https://github.com/cloud-barista/cb-spider/tree/v0.3.19
- CB-Tumblebug: https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.3.12

## CB-Dragonfly FW 연동 현황

Supported CloudOS:

  | CloudOS(CSP)      | 시험현황 (에이전트 설치/모니터링 수집) |
  |:-------------:|:-------------:
| **Amazon Web Services** | 완료 |
| **Microsoft Azure** | 완료(일부이슈존재) |
| **Google Cloud Platform**      | - | 
| **Alibaba Cloud** |  -       |
| **Innogrid Cloudit** |  진행중  |
  | OpenStack Platform |  진행중(일부이슈존재)      |

## CB-Tumblebug FW 기능 테스트 현황
  | 기능     | 시험현황 |
  |:-------------:|:-------------:|
  | 에이전트 설치      | 진행중(Cloudit)|
  | MCIS 모니터링      | 완료|
  | VM 모니터링      | 완료|
  | 이벤트 핸들러 관리 기능      |완료|
  | 알람 기능      |완료|
  | 알람 연동 (Slack)      | 완료|
  | 알람 연동 (SMTP)      | 진행중|