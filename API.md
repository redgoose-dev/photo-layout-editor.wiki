직접만든 이벤트로 PLE를 컨트롤할때 객체에 접근하는 수고를 덜기 위하여 API 컴포넌트를 별도로 만들었습니다.  
API를 통하여 최대한 많은일을 할 수 있도록 많은 메서드들을 만들었습니다. 이것들을 조합하여 다른 멋진 기능들을 만들 수 있다는것을 기대하고 있습니다.

### Gridster
에디터 영역에 관한 메서드들입니다. 객체는 `PLE.gridster`

#### shuffle
블럭을 무작위로 위치와 사이즈를 변경합니다.

```
PLE.gridster.shuffle();
```

#### add
빈 블럭을 하나 만듭니다.
```
/**
 * @param {Object} options
 * @param {int} options.col 가로 사이즈
 * @param {int} options.row 세로 사이즈
 */
PLE.gridster.add(options);
```

#### attachImages
빈 블럭 순서대로 이미지를 붙입니다. 빈 블럭보다 이미지의 수가 많으면 빈 블럭을 만들고 이미지를 붙입니다.  
배열 형식으로 여러장의 이미지를 넣을 수 있습니다.
```
/**
 * @param {Array} options
 */
PLE.gridster.attachImages(images);
```

#### assignImage
특정 블럭에 이미지를 붙입니다. 옵션을 통하여 이미지 위치나 사이즈를 조절할 수 있습니다.
```
/**
 * @param {Object} $target
 * @param {String} image
 * @param {Object} imageOptions
 */
PLE.gridster.assignImage($target, image, imageOptions);
```

#### changeColor
블럭의 색상을 변경합니다.
```
/**
 * @param {Object} $target
 * @param {String} color
 */
PLE.gridster.changeBlockColor($target, color);
```

#### remove
블럭을 삭제합니다.
```
/**
 * @param {Object} $target
 */
PLE.gridster.remove($target);
```

#### clearImage
이미지 붙어있는 블럭을 이미지 삭제합니다.
```
/**
 * @param {Object} $target
 */
PLE.gridster.clearImage($target);
```










### Side

업로드한 이미지들을 담고있는 사이드 영역입니다. 객체는 `PLE.side`

(TODO : API 메서드에 대한설명)







```
// TODO : 아래 주석된 api호출 예제코드들을 도큐먼트를 작성하는데 사용하기.

//var api = window.PLE.api;
//document.getElementById('fooo').addEventListener('click', function(e){
//	// $('#gridster li').eq(0)
//
//	// 이미지를 경로 그대로 가져온다
//	//	api.gridster.export(null, function(res){
//	//		log(res);
//	//	});
//
//	// 이미지를 base64코드로 변환하여 가져온다.
//	//	api.gridster.export({
//	//		type: 'image/jpeg',
//	//		quality : 0.5
//	//	}, function(res){
//	//		log(res);
//	//	});
//
//	// 모두 모아져 있는 이미지 만들기
//	//	api.gridster.makeImage({
//	//		type : 'image/jpeg',
//	//		quality : 0.5,
//	//		bgColor : '#ff0000'
//	//	}, function(res){
//	//		log(res);
//	//	});
//
//	//	api.gridster.makeImage({ type: 'image/png', quality: 0.1, bgColor: '#7e04f2' }, function(res){
//	//		$('body').append('<img src="' + res + '" />');
//	//	});
//
//	//	api.gridster.assignImage(
//	//		$('#gridster').find('li:nth-child(1), li:nth-child(3)'),
//	//		'./images/rg3144.jpg',
//	//		{
//	//			size: '80px auto',
//	//			position: '-20px -10px'
//	//		}
//	//	);
//
//	// api.side.attach([1,8]);
//
//	// api.side.remove([1,2]);
//
//	// api.side.select([0,2,3]);
//
//	//api.side.unSelect([1,2,4]);
//
//	//api.side.toggleSelectAll();
//
//	// log(api.side.export());
//});
//document.getElementById('fooo2').addEventListener('click', function(e){
//	api.gridster.unSelect($('#gridster li').eq(2));
//});
```