# PTP proposal 전달 확인 (participant A → B)

같은 synchronizer 에 연결된 participant A, B 가 있을 때 확인하는 내용입니다.
B 에 온보딩할 party 의 PartyToParticipant(PTP) proposal 을 **A 에만** 제출하면,
B 가 서명하기 전이라도 synchronizer 를 거쳐 B 의 topology store 에 pending 상태로 들어오는지 봅니다.

루트 `docker-compose.yaml` 위에 participant B 를 얹는 override 로 구성했습니다.

## 실행

루트 README 의 사전 준비(`.env`, `./scripts/gen-keys.sh`)를 마친 뒤 리포 루트에서 실행합니다.

```sh
alias dc='docker compose -p ptp-example -f docker-compose.yaml -f examples/ptp-propagation/compose.override.yaml'

dc up -d --wait
dc logs bootstrap        # "bootstrap complete: A=... B=..." 가 보이면 A, B 모두 연결된 상태
dc run --rm console run /example/scripts/ptp-propagation.canton --no-tty
dc down -v
```

party 이름에 실행 시각이 붙으므로 같은 환경에서 여러 번 실행해도 됩니다.
검사가 하나라도 실패하면 예외를 던지고 exit code 1 로 끝납니다.

## 케이스

| 케이스 | A 에서 제안하는 호스팅 | 멀티호스팅 |
| --- | --- | --- |
| 1 | 신규 party (A namespace) → B 단독 | 아님 |
| 2 | A 에 호스팅된 기존 party → A + B | 맞음 |
| 3 | A 에 호스팅된 기존 party → B 단독 (이전) | 아님 |

케이스마다 확인하는 것은 다음과 같습니다.

1. A 에서만 `party_to_participant_mappings.propose` 실행
2. B 의 Synchronizer store 에 같은 mapping 의 proposal 이 생겼는지, 서명자가 A namespace 뿐인지, 아직 authorized 상태가 아닌지
3. B 가 같은 mapping 을 propose 해서 서명을 더하면 A, B 양쪽에서 authorized 로 바뀌는지

## 결과 (3.7.1)

세 케이스 모두 통과했습니다. 멀티호스팅 여부와 상관없이, A 에만 제출한 proposal 이 1초 안팎으로 B 의 Synchronizer store 에 pending 상태로 들어왔습니다.

```
-- after A proposed
   A proposal   serial=1 hosts=participantb:Submission signedBy=122030236d14
   B proposal   serial=1 hosts=participantb:Submission signedBy=122030236d14
   [PASS] B received pending proposal (1358ms)
   [PASS] proposal on B is signed by A only
   [PASS] target mapping not yet authorized on B
   [PASS] authorized on A after B co-signed
   [PASS] authorized on B after B co-signed
-- after B co-signed
   A authorized serial=1 hosts=participantb:Submission signedBy=12204328d6fe,122030236d14
   B authorized serial=1 hosts=participantb:Submission signedBy=12204328d6fe,122030236d14
```

- B 의 Synchronizer store 에는 sequencer 가 전달한 topology 메시지만 들어옵니다. 따라서 B 에서 보인 proposal 은 synchronizer 를 거쳐 받은 것입니다.
- pending proposal 은 synchronizer 멤버 전체에게 broadcast 됩니다. 대상 party 가 B 에 이미 호스팅돼 있을 필요가 없습니다.

## 범위 밖

이 예제의 party 들에는 contract 가 없습니다. contract 가 있는 party 를 B 로 옮기거나 B 에 추가로 호스팅하려면
ACS export/import 와 onboarding 절차가 따로 필요합니다. 이 예제는 topology proposal 이 전달되는지만 확인합니다.

## 파일

| 파일 | 역할 |
| --- | --- |
| `compose.override.yaml` | `participantb` 서비스 추가, bootstrap/console 이 이 예제의 설정과 스크립트를 쓰도록 변경 |
| `config/participant-b.conf` | participant B 노드 설정 (DB `participantb`, Admin API JWT 설정은 A 와 같음) |
| `config/postgres-init-b.sql` | `participantb` DB 생성 (postgres 볼륨을 처음 만들 때만 실행) |
| `config/remote.conf` | 원격 콘솔에 `participanta`, `participantb` 등록. 두 participant 는 같은 audience 의 토큰 하나를 씀 |
| `scripts/bootstrap.canton` | synchronizer 초기화 후 A, B 연결 |
| `scripts/ptp-propagation.canton` | 테스트 스크립트 |
