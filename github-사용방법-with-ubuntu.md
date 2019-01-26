터미널에서 github 와 연결
1. 먼저 깃을 연동할 폴더를 내 컴퓨터 내에 만든다
2. 터미널을 통해 해당 폴더로 이동한다 e.g.) cd (Mydesktop) 괄호 부분은 폴더 명
3. 터미널창에 git init 입력 // 설정 초기화 코드
4. git add (mydata.html) 괄호안에 자신이 저장소에 업로드 하고 싶은 파일아나 폴더명을 입력한다. 
5. git remote add (name) (url) 'name':리모트의 이름 'url' 자신의 파일을 저장할 저장소 주소
6. git push (저장소명) (브렌치명) '저장소명'은 리모트로 저장해 놓은 장소를 입력하면 된다. 예를 들어 git remote add gold https//github.com 으로 gold라는 리모트를 저장했을때 git push gold (브렌치명)을 적으면 된다.
 