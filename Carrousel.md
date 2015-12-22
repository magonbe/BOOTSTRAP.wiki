
-Código html-
```html


<div id="myCarousel" class="carousel slide">
	<ol class="carousel-indicators">
		<li data-target="#myCarousel" data-slide-to="0" class="active"></li>
		<li data-target="#myCarousel" data-slide-to="1"></li>
		<li data-target="#myCarousel" data-slide-to="2"></li>
	</ol>
	<div class="carousel-inner">
		<div class="item active">
		<img src="./assets/img/slide1.jpg">
		<div class="container active">
			<div class="carousel-caption">
				<h1>MUÉVEME</h1>
				<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
				tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
				quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
				consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
				cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
				proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
				<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
			</div>
			
		</div>
		</div>

		<div class="item">
		<img src="./assets/img/slide2.jpg">
		<div class="container active">
			<div class="carousel-caption">
				<h1>MUÉVEME</h1>
				<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
				tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
				quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
				consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
				cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
				proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
				<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
			</div>
			
		</div>
		</div>

		<div class="item">
		<img src="./assets/img/slide3.jpg">
		<div class="container active">
			<div class="carousel-caption">
				<h1>MUÉVEME</h1>
				<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
				tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
				quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
				consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
				cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
				proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
				<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>
			</div>
			
		</div>
		</div>

	</div>
		<a class="left carousel-control" href="#myCarousel" data-slide="prev"><span class="glyphicon glyphicon-chevron-left"></span></a>
		<a class="right carousel-control" href="#myCarousel" data-slide="next"><span class="glyphicon glyphicon-chevron-right"></span></a>

</div>
```
-CódigoCSS-
```css
.carousel-caption{
	z-index: 10;
}
.carousel-inner>.item>img{
	position: absolute;
	top: 50px;
	left: 0;
	min-width: 100%;
	height: auto;
}
.carousel-inner>.item{
	height: 500px;
}
@media(min-width: 768px){
	.carousel-inner> .item{
		height: 700px;
	}
}
.padded{
	padding: 100px 15px;
}
```
-Código java script-
```js
<script>
$(function (){
	$('.carousel').carousel({
		interval: 4000
	})
	
})
</script>
```