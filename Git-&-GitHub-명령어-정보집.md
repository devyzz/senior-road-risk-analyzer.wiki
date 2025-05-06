# Git 명령어 정리

## 1. 로컬 저장소 설정
```bash
git init               # Git 저장소 초기화
git clone <URL>        # 원격 저장소 복제 (GitHub에서 Code → Clone HTTPS 주소 사용)
```
## 2. 브랜치 작업
```bash
git branch                       # 브랜치 목록 확인
git checkout dev                 # dev 브랜치로 이동
git pull origin dev              # dev 브랜치 최신상태유지
git checkout -b feat/login       # 새 브랜치 생성 후 이동
```
- 새 브랜치를 만들기 전 항상 git checkout dev 로 최신 dev 상태로 이동한 뒤 브랜치를 생성하기!!
- 브랜치 이름은 작업 단위를 표현해서 만들기!!

## 3. 커밋 기본 흐름 (add → commit → push)
```bash
git status                         # 변경 파일 목록 확인
git add .                          # 전체 변경 사항 스테이징
git add <파일명>                   # 특정 파일만 스테이징
git commit -m "feat: 기능 추가"     # 커밋 메시지와 함께 저장
git push origin <브랜치명>         # 원격 브랜치에 푸시
```

## 4.병합 (Pull Request - PR)
- Github에서 Pull Request 생성 후 리뷰/병합
- 병합 후 브랜치 삭제
```bash
git pull origin dev               # 원격 dev 브랜치 최신 상태로 가져오기
git branch -d feat/login          # 병합된 로컬 브랜치 삭제
git push origin --delete feat/login  # 병합된 원격 브랜치 삭제
``` 

## +. 가상환경 & 패키지정리
```bash
python3 -m venv .venv             # 가상환경 생성
source .venv/bin/activate         # 가상환경 활성화 (Mac/Linux)
.venv\Scripts\activate            # (Windows)
pip install -r requirements.txt   # 필요한 패키지 설치
pip freeze > requirements.txt     # 현재 가상환경 패키지 목록 저장
```
