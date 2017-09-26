## javascript 확장프로그램

### Eslint
- 문법 검사 확장 프로그램
- 프로젝트를 할떄마다 해당 폴더에 설치
- 익숙해지면 set up 기준 git clone으로 응용
- eslint.org
- http://poiemaweb.com/eslint
- 해당 설치하고 vscode하단에 html파일을 로드했을 때, 하단에 ESLint 흰글씨가 나와야함
- 자바스크립트 파일뿐만이 아니라, html에서 불러온 js파일도 문법검사를 해줌
- 위 링크의 방법으로 설치했을때 ESLint!노란색으로 표기되면 오류
- 그럴경우 밑의 방법으로 진행 (글로벌이 아닌 로컬로)
'''
$npm init --y
$npm install -save-dev eslint
$./node_modules/.bin/eslint --init
'''

- 이후 퀘스쳔은 상단 링크와 동일하게 진행
