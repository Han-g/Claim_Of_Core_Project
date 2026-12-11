# Claim of Core

Unreal Engine 클라이언트와 C++ IOCP 서버를 연결한 팀 기반 온라인 액션 게임.

| 항목 | 내용 |
|---|---|
| 개발 형태 | 3인 협업 프로젝트 |
| 개발 기간 | 2025.11 ~ 2026.06 |
| 클라이언트 | Unreal Engine, C++ |
| 서버 | C++, Windows IOCP, TCP |
| 문서·개발 방침 | 협업 결과 보존. 추가 기능 개발 계획 없음 |

> 문서 기준: 2026-11-01. 구현 상태는 소스 검토 기준이며, 이 문서 갱신 과정에서 빌드·플레이·성능 실험을 새로 실행하지 않았습니다.

## 1. 프로젝트 소개

플레이어가 역할과 팀을 선택하고, 맵별 환경 요소와 아이템을 활용해 라운드를 진행하는 온라인 게임입니다. 접속·로그인·방 입장부터 경기와 결과 처리까지 클라이언트와 서버를 연결했습니다.

이 README의 기능 목록은 팀 전체 결과물입니다. 개인 담당 범위는 4절에 따로 기록했습니다.

## 2. 실행·시연 방법

소스에 기록된 실행 환경은 다음과 같습니다.

| 구성 | 진입점 / 준비 사항 |
|---|---|
| Unreal 클라이언트 | [Claim_Of_Core.uproject](https://github.com/Han-g/Claim_Of_Core_Project/blob/master/MainClient_Codes/Claim_Of_Core/Claim_Of_Core.uproject); EngineAssociation 5.7 |
| C++ 서버 | [MainServer.slnx](https://github.com/Han-g/Claim_Of_Core_Project/blob/master/UnrealConnectServer_last/MainServer/MainServer/MainServer.slnx); 프로젝트의 PlatformToolset은 v145 |
| 서버 설정 | [server_config.ini.example](https://github.com/Han-g/Claim_Of_Core_Project/blob/master/UnrealConnectServer_last/MainServer/MainServer/server_config.ini.example)를 참고해 로컬 설정 준비 |
| 부하 도구 | [StressClient 안내](https://github.com/Han-g/Claim_Of_Core_Project/blob/master/Tool/StressClient/README_StressClient.md) |

1. 팀에서 사용한 엔진·컴파일러와 필요한 플러그인, DB 실행 환경을 준비합니다.
2. 설정 예제를 바탕으로 로컬 서버 설정과 DB를 준비하고 서버를 실행합니다.
3. 클라이언트의 접속 대상을 실행 중인 서버에 맞춥니다.
4. 로그인 후 방에 입장하고, 역할 선택과 준비를 거쳐 경기를 시작합니다.

DB 준비 절차와 팀 최종 배포본 링크는 추가로 정리할 예정입니다. 로컬 설정에는 실행 환경에 맞는 접속 정보를 사용합니다.

기본 조작은 이동 WASD, 시점 마우스, 공격 왼쪽 클릭, 점프 Space, 아이템 획득 F, 역할 스킬 C입니다. 최종 배포본의 조작은 팀 플레이 안내와 함께 확인합니다.

## 3. 현재 구현된 기능

| 영역 | 소스에서 확인한 구현 |
|---|---|
| 접속·로비 | 접속, 로그인·회원가입 요청, 방 생성·입장·퇴장 |
| 경기 진행 | 역할·팀 구분, 준비 상태, 맵 로딩과 라운드 진행 |
| 플레이 | 이동, 공격, 피해, 사망, 아이템, 역할 스킬 관련 처리 |
| 맵 환경 | 건물 잔해, 얼음 바닥·고드름, 정글 독안개, 우주 블랙홀, 하늘섬 관련 처리 |
| 동기화 | 클라이언트 입력 송신, 서버 상태·이벤트 수신, 원격 객체 반영 |
| 개발 도구 | 접속·계정·방·이동 시나리오용 StressClient |

기능별 최종 동작과 시연 가능한 맵 범위는 팀 최종 배포본을 기준으로 확정합니다.

## 4. 담당 범위와 사용 자료

이 저장소는 3인 협업 프로젝트의 전체 결과물입니다.

### Han-g 담당

- 서버 구축
- 클라이언트 동기화
- 맵 작업
- 캐릭터 에셋 작업
- 애니메이션 작업

팀 전체 구현 기능과 위 개인 담당 범위를 구분합니다. 담당 파일·작업 기록, 팀원별 세부 분담, 직접 제작·수정한 에셋과 외부 자료의 출처는 추가로 정리할 예정입니다.

외부 에셋과 엔진·플러그인의 사용 조건은 각 원본을 따릅니다.

## 5. 핵심 구조와 설계

```text
Unreal 입력·UI
  → ClientNetworking의 송신 명령 큐
  → 네트워크 워커 / TCP
  → IOCP 완료 처리 · 패킷 분배
  → SessionManager / RoomManager / GameLogic
  → 상태 스냅샷 · 게임 이벤트
  → 클라이언트 이벤트 큐
  → 게임 스레드에서 캐릭터·맵·UI 반영
```

- 네트워크 송수신 작업과 Unreal 게임 스레드의 화면 반영을 구분합니다.
- 서버는 세션·방·게임 로직·DB 관련 코드를 별도 단위로 구성합니다.
- 맵 환경과 전투는 상태 패킷 및 이벤트를 통해 연결합니다.

[서버·클라이언트 흐름 문서](https://github.com/Han-g/Claim_Of_Core_Project/blob/master/ClaimOfCore_Server.md)는 구조를 이해하는 참고 자료입니다. 과거 함수 설명과 현재 코드가 다른 부분은 최종 소스를 기준으로 읽습니다.

## 6. 문제 해결과 검증 기록

| 주제 | 현재 남아 있는 근거 | 문서화 상태 |
|---|---|---|
| 클라이언트 동기화 | 송수신 워커, 이벤트 큐, 원격 객체 처리 코드 | 문제 해결 과정과 전후 영상 추가 예정 |
| 서버 검증 | StressClient 코드와 시나리오 안내 | 실제 측정 환경·동시 접속·지연 결과 미첨부 |
| 맵·캐릭터·애니메이션 | 프로젝트 내 관련 코드와 에셋 | 개인 작업 과정과 적용 장면 추가 예정 |

StressClient의 존재만으로 특정 동시 접속 수나 지연 성능을 보장하지 않습니다. 측정 자료를 추가할 때 실제 수행한 조건과 결과를 함께 기록합니다.

## 7. 현재 제한과 다음 작업

추가 기능 개발이나 구조 변경은 진행하지 않습니다. 협업 결과를 현재 상태로 보존하고, 다음 문서 자료만 정리합니다.

- [ ] 팀 최종 배포본과 플레이 영상 연결
- [ ] 개인 담당 파일·작업 기록 연결
- [ ] 개발 환경과 DB 준비 절차 정리
- [ ] 팀원·외부 에셋 출처 표기
- [ ] 현재 코드와 배포본 사이의 차이, 알려진 제한 기록

---

저장소: [Claim_Of_Core_Project](https://github.com/Han-g/Claim_Of_Core_Project)
