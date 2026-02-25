# git init 

 - folder 초기화
 - 새로운 git 저장소 초기화
 - 해당 폴더에 숨김 폴더 .git이 생성 
 - .git - git이 모든 버전 이력을 저장하는 데이터베이스
 - 실무에서는 사용하지 않음

# git branch 

 - 지금 존재하는 브랜치 확인

# git add .

 - 현재 수정한 파일을 관리하는 곳에 추가
 - . - 변경된 전체 파일을 모두 스테이징 영역(Stage)에 추가

# git add file_name

 - 해당 파일만 스테이징 영역(Stage)에 추가

# git commit -m 'message'

 - 수정한 파일에 대한 설명 (특정 파일을 수정하여 github에 파일을 생성)
 - 버전 추가
 - 한 줄 설명에 유용


# git commit
 - 수정한 파일에 대한 여러 줄 설명에 유용
 - git commit -> 열린 창에 여러 줄의 수정 메시지 입력 -> :wq 입력시 저장

# git commit --amend -m "new commit message"

 - 마지막 commit 수정

# git reset HEAD~마지막부터_돌아갈_commit_stage 

 - 특정 commit으로 되돌리기
 - 현재 브랜치의 HEAD(commit 포인터)를 과거의 특정 commit으로 되돌리는 명령어
 - 해당 commit에서 변경된 파일 내용이 지워지지 않고 파일 수정 상태로 남아있음

# git reset --hard HEAD~마지막부터_돌아갈_commit_stage 

 - --hard 모드 -> 완전히 지정한 커밋 시점으로 돌아감, 그 이후 commit을 없애고 변경사항 전부 버려짐

# git revert 되돌릴commit해시 

 - 이력을 지우지 않고 되돌리는 내용의 "취소 commit"을 추가
 - 과거 기록은 건드리지 않고 문제 된 변경만 취소

# git branch branch_name

 - 브랜치 생성

# git merge branch_name

 - 브랜치에서 가져와 코드 합치기 (브랜치 병합)
 - 병합 메시지 입력 후 저장

# git push origin branch_name

 - 로컬에서 커밋한 내용을 원격 저장소로 업로드(밀어넣기) 하는 명령어
 - 원격 저장소 - 보통 origin
 - 보내고 싶은 로컬 브랜치 이름 작성

# git branch -d branch_name

 - 브랜치 병합 확인 후 브랜치 삭제
 - 삭제 x -> 많은 브랜치 활성화

# git status

 - 현재 저장소의 상태 (파일 수정 및 추적 여부)

# git remote add origin https://github.com/user_name/project_name.git

 - 원격 저장소 관리
 - 원격 저장소 - 인터넷 상의 git 저장소 (github)
 - 연결하면 내 컴퓨터에서 만든 커밋을 다른 사람들과 공유 가능
 - 연결하면 다른 사람이 올린 변경사항을 받아올 수 있음

# git fetch origin

 - 원격 저장소에서 가져오기
 - origin 원격의 최신 변화들을 가져오기
 - "가져오기"만 하기 때문에 내 로컬 저장소의 기록으로만 저장
 - "git merge"해야 내 로컬 저장소에서 원격 저장소의 변경사항 반영

# git pull origin main

 - 원격 저장소의 변경사항을 가져온 뒤 자동으로 내 현재 브랜치에 병합까지 한 번에 수행
 - git fetch + git merge를 줄여 놓은 동작
 - 협업 시에는 보통 새로운 작업을 시작하기 전에 git pull로 최신 코드를 받아 내 로컬을 업데이트하는 습관이 중요
 - origin 원격의 main 브랜치 변경사항 가져와 현재 브랜치에 바로 병합

# git stash

 - 변경 사항 임시 저장
 - 현재 진행 중인 작업을 완료 못하고 다른 branch로 넘어가는 경우

# git stash pop

 - 임시 저장 불러오기
 - 진행 중이던 작업 다시 복원 후 자동 삭제

# git stash drop

 - 임시 저장 삭제
 - 임시 저장한 파일들이 필요 없어진 경우
