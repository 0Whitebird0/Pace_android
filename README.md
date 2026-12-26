# Pace · 이동 경로와 일정 관리

Pace는 약속 시간에 맞춰 언제 출발해야 할지 알려 주는 Android 캘린더 앱입니다. 약속 장소까지 가는 경로를 일정에 연결하고 출발 알림을 설정할 수 있습니다.

이 저장소는 [UMC 9기 Pace Android 팀 저장소](https://github.com/UMCTeamPace/Pace_android)를 포크한 개인 작업 기록입니다.

**신한석 · Android 팀장** &nbsp; 2026.01 – 2026.07 · 미출시

Android 파트의 역할을 나누고 서버 팀과 API 규격을 협의하며 QA를 진행했습니다. 캘린더와 경로 탭을 중심으로 일정 작성·수정, 장소 상세 화면, 출발 알림과 경로 일정 변환을 구현했습니다. 로그인과 사용자 설정 연동에도 참여했습니다.

## 앱 화면

**[Pace 실행 영상 보기 · 23초](./docs/readme/pace-schedule.mp4)** &nbsp; 홈 → 공연 경로 확인 → 월간·주간 달력 → 일정 상세 → 다음 날 일정

| 오늘의 일정 | 월간 달력 | 이동 경로와 알림 |
| :---: | :---: | :---: |
| <img src="./docs/readme/home.png" width="215" alt="홈에서 재즈 공연의 출발 시각과 오늘의 일정을 확인하는 화면"> | <img src="./docs/readme/month.png" width="215" alt="기간 일정과 반복 일정이 함께 표시된 월간 달력"> | <img src="./docs/readme/detail.png" width="215" alt="서울도서관에서 성수 공연장까지의 도보와 지하철 구간, 일정과 출발 알림을 표시한 화면"> |

2026년 12월 3일 기준 로컬 코드를 바탕으로 시연용 앱을 빌드해 Android 에뮬레이터에서 촬영했습니다. 일정과 이동 경로는 목데이터입니다. 로그인, 실시간 길찾기와 기기 캘린더 동기화는 시연에서 제외했습니다.

## 기능별 구현

영상 속 재즈 공연은 오후 8시에 시작합니다. 서울도서관에서 오후 7시 15분에 출발해 35분 동안 이동하면 공연 시작 10분 전에 도착합니다. 이 일정으로 달력, 경로, 알림이 어떻게 연결되는지 살펴볼 수 있습니다.

### 캘린더와 일정 관리

<details>
<summary><strong>월간·주간 달력과 하루 일정 바텀시트</strong> · 날짜를 누르거나 목록을 넘겨도 같은 날을 표시합니다.</summary>

| 선택한 날 | 다음 날로 넘긴 뒤 | 날짜별 리스트 |
| :---: | :---: | :---: |
| <img src="./docs/readme/week.png" width="200" alt="12월 26일 토요일의 주간 달력과 하루 일정"> | <img src="./docs/readme/next-day.png" width="200" alt="화면을 옆으로 넘겨 12월 27일 일요일로 이동한 모습"> | <img src="./docs/readme/list.png" width="200" alt="이틀간의 일정을 날짜별로 모아 보여 주는 목록"> |

날짜를 선택하면 두 달력의 선택 표시를 바꾸고 하루 일정 목록의 `ViewPager2`를 해당 날짜로 이동합니다. 반대로 목록을 넘겨도 달력의 선택일을 바꿉니다. 이때 코드가 페이지를 이동시킨 경우와 사용자가 직접 넘긴 경우를 구분해 같은 동작이 반복되지 않게 했습니다.

이미 선택한 날짜를 다시 누르면 하단 일정 목록이 열리거나 닫힙니다. 홈의 선택일은 별도로 관리해, 일정 탭에서 다음 주 약속을 찾은 뒤 홈으로 돌아와도 보고 있던 날짜가 유지됩니다.

[선택일과 바텀시트 제어](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L635) · [홈에서 선택한 날짜](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/home/HomeFragment.kt#L241)

</details>

<details>
<summary><strong>여러 날에 걸친 일정 배치</strong> · 기간이 겹치는 약속은 서로 다른 줄에 놓습니다.</summary>

금요일부터 일요일까지 이어지는 여행과 토요일 약속이 있으면 토요일 칸에 두 일정이 겹칩니다. 날짜마다 따로 줄을 정하면 여행 일정이 중간에 다른 줄로 밀릴 수 있습니다.

일정이 표시될 날짜를 먼저 구하고, 해당 기간 동안 비어 있는 줄을 찾아 배치했습니다. 반복 일정은 같은 원본 ID를 공유하므로 회차를 구분하는 키를 사용했습니다. 월간 화면에서는 달력의 높이에 맞춰 표시할 줄 수를 제한했습니다.

[표시 날짜와 행 배정](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L1096)

</details>

<details>
<summary><strong>일정 저장과 반복 편집</strong> · 매주 있는 약속 중 이번 주 일정만 옮길 수 있습니다.</summary>

작성 화면에서 날짜와 시간, 저장할 캘린더, 반복 규칙과 알림을 선택합니다. 저장 요청을 처리하는 동안에는 저장 버튼을 다시 눌러도 추가 요청을 보내지 않습니다.

반복 일정 전체를 수정하면 원본을 변경합니다. 이번 회차만 수정할 때는 원본의 해당 날짜를 제외한 뒤 변경한 내용을 반복 없는 일정으로 저장합니다. 다른 주의 시간은 유지되지만, 두 작업 사이에 저장이 실패하면 해당 회차가 빠질 수 있습니다.

[저장 중 중복 입력 방지](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/add_schedule/GerneralScheduleFragment.kt#L256) · [반복 일정 수정 범위](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1173)

</details>

<details>
<summary><strong>기기 캘린더와 서버 일정 통합</strong> · 두 곳에 저장한 약속을 한 목록에서 확인합니다.</summary>

```mermaid
flowchart LR
    A["일반 일정"] --> B["기기 캘린더"]
    C["경로 일정"] --> D["Pace 서버"]
    B --> E["Room"]
    D --> E
    E --> F["홈 · 월간 · 주간 달력"]
```

일반 일정의 원본은 Android Calendar Provider에, 이동 경로가 있는 일정의 원본은 Pace 서버에 있습니다. 두 곳의 일정을 Room에 모을 때 앱에서만 쓰는 고정 날짜와 장소 정보가 기기 캘린더의 값으로 덮이지 않도록 기존 데이터를 함께 읽습니다.

`ScheduleViewModel`은 Room의 일정과 사용자가 선택한 캘린더 설정을 결합해 날짜별 목록을 만듭니다. 여러 날에 걸친 일정은 시작일부터 종료일까지 각 날짜에서 찾을 수 있습니다.

[기기 일정 병합](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L168) · [날짜별 일정 목록](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L323)

</details>

### 장소 탐색과 경로 일정

<details>
<summary><strong>장소 상세와 지도 복귀</strong> · 여러 장소를 비교할 때 검색 결과와 마커를 다시 보여 줍니다.</summary>

현재 위치나 지도 중심을 기준으로 장소를 고를 수 있습니다. 검색 결과에서 장소를 누르면 사진 유무에 따라 상세 화면의 구성을 바꿉니다. 추가 정보 조회에 실패해도 기존 검색 결과로 간략한 상세 화면을 엽니다.

뒤로 가기를 누르면 마지막 검색 결과로 목록과 마커를 복원합니다. 이때 지도 카메라를 다시 이동하지 않고 바텀시트 높이에 맞춰 지도 여백을 조정해, 사용자가 보고 있던 지역에서 다른 장소를 고를 수 있게 했습니다.

[지도 중심 주소 조회](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L3382) · [사진 유무에 따른 상세 화면](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L5175) · [검색 결과와 마커 복원](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L3092)

</details>

<details>
<summary><strong>경로 탐색과 일정 연결</strong> · 약속 시각에 맞지 않는 경로는 다시 검색할 수 있습니다.</summary>

출발지와 도착지를 고르면 장소 ID와 좌표로 같은 장소인지 확인합니다. 두 지점이 같으면 경로 조회를 중단합니다. 도착 시각을 기준으로 검색할 때는 설정한 만큼 일찍 도착할 수 있도록 검색 시각을 조정합니다.

경로를 일정에 연결할 때는 도착 예정 시각과 약속 시작 시각을 비교합니다. 약속보다 늦게 도착하거나 대기 시간이 60분을 초과하면 저장 전에 경로를 다시 찾도록 안내합니다.

[출발지와 도착지 비교](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L995) · [도착 여유 시간 반영](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L689) · [저장 전 시각 검사](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/add_schedule/RouteScheduleFragment.kt#L1519)

</details>

<details>
<summary><strong>출발 알림과 일정 알림</strong> · 경로가 바뀌면 이전 알림을 취소하고 새 시각으로 예약합니다.</summary>

<img src="./docs/readme/journey.png" width="230" alt="공연 상세 팝업의 일정 10분 전, 출발 15분 전 알림 설정">

공연에 맞춰 오후 7시 15분에 출발한다면 ‘출발 15분 전’은 오후 7시, ‘일정 10분 전’은 오후 7시 50분입니다. 두 알림의 기준 시각이 달라서 일정 ID, 알림 종류, 남은 분을 조합해 구분했습니다.

경로를 수정하면 기존 `AlarmManager` 알림과 도착 후 변환 작업을 취소합니다. 이후 변경된 경로로 두 종류의 알림과 `WorkManager` 작업을 다시 예약합니다.

[알림 구분과 예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/util/AlarmScheduler.kt#L33) · [경로 변경 시 예약 교체](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L992-L1018)

</details>

<details>
<summary><strong>도착 예정 시각 이후 일반 일정으로 변환</strong> · 기기에 저장한 결과를 확인한 뒤 서버에 원본 삭제를 요청합니다.</summary>

서버에서 경로 일정을 먼저 지우면 기기 캘린더에 저장하지 못했을 때 약속 기록까지 사라질 수 있습니다. 그래서 다음 순서로 처리했습니다.

1. 도착 예정 시각을 기준으로 `WorkManager` 작업을 예약합니다. 실제 실행 시점은 기기 상태에 따라 달라질 수 있습니다.
2. Room에서 원본 경로 ID로 이미 변환한 일정을 찾아 재사용합니다. 없으면 기기 캘린더에 일반 일정을 만들고 Room에 원본 경로 ID를 연결합니다.
3. 저장한 일정을 다시 조회한 뒤 변환 완료를 표시합니다. 기존 알림과 예약 작업을 취소하고 서버에 원본 삭제를 요청합니다.

기기 저장에 실패하면 서버 원본을 남깁니다. 마지막 서버 삭제가 실패하면 양쪽에 기록이 남을 수 있습니다.

[변환 작업 예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1085) · [변환과 원본 삭제 순서](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L1458-L1548)

</details>

### 계정과 설정

<details>
<summary><strong>카카오 로그인과 사용자 설정</strong> · 알림과 도착 여유 시간을 저장하고 서버와 동기화합니다.</summary>

카카오 로그인에서 받은 토큰을 Pace 인증 서버에 전달합니다. 설정에서는 일반 일정을 저장할 기본 캘린더와 앱에서 함께 볼 캘린더를 따로 선택할 수 있습니다.

사용자가 알림이나 도착 여유 시간을 바꿀 때 서버 응답을 기다리지 않고 화면에 반영할 수 있도록 Room에 먼저 저장합니다. 서버에 반영하지 못한 설정은 미동기화 상태로 남기고 네트워크가 연결됐을 때 재시도하도록 예약합니다.

[카카오 로그인 연동](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/onboarding/OnboardingFragment.kt#L157) · [설정 저장과 재시도](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/SettingsRepositoryImpl.kt#L41)

</details>

## 기술 스택

- **화면** · Kotlin, XML, ViewBinding, Fragment, ViewPager2
- **상태와 데이터** · ViewModel, Coroutines, Flow, Room, Android Calendar Provider
- **경로와 예약** · Google Maps SDK, Places SDK, WorkManager, AlarmManager

## 현재 상태

미출시 프로젝트입니다. 개발 당시 실기기에서 동작을 확인했습니다. 현재 외부 서비스와 연결한 버전에서 발생하는 실행 문제의 원인은 아직 확인되지 않았습니다. 본문의 코드 링크는 개인 포크의 `develop` 브랜치를 가리키며, 촬영에 사용한 로컬 버전과 일부 구현이 다릅니다.

<details>
<summary>팀 프로젝트 협업 규칙</summary>

### 브랜치

팀은 배포용 `main`과 개발 통합용 `develop`을 구분했습니다. 작업 브랜치는 `유형/#이슈번호-기능요약` 형식으로 만들었습니다.

| 유형 | 용도 |
| --- | --- |
| `feat` | 기능 추가, 파일 추가, 라이브러리 변경 |
| `hotfix` | 긴급 버그 수정 |
| `refactor` | 리팩터링 |

### 커밋과 이슈

- 커밋은 `[Feat]`, `[Fix]`, `[Docs]`, `[Style]`, `[Refactor]`, `[Test]`, `[Chore]` 중 하나로 시작합니다.
- 이슈 제목은 `[유형] 내용 - #이슈번호` 형식을 사용합니다. 유형은 `Bug`, `Feat`, `Refactor`, `Docs`, `Deps`입니다.
- `main`에 직접 푸시하지 않습니다. 리뷰 요청 시 변경 사항을 명확하게 설명하고 화면 변경은 이미지로 공유합니다.

### 코드 스타일

문자열은 큰따옴표로 감쌉니다. 함수와 변수는 camelCase, 생성자는 대문자로 시작합니다. 한 줄에 한 문장씩 작성하고 주석은 설명할 코드에 맞춰 들여씁니다. 연산자 양옆과 쉼표 뒤에 공백을 둡니다.

</details>
