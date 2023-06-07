## MCIS(VM) 모니터링 메트릭
<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=11>Cpu</td>
            <td>cpu_utilization</td>
            <td>CPU 활용률</td>
        </tr>
        <tr>
            <td>cpu_system</td>
            <td>시스템 모드에서의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_idle</td>
            <td>유휴 작업에 걸린 CPU 시간</td>
        </tr>
        <tr>
            <td>cpu_iowait</td>
            <td>CPU의 I/O 관련 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_hintr</td>
            <td>CPU의 인터럽트 처리 시간</td>
        </tr>
        <tr>
            <td>cpu_sintr</td>
            <td>CPU의 softirq 처리 시간</td>
        </tr>
        <tr>
            <td>cpu_user</td>
            <td>유저 모드에서의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_nice</td>
            <td>유저 모드에서 낮은 우선 순위의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_steal</td>
            <td>가상 환경에서 구동 중인 다른 OS의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_guest</td>
            <td>Guest OS를 위한 Virtual CPU 구동 시간</td>
        </tr>
        <tr>
            <td>cpu_guest_nice</td>
            <td>우선 순위가 정해진 Guest OS를 위한 Virtual CPU 구동 시간</td>
        </tr>
        <tr>
            <td>CpuFreq</td>
            <td>cpu_speed</td>
            <td>CPU 처리 속도</td>
        </tr>
        <tr>
            <td rowspan=7>Memory</td>
            <td>mem_utilization</td>
            <td>메모리 활용률</td>
        </tr>
        <tr>
            <td>mem_total</td>
            <td>메모리 총 용량</td>
        </tr>
        <tr>
            <td>mem_used</td>
            <td>사용 중인 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_free</td>
            <td>유휴 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_shared</td>
            <td>공유 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_buffers</td>
            <td>메모리 버퍼 용량</td>
        </tr>
        <tr>
            <td>mem_cached</td>
            <td>메모리 캐시 용량</td>
        </tr>
        <tr>
            <td rowspan=8>Network</td>
            <td>bytes_in</td>
            <td>네트워크 수신 바이트 총 크기</td>
        </tr>
        <tr>
            <td>bytes_out</td>
            <td>네트워크 송신 바이트 총 크기</td>
        </tr>
        <tr>
            <td>pkts_in</td>
            <td>인터페이스 수신 패킷 수</td>
        </tr>
        <tr>
            <td>pkts_out</td>
            <td>인터페이스 송신 패킷 수</td>
        </tr>
        <tr>
            <td>errors_in</td>
            <td>인터페이스에서 감지한 총 수신 오류 수</td>
        </tr>
        <tr>
            <td>errors_out</td>
            <td>인터페이스에서 감지한 총 전송 오류 수</td>
        </tr>
        <tr>
            <td>drops_in</td>
            <td>인터페이스에서 삭제한 총 수신 패킷 수</td>
        </tr>
        <tr>
            <td>drops_out</td>
            <td>인터페이스에서 삭제한 총 전송 패킷 수</td>
        </tr>
        <tr>
            <td rowspan=10>Disk</td>
            <td>disk_utilization</td>
            <td>디스크 사용률</td>
        </tr>
        <tr>
            <td>disk_total</td>
            <td>디스크의 총 용량</td>
        </tr>
        <tr>
            <td>disk_used</td>
            <td>디스크의 사용중인 용량</td>
        </tr>
        <tr>
            <td>disk_free</td>
            <td>디스크의 남은 용량</td>
        </tr>
        <tr>
            <td>kb_read</td>
            <td>블록 디바이스의 Read 바이트 크기</td>
        </tr>
        <tr>
            <td>kb_written</td>
            <td>블록 디바이스의 Write 바이트 크기</td>
        </tr>
        <tr>
            <td>ops_read</td>
            <td>디스크 읽기 시간 및 성능</td>
        </tr>
        <tr>
            <td>ops_write</td>
            <td>디스크 쓰기 시간 및 성능</td>
        </tr>
        <tr>
            <td>read_time</td>
            <td>디스크 읽기 시간</td>
        </tr>
        <tr>
            <td>write_time</td>
            <td>디스크 쓰기 시간</td>
        </tr>
    </tbody>
</table>

## MCIS (특화) 모니터링 메트릭

<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Cpu</td>
            <td>CpuS</td>
            <td>단일 cpu 처리 성능</td>
        </tr>
        <tr>
            <td>CpuM</td>
            <td>다수 cpu 처리 성능</td>
        </tr>
        <tr>
            <td rowspan=2>Memory</td>
            <td>MemR</td>
            <td>초당 메모리 읽기 속도</td>
        </tr>
        <tr>
            <td>MemW</td>
            <td>초당 메모리 쓰기 속도</td>
        </tr>
        <tr>
            <td rowspan=2>File I/O</td>
            <td>FioR</td>
            <td>초당 파일 읽기 속도</td>
        </tr>
        <tr>
            <td>FioW</td>
            <td>초당 파일 쓰기 속도</td>
        </tr>
        <tr>
            <td rowspan=4>Database</td>
            <td>InitDB</td>
            <td>데이터베이스 생성 시간</td>
        </tr>
        <tr>
            <td>ResetDB</td>
            <td>데이터베이스 삭제 시간</td>
        </tr>
        <tr>
            <td>DBR</td>
            <td>초당 데이터베이스 읽기 속도(OLAP)</td>
        </tr>
        <tr>
            <td>DBW</td>
            <td>초당 데이터베이스 쓰기 속도(OLTP)</td>
        </tr>
        <tr>
            <td rowspan=2>Network</td>
            <td>RTT</td>
            <td>단일 에이전트(VM)와의 통신 속도</td>
        </tr>
        <tr>
            <td>MRTT</td>
            <td>여러 에이전트(VM)와의 통신 속도</td>
        </tr>
        <tr>
            <td rowspan=5>Process</td>
            <td>User</td>
            <td>프로세스를 실행시킨 User 이름</td>
        </tr>
        <tr>
            <td>Pid</td>
            <td>프로세스 아이디</td>
        </tr>
        <tr>
            <td>CPU Usage</td>
            <td>프로세스가 사용 중인 CPU</td>
        </tr>
        <tr>
            <td>Memory Usage</td>
            <td>프로세스가 사용 중인 메모리</td>
        </tr>
        <tr>
            <td>Command</td>
            <td>프로세스를 실행시킨 명령어</td>
        </tr>
        <tr>
            <td rowspan=4>Network</td>
            <td>Destination IP</td>
            <td>송신 중인 목적지 IP</td>
        </tr>
        <tr>
            <td>Packet_cnt</td>
            <td>송신 중인 패킷 개수</td>
        </tr>
        <tr>
            <td>Packet_bytes</td>
            <td>송신 중인 패킷들의 크기</td>
        </tr>
        <tr>
            <td>MSG</td>
            <td>송신 현황 시스템 메세지</td>
        </tr>
    </tbody>
</table>

## WINDOW VM 모니터링 메트릭
<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=11>Cpu</td>
            <td>cpu_utilization</td>
            <td>CPU 활용률</td>
        </tr>
        <tr>
            <td>cpu_system</td>
            <td>시스템 모드에서의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_idle</td>
            <td>유휴 작업에 걸린 CPU 시간</td>
        </tr>
        <tr>
            <td>cpu_iowait</td>
            <td>CPU의 I/O 관련 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_hintr</td>
            <td>CPU의 인터럽트 처리 시간</td>
        </tr>
        <tr>
            <td>cpu_sintr</td>
            <td>CPU의 softirq 처리 시간</td>
        </tr>
        <tr>
            <td>cpu_user</td>
            <td>유저 모드에서의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_nice</td>
            <td>유저 모드에서 낮은 우선 순위의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_steal</td>
            <td>가상 환경에서 구동 중인 다른 OS의 CPU 점유 시간</td>
        </tr>
        <tr>
            <td>cpu_guest</td>
            <td>Guest OS를 위한 Virtual CPU 구동 시간</td>
        </tr>
        <tr>
            <td>cpu_guest_nice</td>
            <td>우선 순위가 정해진 Guest OS를 위한 Virtual CPU 구동 시간</td>
        </tr>
        <tr>
            <td rowspan=7>Memory</td>
            <td>mem_utilization</td>
            <td>메모리 활용률</td>
        </tr>
        <tr>
            <td>mem_total</td>
            <td>메모리 총 용량</td>
        </tr>
        <tr>
            <td>mem_used</td>
            <td>사용 중인 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_free</td>
            <td>유휴 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_shared</td>
            <td>공유 메모리 용량</td>
        </tr>
        <tr>
            <td>mem_buffers</td>
            <td>메모리 버퍼 용량</td>
        </tr>
        <tr>
            <td>mem_cached</td>
            <td>메모리 캐시 용량</td>
        </tr>
        <tr>
            <td rowspan=8>Network</td>
            <td>bytes_in</td>
            <td>네트워크 수신 바이트 총 크기</td>
        </tr>
        <tr>
            <td>bytes_out</td>
            <td>네트워크 송신 바이트 총 크기</td>
        </tr>
        <tr>
            <td>pkts_in</td>
            <td>인터페이스 수신 패킷 수</td>
        </tr>
        <tr>
            <td>pkts_out</td>
            <td>인터페이스 송신 패킷 수</td>
        </tr>
        <tr>
            <td>errors_in</td>
            <td>인터페이스에서 감지한 총 수신 오류 수</td>
        </tr>
        <tr>
            <td>errors_out</td>
            <td>인터페이스에서 감지한 총 전송 오류 수</td>
        </tr>
        <tr>
            <td>drops_in</td>
            <td>인터페이스에서 삭제한 총 수신 패킷 수</td>
        </tr>
        <tr>
            <td>drops_out</td>
            <td>인터페이스에서 삭제한 총 전송 패킷 수</td>
        </tr>
        <tr>
            <td rowspan=10>Disk</td>
            <td>disk_utilization</td>
            <td>디스크 사용률</td>
        </tr>
        <tr>
            <td>disk_total</td>
            <td>디스크의 총 용량</td>
        </tr>
        <tr>
            <td>disk_used</td>
            <td>디스크의 사용중인 용량</td>
        </tr>
        <tr>
            <td>disk_free</td>
            <td>디스크의 남은 용량</td>
        </tr>
        <tr>
            <td>kb_read</td>
            <td>블록 디바이스의 Read 바이트 크기</td>
        </tr>
        <tr>
            <td>kb_written</td>
            <td>블록 디바이스의 Write 바이트 크기</td>
        </tr>
        <tr>
            <td>read_time</td>
            <td>디스크 읽기 시간</td>
        </tr>
        <tr>
            <td>write_time</td>
            <td>디스크 쓰기 시간</td>
        </tr>
    </tbody>
</table>

## WINDOW MCIS 모니터링 메트릭

<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Network</td>
            <td>RTT</td>
            <td>단일 에이전트(VM)와의 통신 속도</td>
        </tr>
        <tr>
            <td>MRTT</td>
            <td>여러 에이전트(VM)와의 통신 속도</td>
        </tr>
    </tbody>
</table>

## MCK8S 모니터링 메트릭
<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>상세 메트릭 분류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
    <tr>
        <td rowspan=13>Node</td>
        <td>CPU</td>
        <td>cpu_usage_core_nanoseconds</td>
        <td>클러스터 구성 노드의 CPU 사용량</td>
    </tr>
    <tr>
        <td rowspan=4>Memory</td>
        <td>memory_usage_bytes</td>
        <td>클러스터 구성 노드의 Memory 사용량</td>
    </tr>
    <tr>
        <td>memory_available_bytes</td>
        <td>클러스터 구성 노드의 Memory 유휴량</td>
    </tr>
    <tr>
        <td>memory_working_set_bytes</td>
        <td>클러스터 구성 노드의 쿠버네티스 구동 관련 메모리 사용량</td>
    </tr>
    <tr>
        <td>memory_rss_bytes</td>
        <td>클러스터 구성 노드의 쿠버네티스 할당 메모리 양</td>
    </tr>
    <tr>
        <td rowspan=4>Network</td>
        <td>network_rx_bytes</td>
        <td>클러스터 구성 노드의 수신 네트워크 데이터 양</td>
    </tr>
    <tr>
        <td>network_rx_errors</td>
        <td>클러스터 구성 노드의 수신 네트워크의 에러 데이터 양</td>
    </tr>
    <tr>
        <td>network_tx_bytes</td>
        <td>클러스터 구성 노드의 송신 네트워크 데이터 양</td>
    </tr>
    <tr>
        <td>network_tx_errors</td>
        <td>클러스터 구성 노드의 송신 네트워크 에러 데이터 양</td>
    </tr>
    <tr>
        <td rowspan=4>Filesystem</td>
        <td>fs_capacity_bytes</td>
        <td>클러스터 구성 노드의 파일 시스템 전체 용량</td>
    </tr>
    <tr>
        <td>fs_used_bytes</td>
        <td>클러스터 구성 노드의 파일 시스템 전체 사용량</td>
    </tr>
    <tr>
        <td>runtime_image_fs_capacity_bytes</td>
        <td>클러스터 구성 노드 컨테이너 런타임의 파일 시스템 전체 용량</td>
    </tr>
    <tr>
        <td>runtime_image_fs_usage_bytes</td>
        <td>클러스터 구성 노드 컨테이너 런타임의 파일 시스템 전체 사용량</td>
    </tr>
    <tr>
        <td rowspan=12>Pod</td>
        <td>CPU</td>
        <td>cpu_usage_nanocores</td>
        <td>파드 내부 컨테이너들의 CPU 사용량</td>
    </tr>
    <tr>
        <td rowspan=3>Memory</td>
        <td>memory_usage_bytes</td>
        <td>파드 내부 컨테이너들의 Memory 사용량</td>
    </tr>
    <tr>
        <td>memory_rss_bytes</td>
        <td>파드 내부 컨테이너들의 애플리케이션 할당 메모리 양</td>
    </tr>
    <tr>
        <td>memory_working_set_bytes</td>
        <td>파드 내부 컨테이너들의 애플리케이션 메모리 사용량</td>
    </tr>
    <tr>
        <td rowspan=4>Network</td>
        <td>rx_bytes</td>
        <td>파드의 수신 네트워크 데이터 크기</td>
    </tr>
    <tr>
        <td>rx_errors</td>
        <td>파드의 수신 네트워크 에러 데이터 크기</td>
    </tr>
    <tr>
        <td>tx_bytes</td>
        <td>파드의 송신 네트워크 데이터 크기</td>
    </tr>
    <tr>
        <td>tx_errors</td>
        <td>파드의 송신 네트워크 에러 데이터 크기</td>
    </tr>
    <tr>
        <td rowspan=4>Filesystem</td>
        <td>rootfs_capacity_bytes</td>
        <td>파드 내부 Root 파일 시스템의 전체 용량</td>
    </tr>
    <tr>
        <td>rootfs_used_bytes</td>
        <td>파드 내부 Root 파일 시스템의 사용량</td>
    </tr>
    <tr>
        <td>logsfs_capacity_bytes</td>
        <td>파드 로그 저장 파일 시스템 전체 용량</td>
    </tr>
    <tr>
        <td>logsfs_usage_bytes</td>
        <td>파드 로그 저장 파일 시스템 사용량</td>
    </tr>
    <tr>
        <td rowspan=9>Cluster</td>
        <td rowspan=2>Storage</td>
        <td>pod_capacity</td>
        <td>클러스터 파드 생성 전체 용량</td>
    </tr>
    <tr>
        <td>pod_available</td>
        <td>클러스터 파드 생성 가용량</td>
    </tr>
    <tr>
        <td rowspan=2>Network</td>
        <td>master_worker_rtt</td>
        <td>클러스터 워커노드와 apiserver 사이의 평균 통신 시간</td>
    </tr>
    <tr>
        <td>worker_worker_rtt</td>
        <td>클러스터 워커 노드 사이 평균 통신 시간</td>
    </tr>
    <tr>
        <td rowspan=2>Filesystem</td>
        <td>file_read_speed</td>
        <td>클러스터 평균 파일 읽기 속도</td>
    </tr>
    <tr>
        <td>file_write_speed</td>
        <td>클러스터 평균 파일 쓰기 속도</td>
    </tr>
    </tbody>
</table>

## MCK8S 특화 모니터링 메트릭
<table>
    <thead>
        <tr>
            <th>분류</th>
            <th>메트릭 종류</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Pod</td>
            <td>pod_capacity</td>
            <td>클러스터의 파드 생성 전체 용량</td>
        </tr>
        <tr>
            <td>pod_available</td>
            <td>클러스터의 파드 생성 가용량</td>
        </tr>
        <tr>
            <td rowspan=2>File I/O</td>
            <td>file_read_speed</td>
            <td>클러스터의 평균 파일 읽기 속도</td>
        </tr>
        <tr>
            <td>file_write_speed</td>
            <td>클러스터의 평균 파일 쓰기 속도</td>
        </tr>
        <tr>
            <td rowspan=2>Network</td>
            <td>master_worker_rtt</td>
            <td>클러스터의 워커 노드와 API 서버 사이의 평균 통신 시간</td>
        </tr>
        <tr>
            <td>worker_worker_rtt</td>
            <td>클러스터의 워커 노드 사이의 평균 통신 시간</td>
        </tr>
    </tbody>
</table>