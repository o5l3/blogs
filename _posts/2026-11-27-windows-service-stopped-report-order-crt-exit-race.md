---
title: "SERVICE_STOPPED 보고와 객체 소멸이 겹쳐 생긴 Windows 서비스 종료 크래시"
excerpt: "Windows 서비스가 SERVICE_STOPPED를 알린 뒤 객체를 정리하는 순서가 메인 스레드의 CRT 종료와 겹치면 접근 위반이 난다. 로그도 덤프도 남기지 못하고 상태 필드에만 예외가 찍히던 사례를 MSDN 문서와 디스어셈블로 추적한 과정을 정리한다."
category: tech
date: 2026-11-27
author: kim-tigerj
tags: [Windows 서비스, SCM, CRT, 레이스컨디션, 디버깅, Orange Platform]
---

## 증상

Windows 11 PC 한 대에서 OS 재부팅 직전 에이전트 서비스가 정상적으로 정지(Destroy 완료 로그까지 남김)했는데, 다음 기동 때 이전 종료 상태가 "정상"이 아니라 "예외"로 읽혔다. 짧게 돌다 끝난 실행이 세 번 연속 같은 꼴로 남았고, 전부 `ServiceMain done` 로그 뒤에 기록됐다.

그런데 `exception.log`도 크래시 덤프도 없었다. 서버 쪽 크래시 기록도 없었다. 남은 흔적은 "이전 상태 = 예외"라는 상태 필드 하나뿐이었다. 이 값이 한 번 예외로 찍히면 정상 상태로의 승격이 막혀, 서버가 이 PC를 계속 불안정한 것으로 취급했다.

## 원인

서비스 종료 흐름을 코드로 추적했다.

1. `ServiceMain`이 `SERVICE_STOPPED`를 SCM에 알린다.
2. 그 직후 에이전트 객체를 `delete`해서 로거 20개를 포함한 리소스를 정리한다.

문제는 이 두 단계 사이의 순서였다. SCM 디스패처(`StartServiceCtrlDispatcher`)는 등록된 모든 서비스가 STOPPED를 보고하면 바로 반환한다. 그러면 메인 스레드는 거기서 돌아와 CRT 종료 절차(stdio 락 해제 등)와 `ExitProcess`로 들어간다. 이 메인 스레드와, STOPPED를 보고한 뒤에도 여전히 객체를 정리하고 있는 `ServiceMain` 스레드 사이에는 순서를 보장하는 코드가 전혀 없었다.

운이 나쁘면 메인 스레드의 CRT 종료가 먼저 끝난다. 그러면 전역 로그 핸들이 이미 NULL로 비워진 상태에서, 정리 중인 스레드가 로거 소멸자(파일 핸들을 닫는 경로)를 타다가 접근 위반이 났다. 예외 핸들러가 상태 필드에 "예외"를 쓰려고 시도했지만, 그 핸들러가 참조하려는 로거 객체 역시 이미 NULL이라 핸들러 자신도 다시 죽었다. 그래서 로그도 덤프도 남기지 못하고 상태 필드만 바뀌는 조용한 실패가 만들어졌다.

## 재현

직접 `sc stop`을 반복해서는 재현되지 않았다(32회 전부 정상 종료). 디버거(`cdb`)를 서비스 프로세스에 붙여 종료 타이밍을 흔든 뒤에야 4회 중 2회 종료 단계에서 접근 위반을 잡을 수 있었다. 예외가 난 스레드는 정리 중인 `ServiceMain` 스레드였고, 다른 스레드는 이미 `RtlExitUserProcess`로 들어가 있었다 — 코드 추적으로 세운 가설과 정확히 일치했다.

## 근거로 확인한 것

수정 방향을 정하기 전에 MSDN 문서 세 가지를 먼저 확인했다.

- **SetServiceStatus**: 정리를 모두 끝낸 뒤 STOPPED를 단 한 번만 보고하고, 그 이후에는 어떤 작업도 하지 말라고 명시한다.
- **StartServiceCtrlDispatcher**: 등록된 서비스가 모두 STOPPED가 되면 반환한다. `ServiceMain` 스레드가 실제로 종료되는 것까지는 기다리지 않는다.
- **서비스 상태 전이 / ControlService**: STOP_PENDING을 보고한 뒤에는 SCM이 그 서비스로 더 이상 제어 메시지를 보내지 않는다. 즉 정리 중인 객체를 다른 제어 핸들러가 건드릴 위험은 없다.

여기에 더해 실제 대상 OS(Windows 11, sechost.dll)의 디스어셈블로 `ScSvcctrlThreadA`가 `ServiceMain` 반환 직후 곧바로 끝나고, 디스패처 루프 어디에도 그 스레드를 기다리는 호출이 없다는 것을 확인했다. MSDN의 "기다리지 않는다"는 문장이 실제 바이너리 동작과 일치했다.

## 수정

후보 두 가지를 검토했다.

1. 메인 스레드가 정리 스레드의 종료를 최대 10초 기다리게 한다.
2. STOPPED 보고와 객체 정리의 순서를 바꾼다 — 정리를 먼저 끝내고 그 다음에 STOPPED를 보고한다.

1안은 Windows 11에서 `ServiceMain` 반환 뒤 그 스레드가 실제로 언제 끝나는지가 불확실했고, 매 종료마다 불필요한 대기가 생길 수 있었다. 2안을 택했다.

```cpp
// 전 — STOPPED를 먼저 보고한 뒤 정리
::SetServiceStatus(hServiceStatus, &status);
delete pAgent2;   // 메인 스레드의 CRT 종료와 겹칠 수 있는 구간

// 후 — 정리를 끝낸 뒤에야 STOPPED 보고
SERVICE_STATUS_HANDLE hStatus = hServiceStatus;   // pAgent2 소멸 전에 지역 변수로 복사
SERVICE_STATUS status = ...;
delete pAgent2;
::SetServiceStatus(hStatus, &status);
```

`SetServiceStatus`를 호출하는 핸들은 객체 소멸 전에 지역 변수로 따로 꺼내 둬야 한다. 핸들 자체가 객체 멤버였기 때문이다. 이 순서로 바꾸면 메인 스레드는 STOPPED 보고가 끝난 뒤에야 디스패처에서 돌아와 CRT 종료로 들어가므로, 정리 작업과 CRT 종료가 겹치는 구간 자체가 없어진다. 대신 정리 중에 죽으면 STOPPED를 아예 보고하지 못한 것이 되므로, SCM의 자동 복구(재시작)가 그 경우를 받아 처리하게 했다.

## 검증

두 대의 테스트 VM(Windows 11, Windows 10)에 수정판을 설치하고 아래를 각각 실행했다.

- `sc stop`을 시작 후 0·3·10·30·60·120초 시점에 각각 걸어 정지 — 정지마다 20초 동안 1초 간격으로 상태 조회
- 정상 재부팅(종료 경로가 다른 PRESHUTDOWN 신호) 2회

두 VM 모두 "정지했는데 다시 뜬다" 사례 0건, 이벤트 로그의 서비스 비정상 종료 기록 0건, `exception.log`·크래시 덤프 생성 0건으로 통과했다. 정지·재부팅 총 18회 모두 다음 기동의 이전 상태가 정상 종료로 기록됐다.

---

*Orange Platform의 Windows 서비스 종료 순서 경합 진단 사례 정리입니다.*
