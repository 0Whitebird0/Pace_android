# Pace Android

약속 시간과 이동 경로에 맞춰 언제 출발해야 하는지 알려 주는 캘린더 앱입니다.

**신한석** · Android 팀장 (4인 팀) · UMC 9기 · 2026.01 – 2026.07 · 미출시

제가 주로 맡은 부분은 **일정 탭**입니다. 월간·주간 달력을 만들고 기기 캘린더와 Pace 서버에 저장된 일정을 한 화면에서 보고 편집할 수 있게 했습니다. 일부 UI는 팀원과 함께 구현했습니다.

홈 탭에서는 날짜 선택을, 경로 탭에서는 지도와 하단 패널의 동작을 다듬었습니다. Android 팀장으로서 개발 업무를 나누고 서버 팀과 API 규격을 맞췄습니다. 일정 등록과 경로 검색은 팀원들과 함께 점검했습니다.

[팀 README](https://github.com/UMCTeamPace/Pace_android/blob/develop/README.md) · [Android 소스 코드](https://github.com/0Whitebird0/Pace_android/tree/develop/app/src/main/java/com/example/pace)

## 주요 구현

### 기기 캘린더와 서버 일정 통합

서울도서관에 책을 반납하고 성수아트홀에서 공연을 보는 날, 달력에는 두 일정이 나란히 보입니다. 도서 반납은 기기 캘린더에, 이동 경로를 추가한 공연은 Pace 서버에 저장됩니다.

두 곳에서 읽어 온 일정을 Room에 모았습니다. 이때 기기 캘린더에서 반납 시간을 바꿔도 Pace에서 꽂아 둔 핀은 남아야 합니다. 그래서 일정 ID로 기존 기록을 찾아 핀과 장소 정보는 그대로 두고 바뀐 시간을 반영했습니다.

`ScheduleViewModel`에서 일정 목록과 캘린더 표시 설정을 `combine`으로 묶어 홈과 일정 탭에 날짜별로 전달했습니다. 표시할 캘린더를 선택해도 경로 일정은 항상 보입니다.

<sub>[기기 일정 병합](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L208-L242) · [서버 일정 조회](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L285-L323) · [날짜별 목록 구성](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L323-L352)</sub>

### 일반 일정과 경로 일정의 등록·수정·삭제

| 작업 | 일반 일정 | 경로 일정 |
| --- | --- | --- |
| 등록 | [기기 캘린더에서 받은 ID](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L409-L454)로 Room에 저장 | [서버에서 받은 일정과 이동 경로](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L511-L619)를 함께 저장 |
| 수정 | [기기 캘린더 수정](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L94-L102)에 성공하면 Room 갱신 | [일정과 경로 수정](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L1404-L1450) 후 서버에서 상세 정보를 다시 받아 Room 갱신 |
| [삭제](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L1326-L1364) | 기기 캘린더에 삭제를 요청한 뒤 Room에서 삭제 | 서버에서 삭제에 성공한 뒤에만 Room에서 삭제 |

### 달력과 하루 일정 사이의 이동

달력에서 날짜를 누르면 목록이 그날로 이동하고, 목록을 옆으로 넘기면 달력의 선택 날짜가 따라갑니다. 목록을 펼치면 선택한 주만 보이고, 닫으면 다시 한 달이 보입니다.

날짜를 눌러 `ViewPager2`를 이동해도 직접 넘겼을 때처럼 `onPageSelected`가 호출됩니다. 코드로 이동하는 동안에는 이 콜백을 건너뛰었습니다. 직접 넘겼을 때는 `scrollToPager = false`로 달력만 갱신해 목록이 다시 움직이지 않게 했습니다.

<sub>[월간·주간 전환](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L417-L470) · [날짜 선택](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L635-L682) · [목록 스와이프](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L806-L831)</sub>

### 여러 날에 걸친 일정 배치

월요일부터 수요일까지 이어지는 출장 일정이 있다면, 화요일 첫 줄에만 다른 일정이 있어도 출장은 사흘 모두 두 번째 줄에 표시됩니다.

날짜마다 사용 중인 줄을 기록해 두고, 일정 기간 내내 비어 있는 첫 줄을 찾았습니다. 달력의 각 칸을 그릴 때는 미리 정해 둔 줄 번호를 그대로 씁니다.

<sub>[날짜별 빈 줄 확인](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L1121-L1199) · [배치 결과 재사용](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/CalendarPageFragment.kt#L1106-L1119)</sub>

### 반복 일정 중 하루만 옮기기

매주 화요일에 있는 약속을 이번 주만 수요일로 옮기면, 원래 일정에서 이번 화요일을 제외하고 수요일에 별도 일정을 만듭니다. 다음 주부터는 다시 화요일에 표시됩니다.

‘전체 수정’을 선택하면 원래 일정에 변경 사항을 반영합니다. ‘매월 10일’과 ‘매월 둘째 화요일’은 서로 다른 `RRULE`로 표현하고, 반복 횟수와 종료일은 각각 `COUNT`와 `UNTIL`로 지정했습니다.

<sub>[반복 규칙 생성](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repeat/RepeatRuleHelper.kt#L14-L94) · [수정 범위 처리](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1174-L1276) · [취소한 날짜 제외](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L875-L925)</sub>

### 홈의 날짜 선택과 경로 탭의 지도

**홈**에서 오늘 일정을 보다가 일정 탭에서 다음 주 약속을 확인하고 돌아오면 다시 오늘 일정이 보입니다. [탭마다 선택한 날짜를 따로 저장](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/home/HomeFragment.kt#L219-L243)하고, 날짜나 목록이 바뀔 때는 [열려 있던 스와이프 메뉴](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/home/ScheduleRVAdapter.kt#L46-L75)를 닫았습니다.

**경로 탭**에서는 하단 패널을 펼쳐도 경로와 ‘내 위치’ 버튼이 가려지지 않게 [지도 여백과 버튼 위치](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L4814-L4871)를 조정했습니다. 장소 사진이 없거나 상세 정보 요청에 실패하면 [검색 결과에 있는 이름과 주소](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L5175-L5232)로 간단한 상세 화면을 띄웁니다.

길을 찾기 전에 [출발지와 도착지가 같은지](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L995-L1017) 확인합니다. 약속에 늦거나 도착 후 60분 넘게 기다려야 하는 경로라면 저장 전에 [다시 검색하도록 안내](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/add_schedule/RouteScheduleFragment.kt#L1519-L1534)합니다.

### 출발 알림과 일정 알림

오후 8시 공연을 보러 7시 15분에 출발한다면, 출발 15분 전 알림은 **7시**, 공연 시작 10분 전 알림은 **7시 50분**에 울려야 합니다.

출발 시각과 공연 시작 시각을 기준으로 알림 시간을 각각 계산해 `AlarmManager`에 예약했습니다. 도착 예정 시각이 지난 뒤 경로 일정을 일반 일정으로 옮기는 작업은 `WorkManager`에 맡겼습니다. 경로를 바꾸면 알림과 전환 작업을 모두 다시 예약합니다.

<sub>[알림 시각 계산](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1049-L1083) · [알림 예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/util/AlarmScheduler.kt#L21-L54) · [일정 전환 예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1085-L1137) · [경로 변경 후 재예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L992-L1018)</sub>

## 트러블슈팅

<details>
<summary><strong>경로 일정을 옮길 때 서버 원본을 지우는 시점</strong></summary>

서버에서 경로 일정을 먼저 지우면 기기 캘린더에 저장하는 도중 오류가 났을 때 원본까지 잃게 됩니다.

원래 경로 일정의 ID로 이미 옮긴 기록을 먼저 찾고, 없을 때만 기기 캘린더에 일반 일정을 만듭니다. Room에서 새 일정을 다시 읽을 수 있어야 서버에 원본 삭제를 요청합니다. 이 마지막 요청이 실패하면 양쪽에 기록이 남을 수 있습니다.

<sub>[저장 확인과 원본 삭제](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L1458-L1548)</sub>

</details>

<details>
<summary><strong>이번 주 일정에 꽂은 핀이 다음 주에도 보이는 문제</strong></summary>

반복 일정은 모든 회차가 같은 ID를 씁니다. 원본에 고정 여부만 기록하면 어느 주에 핀을 꽂았는지 알 수 없었습니다.

고정한 회차의 시작일을 `pinnedDates`에 저장하고, 목록을 다시 만들 때 그 날짜에만 핀을 표시했습니다. 홈 목록의 `DiffUtil`도 일정 ID와 시작일을 함께 비교합니다.

<sub>[고정 날짜 저장](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L1278-L1319) · [회차별 핀 표시](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L914-L925) · [목록 항목 비교](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/home/ScheduleRVAdapter.kt#L139-L148)</sub>

</details>

<details>
<summary><strong>‘출발 10분 전’으로 바꿔도 남아 있는 30분 전 알림</strong></summary>

예약을 취소하려면 처음 예약할 때와 같은 `PendingIntent`를 찾아야 합니다. Pace에서는 `pace://alarm/{일정 ID}/{알림 종류}/{분}`으로 예약을 구분합니다. 마지막 값이 30에서 10으로 바뀌니 새 URI로는 기존 예약을 찾을 수 없었습니다.

그래서 서버에 수정 요청을 보내기 전에 기존 설정을 읽어 뒀습니다. 수정이 성공하면 이전 값으로 예약을 취소한 뒤, 변경된 일정으로 다시 예약합니다.

<sub>[알림 식별과 취소](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/util/AlarmScheduler.kt#L57-L101) · [수정 전 설정 조회](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L928-L957) · [재예약](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L992-L1018)</sub>

</details>

<details>
<summary><strong>종일 반복 일정의 취소 날짜가 하루 어긋난 이유</strong></summary>

서울의 3월 28일 자정은 UTC로 3월 27일 오후 3시입니다. 28일 종일 일정을 취소할 때 서울 자정을 그대로 변환하면 원래 회차의 날짜와 맞지 않았습니다.

3월 28일 하루를 취소할 때는 UTC 기준으로 28일 0시부터 29일 0시까지를 저장했습니다. 시작 시각이 정해진 일정에는 기기 시간대를 적용했습니다.

<sub>[Calendar Provider에 취소 예외 기록](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/ScheduleRepositoryImpl.kt#L112-L152)</sub>

</details>

<details>
<summary><strong>지도를 옮긴 뒤에도 이전 장소가 표시될 때</strong></summary>

지도를 연달아 움직이면 처음 요청한 장소 정보가 나중에 도착할 수 있습니다. 지도 중심이 바뀔 때마다 요청에 번호를 붙이고, 가장 최근 번호의 응답만 화면에 반영했습니다.

이전 위치의 조회가 뒤늦게 실패하면서 현재 장소의 선택 버튼을 비활성화할 수도 있어, 실패 응답에도 같은 검사를 적용했습니다.

<sub>[장소 조회와 버튼 상태 처리](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L3382-L3441)</sub>

</details>

<details>
<summary><strong>잠금을 풀지 않고 출발 알림 끄기</strong></summary>

알람 화면을 열 때 잠금 해제를 요청하던 `requestDismissKeyguard()` 호출을 뺐습니다. 잠금 화면 위에 알람을 띄우고, ‘알림 끄기’를 누르면 알림을 지우고 알람 화면을 닫습니다.

Android 16 에뮬레이터에서 별도 테스트 앱으로 출발 알림을 한 건 예약했을 때는 화면이 꺼져 있어도 예약 시각에 전체 화면 알람이 열렸습니다. 알림을 끄면 잠금 화면으로 돌아갔습니다.

다만 이전 알림을 지우지 않고 다음 알림을 예약했을 때는 진동이 기록돼도 전체 화면이 다시 열리지 않는 경우가 있었습니다.

<sub>[잠금 화면 표시와 종료](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/AlertActivity.kt#L105-L130) · [알림 수신과 진동 설정](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/AlarmReceiver.kt#L36-L64)</sub>

</details>

## 그 밖의 작업

**검색과 장소 관리**

- 일정 검색에 [색상과 경로 포함 여부 필터](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/ScheduleViewModel.kt#L258-L305)를 연결하고, [결과를 날짜별로 묶어](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/calendar/SearchFragment.kt#L341-L355) 보여 줍니다.
- 장소를 검색한 뒤 지도 중심을 300m 이상 옮기면 [현재 지역에서 다시 검색하는 버튼](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/route/RouteFragment.kt#L3845-L3863)을 표시합니다.
- 저장한 장소의 그룹을 편집할 때 처음 선택과 비교해 [새로 추가하거나 해제한 그룹만](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/search_box/group/SavePlaceGroupSelectBottomSheet.kt#L104-L125) 서버에 반영하도록 했습니다.

**로그인과 인증**

- [카카오 로그인 결과를 Pace 서버 인증에 연결](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/onboarding/OnboardingFragment.kt#L157-L195)했습니다. 앱을 다시 열면 [저장된 토큰과 권한 상태](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/splash/SplashActivity.kt#L57-L100)에 따라 첫 화면을 정합니다.
- 여러 요청에서 동시에 401 응답을 받으면 [먼저 갱신된 토큰을 재사용](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/auth/TokenAuthenticator.kt#L30-L95)합니다.

**사용자 설정과 화면 전환**

- 새 일정을 저장할 [기본 캘린더와 화면에 표시할 캘린더](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/viewmodel/SettingsViewModel.kt#L52-L86)를 따로 선택할 수 있게 했습니다.
- [알림과 도착 여유 시간 설정](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/data/repository/repositoryImpl/SettingsRepositoryImpl.kt#L41-L98)은 Room에 먼저 저장하고, 서버 전송에 실패하면 네트워크가 연결됐을 때 다시 전송합니다.
- [탭을 전환할 때](https://github.com/0Whitebird0/Pace_android/blob/develop/app/src/main/java/com/example/pace/ui/main/MainActivity.kt#L389-L410)는 기존 Fragment를 찾아 다시 표시하고, 같은 탭을 연달아 눌러도 화면을 새로 만들지 않게 했습니다.

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 화면 | Kotlin, XML, View Binding, Fragment, ViewPager2 |
| 상태 관리 | ViewModel, Coroutines, Flow |
| 저장과 통신 | Android Calendar Provider, Room, Retrofit, OkHttp |
| 지도 | Google Maps SDK for Android, Places SDK for Android |
| 알림과 백그라운드 작업 | AlarmManager, PendingIntent, NotificationChannel, WorkManager |
