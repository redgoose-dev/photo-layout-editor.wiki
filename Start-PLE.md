데모파일(`./demoindex.html`)의 소스를 보시면 기본적으로 구성되어있는 형태를 확인할 수 있습니다.

## Load files

먼저 필요한 파일들을 부릅니다.
```
<link rel="stylesheet" href="./dist/css/vendor.pkgd.css"/>
<link rel="stylesheet" href="./dist/css/app.pkgd.css"/>

<script src="./dist/js/vendor.pkgd.min.js"></script>
<script src="./dist/js/app.pkgd.js"></script>
```

### html
PLE를 출력할 위치에 html코드를 넣습니다. 아래 cropper와 result는 팝업으로 뜨는 영역이기때문에 소스 마지막에 넣어주는것을 권장합니다.
```
<div class="ple-editor" id="app">
	<div class="container">
		<div id="ple_app"></div>
	</div>
	<div id="ple_side"></div>
</div>

<div id="cropper"></div>
<div id="result"></div>
```

### javascript
`PLE.init()` 메서드 실행으로 PLE를 초기화 및 구동을 합니다.  
html와 불러오는 스크립트 아래쪽에 다음과 같이 PLE를 초기화하는 코드를 넣습니다. 필수이며 주요한 옵션값은 `elements`이며 위에 html섹션에서 넣었던 dom을 선택해서 넣어주시면 됩니다.
```
PLE.init({
	elements : {
		app : document.getElementById('app'),
		container : document.getElementById('ple_app'),
		side : document.getElementById('ple_side'),
		cropper : document.getElementById('cropper'),
		result : document.getElementById('result')
	},
	preference : {
		uploadScript : '',
		removeScript : '',
		defaultImagesScript : '',
		showSide : true,
		gridster : {
			nameID : 'gridster',
			createNow : true,
			createCount : 4,
			blockColor : '#DDDDDD',
			params : null
		},
		setting : {
			width : 100,
			height : 100,
			max_col : 5,
			max_scale : 2,
			outer_margin : 10,
			inner_margin : 10
		}
	}
});
```

#### elements
`elements`값의 옵션 설명은 다음과 같습니다. 값은 선택한 dom엘리먼트를 넣어야 합니다. ex) `$('#foo').get(0)`

- app : PLE의 컨테이너
- container : 왼쪽 레이아웃 에디터와 툴바버튼 영역
- side : 오른쪽 이미지 목록영역
- cropper : 블럭을 편집할때 팝업으로 뜨는 영역
- result : 결과물을 팝업으로 뜨는 영역

#### preference
preference값은 좀더 디테일한 옵션값들을 담고 있습니다. 이 값이 없으면 기본값으로 사용됩니다.

| name                | Type    | comment      |
|---------------------|---------|--------------|
| uploadScript        | String  | 서버에서 업로드할때 서버에서 처리하는 프로그램 경로입니다.<br/>결과값은 json데이터이며 `./demo/script/imageUpload.json`파일의 내용을 참고해보세요. |
| removeScript        | String  | 이미지를 삭제할때 서버에서 처리해야할때 실행하는 프로그램 경로입니다.<br/>결과값은 json데이터이며 `./demo/script/imageRemove.json`파일의 내용을 참고해보세요. |
| defaultImagesScript | String  | 처음 시작할때 이미지를 자져올때 사용되는 스크립트입니다.<br/>결과값은 json데이터이며 `./demo/script/defaultImages.json`파일의 내용을 참고해보세요. |
| showSide            | Boolean | 시작할때 side패널을 열어둘건지 정합니다. |

__gridster__

| name                | Type    | comment      |
|---------------------|---------|--------------|
| gridster.nameID     | String  | 플러그인 엘리먼트의 id 이름 |
| gridster.createNow  | Boolean | 시작할때 빈 블럭을 만드는지에 대한 여부 |
| gridster.createCount | int | 시작할때 만들 빈 블럭의 갯수 |
| gridster.blockColor | String | 블럭의 기본 배경컬러 |
| gridster.params | Array | 사용자 블럭을 가져옵니다. 데모파일의 소스를 확인해주세요. |

__setting__

| name                | Type    | comment      |
|---------------------|---------|--------------|
| setting.width | int | 블럭의 가로 사이즈 |
| setting.height | int | 블럭의 세로 사이즈 |
| setting.max_col | int | 영역의 가로크기. 한줄에 작은 블럭을 기준으로 몇개가 들어가는지에 대한 수치 |
| setting.max_scale | int | 한 블럭의 크기. 블럭의 기본사이즈에서 몇배의 크기로 늘릴 수 있는에 대한 수치. 가로,세로 공통 |
| setting.outer_margin | int | 영역 외곽쪽 여백. 테두리 굵기라고 볼 수 있습니다. |
| setting.inner_margin | int | 블럭 사이의 여백 |

