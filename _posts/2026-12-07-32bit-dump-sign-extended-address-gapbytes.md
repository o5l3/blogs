---
title: "32비트 크래시 덤프의 2GB 넘는 주소가 부호 확장돼 분석기가 못 읽은 문제"
excerpt: "32비트 프로세스의 메모리 덤프에서 2GB 이상 주소가 0xFFFFFFFF80000000 같은 부호 확장된 값으로 저장되는 것을 분석기가 그대로 계산에 써서, 메모리 공간 분석 결과가 int64 범위를 넘어 서버 저장까지 실패하던 사례를 정리한다."
category: tech
date: 2026-12-07
author: kim-tigerj
tags: [메모리 덤프 분석, 크래시 덤프, 32비트, WinDbg, Orange Platform]
---

## 증상

Orange 분석가(Analyst)가 한 32비트 프로세스(한글 워드프로세서 Hwp.exe, LAA로 4GB 이상 메모리를 쓰도록 빌드된 버전)의 크래시 덤프를 분석한 리포트에서, 프로세스의 메모리 공간 빈틈 크기를 나타내는 `addressSpace.gapBytes` 값이 18446744069414584320으로 찍혔다. 이 수는 2^64 − 2^32(16진수로 0xFFFFFFFF00000000)다. 같은 리포트의 `user.reason`은 "limitUnknown"(메모리 한도를 알 수 없음)으로 남았다.

이 값은 int64 범위(약 9.2×10^18)를 넘는다. 서버가 이 리포트를 저장하려다 실패하는 별도 결함(OR-2685)으로 이어졌다.

## 원인

32비트 덤프의 `MemoryInfoList`(메모리 영역 목록)는 2GB(0x80000000) 이상 주소를 담을 때 0xFFFFFFFF80000000처럼 상위 32비트를 전부 1로 채운 부호 확장된 값으로 저장한다. 32비트 포인터를 64비트 필드에 그대로 넣는 Windows 덤프 포맷의 관례다.

분석기의 `Analyst/Case/CDumpProcessState.h`에 있는 `AddressSpace()` 함수는 이 값을 부호 확장 여부를 따지지 않고 그대로 계산에 썼다.

- 메모리 영역 사이 빈틈을 계산하는 줄(`gapBytes += e.BaseAddress - listEnd`)에서, 부호 확장된 BaseAddress를 쓰는 바람에 결과가 0xFFFFFFFF00000000이라는 터무니없는 값으로 나왔다.
- 이어서 "포인터 크기가 4바이트(32비트)인데 목록의 끝 주소가 4GB(0x100000000)를 넘는다"는 조건에 걸려, "한도를 알 수 없음(limitUnknown)" 분기로 빠졌다.

## 수정

32비트(pointer size 4) 덤프에서는 메모리 영역 주소를 하위 32비트만 읽도록 고쳤다. 상위 32비트가 전부 1인 부호 확장 패턴을 걷어내는 것이다. 4GB를 넘는 주소가 남아 있으면 그 스트림 자체를 손상으로 처리(badStream)하도록 했고, 더는 닿을 수 없게 된 limitUnknown 분기는 삭제했다. 변경은 파일 1개, 9줄 추가·5줄 삭제였다.

```cpp
// 전: BaseAddress를 부호 확장된 그대로 사용
gapBytes += e.BaseAddress - listEnd;
if (pointerSize == 4 && listEnd > 0x100000000ull) {
    reason = limitUnknown;
}

// 후: 32비트 덤프는 하위 32비트만 취해 부호 확장을 제거
UINT64 addr = (pointerSize == 4) ? (e.BaseAddress & 0xFFFFFFFFull) : e.BaseAddress;
gapBytes += addr - listEnd;
// limitUnknown 분기는 더 이상 발생하지 않으므로 삭제
```

## 검증

32비트 LAA 덤프 2개로 수정 전후를 비교했다.

| 덤프 | 수정 전 gapBytes / user | 수정 후 gapBytes / user |
| --- | --- | --- |
| Hwp.exe (32비트, LAA) #1 | 18446744069414584320 / limitUnknown | 0 / read, limit 4294901760(regionListEnd) |
| Hwp.exe (32비트, LAA) #2 | 18446744069414584320 / limitUnknown | 0 / read, limit 4294901760(regionListEnd) |

64비트 덤프 2개(WOW64 프로세스)는 수정 전후 결과가 그대로 같아, 64비트 경로에는 영향이 없음을 확인했다. 결과 JSON 전체를 필드 단위로 비교해 바뀐 줄이 `addressSpace`와 그 화면 표시 줄(빈틈·한도 표기), 그리고 분석 시각·경로처럼 당연히 달라지는 값뿐임을 확인했다.

실제 배포판(1.6.242.1188)으로도 같은 덤프 2개를 다시 분석해 같은 결과를 얻었고, 결과 JSON에 int64 범위를 넘는 정수가 하나도 없음을 확인했다. 이 수정이 실제로 서버 저장 실패(OR-2685)를 없애는지는 해당 고객사 PC가 새 버전을 받아 32비트 덤프를 다시 올린 뒤 서버에서 숫자로 저장되는지 지켜봐야 하는 부분으로 남겼다.

## 같은 원인이 걸린 다른 지점

같은 32비트 덤프 2개를 다른 분석 모듈에도 통과시켜 보니, WMI 흔적을 읽는 `CDumpWmiTraces.h`도 같은 부호 확장 문제를 안고 있었다. 메모리 영역 목록뿐 아니라 영역 안에서 읽은 32비트 포인터 값으로 데이터를 다시 찾아가는 경로(`Memory64List` 기반)도 2GB 이상 주소에서 같은 패턴이 나타났다. 영역 목록과 포인터 값 양쪽 주소를 모두 보정하는 공용 함수(`Address()`)로 고쳤고, 전후 비교에서 2GB 이상 주소를 가리키는 32비트 포인터를 찾아내는 수(13개 표본 중 0개 → 13개)가 늘었을 뿐 그 외 분석 결과는 동일했다.

같은 부호 확장 가능성이 남은 지점으로 `CDumpFile.h`(모듈 메모리/누락 영역 재탐색), `CDumpLockOwner.h`(2GB 이상 모듈의 SRW 락 소유자 추적), `CDumpStackGroups.h`(콜스택 대상 주소)가 확인됐고, 이번 수정에는 포함하지 않고 후속 과제로 남겼다.

---

*Orange Platform의 크래시 덤프 분석기(Analyst) 32비트 메모리 주소 처리 트러블슈팅 사례입니다.*
