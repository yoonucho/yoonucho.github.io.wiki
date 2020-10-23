----

* 작성자: 조윤우

* 작성일자: 10월 16일
    

----





# 컨퍼런스에어 웹퍼블리싱 인수인계서

* 2020년 7월27일부터  10월 23일까지(26일퇴사, 연차대체) 작업한 내용에 대한 인수인계서입니다.



## 사용툴 (Text Editor)

* VS Code

### 주요 익스텐션

* [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag) - 태그를 열었을때 자동으로 닫아주는 태그를 제공합니다. 


![usage](https://github.com/formulahendry/vscode-auto-close-tag/raw/master/images/usage.gif)



* [Beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify)  - code를 예쁘게 만들어줍니다.
  
* [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer) -  일치하는 괄호를 색상으로 구별할 수 있습니다. 사용자는 일치시킬 문자와 사용할 색상을 정의할 수 있습니다.

![Bracket Pair Colorizer](https://github.com/CoenraadS/BracketPair/raw/master/images/example.png)


## 소스형상관리툴

* SCM: [Bitbucket](https://bitbucket.org) 
* GUI : [Sourcetree](https://www.sourcetreeapp.com/)
* CLI:  Vs Code TERMINAL


## 사용 프레임워크

* Angular: 10.0.14

*  Angular CLI: 10.0.8
*  Node: 12.18.3
*  OS: darwin x64
*  typescript  3.9.7

## CSS 전처리기

* SCSS 


## 프로젝트 정보


| 순번 | 주최자명 | 프로젝트명 | 행사기간| 관리자계정 | Bitbucket  | Design  | 
| :---:| --- | --- | --- | --- | ---| ---| 
| 1 |  삼성서울병원| [SCRMI2020](http://scrmi2020.cf-air.com)  | 2020.9.11 | [id:scrmi](http://admin.cf-air.com)  | [ Repository](https://bitbucket.org/ikoob_cade/web-cfair-samsung/src/master) | [개발용 링크](https://xd.adobe.com/view/83874e9a-4cfe-4cdf-9dc1-6f89172c96ba-d6d4/screen/82f2438c-3a24-4a61-a575-24185a236c15)  | 
| 2 |  대한당뇨병학회| [ICDM2020](http://icdm2020.cf-air.com) | 2020.9.18 ~ 9.20| [id:icdm](http://admin.cf-air.com)  | [ Repository](https://bitbucket.org/ikoob_cade/web-cfair-client/src/master)| [개발용 링크](https://xd.adobe.com/view/e22bb202-91e8-40cd-a7ff-84ae719a22f5-b778/specs) | 
| 3 |  대한정형외과학회| [KOA2020](http://koa2020.cf-air.com) | 2020.10.15 ~ 10.17 | [id:koa](http://admin.cf-air.com)  | [ Repository](https://bitbucket.org/ikoob_cade/web-cfair-koa/src/master) | [개발용 링크](https://xd.adobe.com/view/746c9b30-8461-48ab-a4b2-8a903ce27b5d-213f) |
| 4 |  대한신경외과학회| [KNS2020](http://kns2020.cf-air.com) | 2020.10.23 ~ 10.24 | [id:kns](http://admin.cf-air.com)  |  [ Repository](https://bitbucket.org/ikoob_cade/web-cfair-kns/src/master) | [개발용 링크](https://xd.adobe.com/view/d319b111-ec3c-4904-a678-cb0ea90bdfd0-864a/screen/0d3808fb-e19b-4dc5-9334-04aa9cf37edd) |



## 이슈 및 문제해결


### 사파리브라우저 및 모바일 웹뷰(네이버앱, 카카오앱,IOS) 이슈 (ICDM2020)

![스크린샷 2020-10-17 오후 1 12 22](https://user-images.githubusercontent.com/2981954/96328452-26ee3080-107e-11eb-829f-fcec02685b53.png)

#### 문제 발생

* 깃발배너(flag-wrapper영역)의 display를  inline-flex로 지정했을때 사파리,모바일 웹뷰에서는 height를 브라우저 height 전체 영역으로 잡히는  이슈가 발생했습니다

#### 해결방법

* inline-flex를 inline-block으로 변경하니 해결되었습니다.


### 스폰서 모달팝업 안에 아이프레임 제어

#### 기본적인 방법

* iframe을 반응형처럼 제어하는 방법으로는 iframe을 div영역으로 감싸고  padding-bottom: 56.25%(16:9)를 넣는 방법이 있습니다.

```scss
.only-iframe-wrapper {
  overflow: hidden;
  position: relative;
  height: 0;
  padding-bottom: 56.25%;

  iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
}

```

#### 문제 발생

* 문제는 Admin계정에서 넣은 데이터는 출력되는 마크업구조가 p태그안에 iframe이나 다른 태그를 감싸는 방식으로 padding -bottom 값을 넣으면 iframe이외의 요소가 영향을 받아서 사용할 수 없다는 생각을 하였고 다른 방법을 시도했습니다.

![화면 예시 2020-10-20 125400](https://user-images.githubusercontent.com/2981954/96538572-c9532180-12d3-11eb-8259-e825efe20c49.jpg)


#### 해결방법

* iframe의 부모영역(이하 iframe-wrapper)에 padding-bottom 대신 아래와 같은 속성을 넣어주었습니다.

* 주의사항은 iframe은 현재 프로젝트 환경(angular 10.0)에서는  root css인 styles.scss에 넣어주어야 적용이 됩니다.

// styles.scss

```scss
.iframe-wrapper {
    max-width: 640px;
    min-width: 100%;
    padding: 8px;
    text-align: center;

		& iframe {
			width: 100%;
    	height: auto;
    	min-height: 30vh
		}
}

```

### 스폰서 모달팝업 안에 첨부파일

#### 문제 발생

   * 웹( 스폰서 모달팝업 안에 아이프레임 제어 이미지 참고)에서 아래와 같이 첨부 파일 영역을 모바일로 볼때 바뀌는 디자인이  가장 난이도가 있었습니다. 
  
  ![화면 모바일 2020-10-20 130250](https://user-images.githubusercontent.com/2981954/96538890-a117f280-12d4-11eb-8f91-32c2f06ee388.jpg)
 
  
	#### 해결방법

 * 많이 고민한 결과 아래와 같이 구조를 잡았습니다.
  
  	* 웹일때는 상단 로고(image-wrapper)와 오른쪽에 있는 세부내용(item-info) 그리고 첨부파일 영역(item-inner)의 부모(sponsors)의 display에 flex 속성을 줍니다. 
  	
		* item-info는 position속성을 absolute로 주어 강제로 띄우고 item-inner는 item-info 의 height만큼  padding-top을 주었습니다. 만약 item-info의 height가 길어진다면 padding-top값을 더 늘려야 합니다.
		 
		* 모바일에서는 item-inner의 max-width값을 100%로 변경하여 하단으로 영역이 떨어지게 처리했습니다.
  
	![화면 캡처 2020-10-20 131553](https://user-images.githubusercontent.com/2981954/96539618-77f86180-12d6-11eb-84f3-88e046f4a5f8.jpg)

	![201020](https://user-images.githubusercontent.com/2981954/96540161-eab60c80-12d7-11eb-8787-bb45eadf8250.gif)

	![201020-2 gif](https://user-images.githubusercontent.com/2981954/96540164-ec7fd000-12d7-11eb-8207-b1a01d18f9a4.gif)



### E-Booth Item  


#### 문제발생

* Admin계정에 1회 업로드 할 수 있는 최대용량이 200KB인데 e-booth  디자인상 item 하나당 200KB가 넘는 상황이 발생하였습니다. (ICDM) 


#### 문제해결 (ft. 기존 문과장님)

* 등급 클래스를  booth[index]로 주고 리스트의 인덱스와 이미지파일명의 인덱스를 반복문으로 돌립니다. 마크업 구조는 아래와 같습니다. 

```html

<div class="content-wrapper bg-e-booth" *ngFor="let category of categories; let i = index;" [ngClass]="'booth-' + i">
	<div>
		<article>
			<div class="e-booth-banner">
				<img src="assets/img/e-booth/booth{{i}}/banner.png" alt="배너">
				<!-- 중략  -->
			</div>
			<div class="e-booth-wrapper">
				<div class="booth{{i}}-spon" *ngFor="let booth of category.booths; let a = index;">
					<button type="button" [attr.data-target]="'#e-boothModal'" data-toggle="modal" (click)="getDetail(booth)">
						<img src="assets/img/e-booth/booth{{i}}/booth-spon{{a + 1}}.png" alt="스폰{{a + 1}}">
					</button>
				</div>
				<!-- 중략  -->
			</div>
		</article>
	</div>
</div>

```

* 이미지의 위치는 각 등급의 폴더를 만들어  아래와 같이 구조를 잡습니다.

![스크린샷 2020-10-21 오후 2 21 55](https://user-images.githubusercontent.com/2981954/96677721-240b7c80-13ab-11eb-8ce3-94c95cbb0cd2.png)

* 미디어쿼리없이 반응형을 대응하기 위해  각 아이템은 %로  지정하였습니다.

ex> 해상도 1920기준 아이템의  width값이 960이면 960/1920*100 = 50%

*  추후 아이템이  추가로  발생할걸 대비하여 nth-child(n) 가상 클래스 속성을 사용하였습니다.

```css

    /* 4번째부터 + 3 ex) 4,7,10... 적용 */
    &:nth-child(3n+4) {
      max-width: 40.73%;

    }
      
```



## 참고사항 (ft. TMI)


### 웹퍼블리싱  주의사항

1. css에서 !important는 되도록 지양합니다. 강제로 최우선순위로 코드가 적용되면 유지보수할 시 이슈가 생길 수 있습니다.
2. width값을 px로 지정하면  반응형 작업시 문제가 될 수 있으니 max-width나 속성을 %,vw 단위로 지정해주세요.
3. 마크업은 [웹표준](https://ko.wikipedia.org/wiki/%EC%9B%B9_%ED%91%9C%EC%A4%80)에 맞게 작성해주세요. 모든 인라인(ex>img,span,button)요소에는 블럭(ex> div, p)요소를 넣을수 없는데  a 태그는 유일하게 가능합니다. (html5이상기준) ※ [웹 역사 웹툰](https://kwag.net/webtoon/)


### 폴리필 설정 방법

* 지금은 설정을 해제하였으나 추후에 앵귤러환경에서 IE11을 지원해야 한다면 참고해주세요.


#### Angular10 IE11 지원 방법 

* polyfills.ts - IE10,11 관련 주석 제거 및 npm install

	<code>import 'classlist.js';  // Run `npm install --save classlist.js`.</code>
	<code>iimport 'web-animations-js';  // Run `npm install --save web-animations-js`.</code>


* tsconfig.base.json - target: es2015 -> es5
* .browserslistrc - not 제거

#### 한글 입력시 마지막 글자 잘리는 문제 

*  [https://angular.io/api/forms/COMPOSITION_BUFFER_MODE](https://angular.io/api/forms/COMPOSITION_BUFFER_MODE)

	<code> app.module.ts line:107 </code>

	<code> { provide: COMPOSITION_BUFFER_MODE, useValue: false }, </code>


#### css변수(scss) 지원 플러그인 설치

* [css-vars-ponyfill](https://www.npmjs.com/package/css-vars-ponyfill)를 설치합니다.

	<code>npm i css-vars-ponyfill</code>



### 지원가능 브라우저 (IE)

* 초반에는 IE11 대응을 하였으나 현재는 IE 접속시 지원불가 안내 페이지로 이동합니다.

![스크린샷 2020-10-16 오전 11 19 15](https://user-images.githubusercontent.com/2981954/96328445-09b96200-107e-11eb-932f-68cfe89e20cf.png)


### CSS  Animation 효과

![ezgif com-gif-maker](https://user-images.githubusercontent.com/2981954/96322792-79ffbd80-1055-11eb-9aa2-c3ab10ac86d7.gif)


* @keyframes을 만들고 animation에 연결하여 사용합니다.
* animation에 대한 자세한 내용은 [여기](https://poiemaweb.com/css3-animation)를 참고하세요.


#### 1. vod 경고효과 (ICDM2020)


##### Html code

```html
<div class="title-wrapper">
	<h2 class="vod">VOD session<br class="d-block d-sm-none">
	   <span class="vod-title-label">
	      <i aria-hidden="true" class="icon-warning"></i>
	      <span class="slideX"> 본 세션은 평점이 인정되지 않는 세션입니다.</span> 
      </span>
	</h2>
</div>

```
##### Css code


```css
/* shine 애니메이션 */

@keyframes shineAnimation {
  from {
    background-repeat: no-repeat;
    background-image: -webkit-linear-gradient(top left,
        rgba(255, 255, 255, 0.0) 0%,
        rgba(255, 255, 255, 0.0) 45%,
        rgba(255, 255, 255, 0.5) 48%,
        rgba(255, 255, 255, 0.8) 50%,
        rgba(255, 255, 255, 0.5) 52%,
        rgba(255, 255, 255, 0.0) 57%,
        rgba(255, 255, 255, 0.0) 100%);
    background-position: -300px -300px;
    background-size: 600px 600px
  }

  to {
    background-repeat: no-repeat;
    background-position: 300px 300px;
  }
}

/* twinkle  */
@keyframes twinkle {
  50% {
    transform: scale(0.5);
    opacity: 0.5;
  }
}

/* slide x축 */
@keyframes slideX {
  0% {
    transform: translateX(-80px);
    opacity: 0;
  }

  100% {
    transform: translateX(0);
    opacity: 1;
  }
}

/* 중략 */

.title-wrapper {
  h2 {
    
    &.vod {
      color: var(--blue2);
    }

    span.vod-title-label {
      
      /* 중략 */
       animation: shineAnimation 5s 4.5s infinite;
      -webkit-animation: shineAnimation 5s 1.5s infinite cubic-bezier(.12, .89, .98, .47);
        
    }
  }
}

.icon-warning {
  /* 중략 */
   animation: twinkle 1s infinite;
  -webkit-animation: twinkle 1s infinite;
  }

.slideX {
  animation: slideX 1s ease-in infinite;
  -webkit-animation: slideX 1s ease-in infinite;
}




```

#### 2. table 이동  버튼 바운스 효과  (KOA2020)

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/2981954/96326536-73307500-106c-11eb-94ec-f81edfd021bd.gif)


##### Html code

```html
<div class="btn-wrapper">
    <a (click)="scrollToTable()" class="go-btn content-link view-more"><img src="assets/icons/go-time-table.svg" alt="go-time-table"></a>
    <span>go Timetable</span>
 </div>
 
```
##### Css code


```css
/*  버튼 바운스 효과 */

@keyframes movement {
  from {
    transform: translateY(0px);
    -webkit-transform: translateY(0px);
    -moz-transform: translateY(0px);
    -ms-transform: translateY(0px);
    -o-transform: translateY(0px);
  }

  to {
    transform: translateY(-5px);
    -webkit-transform: translateY(-5px);
    -moz-transform: translateY(-5px);
    -ms-transform: translateY(-5px);
    -o-transform: translateY(-5px);
  }
}

.btn-wrapper {
	/* 중략 */
    animation: movement 1s ease 0s infinite alternate;
    -webkit-animation: movement 1s ease 0s infinite alternate;
  }

```


#### 추천 사이트

* [엘리의 드림코딩- 웹사이트 따라만들기, 반응형 헤더편](https://www.youtube.com/watch?v=X91jsJyZofw&t=9s)
* [이미지압축사이트](https://tinypng.com)
* [1분코딩(youtube)- CSS Flexbox와 CSS Grid, 한번에 정리!](https://www.youtube.com/watch?v=eprXmC_j9A4)
* [1분코딩(web)](https://studiomeal.com/archives/197)
* [더미텍스트  (영문) ](https://www.lipsum.com)
* [더미텍스트 (한글)](http://guny.kr/stuff/klorem)

