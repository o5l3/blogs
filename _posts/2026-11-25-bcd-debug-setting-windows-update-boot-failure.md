---
title: "BCD debug 설정 하나가 남아 있다가 Windows 업데이트 뒤 부팅을 막은 사례"
excerpt: "오래전 커널 디버깅에 썼던 BCD debugtype 1394 설정이 방치된 채로 있다가, Windows 11 업데이트(KB5132219) 뒤 winload 단계에서 0xc000000d로 부팅이 막혔다. 자동 복구 화면이 가린 진짜 원인을 recoveryenabled 끄기로 드러낸 과정과 재발 방지 패턴을 정리한다."
category: tech
date: 2026-11-25
author: wychoi-orangelabs
tags: [Windows, BCD, 커널디버깅, 부팅실패, WinRE, Orange Platform]
---

## 증상

Windows 11 26100 계열 PC에서 KB5132219(26100.10032)를 설치하고 재부팅하자 부팅이 되지 않았다. 자동 복구 루프에 들어갔고, `SrtTrail.txt`에는 "부팅 이진 손상"으로 적혔다. 하지만 이 판정은 서비스 직후 부팅 실패에 자동으로 붙는 휴리스틱일 뿐, 실제 원인은 아니었다.

`bcdedit /set {default} recoveryenabled No`로 자동 복구를 끄고 나서야 진짜 오류가 드러났다. winload 단계에서 `0xc000000d`가 났고, 실패한 파일명은 나오지 않았다.

## 근본 원인

BCD에 `debug Yes`와 `{dbgsettings}`의 `debugtype 1394`가 함께 설정돼 있었다. 이 PC는 과거 커널 디버깅(KD)에 쓰인 적이 있었고, 그때 설정한 `debugtype 1394`가 그대로 남아 있었다.

문제는 이 값이 오랫동안 들키지 않았다는 점이다. Local KD(`debugtype local`)는 transport 자체를 쓰지 않으므로, `debug on`만 켜 둔 상태에서도 평소에는 멀쩡히 동작한다. `debugtype`이 `1394`로 남아 있어도 당장 문제가 생기지 않으니 그대로 방치됐다.

그런데 1394 transport는 Windows 10 1607 이후 제거되어 관련 kd DLL 자체가 없다. 10013까지의 boot binary는 이 로드 실패를 묵인했지만, 10032로 올라가는 재부팅에서는 이를 fatal로 처리하면서 `0xc000000d`로 막혔다.

## 원인이 아니었던 것

조사 과정에서 혼동하기 쉬운 것들을 먼저 배제했다.

- 패키지 상태의 "설치 보류 중" + "제거 보류 중" 충돌: 누적 업데이트(LCU) 적용 중 정상적으로 나타나는 중간 상태다.
- `SrtTrail.txt`의 "부팅 이진 손상": 앞서 말한 휴리스틱 판정. 진짜 원인이 아니다.
- offline servicing 시도 중 만난 `0x800f082f`, `0x800f0825`: 부수적으로 발생한 오류였다.
- 직접 만든 드라이버, `testsigning` 설정: 커널 로드 이전 단계에서 이미 실패했으므로 무관했다.

## 영향 범위

`bcdedit /debug on`만 켜도 `{dbgsettings}`의 `debugtype`이 `1394`/`usb`/`net`로 남아 있으면 같은 업데이트에서 재현될 수 있다. KD를 쓰거나 써 본 적 있는 개발·분석·검증 PC 전부가 점검 대상이다.

## 응급 복구

이미 부팅이 안 되는 상태라면 WinRE의 명령 프롬프트에서 다음을 실행한다.

```
bcdedit /set {default} recoveryenabled No
bcdedit /set {default} debug No
```

- `recoveryenabled No`: 자동 복구 루프를 꺼서 진짜 오류 코드를 드러낸다.
- `debug No`: 문제가 된 debug 경로를 꺼서 부팅을 성공시킨다.

로그인에 성공한 뒤에는 반드시 아래 "올바른 재설정"을 수행해야 한다. debug를 끈 상태로 그대로 두면 안 된다.

## 올바른 재설정

관리자 권한 cmd에서 실행한다.

```
bcdedit /dbgsettings local
bcdedit /debug on
bcdedit /set {default} recoveryenabled Yes
```

- `/dbgsettings local`: transport를 local로 되돌려 1394/usb/net DLL 참조를 끊는다.
- `/debug on`: 로컬 KD는 그대로 유지한다.
- `recoveryenabled Yes`: 응급 복구 중 꺼 둔 것을 원래대로 되돌린다.

## 재발 방지: 권장 BCD 패턴

KD는 별도 boot entry로 분리해 둔다. 같은 사고가 또 나도 일반 entry로 바로 부팅할 수 있다.

```
bcdedit /copy {default} /d "Windows (KD)"
```

이렇게 복제한 entry에만 `debug on`을 적용한다.

`{dbgsettings}`의 `debugtype`은 `local`로 고정해 둔다. 조사를 위해 1394/usb/net으로 바꿔 쓴 뒤에는 반드시 `local`로 되돌려야 한다.

## 영향받을 수 있는 PC 점검 체크리스트

관리자 권한 cmd에서 실행한다.

```
bcdedit /enum all
bcdedit /dbgsettings
```

- 각 entry의 `debug` 필드를 확인한다.
- `{dbgsettings}`의 `debugtype`을 확인한다.
- `debug Yes`인 entry가 있는데 `debugtype`이 `local`이 아니면 다음 업데이트에서 터질 수 있다. 선제적으로 `local`로 바꿔 둔다.

## 확인

재설정 후 다음 순서로 확인했다.

1. `bcdedit /enum all`로 모든 entry의 `debug` 값과 `{dbgsettings}`의 `debugtype local`을 재확인했다.
2. KB5132219를 재설치했다.
3. 재부팅이 성공하는 것을 확인했다.

복구 과정에서 `SessionsPending\Exclusive`를 `0`으로 바꾸고 `RevertPendingActions`를 예약했기 때문에, 패키지 상태도 함께 점검했다.

```
dism /online /get-packages /format:table | findstr /i rollup
```

이상이 있으면 `dism /online /cleanup-image /restorehealth`로 복구한다.

## 교훈

자동 복구 화면은 실제 오류를 가린다. 원인부터 보고 싶으면 `recoveryenabled No`를 먼저 쓴다.

KD는 별도 boot entry로 분리해 두면 같은 상황에서 일반 entry로 바로 부팅할 수 있다.

`debug on`은 쓸 때마다 `{dbgsettings}`의 `debugtype`이 어디로 가 있는지 함께 확인해야 한다.

## 남은 불확실성

10032의 winload 동작이 바뀐 것인지, 반쯤 교체된 상태에서만 깨진 것인지는 확인하지 못했다. 다만 `/dbgsettings local`로 바꾼 뒤 재설치가 정상적으로 끝났으므로, 어느 쪽이든 재발 조건은 제거된 상태다.

---

*Orange Platform 운영 PC에서 겪은 Windows 업데이트 부팅 실패 진단 사례 정리입니다.*
