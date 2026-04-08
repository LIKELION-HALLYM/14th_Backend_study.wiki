> 한림대학교 멋쟁이사자처럼 백엔드 스터디 | 초보자 기준
 
---
 
## 전체 흐름
 
```
Fork → Clone → Upstream 등록 → 브랜치 생성 → 과제 수행 → Push → PR 제출
```
 
---
 
## 1. Fork
<img width="996" height="352" alt="image" src="https://github.com/user-attachments/assets/4774f837-b316-4d8c-8610-338ff51d56f8" />

원본 레포에서 우측 상단 **Fork** 버튼을 클릭합니다.
 
<img width="885" height="591" alt="image" src="https://github.com/user-attachments/assets/79f95a2b-1b75-4220-ba7a-3f75dca32e9f" />

완료되면 본인 GitHub 계정에 동일한 레포가 생성됩니다.

 
---
 
## 2. Clone
 
<img width="827" height="436" alt="image" src="https://github.com/user-attachments/assets/2a314254-0a42-45de-bd9a-d595fd5b986f" />

```bash
git clone 내-repo-url
cd 레포명
```
 
---
 
## 3. Upstream 등록
 
> 최초 1회만 진행합니다.
 
| 이름 | 가리키는 곳 |
|---|---|
| `origin` | 내 Fork 레포 (내 GitHub) |
| `upstream` | 원본 레포 (멋사 GitHub) |
 
`upstream`을 등록해두어야 새 주차 폴더를 pull 받을 수 있습니다.
 
```bash
git remote add upstream https://github.com/LIKELION-HALLYM/14th_Backend_study.git
```
 
등록 확인
 
```bash
git remote -v
```
 
<img width="725" height="108" alt="image" src="https://github.com/user-attachments/assets/7f27faf9-92c3-4999-bee2-401c384835ab" />

---
 
## 4. 새 주차 시작 전 — Pull
 
> 운영진이 새 주차 폴더 생성을 안내했을 때 진행합니다.
 
```bash
git checkout main
git pull upstream main
```
 
완료되면 새 주차 폴더(`week2` 등)가 로컬에 생깁니다.
 
---
 
## 5. 브랜치 생성 및 전환
 
브랜치는 과제 작업을 `main`과 분리하기 위해 생성합니다.
 
```bash
# 브랜치 생성과 동시에 전환
git checkout -b feat/week1-이름
```
 
예시
 
```bash
git checkout -b feat/week1-이평강
```
 
이미 브랜치를 만든 경우 전환만 할 때는 `-b` 없이 실행합니다.
 
```bash
git checkout feat/week1-이평강
```
 
현재 브랜치 확인
 
```bash
git branch
```
 
---
 
## 6. 과제 및 실습 수행
 
### 폴더 구조
 
운영진이 아래 구조까지 미리 생성해둡니다. 본인 `src` 폴더 안에 파일만 추가하면 됩니다.

과제 관련(과제 설명, 요구사항, 제출 기준) 설명은 주차별 `week` 폴더 바로 안 `README.md`를 참고하여 수행합니다.
 
```
week1/
└── README.md
└── 본인이름/
    └── src/
        └── 여기에 코드 작성
```
<img width="459" height="173" alt="image" src="https://github.com/user-attachments/assets/bc09a74b-a93b-4d4d-bbea-562b7ff319cb" />

 
예시
 
```
week1/이평강/src/1주차_실습1_이평강.java
```
 
### 주의사항
 
| 항목 | 허용 여부 |
|---|---|
| 본인 `src` 폴더 내 작업 | O |
| 다른 사람 폴더 수정 | X |
| `README` 수정 | X |
 
---
 
## 7. Commit & Push
 
```bash
git add .
git commit -m "feat: week1 과제 제출"
git push origin feat/week1-이름
```
 
---
 
## 8. Pull Request 생성
 
### 1) GitHub에서 "Compare & pull request" 클릭
 
### 2) 브랜치 설정 확인
 
> **이 설정이 틀리면 제출이 인정되지 않습니다.**
 
| 항목 | 값 |
|---|---|
| base repository | 원본 레포 |
| base branch | `submission`  |
| compare | 본인 레포 |
| compare branch | `feat/week1-이름` |
 
**base 브랜치를 `main`으로 설정하면 안 됩니다.**
 
### 3) PR 제목
 
```
[week1] 이름 과제 제출
```
 
### 4) PR 본문 템플릿
 
```markdown
## 과제 이름
- 
 
## 어려웠던 점 / 느낀 점
- 
 
## 실행 화면
<!-- 실행 결과 스크린샷을 첨부해주세요 -->
 
## 체크리스트
- [ ] 정상 실행 확인
- [ ] 요구사항 구현 완료
```
 
---
 
## 9. 제출 완료 기준
 
PR 생성 시점에 제출이 인정됩니다. Merge 여부와는 무관합니다.
 
---
 
## 10. PR 업데이트 (선택)
 
아래 메시지가 표시되는 경우에만 진행합니다.
 
```
This branch is out-of-date with the base branch
```
 
**방법 1 — GitHub UI (권장)**
 
GitHub 페이지에서 **Update branch** 버튼을 클릭합니다.
 
**방법 2 — CLI**
 
본인 작업 브랜치에서 실행합니다.
 
```bash
# 현재 브랜치 확인
git branch
 
# 본인 브랜치가 아니라면 이동
git checkout feat/week1-이평강
 
# 원본 레포의 submission 브랜치 내용을 가져와 반영
git pull upstream submission
 
# 반영된 내용을 본인 원격 브랜치에 push
git push origin feat/week1-이평강
```
 
---
 
## 자주 하는 실수
 
- PR 없이 push만 하는 경우
- base 브랜치를 `main`으로 설정하는 경우
- 폴더 구조를 지키지 않는 경우
- 다른 사람 폴더를 수정하는 경우
 
---
 
## FAQ
 
**Q. pull 하면 다른 사람 폴더가 생기나요?**
 
네, 정상입니다. 본인 폴더 외에는 절대 수정하지 마세요.
 
**Q. upstream은 꼭 등록해야 하나요?**
 
네, 등록하지 않으면 새 주차 폴더를 pull 받을 수 없습니다. 최초 1회만 진행하면 됩니다.
 
**Q. pull을 꼭 해야 하나요?**
 
처음 제출할 때는 필요 없습니다. 

단, PR을 올린 뒤 다른 사람의 PR이 먼저 merge되면 `out-of-date` 메시지가 표시됩니다. 이 경우 10번 항목을 참고해 pull 후 다시 push하세요.
 
**Q. merge는 누가 하나요?**
 
운영진이 직접 진행합니다. 기다려주세요.
 
---
 
## 핵심 요약
 
```
PR을 submission 브랜치로 보내야 제출이 인정됩니다.
```
 