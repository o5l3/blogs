---
title: "orange.user.exe 종료 시 트레이 스레드 대기 3초를 넘기면 CRT 종료와 겹쳐 예외가 나고 덤프도 안 남는다"
excerpt: "서비스 중지 명령 뒤 orange.user.exe 가 끝나는 과정에서 예외 2건이 났지만 덤프 파일이 비어 있었다. CUser2::Run 이 트레이 스레드를 3초만 기다리고 소멸자·CRT 종료로 넘어가는 구조가 IPC 스레드의 3초 대기보다 먼저 끝나면서 겹친 것과, 예외 처리기가 덤프를 맨 끝에 쓰는 순서를 함께 확인했다."
category: tech
date: 2026-12-27
author: kim-tigerj
tags: [Windows, CRT, 스레드, 예외처리, 덤프, Orange Platform]
---

## 현상

W1507 11-22 15:39:07.020·.036 에 `orange.user.exe` 에서 예외가 2건 났다(`CException::GlobalHandler`, `agent.exception.log` 613~616). `sc stop Orange`(15:39:02) 뒤 `orange.user.exe` 가 끝나던 때였다. OR-2757 Driver Verifier 재로드 시험 50번 중 1번 나왔다.

`DumpPath` 에 `orange.user.exe(0).dmp` 가 적혔지만 실제 파일은 없었다. 서버 쪽 crash 기록도 없었다.

## 원인

- `CUser2::Run`(`User2/CUser2.h:864-884`)이 트레이 스레드를 상한 3초만 기다리고, 넘으면 그대로 `~CUser2`(로거·락 삭제) → `return` → CRT 종료로 넘어간다.
- 트레이 스레드 안의 IPC 스레드 대기 3초(`module/CIPC21.h:589`)는 main 의 3초보다 늦게 시작한다. IPC 쪽이 늦으면 main 이 먼저 시한을 넘겨, 아직 끝나지 않은 스레드와 소멸·CRT 종료가 겹친다.
- 실제 로그 시각: `USER DISCONNECTED` 15:39:03.897 → 예외 07.020(3.12초 뒤). 정상 종료는 0.47초 만에 끝난다.
- 덤프가 없는 까닭: `CException::GlobalHandler`(`include/CException.h:131-168`)가 시각·`DumpPath` 줄을 먼저 찍고 `Dump()` 를 맨 끝에 부른다. 이 경로에서는 그 두 줄을 찍은 뒤 끊겨 `Dump()` 호출까지 가지 못했다.
- 서버 crash 기록이 없는 까닭: crash 판정은 서비스 핸들러가 쓰는 `Status` exception 으로만 하는데, user.exe 핸들러는 `Status` 를 쓰지 않는다.

## 할 일

- A. `CUser2::Run` 이 트레이 스레드가 끝난 것을 확인했을 때만 소멸자·CRT 종료로 간다. 시한을 넘기면 소멸자를 타지 않고 프로세스를 바로 끝낸다.
- B. `GlobalHandler`(서비스 `main.cpp` 핸들러도 같은 순서)가 덤프를 로그·콜스택보다 먼저 쓰고, 첫 줄에 PID·TID·예외 코드·주소를 찍는다.

A 와 B 는 서로를 대신하지 못한다.

## 확인

재현 시도 때는 `sc stop` 과 `sc start` 사이에 `Log\user*.log` 를 떠 두거나 procdump 를 붙인다. `user.log`·`user.ipc.log` 는 다음 기동 때 지워진다.

## 미확인

예외 코드·주소·죽은 스레드, 어느 쪽 3초 시한이 넘었는지, Driver Verifier 와의 관계는 아직 확인하지 못했다.

---

*orange.user.exe 종료 경로의 스레드 대기·CRT 종료 경쟁 조사 기록입니다.*
