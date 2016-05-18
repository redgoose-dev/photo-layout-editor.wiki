직접만든 이벤트로 PLE를 컨트롤할때 객체에 접근하는 수고를 덜기 위하여 API 컴포넌트를 별도로 만들었습니다.  
API를 통하여 최대한 많은일을 할 수 있도록 많은 메서드들을 만들었습니다. 이것들을 조합하여 다른 멋진 기능들을 만들 수 있다는것을 기대하고 있습니다.


## Gridster
에디터 영역에 관한 메서드들입니다. 객체는 `PLE.gridster`


#### shuffle
```
PLE.api.gridster.shuffle()
```
블럭을 무작위로 위치와 사이즈를 변경합니다.


#### add
```
/**
 * @param : options {Object}
 * @param : options.col {int} 가로 사이즈
 * @param : options.row {int} 세로 사이즈
 */
PLE.api.gridster.add(options)
```
빈 블럭을 하나 만듭니다.


#### attachImages
```
/**
 * @param {Array} images 이미지 주소 배열
 */
PLE.api.gridster.attachImages(images)
```
빈 블럭 순서대로 이미지를 붙입니다. 빈 블럭보다 이미지의 수가 많으면 빈 블럭을 만들고 이미지를 붙입니다.  
배열 형식으로 여러장의 이미지를 넣을 수 있습니다.


#### assignImage
```
/**
 * @param {Object} $target Block elements Block elements
 * @param {String} image
 * @param {Object} imageOptions
 */
PLE.api.gridster.assignImage($target, image, imageOptions)
```
특정 블럭에 이미지를 붙입니다. 옵션을 통하여 이미지 위치나 사이즈를 조절할 수 있습니다.

__example__
```
PLE.api.gridster.assignImage(
	$('#gridster').find('li:nth-child(1), li:nth-child(3)'),
	'apple.jpg',
	{
		size: '80px auto',
		position: '-20px -10px'
	}
);
```


#### changeColor
```
/**
 * @param {Object} $target Block elements
 * @param {String} color
 */
PLE.api.gridster.changeBlockColor($target, color)
```
블럭의 색상을 변경합니다.


#### remove
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.remove($target)
```
블럭을 삭제합니다.


#### clearImage
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.clearImage($target)
```
이미지 붙어있는 블럭에서 이미지를 삭제합니다.


#### reset
```
/**
 * @param {Boolean} sw 삭제할때 블럭의 내용을 저장할것인지에 대한 여부
 */
PLE.api.gridster.reset(sw)
```
블럭을 리셋합니다.


#### duplicate
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.duplicate($target)
```
블럭을 복제합니다.


#### select
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.select($target)
```
블럭을 선택합니다.


#### unSelect
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.unSelect($target)
```
선택한 블럭을 해제합니다.


#### toggleSelect
```
/**
 * @param {Object} $target Block elements
 */
PLE.api.gridster.toggleSelect($target)
```
블럭 선택을 토글링합니다.


#### importParams
```
/**
 * @param {Array} arr
 */
PLE.api.gridster.importParams(arr)
```
gridster params 데이터를 가져와서 블럭을 추가합니다. params데이터의 형식은 다음과 같습니다.
```
[
	{ "col":1, "row":1, "size_x":2, "size_y":2 },
	{ "col":3, "row":1, "size_x":2, "size_y":1 },
	{ "col":5, "row":1, "size_x":1, "size_y":2 },
	{ "col":4, "row":2, "size_x":1, "size_y":1 },
	{ "col":3, "row":2, "size_x":1, "size_y":1 }
]
```
관련 링크 : http://gridster.net/#documentation


#### importPreference
```
/**
 * @param {Object} setting
 * @param {int} setting.width 
 * @param {int} setting.height
 * @param {int} setting.max_col
 * @param {int} setting.max_scale
 * @param {int} setting.outer_margin
 * @param {int} setting.inner_margin
 */
PLE.api.gridster.importPreference(setting)
```
가져온 Gridster 설정값을 적용합니다.


#### exportPreference
```
/**
 * @return {Object}
 */
PLE.api.gridster.exportPreference()
```
Gridster 설정값을 가져옵니다.


#### export
```
/**
 * @param {Object} packImageOptions
 * @param {String} packImageOptions.type (image/jpeg, image/png)
 * @param {int} packImageOptions.quality 이미지 퀄리티 (0~1)
 * @param {Function} callback
 */
PLE.api.gridster.export(packImageOptions, callback)
```
PLE의 gridster 데이터를 추출해냅니다.

__example__
```
// 이미지를 경로 그대로 가져온다
PLE.api.gridster.export(null, function(res){
	log(res);
});

// 이미지를 base64코드로 변환하여 가져온다.
PLE.api.gridster.export({
	type: 'image/jpeg',
	quality : 0.5
}, function(res){
	log(res);
});
```


#### makeImage
```
/**
 * @param {Object} options
 * @param {String} options.type (image/jpeg, image/png)
 * @param {int} options.quality 이미지 퀄리티 (0~1)
 * @param {String} options.bgColor (#ffffff)
 * @param {Function} callback
 */
PLE.api.gridster.makeImage(options, callback)
```
gridster 레이아웃을 토대로 이미지를 만듭니다.

__example__
```
// 이미지 만들기 (base64코드로 만들기)
api.api.gridster.makeImage({
	type : 'image/jpeg',
	quality : 0.75,
	bgColor : '#ff0000'
}, function(res){
	console.log(res);
});

// 만든 이미지로 페이지에 넣기
PLE.api.gridster.makeImage({ type: 'image/png', quality: 0.75, bgColor: '#7e04f2' }, function(res){
	$('body').append('<img src="' + res + '" />');
});
```


<p><br/></p>


## Side
업로드한 이미지들을 담고있는 사이드 영역입니다. 객체는 `PLE.side`


#### add
```
/**
 * @param {Array} files
 */
PLE.api.side.add(files)
```
이미지를 추가합니다.


#### remove
```
/**
 * @param {int|Array} keys
 */
PLE.api.side.remove(keys)
```
이미지를 삭제합니다.

__example__
```
PLE.api.side.remove([1,2]);
```


#### clear
```
PLE.api.side.clear()
```
이미지를 모두 삭제합니다.


#### select
```
/**
 * @param {int|Array} keys
 */
PLE.api.side.select(keys)
```
이미지를 선택합니다.


#### unSelect
```
/**
 * @param {int|Array} keys
 */
PLE.api.side.unSelect(keys)
```
선택된 이미지를 해제합니다.


#### toggleSelectAll
```
PLE.api.side.toggleSelectAll()
```
모든 이미지를 선택하거나 해제합니다.


#### export
```
/**
 * @return {Array}
 */
PLE.api.side.export()
```
이미지의 목록을 추출합니다.


#### attach
```
/**
 * @param {int|Array} keys
 */
PLE.api.side.attach(keys)
```
이미지를 gridster 블럭에 붙입니다.


#### getItems
```
/**
 * @param {Boolean} selected (true : selected images, false : all images)
 * @return {Array}
 */
PLE.api.side.getItems(selected)
```
이미지의 키를 가져옵니다.