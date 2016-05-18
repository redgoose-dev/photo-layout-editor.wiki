PLE의 기능을 수정하거나 더하려면 개발할 수 있는 환경을 구성해야합니다.  
우선 node.js v5.0이상의 버전이 설치되어 있어야 하고, 커멘드라인에서 다음과 같은 형태로 설치해줍니다.

```
git clone https://github.com/RedgooseDev/PhotoLayoutEditor.git
cd PhotoLayoutEditor
npm install
```

### Build vendor
외부 라이브러리는 로딩 개선을 위하여 `./dist/vendor.pkgd.min.js`파일로 묶었습니다.  
개발용으로 vendor를 사용하려면 `./dist/vendor.pkgd.js`파일을 사용하는것을 권장합니다.

만약 vendor를 수정하고 싶다면 `./gulpfile.js`파일에서 `externalResource`함수의 내용을 수정한 뒤에 커멘드라인에서 다음과 같은 명령을 실행해주시면 벤더 파일을 빌드합니다.
```
gulp vendor
```

### Build App
커멘드라인에서 다음과 같은 명령어 실행하여 빌드합니다.
```
gulp js
```
webpack을 통하여 빌드하며 빌드를 실행하면 빌드 대기상태가 되며, `./src/jsx/`에 있는 코드가 변경되면 빌드합니다.

### Build scss to css
`gulp scss`를 실행하여 빌드하거나 `gulp scss:watch`를 실행하여 빌드 대기상태로 두어 scss가 수정되면 빌드가 되도록 할 수 있습니다.


### Component tree

PLE 컴포넌트의 구조에 대하여 소개합니다.
