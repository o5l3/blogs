---
title: "불량 블록 USB 외장 디스크의 파일을 아이콘으로 매핑 읽다가 orange.exe 가 c0000006 으로 죽다"
excerpt: "한 대학 노드에서 orange.exe 가 c0000006(IN_PAGE_ERROR)으로 종료됐다. 그 PC 에 불량 블록이 있는 USB 외장 디스크가 물려 있었고, 크래시는 그 디스크의 파일을 아이콘으로 매핑해 읽던 코드에서 났다. SEH 없이 C++ try/catch 만 있던 매핑 읽기 코드를 덤프로 확정한 기록이다."
category: report
date: 2026-12-22
author: kim-tigerj
tags: [Windows, SEH, IN_PAGE_ERROR, 메모리 매핑, 덤프분석, Orange Platform]
---

## 현상

12-15 13:43:40 한 대학 노드(PID 1212)에서 `orange.exe` 가 c0000006(IN_PAGE_ERROR)으로 종료되어 SCM 이 재시작했다. 이 PC 에는 불량 블록이 있는 USB 외장 디스크가 물려 있었고, 13:30~13:50 사이 디스크 154 오류가 516건 찍혔다. 그중 하나는 크래시와 같은 밀리초(13:43:40.782)에 찍혔다.

## 원인

덤프로 다음까지 확정했다.

- Windows 이벤트에서 얻은 exe 경로로 아이콘을 추출하는 과정에서 `LoadLibraryExW(... AS_DATAFILE | AS_IMAGE_RESOURCE)` 로 그 파일을 메모리에 매핑한다(`common\CreateIconFromFile.cpp:441-442`).
- 매핑한 리소스를 복사하는 `memcpy(data.data() + 22, pData, dwSize)`(`:544`)에서 페이지를 읽지 못했다.
- 덤프 예외 인자: 못 읽은 주소 `0x37590000`, 상태 `0xC0000483`(STATUS_DEVICE_HARDWARE_ERROR). `rsi` 가 같은 주소를 가리키고 있었다.
- 이 함수에는 C++ `try/catch(std::exception&)` 만 있고 SEH 가 없었다(`:521-550`).
- MS 문서(Reading and Writing From a File View)는 매핑한 파일 접근을 SEH 로 감싸야 한다고 명시한다.
- 1212·1216·HEAD 모두 같은 코드다.

즉 불량 블록이 있는 디스크의 파일을 `LoadLibraryExW` 로 매핑해 읽다가, 그 페이지에 실제로 접근하는 순간 하드웨어 I/O 오류가 구조적 예외(SEH)로 올라왔는데, 이 코드는 C++ 예외만 잡고 있어 그 예외를 잡지 못하고 그대로 죽었다.

## 할 일

- `CopyLargestIconResource` 의 매핑 읽기 부분(매핑 머리 `:467-519` + 복사 `:544`)을 작은 함수로 빼서 `__try`/`__except` 로 감싼다. `EXCEPTION_IN_PAGE_ERROR` 만 잡고, 잡히면 아이콘 없이 끝낸다. `ExtractIconEx` 로 물러서지 않는다.
- 같은 종류의 매핑 읽기 코드를 확인한다: `yagent21\CETW.cpp:2411`(AS_DATAFILE), `Plugin\Network\CNetworkPlugin.NETCHECK.cpp:1025`(MapViewOfFile).
- 예외 처리기가 `ExceptionInformation`(주소·NTSTATUS)을 기록하게 한다(`yagent21\main.cpp:268-270`).
- diff → 자체 리뷰 2회 → 결재 → VM 시험(매핑 읽기 실패를 흉내 낸다).

---

*한 대학 노드의 orange.exe c0000006 크래시 원인 분석 기록입니다.*
