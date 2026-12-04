# Descent Planning (모바일)

강하 계획 학습·시뮬레이션 앱. Capacitor로 만든 Android·iOS 앱이며, 같은 `www/`를 GitHub Pages 웹으로도 배포한다.

- 앱 ID: `com.rufnek.descentplanning`
- 웹 소스: `www/index.html`
- 빌드 방법: `DEVELOPMENT.md`, `IOS_BUILD.md`
- 스토어 등록 문구: `store/LISTING.md`
- 과거 상세 기록: `WORK_LOG.md`

## 현재 상태

| 구분 | 버전 | 상태 |
|---|---|---|
| App Store | 1.0.1 (빌드 7) | 공개 중 |
| Google Play | 1.0.1 (versionCode 5) | 공개 중 |
| 웹 (GitHub Pages) | 1.0.1 내용 | 반영됨 |

- 심사·대기 중인 빌드 없음
- `main`에 미출시 수정 있음: iOS 후원 결제창 속도 개선(`1960556`) → 다음 업데이트(1.0.2)에 포함
- 규칙: 두 스토어는 같은 버전을 같은 날 공개, 업로드는 허락 후

## 변경 기록

### 2026-12-05
- iOS 후원 버튼 결제창이 늦게 뜨는 문제 수정: 앱 시작 시 IAP 상품 미리 받기 (`IapPlugin.swift`, 커밋 `1960556`). 시뮬레이터 빌드만 통과, 실기기 미확인
- CLAUDE.md: PR 규칙은 폰(클라우드) 세션에만 적용, 맥 작업은 `main`에 바로 push
- Android 에뮬레이터 확인: 후원 버튼 → Chrome에서 카카오페이 링크 정상 열림 (에뮬에는 카카오톡이 없어 송금 화면 전 단계에서 멈춤)
- 다음 할 일:
  - 1.0.2 준비: iOS 빌드 8 / Android versionCode 6으로 버전 올려 TestFlight에서 후원 결제창 속도 확인
  - 업로드·심사는 다른 수정과 모아서 허락 후, 두 스토어 같은 버전으로
  - 실제 Android 폰(카카오톡 설치)에서 카카오페이 송금 화면까지 넘어가는지 확인
  - 참고: Android 후원은 Play 결제가 아닌 카카오페이 외부 링크. Google 정책 문제 시 Play 결제 전환 또는 Android 후원 섹션 제거

### 2026-11-22
- 현재 상태 점검: 두 스토어 모두 1.0.1 공개 중, 작업 중인 변경 없음
- README.md 신설, 세션 마무리 규칙을 `CLAUDE.md`에 추가 ("오늘 마무리 하자" → README 변경 기록 작성)
- 마무리 규칙: 문서 기록은 `main`에 바로 push, 앱 코드 변경은 작업 브랜치 + PR로 남김
- 참고: `package.json` version은 아직 `1.0.0` (앱 버전은 1.0.1), WORK_LOG 아래쪽 "다음에 이어서 할 일"은 예전 내용
