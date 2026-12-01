# 숫자 야구 · 업다운 — 안드로이드 게임 앱

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-007396?logo=openjdk&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-21-3DDC84)
![targetSdk](https://img.shields.io/badge/targetSdk-33-3DDC84)
![Android Studio](https://img.shields.io/badge/IDE-Android%20Studio-3DDC84?logo=androidstudio&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-7.5%20%2F%20AGP%207.4.2-02303A?logo=gradle&logoColor=white)

모바일 프로그래밍 기말 프로젝트로 만든 안드로이드 앱입니다. 메인 화면에서 두 가지 숫자 맞히기 게임
(**숫자 야구**, **업다운**)을 골라 실행하고, 결과는 `Toast`와 `AlertDialog`로 바로 확인합니다.
화면은 XML 레이아웃, 게임 로직은 Activity(Java)로만 구성되어 있고 서버 통신이나 DB 없이 단말 안에서 동작합니다.

| 항목 | 내용 |
| --- | --- |
| 패키지 | `com.example.finalproject003` |
| 화면 | 메인(`MainActivity`), 숫자 야구(`baseball`), 업다운(`updown`) |
| 발표 자료 | `Mobile+Programing+Final+Project.pptx` (18장) |

---

## 목차

1. [화면 구성](#화면-구성)
2. [게임 규칙](#게임-규칙)
3. [기술 스택](#기술-스택)
4. [프로젝트 구조](#프로젝트-구조)
5. [실행 방법](#실행-방법)
6. [구현 메모와 제한 사항](#구현-메모와-제한-사항)
7. [발표 자료](#발표-자료)

---

## 화면 구성

| 화면 | Activity | 레이아웃 | 구성 |
| --- | --- | --- | --- |
| 메인 | `MainActivity` | `res/layout/activity_main.xml` | 제목(`게임을 선택하세요`), `숫자 야구`·`업다운` 버튼(각 40sp), 하단 `게임 버그 신고` 버튼 |
| 숫자 야구 | `baseball` | `res/layout/baseball.xml` | 제목, 게임 이미지, 숫자 입력 `EditText`, `제출`·`이전 화면` 버튼 |
| 업다운 | `updown` | `res/layout/updown.xml` | 같은 구성 (이미지와 문구만 다름) |

세 화면 모두 세로 `LinearLayout`으로 배치했고, 입력 필드는 `inputType="number"`라 숫자 키패드만 열립니다.
중간 결과는 별도 TextView 없이 `Toast`로, 판이 끝날 때는 `AlertDialog`로 표시합니다.

---

## 게임 규칙

| 항목 | 숫자 야구 | 업다운 |
| --- | --- | --- |
| 정답 | `100`~`1099` 사이 임의의 수 (`Random.nextInt(1000) + 100`) | `1`~`100` 사이 임의의 수 (`Random.nextInt(100) + 1`) |
| 입력 | 세 자리 수 (자릿수 검증은 없음) | 숫자 (자릿수 제한 없음) |
| 힌트 | 자리와 값이 모두 같으면 Strike, 값만 같으면 Ball → `Strike: n  Ball: m` | 정답보다 작으면 `Up!`, 크면 `Down!` |
| 성공 | 스트라이크 3 → `정답입니다.` 다이얼로그 (`homerun` 이미지, 시도 횟수) | 정답 → `정답입니다!` 다이얼로그 (`jungdap` 이미지, 시도 횟수) |
| 실패 | 10회 시도 → `게임 오버!` 다이얼로그 (`out` 이미지, 정답 공개) | 10회 시도 → `게임 오버!` 다이얼로그 (`ohdap` 이미지, 정답 공개) |

숫자 야구는 입력값과 정답을 문자열로 바꾼 뒤 자리별로 비교해 스트라이크·볼을 셉니다(`checkBaseballGuess`).
업다운은 `checkUpDownGuess`에서 대소만 비교합니다. 판이 끝나면 `resetGame()`이 입력값과 시도 횟수를 초기화합니다.

---

## 기술 스택

- **Java 8** (`sourceCompatibility` / `targetCompatibility` 1.8)
- **Android SDK** `compileSdk 33`, `minSdk 21`, `targetSdk 33`
- **AppCompat** `com.android.support:appcompat-v7:28.0.0`, `com.android.support.constraint:constraint-layout:2.0.4`
  (AndroidX가 아닌 구 support 라이브러리 기준)
- **Gradle 7.5**, Android Gradle Plugin 7.4.2
- **테스트**: JUnit 4.13.2, Espresso 3.0.2 — 프로젝트 생성 시 만들어진 기본 테스트만 있습니다
- **화면**: XML 레이아웃, `Theme.AppCompat.Light.DarkActionBar` 테마, 색상은 기본 purple/teal에 `red` 추가
- **이미지 자원**: `drawable/`의 게임 이미지 6종(`baseball`, `updown`, `homerun`, `jungdap`, `ohdap`, `out`)

---

## 프로젝트 구조

```text
MobileProgramming/
├── FinalProject003/                        # Android Studio 프로젝트
│   ├── build.gradle                        # AGP 7.4.2
│   ├── settings.gradle
│   ├── gradle/wrapper/                     # Gradle 7.5
│   └── app/
│       ├── build.gradle                    # compileSdk 33, minSdk 21
│       └── src/main/
│           ├── AndroidManifest.xml          # MainActivity(런처) + 게임 Activity 2개
│           ├── java/com/example/finalproject003/
│           │   ├── MainActivity.java        # 게임 선택, 버그 신고 버튼
│           │   ├── baseball.java            # 숫자 야구
│           │   └── updown.java              # 업다운
│           └── res/
│               ├── layout/                  # activity_main, baseball, updown
│               ├── drawable/                # 게임 이미지 6종
│               └── values/                  # strings, colors, themes (+ values-night)
├── Final+Project003.zip                    # 위 프로젝트와 같은 소스의 압축본
├── Mobile+Programing+Final+Project.pptx    # 발표 자료 (18장)
└── README.md
```

---

## 실행 방법

1. Android Studio에서 `File > Open`으로 `FinalProject003` 폴더를 엽니다. (압축 파일이 아니라 폴더를 엽니다.)
2. Gradle sync를 실행합니다. SDK 33과 빌드 도구가 없으면 설치 안내를 따릅니다.
   Gradle 7.5 / AGP 7.4.2 기준이라 **JDK 11 이상**이 필요합니다.
3. 에뮬레이터나 USB 디버깅을 켠 기기에서 `app` 모듈을 실행합니다(`minSdk 21`).
4. 메인 화면에서 `숫자 야구` 또는 `업다운`을 눌러 게임을 시작합니다. `이전 화면` 버튼으로 메인으로 돌아옵니다.

빌드된 APK는 저장소에 없습니다.

---

## 구현 메모와 제한 사항

- **업다운은 판이 끝나도 정답이 바뀌지 않습니다.** `updown.resetGame()`은 입력값과 시도 횟수만 초기화하고
  정답을 다시 뽑지 않습니다. 숫자 야구는 `resetGame()`에서 정답을 새로 생성합니다.
- **시도 횟수가 10인 상태에서 정답을 맞히면** 정답 다이얼로그 뒤에 게임 오버 다이얼로그가 한 번 더 뜹니다.
  정답 판정과 `attemptCount >= 10` 검사가 각각 실행되기 때문입니다.
- **숫자 야구는 네 자리 정답이 나올 수 있습니다.** `Random.nextInt(1000) + 100`이라 정답 범위가 `100`~`1099`이고,
  `1000` 이상이 걸리면 네 자리 수가 되어 세 자리 입력으로는 스트라이크 3을 만들 수 없습니다.
- **입력 검증은 비어 있는지만 확인합니다.** `inputType="number"`로 숫자 키패드만 열리지만
  `Integer.parseInt` 앞에 예외 처리는 없고, 자릿수도 제한하지 않아 세 자리가 아닌 수를 넣으면 그대로 비교합니다.
- **`이전 화면` 버튼**은 `finish()` 후 `MainActivity`를 다시 `startActivity`합니다. 화면은 정상적으로 돌아가지만
  메인 Activity가 백스택에 하나 더 쌓입니다.
- **`게임 버그 신고` 버튼**은 `Intent.ACTION_WEB_SEARCH`로 `112`를 검색합니다. `https://www.police.go.kr` Uri는
  선언만 되어 있고 사용되지 않습니다.
- **런처 앱 이름**은 `res/values/strings.xml`의 `app_name` 값인 `Kim Geon Hyo`로 표시됩니다.
- **게임 상태를 저장하지 않습니다.** 최고 기록이나 진행 상황을 보관하지 않아 앱을 다시 켜면 초기화됩니다.
- **사용하지 않는 필드와 뷰가 남아 있습니다.** `resultTextView`, `baseballImage`, `updownImage`는 `findViewById`로
  연결만 하고 참조하지 않으며, `activity_main.xml`의 `game_layout`은 `visibility="gone"`인 빈 컨테이너입니다.

---

## 발표 자료

`Mobile+Programing+Final+Project.pptx` (18장) 슬라이드를 README에 그대로 옮겨 두었습니다.

<details>
<summary>발표 자료(PPT) 슬라이드 보기 (18장)</summary>

<br>

![슬라이드1](https://github.com/user-attachments/assets/43e51f30-3ca9-4b19-8bb3-f4eae4252436)
![슬라이드2](https://github.com/user-attachments/assets/2c547052-6976-4d58-b96d-0d8acfaea343)
![슬라이드3](https://github.com/user-attachments/assets/11eba4bc-9177-4a87-9f36-44eb08b186db)
![슬라이드4](https://github.com/user-attachments/assets/aee17c2c-91f8-4c28-bf42-51fb04bb98ab)
![슬라이드5](https://github.com/user-attachments/assets/52e98f19-d6d1-47f9-a8ac-a0afe3b70592)
![슬라이드6](https://github.com/user-attachments/assets/981796be-f3ba-4771-b2be-1e0655cab2da)
![슬라이드7](https://github.com/user-attachments/assets/89e28b97-1068-4282-949f-2eb9f6f67773)
![슬라이드8](https://github.com/user-attachments/assets/a96525e1-3d0e-4144-a57b-ba0d4115029c)
![슬라이드9](https://github.com/user-attachments/assets/9dff263b-c1e8-4f39-8259-5bdc0eab035a)
![슬라이드10](https://github.com/user-attachments/assets/185c97cc-0090-412e-bfd4-71d1961bbb44)
![슬라이드11](https://github.com/user-attachments/assets/5aeae942-2b13-46bb-840b-545f556575b2)
![슬라이드12](https://github.com/user-attachments/assets/df7de52f-8e24-41a0-b69b-d0f29a89e754)
![슬라이드13](https://github.com/user-attachments/assets/69f74f2f-4197-482a-b50c-1cdccf6083b9)
![슬라이드14](https://github.com/user-attachments/assets/44a0c65e-917d-486a-81dd-a8c2e35da656)
![슬라이드15](https://github.com/user-attachments/assets/49b1cbf9-c23a-4135-9abc-a85869e4b461)
![슬라이드16](https://github.com/user-attachments/assets/df25ef64-f51a-47c7-9494-aa74e2be7a91)
![슬라이드17](https://github.com/user-attachments/assets/eeea4bb5-b2f4-496a-a038-fa66f9cde6c3)
![슬라이드18](https://github.com/user-attachments/assets/c1617b00-0ee7-47dc-a3dc-0fc70bff4a3f)

</details>
