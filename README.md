# CatchWord

흩어진 글자를 순서대로 골라 제시어를 완성하는 **Java Swing 데스크톱 게임**입니다.

## 1. 주요 기능

**계정**
- 회원가입, 로그인, 로그아웃
- 내 최고 점수와 레벨 조회, 전체 랭킹

**플레이**
- 5단계 난이도, 한 판 5문제, 제한 시간 60초
- 아이템: 일시정지, 힌트, 시간 추가
- 방해 요소: 암전, 글자 잠금

## 2. 기술 스택

**Language / UI**<br>
![Java](https://img.shields.io/badge/Java%2017-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-5382A1?style=for-the-badge)

**저장**<br>
![Text File](https://img.shields.io/badge/Text%20File-555555?style=for-the-badge)

**개발 환경**<br>
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)

## 3. 시스템 아키텍처

<p align="center">
  <img src="docs/images/architecture.png" alt="CatchWord 시스템 아키텍처" width="100%">
</p>

| 구성 | 역할 |
| --- | --- |
| `login` | 시작, 로그인, 회원가입 화면 |
| `main` | 프로그램 시작점, 메뉴, 계정과 기록 처리 |
| `game` | 게임 진행과 결과 화면 |
| `data` | 제시어, 계정, 기록 텍스트 파일 |
| `resources/imgs` | 배경, 버튼, 아이콘 이미지 |

## 4. 실행 방법

JDK 17 이상이 필요합니다. 아래 명령은 Windows cmd 기준이며, **프로젝트 최상위 폴더**에서 실행합니다. 이미지와 데이터를 상대경로로 읽기 때문입니다.

```bat
dir /s /b src\*.java > sources.txt
javac -encoding UTF-8 -d bin @sources.txt
java -cp bin main.GameManager
```

Eclipse를 쓴다면 프로젝트를 가져온 뒤 `main.GameManager`를 실행합니다.

## 5. 프로젝트 구조

```
KGUCatchWordGame/
├── src/
│   ├── login/               # StartFrame, LoginFrame, JoinFrame
│   ├── main/                # GameManager, MainFrame, MainMenu, Player, PlayerRecord
│   ├── game/                # Catchword, Difficulty, ScorePanel, Button
│   └── module-info.java
├── resources/imgs/          # 이미지
├── data/
│   ├── words.txt            # 제시어 180개 (3~7글자)
│   ├── player.sample.txt    # 계정 파일 예시
│   └── record.sample.txt    # 기록 파일 예시
├── docs/images/             # 아키텍처 이미지
└── README.md
```

`data/player.txt`와 `data/record.txt`는 실행 중에 만들어지며 Git에는 올라가지 않습니다.

## 6. 게임 규칙

### 진행

- 화면 위의 제시어를 첫 글자부터 차례로 누릅니다. 맞힌 글자는 파란색이 됩니다.
- 틀리면 1초가 줄고, 경고음과 함께 화면이 빨갛게 깜박인 뒤 제시어가 바뀝니다.
- 5문제를 모두 풀거나 시간이 다 되면 끝납니다.

### 난이도

| 단계 | 글자 수 | 버튼 배열 | 문제당 점수 | 정답 보너스 시간 |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 3 | 3×3 | 1 | 0초 |
| 2 | 4 | 3×3 | 2 | 0초 |
| 3 | 5 | 3×3 | 3 | 3초 |
| 4 | 6 | 4×4 | 4 | 4초 |
| 5 | 7 | 4×4 | 5 | 5초 |

남은 시간은 60초를 넘지 않습니다.

### 아이템

| 아이템 | 단계 | 효과 |
| --- | :---: | --- |
| 일시정지 | 1~5 | 시간을 멈춥니다. 한 판에 한 번이며, 다시 시작하면 제시어가 바뀝니다. |
| 힌트 | 4~5 | 다음에 눌러야 할 버튼의 테두리가 깜박입니다. |
| 시간 추가 | 4~5 | 10초를 더합니다. |

힌트와 시간 추가는 한 판에 둘 중 하나를 한 번만 쓸 수 있고, 사용하면 누적 점수에서 5점이 빠집니다(최저 0점).

### 방해 요소 (3~5단계)

7초마다 둘 중 하나가 무작위로 발생합니다.

| 종류 | 내용 | 해제 |
| --- | --- | --- |
| 암전 | 화면이 어두워지고 제시어가 가려지며 버튼이 눌리지 않습니다. | 스위치 아이콘 |
| 글자 잠금 | 버튼 3개가 자물쇠로 바뀝니다. | 연필 아이콘 |

### 점수와 랭킹

- 최종 점수 = 누적 점수 + 남은 시간(초) × 단계
- 최고 점수를 넘으면 점수와 레벨을 함께 갱신하고, 점수가 같으면 더 높은 레벨만 반영합니다.
- 랭킹은 점수, 레벨 순으로 높은 사람이 위에 옵니다.
