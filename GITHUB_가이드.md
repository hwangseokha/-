# GitHub 초보자를 위한 완벽 가이드 🚀

## 📚 목차
1. [GitHub란 무엇인가?](#1-github란-무엇인가)
2. [Git과 GitHub의 차이](#2-git과-github의-차이)
3. [기본 개념 이해하기](#3-기본-개념-이해하기)
4. [GitHub 시작하기](#4-github-시작하기)
5. [일상적인 작업 흐름](#5-일상적인-작업-흐름)
6. [실전 예제](#6-실전-예제)
7. [자주 사용하는 명령어 모음](#7-자주-사용하는-명령어-모음)
8. [문제 해결 가이드](#8-문제-해결-가이드)

---

## 1. GitHub란 무엇인가?

### 쉽게 설명하면...
**GitHub**는 코드를 저장하고 관리하는 온라인 저장소입니다.

비유하자면:
- **Google Drive/Dropbox** = 일반 파일 저장
- **GitHub** = 코드 파일 저장 + 버전 관리 + 협업 기능

### 왜 GitHub를 사용하나요?

1. **버전 관리**: 코드의 변경 이력을 모두 저장
   - 언제든지 이전 버전으로 되돌릴 수 있음
   - "누가, 언제, 무엇을, 왜" 변경했는지 기록

2. **백업**: 내 컴퓨터가 고장나도 코드는 안전
   - 클라우드에 저장되어 어디서든 접근 가능

3. **협업**: 여러 사람이 함께 작업 가능
   - 동시에 작업해도 충돌 최소화

4. **포트폴리오**: 내 코드를 공개하여 실력 증명
   - 취업할 때 중요한 자료

---

## 2. Git과 GitHub의 차이

### Git (깃)
- **소프트웨어/도구**: 내 컴퓨터에 설치하는 프로그램
- 버전 관리를 해주는 도구
- 로컬(내 컴퓨터)에서 작동

### GitHub (깃허브)
- **웹사이트/서비스**: github.com
- Git으로 관리하는 코드를 온라인에 저장하는 곳
- 인터넷을 통해 접근

**비유:**
- Git = 카메라 (사진을 찍는 도구)
- GitHub = 인스타그램 (사진을 올리는 곳)

---

## 3. 기본 개념 이해하기

### 📁 Repository (저장소, 레포)
- 프로젝트 폴더를 의미
- 코드와 파일들이 저장되는 공간
- 예: 당신의 현재 프로젝트도 하나의 저장소

### 💾 Commit (커밋)
- 변경사항을 저장하는 것
- "저장 버튼"을 누르는 것과 비슷하지만, 변경 이력이 남음
- 각 커밋마다 메시지를 작성하여 "무엇을 했는지" 설명

**예시:**
```
커밋 1: "로그인 페이지 HTML 작성"
커밋 2: "로그인 페이지 CSS 스타일링 추가"
커밋 3: "로그인 버튼 클릭 이벤트 추가"
```

### 🌿 Branch (브랜치)
- 나뭇가지처럼 갈라지는 작업 공간
- 메인 코드를 건드리지 않고 새 기능을 개발할 때 사용

**비유:**
- **main/master 브랜치**: 완성된 정식 버전
- **feature 브랜치**: 새로운 기능을 실험하는 공간

### ⬆️ Push (푸시)
- 로컬(내 컴퓨터)의 커밋을 GitHub에 업로드
- "업로드" 버튼을 누르는 것

### ⬇️ Pull (풀)
- GitHub의 최신 코드를 내 컴퓨터로 다운로드
- "동기화" 버튼을 누르는 것

### 🔄 Clone (클론)
- GitHub 저장소를 처음으로 내 컴퓨터에 복사
- "다운로드" 버튼을 누르는 것

---

## 4. GitHub 시작하기

### 단계 1: GitHub 계정 만들기
1. https://github.com 접속
2. "Sign up" 클릭
3. 이메일, 비밀번호, 사용자명 입력
4. 이메일 인증 완료

### 단계 2: 새 저장소 만들기 (온라인)

#### 방법 A: GitHub 웹사이트에서 만들기
1. GitHub 로그인
2. 오른쪽 상단 "+" 버튼 클릭
3. "New repository" 선택
4. 저장소 이름 입력 (예: my-first-project)
5. Public(공개) 또는 Private(비공개) 선택
6. "Create repository" 클릭

### 단계 3: 로컬 프로젝트와 연결하기

당신은 이미 이 단계가 완료되어 있습니다!
현재 프로젝트는 이미 Git 저장소로 초기화되어 있고, 원격 저장소와 연결되어 있습니다.

**확인 명령어:**
```bash
git remote -v
```

만약 새 프로젝트를 시작한다면:
```bash
# 프로젝트 폴더에서
git init                    # Git 저장소 초기화
git add .                   # 모든 파일 추가
git commit -m "첫 커밋"     # 첫 커밋 생성
git branch -M main          # 기본 브랜치 이름을 main으로 설정
git remote add origin [GitHub 저장소 URL]  # 원격 저장소 연결
git push -u origin main     # GitHub에 업로드
```

---

## 5. 일상적인 작업 흐름

### 🔄 매일 작업하는 기본 사이클

#### 1단계: 작업 시작 전 - 최신 코드 가져오기
```bash
git pull origin main
```
**왜?** 다른 사람이 업데이트했을 수 있으니 최신 버전으로 동기화

#### 2단계: 파일 수정/추가/삭제
```bash
# 여기서 실제 코딩 작업을 합니다
# 예: login-page.html 파일을 수정
```

#### 3단계: 변경사항 확인
```bash
git status
```
**결과 보는 법:**
- 🔴 빨간색 = 아직 추가하지 않은 변경사항
- 🟢 초록색 = 커밋할 준비가 된 파일

#### 4단계: 변경사항 추가 (스테이징)
```bash
# 모든 파일 추가
git add .

# 특정 파일만 추가
git add login-page.html
git add login-page.css
```

#### 5단계: 커밋 (저장점 만들기)
```bash
git commit -m "로그인 페이지 디자인 개선"
```

**좋은 커밋 메시지 작성법:**
- ✅ "로그인 버튼 색상 변경"
- ✅ "회원가입 입력 유효성 검사 추가"
- ✅ "메인 페이지 레이아웃 수정"
- ❌ "수정함"
- ❌ "ㅁㄴㅇㄹ"
- ❌ "커밋"

#### 6단계: GitHub에 업로드 (푸시)
```bash
git push -u origin [브랜치이름]
```

현재 당신의 브랜치: `claude/github-setup-guide-011CV5FoG8S884r9ja7ANBAu`

---

## 6. 실전 예제

### 예제 1: 로그인 페이지 수정하기

#### 시나리오
로그인 페이지의 버튼 색상을 변경하고 싶습니다.

```bash
# 1. 최신 코드 가져오기
git pull origin main

# 2. 파일 수정
# (에디터로 login-page.css 파일을 열어 버튼 색상 변경)

# 3. 변경사항 확인
git status
# 출력: modified: login-page.css

# 4. 변경사항 추가
git add login-page.css

# 5. 커밋
git commit -m "로그인 버튼 색상을 파란색으로 변경"

# 6. GitHub에 업로드
git push -u origin claude/github-setup-guide-011CV5FoG8S884r9ja7ANBAu
```

### 예제 2: 새 파일 추가하기

#### 시나리오
비밀번호 찾기 페이지를 새로 만들었습니다.

```bash
# 1. 새 파일 생성
# (forgot-password.html, forgot-password.css 파일 생성)

# 2. 상태 확인
git status
# 출력: Untracked files: forgot-password.html, forgot-password.css

# 3. 새 파일들 추가
git add forgot-password.html forgot-password.css
# 또는
git add .

# 4. 커밋
git commit -m "비밀번호 찾기 페이지 추가"

# 5. 업로드
git push -u origin claude/github-setup-guide-011CV5FoG8S884r9ja7ANBAu
```

### 예제 3: 실수로 잘못 수정했을 때

#### 아직 커밋하지 않은 경우
```bash
# 특정 파일 되돌리기
git checkout -- login-page.html

# 모든 변경사항 되돌리기
git reset --hard
```

#### 이미 커밋한 경우
```bash
# 최근 커밋 취소 (변경사항은 유지)
git reset --soft HEAD~1

# 최근 커밋 완전히 삭제 (변경사항도 삭제)
git reset --hard HEAD~1
```

---

## 7. 자주 사용하는 명령어 모음

### 📊 상태 확인
```bash
git status              # 현재 상태 확인
git log                 # 커밋 이력 보기
git log --oneline       # 커밋 이력 간단히 보기
git diff                # 변경사항 상세히 보기
git branch              # 브랜치 목록 보기
git remote -v           # 원격 저장소 확인
```

### ➕ 추가 및 커밋
```bash
git add .                       # 모든 변경사항 추가
git add 파일명                   # 특정 파일만 추가
git commit -m "메시지"           # 커밋
git commit -am "메시지"          # add와 commit 동시에
```

### 🔄 동기화
```bash
git pull                        # 최신 코드 가져오기
git push                        # 내 코드 업로드
git push -u origin 브랜치명      # 처음 푸시할 때
```

### 🌿 브랜치 작업
```bash
git branch                      # 브랜치 목록
git branch 브랜치명              # 새 브랜치 만들기
git checkout 브랜치명            # 브랜치 이동
git checkout -b 브랜치명         # 브랜치 만들고 바로 이동
git merge 브랜치명               # 브랜치 병합
```

### 🔍 정보 확인
```bash
git show                        # 최근 커밋 상세 정보
git show 커밋ID                  # 특정 커밋 정보
git blame 파일명                 # 파일의 각 줄을 누가 수정했는지
```

---

## 8. 문제 해결 가이드

### ❌ 문제: push가 거부됨 (rejected)
**원인:** GitHub에 있는 코드가 더 최신이어서

**해결:**
```bash
git pull origin 브랜치명
# 충돌이 있다면 해결 후
git push -u origin 브랜치명
```

### ❌ 문제: 충돌 발생 (conflict)
**원인:** 같은 파일의 같은 부분을 서로 다르게 수정

**해결:**
1. 충돌 발생한 파일을 열면:
```
<<<<<<< HEAD
내가 수정한 코드
=======
다른 사람이 수정한 코드
>>>>>>> branch명
```

2. 원하는 코드만 남기고 나머지 삭제
3. `<<<<<<<`, `=======`, `>>>>>>>` 표시도 삭제
4. 저장 후:
```bash
git add .
git commit -m "충돌 해결"
git push
```

### ❌ 문제: 실수로 중요한 파일을 삭제함
**해결:**
```bash
# 아직 커밋 안 했다면
git checkout -- 파일명

# 이미 커밋했다면
git log --oneline           # 삭제 전 커밋 찾기
git checkout 커밋ID -- 파일명
```

### ❌ 문제: 커밋 메시지를 잘못 작성함
**해결:**
```bash
# 아직 push 안 했다면
git commit --amend -m "새로운 메시지"

# 이미 push 했다면 (권장하지 않음)
git commit --amend -m "새로운 메시지"
git push -f
```

### ❌ 문제: 비밀번호/API 키를 실수로 커밋함
**즉시 해야 할 일:**
1. 해당 비밀번호/API 키를 즉시 변경
2. 파일에서 제거 후 `.gitignore`에 추가
3. 커밋 후 푸시

```bash
# .gitignore 파일에 추가
echo "config.js" >> .gitignore
git add .gitignore
git commit -m "민감한 정보가 담긴 파일 제외"
git push
```

---

## 💡 추가 팁

### 1. .gitignore 파일 사용하기
특정 파일/폴더를 Git이 무시하도록 설정

**예시 `.gitignore` 파일:**
```
# 환경 설정 파일
.env
config.js

# 의존성 폴더
node_modules/
vendor/

# 빌드 결과물
dist/
build/

# 운영체제 파일
.DS_Store
Thumbs.db

# IDE 설정
.vscode/
.idea/

# 로그 파일
*.log
```

### 2. GitHub Desktop 사용하기
명령어가 어렵다면 GUI 프로그램 사용:
- **GitHub Desktop**: https://desktop.github.com/
- 마우스 클릭만으로 Git 작업 가능
- 초보자에게 추천!

### 3. 커밋 자주 하기
- 작은 단위로 자주 커밋하는 것이 좋음
- 하나의 기능이 완성될 때마다 커밋
- "저장" 버튼 누르듯이 자주 커밋

### 4. Pull Request (PR) 이해하기
- 협업할 때 사용
- "내 코드를 메인 브랜치에 합쳐주세요"라는 요청
- 코드 리뷰를 받을 수 있음

### 5. README.md 작성하기
- 프로젝트 설명 파일
- GitHub 저장소 첫 화면에 표시됨
- 프로젝트가 무엇인지, 어떻게 사용하는지 설명

---

## 📖 학습 리소스

### 한국어 자료
- **Git 공식 문서 (한국어)**: https://git-scm.com/book/ko/v2
- **생활코딩 Git 강의**: https://opentutorials.org/course/3837
- **GitHub Skills**: https://skills.github.com/

### 영어 자료 (추천)
- **GitHub Learning Lab**: https://lab.github.com/
- **Oh My Git!**: https://ohmygit.org/ (게임으로 배우기)

### 연습용 저장소
- 마음껏 실험할 수 있는 테스트 저장소를 하나 만들어 연습하세요
- 실수해도 괜찮습니다. 언제든 삭제하고 다시 만들 수 있어요!

---

## 🎯 당신의 현재 프로젝트 정보

**프로젝트 구조:**
```
├── README.md
├── login-page.html         # 로그인 페이지
├── login-page.css          # 로그인 스타일
├── login-page.jsp          # 로그인 서버 코드
├── register-page.html      # 회원가입 페이지
├── register-page.css       # 회원가입 스타일
├── register-page.jsp       # 회원가입 서버 코드
├── main-page.html          # 메인 페이지
├── main-page.css           # 메인 스타일
└── main-page.jsp           # 메인 서버 코드
```

**현재 브랜치:** `claude/github-setup-guide-011CV5FoG8S884r9ja7ANBAu`

**다음 할 일:**
1. 이 가이드를 천천히 읽어보세요
2. 간단한 수정을 해보고 커밋/푸시를 연습하세요
3. GitHub 웹사이트에서 내 저장소를 확인하세요

---

## 💬 마지막 조언

**초보자에게 하고 싶은 말:**

1. **두려워하지 마세요**
   - Git과 GitHub는 처음엔 어렵지만, 쓰다 보면 익숙해집니다
   - 실수해도 대부분 복구 가능합니다

2. **자주 커밋하세요**
   - 커밋은 "저장"이라고 생각하세요
   - 많이 커밋할수록 안전합니다

3. **의미 있는 커밋 메시지를 작성하세요**
   - 나중에 볼 때 무엇을 했는지 알 수 있어야 합니다

4. **혼자 연습하세요**
   - 테스트 저장소를 만들어 마음껏 실험하세요
   - 실수가 최고의 학습 방법입니다

5. **문서를 읽으세요**
   - 궁금한 명령어가 있으면 검색하세요
   - `git help <명령어>` 로 도움말을 볼 수 있습니다

---

## 📞 도움이 필요하면

- **명령어 도움말**: `git help` 또는 `git <명령어> --help`
- **검색**: "git [문제상황]" 으로 구글 검색
- **커뮤니티**: Stack Overflow, GitHub Discussions

화이팅! 🚀

---

**이 가이드는 당신의 프로젝트에 맞춰 작성되었습니다.**
**필요에 따라 계속 업데이트될 수 있습니다.**
