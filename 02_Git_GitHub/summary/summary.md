# Git·GitHub 기초 및 협업

## 목차
1. [Git이 필요한 이유](#1-git이-필요한-이유)
2. [Git과 GitHub](#2-git과-github)
3. [개발 환경 준비](#3-개발-환경-준비)
4. [저장소(Repository)와 git init](#4-저장소repository와-git-init)
5. [Git의 3영역과 파일 상태](#5-git의-3영역과-파일-상태)
6. [상태 확인: git status](#6-상태-확인-git-status)
7. [파일 기록 실습](#7-파일-기록-실습)
8. [커밋 해시(Commit Hash)](#8-커밋-해시commit-hash)
9. [GitHub에 올리고 받기: push와 pull](#9-github에-올리고-받기-push와-pull)
10. [명령어 한눈에 보기](#10-명령어-한눈에-보기)

---

## 1. Git이 필요한 이유

- **필요한 상황:** 파일을 계속 고쳐 가며 저장해야 하는 경우
  - 예: `보고서_최종.docx`, `보고서_최종_진짜.docx`, `보고서_최종_수정2.docx`처럼 파일이 늘어나는 상황
- **장점**
  - 어떤 버전이 최신인지 바로 확인 가능
  - 원하는 시점의 버전으로 복구 가능
  - 누가, 언제, 무엇을 바꿨는지 기록으로 남음

---

## 2. Git과 GitHub

| 구분 | Git | GitHub |
|---|---|---|
| 정체 | 버전 관리 프로그램 | Git 저장소를 올려 두는 온라인 서비스 |
| 위치 | 내 컴퓨터(로컬) | 인터넷(클라우드) |
| 역할 | 파일 변경 이력 기록·관리 | 백업, 공유, 다른 사람과 협업 |
| 비유 | 휴대폰 **갤러리** | **클라우드 앨범** |

- Git만으로도 버전 관리 가능, GitHub는 그 기록을 온라인에 올려 공유하는 용도

---

## 3. 개발 환경 준비

### 3-1. VS Code 기본 터미널을 Git Bash로 변경

1. VS Code 실행
2. `Ctrl + Shift + P` → **Terminal: Select Default Profile** 검색
3. **Git Bash** 선택

### 3-2. 터미널 기본 명령어

| 명령어 / 단축키 | 설명 |
|---|---|
| `` Ctrl + ` `` | VS Code 터미널 열기 (숫자 1 왼쪽 키) |
| `code .` | 현재 폴더를 VS Code로 열기 |
| `pwd` | 현재 위치(경로) 출력 |
| `ls` | 폴더 안 파일 목록 보기 |
| `ls -al` | 숨김 파일까지 자세한 목록으로 보기 |
| `cd 폴더명` | 폴더 이동 (`cd ..`: 상위 폴더로 이동) |
| `mkdir 폴더명` | 새 폴더 만들기 |
| `↑` / `↓` | 이전·다음 명령어 다시 불러오기 |
| `clear` | 터미널 화면 비우기 |
| `Ctrl + C` | 실행 중인 명령 취소 |
| `q` / `:q` | `git log` 같은 긴 화면이나 편집기(Vim)에서 빠져나오기 |

### 3-3. Git 처음 설정 (컴퓨터마다 한 번)

```bash
git config --global user.name "Hong Gildong"        # 커밋 기록에 남을 이름
git config --global user.email "hong@example.com"   # GitHub 가입 이메일
git config --global init.defaultBranch main         # 기본 브랜치 이름을 GitHub와 같은 main으로
git config --global pull.rebase false               # git pull 시 merge 방식으로 합치기
git config --global --list                          # 설정 확인
```

---

## 4. 저장소(Repository)와 git init

- **저장소(Repository):** Git이 변경 이력을 기록하는 폴더
- **`git init`:** 현재 폴더를 Git 저장소로 만드는 명령
  - 실행하면 폴더 안의 모든 파일과 하위 폴더가 Git의 관리 대상이 됨
  - 숨김 폴더 `.git` 생성 → 모든 기록이 보관되는 **앨범** 역할
  - `.git` 폴더를 지우면 기록 전체가 사라지므로 삭제 금지

```bash
mkdir git-practice
cd git-practice
git init
ls -al        # .git 폴더 생성 확인
```

---

## 5. Git의 3영역과 파일 상태

```mermaid
flowchart LR
    subgraph WD["🖊️ 작업 폴더 (Working Directory)"]
        direction TB
        NEW["📄 1일차_과제.md 작성"]
        U["<b>Untracked</b><br/>처음 보는 파일"]
        NEW --> U
    end

    subgraph SA["📥 스테이징 영역 (Staging Area)"]
        S["<b>Staged</b><br/>기록할 준비 완료"]
    end

    subgraph RP["🗄️ 저장소 (Repository)"]
        direction TB
        UM["<b>Unmodified</b><br/>기록과 똑같음"]
        M["<b>Modified</b><br/>기록과 달라짐"]
        UM -- "파일 수정" --> M
    end

    U -- "git add" --> S
    S -- "git commit" --> UM
    M -- "git add" --> S

    style WD fill:#FFF7EB,stroke:#FFF7EB
    style SA fill:#EEF3FF,stroke:#EEF3FF
    style RP fill:#ECFAF0,stroke:#ECFAF0
    style NEW fill:#FFFFFF,stroke:#CBD5E1,stroke-dasharray: 4 3
    style U fill:#FFFFFF,stroke:#94A3B8,color:#334155
    style S fill:#FFFFFF,stroke:#2563EB,color:#1D4ED8
    style UM fill:#FFFFFF,stroke:#16A34A,color:#15803D
    style M fill:#FFFFFF,stroke:#D97706,color:#B45309
```

### 3영역

| 영역 | 하는 일 | 비유 |
|---|---|---|
| 🖊️ 작업 폴더 | 실제로 파일을 만들고 고치는 곳 | 책상 위 |
| 📥 스테이징 영역 | 다음 커밋에 넣을 변경 사항을 골라 두는 곳 | 사진 찍기 전 대기석 |
| 🗄️ 저장소 | 커밋(기록)이 쌓이는 곳 | 앨범 |

### 상태 변화 흐름

| 현재 상태 | 의미 | 다음 단계 |
|---|---|---|
| **Untracked** | Git이 처음 보는 파일 | `git add` → Staged |
| **Staged** | 기록할 준비 완료 | `git commit` → Unmodified |
| **Unmodified** | 마지막 기록과 똑같음 | 파일 수정 → Modified |
| **Modified** | 마지막 기록과 달라짐 | `git add` → Staged |

### VS Code에서 보이는 표시

| 상태 | 의미 | VS Code 표시 |
|---|---|---|
| **Untracked** | Git이 아직 추적하지 않는 새 파일 | `U` |
| **Modified** | 마지막 커밋 이후 내용이 바뀐 파일 | `M` |
| **Staged** | 다음 커밋에 포함하도록 선택한 변경 | **스테이징된 변경 사항** 목록에 표시 |
| **Unmodified** | 마지막 커밋과 내용이 같은 파일 | 표시 없음 |
| **Deleted** | 추적하던 파일이 삭제됨 | `D` |

---

## 6. 상태 확인: git status

- `git status`: **지금 Git이 어떤 상태인지** 확인하는 명령
- 아무것도 바꾸지 않고 보여 주기만 하므로 언제 실행해도 안전
- add, commit, push 전후로 습관처럼 확인하는 것이 중요

| 메시지 | 뜻 |
|---|---|
| `On branch main` | 현재 `main` 브랜치에서 작업 중 |
| `No commits yet` | 아직 커밋이 하나도 없음 |
| `Untracked files` | Git이 처음 보는 파일이 있음 (빨간 글씨) |
| `Changes not staged for commit` | 수정했지만 아직 `git add` 하지 않은 파일이 있음 (빨간 글씨) |
| `Changes to be committed` | `git add` 완료, 커밋 대기 중 (초록 글씨) |
| `nothing to commit, working tree clean` | 기록할 변경 사항 없음, 모두 커밋된 상태 |

---

## 7. 파일 기록 실습

- VS Code의 **Source Control(소스 제어)** 탭에서 파일별 변경 내역과 커밋 상태 확인 가능

### 7-1. 새 파일을 만들었을 때

```bash
# 1. about-me.md 파일 생성 → 내용 입력 → 저장
git status                          # Untracked 상태 확인
git add about-me.md                 # 2. 스테이징 영역에 올리기
git commit -m "about-me.md 추가"     # 3. 저장소에 기록
git status                          # working tree clean 확인
```

### 7-2. 기존 파일을 수정했을 때

```bash
# 1. about-me.md 내용 수정 → 저장
git status                          # Modified 상태 확인
git add about-me.md                 # 2. 수정 내용을 스테이징
git commit -m "about-me.md 자기소개 수정"   # 3. 기록
```

### 7-3. 알아 둘 점

- **`git add .`**: 바뀐 파일 전부를 한 번에 스테이징
  - 편리하지만 의도하지 않은 파일까지 들어갈 수 있음
  - 처음에는 `git add 파일명`으로 하나씩 올리는 방식 권장
- **커밋 메시지:** 무엇을 했는지 알아볼 수 있게 작성
  - 좋은 예: `"about-me.md 취미 항목 추가"`
  - 나쁜 예: `"수정"`, `"ㅇㅇ"`
- **변경 내역 확인**
  - `git log`: 커밋 목록 보기 (`q`로 나가기)
  - `git diff`: 아직 add 하지 않은 변경 내용 보기
  - VS Code의 **Git Graph**로 보면 더 보기 편함

---

## 8. 커밋 해시(Commit Hash)

- **커밋 해시:** 커밋마다 자동으로 붙는 **고유 번호(ID)**
- 사진마다 붙는 고유 파일명처럼, 커밋 하나를 정확히 가리킬 때 사용
- 40자리 16진수(0~9, a~f)로 구성

```text
commit 3f2a9c1e8b7d6a5f4e3d2c1b0a9f8e7d6c5b4a39
Author: Hong Gildong <hong@example.com>
Date:   Mon Dec 21 10:30:00 2026 +0900

    about-me.md 추가
```

### 특징

| 특징 | 설명 |
|---|---|
| 자동 생성 | 직접 정하지 않음, 커밋할 때 Git이 계산해서 붙임 |
| 고유함 | 같은 내용이라도 작성자·시간·이전 커밋이 다르면 해시도 다름 |
| 줄여 쓰기 가능 | 앞 7자리만으로도 구분 가능 (예: `3f2a9c1`) |
| 변경 불가 | 커밋 내용이 바뀌면 해시도 바뀜 → 기록이 몰래 바뀌지 않았음을 보장 |

### 확인·활용 방법

```bash
git log --oneline        # 해시 앞 7자리 + 커밋 메시지를 한 줄씩 보기
# 3f2a9c1 about-me.md 추가
# 8b1e4d0 README 작성

git show 3f2a9c1         # 해당 커밋에서 무엇이 바뀌었는지 보기
```

---

## 9. GitHub에 올리고 받기: push와 pull

### 9-1. 원격 저장소 연결 (처음 한 번)

```bash
git remote add origin https://github.com/아이디/저장소이름.git   # GitHub 저장소를 origin이라는 이름으로 연결
git remote -v                                                   # 연결 확인
git push -u origin main                                         # 첫 push (-u: 이후엔 git push만 써도 됨)
```

- `origin`: 연결한 GitHub 저장소의 별명 (관례적으로 origin 사용)
- `main`: 올리거나 받을 브랜치 이름

### 9-2. push와 pull

| 명령어 | 방향 | 사용 시점 |
|---|---|---|
| `git push origin main` | 내 컴퓨터 → GitHub | 로컬에서 커밋한 내용을 GitHub에 **올릴 때** |
| `git pull origin main` | GitHub → 내 컴퓨터 | GitHub에 있는 새 변경 사항을 내 컴퓨터로 **가져와 합칠 때** |
| `git clone 주소` | GitHub → 내 컴퓨터 | GitHub 저장소를 처음 **통째로 복사해 올 때** |

- push는 **커밋된 것만** 올라감 → add, commit 없이 push하면 반영 안 됨
- 협업 시 작업 시작 전 `pull`, 작업 후 `push` 습관화

### 9-3. push가 거절될 때 (`rejected`, `non-fast-forward`)

```text
! [rejected]        main -> main (non-fast-forward)
hint: Updates were rejected because the tip of your current branch is behind its remote counterpart.
```

- **원인:** GitHub에 내 컴퓨터에는 없는 커밋이 먼저 있음
  - 예: GitHub에서 저장소를 만들 때 README를 함께 생성한 경우
- **해결:** GitHub 내용을 먼저 받아 합친 뒤 다시 push

```bash
git pull origin main
# "refusing to merge unrelated histories" 오류가 나면:
git pull origin main --allow-unrelated-histories
git push origin main
```

- `git push --force`는 GitHub에 있던 커밋을 지워 버리므로 사용 금지

---

## 10. 명령어 한눈에 보기

| 단계 | 명령어 | 설명 |
|---|---|---|
| 설정 | `git config --global ...` | 이름·이메일 등 처음 설정 |
| 시작 | `git init` | 현재 폴더를 Git 저장소로 만들기 |
| 확인 | `git status` | 현재 상태 확인 |
| 준비 | `git add 파일명` / `git add .` | 스테이징 영역에 올리기 |
| 기록 | `git commit -m "메시지"` | 저장소에 기록 (해시 생성) |
| 이력 | `git log` / `git log --oneline` | 커밋 목록·해시 보기 |
| 비교 | `git diff` | 변경 내용 보기 |
| 연결 | `git remote add origin 주소` | GitHub 저장소 연결 |
| 올리기 | `git push origin main` | GitHub에 업로드 |
| 받기 | `git pull origin main` | GitHub 변경 사항 가져와 합치기 |
| 복사 | `git clone 주소` | GitHub 저장소 내려받기 |
