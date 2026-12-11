# Git 연습 미션

조별 프로젝트 전에 Git 사용법을 익히기 위한 연습입니다.
**각자 혼자서** 미션을 순서대로 진행하면 됩니다. 연습용 레포라서 망가뜨려도 괜찮으니 편하게 해 보세요.

> 📌 이 문서에 나오는 `이름`은 **본인 영어 이름(소문자, 띄어쓰기 없이)** 으로 바꿔서 쓰세요.
> 예: `feature/members-이름` → `feature/members-jaehyun`
> 여러 명이 같은 레포를 쓰기 때문에, 이름을 붙여야 다른 사람과 겹치지 않습니다.

---

## 0. 먼저 알아둘 용어

| 용어 | 쉬운 설명 |
|---|---|
| **Git** | 내 컴퓨터에서 파일의 변경 기록을 저장해 주는 프로그램 |
| **GitHub** | 그 기록을 인터넷에 올려 팀원과 공유하는 사이트 |
| **레포(Repository)** | 프로젝트 폴더 하나. 여기서는 `git-practice` |
| **클론(Clone)** | GitHub의 레포를 내 컴퓨터로 복사해 오는 것 |
| **브랜치(Branch)** | 원본을 건드리지 않고 따로 작업하는 공간. 평행세계 같은 것 |
| **커밋(Commit)** | 지금까지의 변경 내용을 하나의 기록으로 저장하는 것. 게임의 세이브 |
| **푸시(Push)** | 내 컴퓨터의 커밋을 GitHub에 올리는 것 |
| **풀(Pull)** | GitHub의 최신 내용을 내 컴퓨터로 받아오는 것 |
| **이슈(Issue)** | GitHub에 등록하는 "할 일" 메모. `#번호`가 붙음 |
| **PR(Pull Request)** | "내 브랜치 작업을 합쳐 주세요"라고 요청하는 것 |
| **머지(Merge)** | 브랜치의 작업을 다른 브랜치에 합치는 것 |
| **충돌(Conflict)** | 같은 곳을 서로 다르게 고쳐서 Git이 어느 쪽을 쓸지 모르는 상태 |

**이 레포의 브랜치**
- `main`: 완성본
- `develop`: 모두의 작업이 모이는 곳
- `feature/...`: 각자 작업하는 곳

작업 흐름은 항상 이렇습니다.

```
develop에서 내 브랜치 만들기 → 파일 수정 → 커밋 → 푸시 → PR → 머지
```

---

## 1. 준비 (처음 한 번만)

### 1-1. 초대 수락
메일함에서 GitHub 초대 메일을 열고 **Accept invitation**을 누릅니다.
초대를 수락해야 내 작업을 올릴 수 있습니다.

### 1-2. IntelliJ로 레포 가져오기 (클론)
1. GitHub 레포 페이지에서 초록색 **`<> Code`** 버튼을 누릅니다.
2. **HTTPS** 탭의 주소 옆 복사 버튼을 누릅니다.
3. IntelliJ 첫 화면에서 **Clone Repository**를 누릅니다.
   (이미 다른 프로젝트가 열려 있다면 메뉴 **File → New → Project from Version Control**)
4. **URL** 칸에 복사한 주소를 붙여넣고 **Clone**을 누릅니다.
5. GitHub 로그인 창이 뜨면 **Log In via GitHub** → 브라우저에서 **Authorize**를 누릅니다.
6. "Trust project?" 창이 뜨면 **Trust Project**를 누릅니다.

### 1-3. 터미널 열기
명령어는 IntelliJ 안의 **터미널**에 입력합니다.

- 단축키 **`Alt` + `F12`**
- 또는 메뉴 **View → Tool Windows → Terminal**
- 또는 화면 왼쪽 아래의 `>_` 모양 아이콘

화면 아래쪽에 검은 입력창이 열리면 성공입니다.

> 💡 **명령어 입력 팁**
> - 이 문서의 명령어는 **한 줄씩 복사해서 붙여넣고 `Enter`** 를 누르면 됩니다.
> - 붙여넣기는 `Ctrl` + `V`입니다.
> - 글자 사이가 이상하게 벌어져 보이면 키보드가 '전자' 모드입니다. `Alt` + `=`를 한 번 누르세요.
> - 한/영 키가 한글로 되어 있으면 명령어가 깨집니다. 영어 상태에서 입력하세요.

### 1-4. 내 정보 등록
아래 세 줄을 한 줄씩 입력합니다. 따옴표 안을 본인 정보로 바꾸세요.

```bash
git config --global user.name "GitHub 아이디"
git config --global user.email "GitHub 가입 이메일"
git config --global pull.rebase false
```

- 첫째, 둘째 줄: 커밋에 "누가 했는지" 기록됩니다.
- 셋째 줄: 나중에 pull할 때 나는 경고를 미리 막아 줍니다.

아무 메시지 없이 다음 줄로 넘어가면 정상입니다.

### 1-5. develop 브랜치로 이동

```bash
git checkout develop
```

### ✅ 준비 완료 확인

```bash
git branch
```

`* develop`이 보이면 준비 끝입니다. (`*`는 "지금 내가 있는 브랜치"라는 뜻)

---

## 미션 1. 첫 PR 올리고 머지하기

### ① 내 브랜치 만들기

```bash
git pull origin develop
git checkout -b feature/members-이름
```

- 첫째 줄: 혹시 모를 최신 내용을 먼저 받아옵니다.
- 둘째 줄: 내 브랜치를 만들고 그 브랜치로 이동합니다.

### ② 파일 만들기
1. 왼쪽 **Project** 창에서 맨 위 `git-practice` 폴더를 **우클릭 → New → Directory**를 누르고 `members`를 입력합니다.
   (이미 `members` 폴더가 있으면 건너뜁니다)
2. `members` 폴더를 **우클릭 → New → File**을 누르고 `이름.md`를 입력합니다. (예: `jaehyun.md`)
3. "Add file to Git?" 창이 뜨면 **Cancel**을 눌러도 괜찮습니다. (아래 명령어로 추가합니다)
4. 열린 파일에 아래 내용을 쓰고 **`Ctrl` + `S`** 로 저장합니다.

```
# 이름
- 담당하고 싶은 파트:
- 한마디:
```

### ③ 커밋하고 올리기

```bash
git add .
git commit -m "docs: 이름 자기소개 추가"
git push origin feature/members-이름
```

- `git add .` : 바뀐 파일을 전부 "저장할 목록"에 담습니다. (`.`은 "전부"라는 뜻)
- `git commit -m "..."` : 담은 내용을 기록으로 저장합니다. 따옴표 안은 무엇을 했는지 짧게 씁니다.
- `git push origin 브랜치이름` : GitHub에 올립니다.

### ④ GitHub에서 PR 열고 머지하기
1. GitHub 레포 페이지를 새로고침합니다.
2. 위쪽에 노란 배너와 **Compare & pull request** 버튼이 보이면 누릅니다.
   (안 보이면 **Pull requests** 탭 → **New pull request**에서 compare를 내 브랜치로 고릅니다)
3. 화면 위쪽에서 **base: develop ← compare: feature/members-이름** 인지 확인합니다.
4. **Create pull request**를 누릅니다.
5. 아래쪽 초록색 **Merge pull request** → **Confirm merge**를 누릅니다.

### ✅ 완료 기준
GitHub 레포에서 브랜치를 `develop`으로 바꿨을 때 `members/이름.md`가 보이면 성공입니다.

---

## 미션 2. 이슈에서 브랜치 만들어 작업하기

실제 팀 프로젝트에서 가장 많이 쓰는 방식입니다.
**할 일을 이슈로 등록 → 이슈에서 브랜치 만들기 → 내 컴퓨터로 가져와 작업**하는 흐름입니다.

> 미션 1과의 차이: 미션 1은 내 컴퓨터에서 브랜치를 만들었고, 이번에는 **GitHub에서 브랜치를 먼저 만들고 가져옵니다.**

### ① 이슈 만들기
1. GitHub 레포 위쪽 **Issues** 탭 → 초록색 **New issue**를 누릅니다.
2. 제목과 내용을 쓰고 **Create** (또는 **Submit new issue**)를 누릅니다.
   - 제목: `[이름] 자기소개에 담당 파트 작성`
   - 내용: `members/이름.md의 담당하고 싶은 파트 채우기`
3. 이슈 제목 옆에 **`#숫자`** 가 붙습니다. 이 번호를 기억해 둡니다. (예: `#5`)

### ② 이슈에서 브랜치 만들기
1. 방금 만든 이슈 화면 오른쪽에서 **Development** 항목의 **Create a branch**를 누릅니다.
2. 창이 뜨면 아래처럼 설정합니다.
   - **Branch name**: `feature/이슈번호-이름` (예: `feature/5-jaehyun`)
   - **Change branch source**를 눌러 **develop**을 고릅니다. ← 꼭 확인!
   - **What's next?** 는 **Checkout locally**를 고릅니다.
3. **Create branch**를 누릅니다.
4. 내 컴퓨터로 가져오는 명령어가 나옵니다. 아래와 같은 내용입니다.

### ③ 내 컴퓨터로 가져오기

```bash
git fetch origin
git checkout feature/이슈번호-이름
```

- `git fetch origin` : GitHub에 새로 생긴 브랜치 목록을 받아옵니다. (파일 내용은 아직 안 바뀜)
- `git checkout 브랜치` : 그 브랜치로 이동합니다.

`branch '...' set up to track 'origin/...'` 메시지가 나오면 성공입니다.
GitHub 브랜치와 연결된 상태라서, 이 브랜치에서는 **`git push`만 입력해도** 올라갑니다.

### ④ 수정하고 올리기
`members/이름.md`의 `- 담당하고 싶은 파트:` 뒤에 내용을 채우고 `Ctrl` + `S`로 저장합니다.

```bash
git add .
git commit -m "docs: 담당 파트 작성 #이슈번호"
git push
```

> 💡 커밋 메시지에 `#5`처럼 이슈 번호를 넣으면, GitHub 이슈 화면에 이 커밋이 자동으로 연결되어 표시됩니다.

### ⑤ PR 열고 이슈 닫기
1. GitHub에서 PR을 엽니다. (**base: develop** 확인)
2. PR 내용 칸에 아래 한 줄을 씁니다.
   ```
   Closes #이슈번호
   ```
3. **Create pull request → Merge pull request → Confirm merge**를 누릅니다.
4. **Issues** 탭으로 가서 내 이슈가 자동으로 **Closed** 된 것을 확인합니다.

### ✅ 완료 기준
이슈가 자동으로 닫히고, 이슈 화면에 브랜치·커밋·PR이 모두 연결되어 보이면 성공입니다.

---

## 미션 3. 최신 코드 받아오기

GitHub에서 머지한 내용은 내 컴퓨터에 **자동으로 오지 않습니다.** 직접 받아와야 합니다.

```bash
git checkout develop
git pull origin develop
```

- 첫째 줄: develop 브랜치로 이동합니다.
- 둘째 줄: GitHub의 최신 develop을 받아옵니다.

### ✅ 완료 기준
왼쪽 Project 창의 `members` 폴더 안에 내 파일(과 다른 팀원 파일)이 보이면 성공입니다.

> 💡 **새 작업을 시작하기 전에는 항상 `develop` 이동 → `pull` → 브랜치 만들기** 순서로 합니다.
> 이 습관이 충돌을 가장 많이 줄여 줍니다.

---

## 미션 4. 충돌 내고 해결하기

혼자서 두 사람 역할을 합니다. 브랜치 A와 B에서 **내 자기소개 파일의 같은 줄**을 서로 다르게 고칩니다.

### ① A 역할

```bash
git checkout develop
git pull origin develop
git checkout -b feature/conflict-a-이름
```

`members/이름.md`의 `- 한마디:` 줄을 아래처럼 고치고 `Ctrl` + `S`로 저장합니다.

```
- 한마디: 사과
```

```bash
git add .
git commit -m "docs: 한마디 사과로 변경"
git push origin feature/conflict-a-이름
```

### ② B 역할
다시 develop으로 돌아가서 새 브랜치를 만듭니다.

```bash
git checkout develop
git checkout -b feature/conflict-b-이름
```

> 파일을 열어 보면 `사과`가 사라져 있습니다. 정상입니다.
> develop에는 아직 A의 작업이 합쳐지지 않았기 때문입니다.

**같은 줄**을 이번에는 이렇게 고치고 저장합니다.

```
- 한마디: 바나나
```

```bash
git add .
git commit -m "docs: 한마디 바나나로 변경"
git push origin feature/conflict-b-이름
```

### ③ 충돌 만들기
1. GitHub에서 **A 브랜치**로 develop에 PR을 열고 **머지**합니다.
2. **B 브랜치**로도 develop에 PR을 엽니다.
3. B의 PR 아래쪽에 **"This branch has conflicts that must be resolved"** 가 뜨면 성공입니다. (일부러 낸 충돌입니다)

### ④ 충돌 해결하기 (내 컴퓨터에서)

```bash
git checkout feature/conflict-b-이름
git pull origin develop
```

`CONFLICT` 라는 글자가 나오면 충돌이 난 것입니다.

1. IntelliJ 오른쪽 아래에 충돌 알림이 뜨면 **Resolve**를 누릅니다.
   (안 뜨면 메뉴 **Git → Resolve Conflicts...**)
2. 목록에서 `members/이름.md`를 고르고 **Merge...** 를 누릅니다.
3. 창이 세 칸으로 나옵니다.
   - **왼쪽**: 내 브랜치 내용 (바나나)
   - **오른쪽**: develop 내용 (사과)
   - **가운데**: 최종 결과
4. 쓰고 싶은 쪽의 **`>>`** 또는 **`<<`** 화살표를 눌러 가운데로 가져옵니다.
   둘 다 쓰고 싶으면 가운데 칸에서 `- 한마디: 사과바나나`처럼 직접 고쳐도 됩니다.
5. 오른쪽 아래 **Apply**를 누릅니다.

해결한 내용을 커밋하고 올립니다.

```bash
git add .
git commit -m "fix: 한마디 충돌 해결"
git push origin feature/conflict-b-이름
```

### ✅ 완료 기준
GitHub의 B PR에서 충돌 표시가 사라지고 **Merge pull request** 버튼이 초록색이 되면, 머지까지 하면 성공입니다.

---

## 미션 5. 열린 PR에 수정 추가하기

실제 프로젝트에서 "PR을 올렸는데 고칠 게 생긴" 상황을 연습합니다.

1. develop을 최신으로 받고 새 브랜치를 만듭니다.
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/review-이름
   ```
2. 내 자기소개 파일에 아무 줄이나 추가하고 저장 → 커밋 → 푸시합니다.
   ```bash
   git add .
   git commit -m "docs: 자기소개 내용 추가"
   git push origin feature/review-이름
   ```
3. GitHub에서 PR을 엽니다. **아직 머지하지 않습니다.**
4. PR의 **Files changed** 탭에서 바뀐 줄에 마우스를 올리면 나오는 파란 **`+`** 를 눌러 코멘트를 남겨 봅니다.
5. 내 컴퓨터에서 **같은 브랜치 그대로** 파일을 한 번 더 고치고, 커밋 → 푸시합니다.
   ```bash
   git add .
   git commit -m "docs: 코멘트 반영"
   git push origin feature/review-이름
   ```
6. GitHub의 PR을 새로고침하면 새 커밋이 자동으로 추가되어 있습니다.
7. 머지합니다.

### ✅ 완료 기준
PR을 새로 열지 않아도, 같은 브랜치에 push하면 PR에 자동으로 반영된다는 것을 확인하면 성공입니다.

---

## 미션 6. 실수 되돌리기

아래 세 가지 상황을 **일부러 만들어서** 하나씩 되돌려 봅니다.
상태 확인은 `git status`, 커밋 기록 확인은 `git log --oneline`으로 합니다.

### ① 파일을 잘못 고쳤다 (아직 커밋 전)
파일 내용을 아무렇게나 바꾸고 저장한 뒤:

```bash
git restore members/이름.md
```

파일이 마지막 커밋 상태로 돌아갑니다.

### ② 커밋 메시지를 잘못 썼다 (아직 push 전)

```bash
git commit --amend -m "올바른 메시지"
```

방금 한 커밋의 메시지만 바뀝니다.

### ③ 방금 한 커밋을 취소하고 싶다 (아직 push 전)

```bash
git reset --soft HEAD~1
```

커밋만 취소되고, 고친 내용은 그대로 남아 있습니다.

> ⚠️ **이미 push한 커밋에는 ②, ③을 쓰지 마세요.**
> GitHub의 기록과 내 컴퓨터의 기록이 어긋나서 더 복잡해집니다.

### ✅ 완료 기준
세 가지를 한 번씩 해 보고, `git log --oneline`으로 기록이 바뀐 것을 확인하면 성공입니다.

---

## 미션 7. 릴리즈하기 (팀장만)

모두의 미션이 끝나면 develop의 내용을 main에 합칩니다. **팀장 한 명만** 진행합니다.

1. GitHub **Pull requests → New pull request**를 누릅니다.
2. **base: main ← compare: develop**으로 고릅니다.
3. **Create pull request → Merge pull request → Confirm merge**를 누릅니다.

### ✅ 완료 기준
GitHub에서 `main` 브랜치에 모든 팀원의 파일이 보이면 성공입니다.

---

## 막혔을 때

| 이런 메시지가 나오면 | 이렇게 하세요 |
|---|---|
| `Please tell me who you are` | 1-4의 내 정보 등록을 하지 않은 상태입니다. 1-4를 진행하세요. |
| `not a git repository` | 다른 폴더에서 터미널을 열었습니다. IntelliJ에서 `git-practice` 프로젝트를 연 상태로 터미널을 다시 여세요. |
| `rejected` / `failed to push` | GitHub에 내 컴퓨터에 없는 내용이 있습니다. `git pull origin 내브랜치`를 먼저 하고 다시 push하세요. |
| `Your local changes would be overwritten` | 저장만 하고 커밋 안 한 내용이 있어서 브랜치를 못 옮깁니다. 먼저 커밋하거나, 필요 없으면 `git restore .`로 버리세요. |
| `error: pathspec ... did not match` | 브랜치 이름 오타입니다. `git branch -a`로 정확한 이름을 확인하세요. |
| `Permission denied` / `403` | GitHub 초대를 수락하지 않았거나 로그인이 안 된 상태입니다. 1-1, 1-2를 확인하세요. |
| 검은 화면에 `~` 표시가 잔뜩 나오고 입력이 안 됨 | Git이 메시지 편집기(Vim)를 연 상태입니다. `Esc`를 누르고 `:wq`를 입력한 뒤 `Enter`를 누르면 빠져나옵니다. |
| 글자 사이가 벌어져서 입력됨 | 키보드가 '전자' 모드입니다. `Alt` + `=`를 누르세요. |

그래도 모르겠으면 **`git status`** 를 입력하고, 나온 화면을 캡처해서 팀 채팅방에 올려 주세요.

---

## 자주 쓰는 명령어 모음

| 명령어 | 의미 |
|---|---|
| `git status` | 지금 상태 확인 (헷갈리면 이것부터) |
| `git branch` | 내 컴퓨터의 브랜치 목록 (`*`가 현재 위치) |
| `git branch -a` | GitHub 브랜치까지 전부 보기 |
| `git checkout 브랜치` | 브랜치 이동 |
| `git checkout -b 브랜치` | 브랜치 만들고 바로 이동 |
| `git add .` | 바뀐 파일 전부 담기 |
| `git commit -m "메시지"` | 담은 내용을 기록으로 저장 |
| `git push origin 브랜치` | GitHub에 올리기 |
| `git pull origin develop` | GitHub의 최신 develop 받기 |
| `git fetch origin` | GitHub에 새로 생긴 브랜치 목록 받기 |
| `git log --oneline` | 커밋 기록을 한 줄씩 보기 (`q`로 나가기) |
| `git restore 파일` | 커밋 전 수정 내용 버리기 |
