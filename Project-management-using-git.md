## 작업 시작 (code 수정)

(git clone은 이미 되어있다고 가정)

1. 원하는 작업 issue에 등록

2. master branch로 이동 (git checkout master)

3. 원격 마스터 브랜치(remote master branch)와 local master branch의 HEAD를 맞춰줌 (git pull)

4. local에 branch 생성 후 작업 시작 (git checkout -b dev/feature/mainPage)

<br/><br/>

## 작업 내용 원격 저장소에 반영

1. local working branch로 이동 (git checkout dev/feature/mainPage)

2. 현재 수정된 사항 stash에 저장 (git stash -u)

3. local master branch로 이동 (git checkout master)

4. 원격 마스터 브랜치(remote master branch)와 local master branch의 HEAD를 맞춰줌 (git pull)

5. local working branch로 이동 (git checkout dev/feature/mainPage)

6. local master의 내용을 local working branch에 반영 (git rebase master)

7. stash에 잠시 저장해두었던 내용을 반영 (git stash pop)

8. 원격 저장소에 push하기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;git add --all

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;git commit -m "(commit message)"

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;git push 

<br/><br/>

### 중요

원격 저장소에 code를 반영했다면 다시 작업 시작하기 위한 처리를 해야한다