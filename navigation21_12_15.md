```html
- Hemos añadido el carrousel y las imagenes con el título y el texto
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="./assets/style/navegacionbootstrap.css">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>

   <link rel="stylesheet" href="./assets/style/navegacionestilo.css">
   
</head>
<body><noscript><meta HTTP-EQUIV="refresh" content="0;url='http://indinet.es/codiad/workspace/IFCT0110/navegacion.html?ModPagespeed=noscript'" /><style><!--table,div,span,font,p{display:none} --></style><div style="display:block">Please click <a href="http://indinet.es/codiad/workspace/IFCT0110/navegacion.html?ModPagespeed=noscript">here</a> if you are not redirected within a few seconds.</div></noscript>

<!-- Navegacion: start -->
<nav class="navbar navbar-default navbar-fixed-top" role="navigation">
	<div class="navbar-header">
		<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
			<span class="sr-only"></span>
			<span class="icon-bar"></span>	
			<span class="icon-bar"></span>	
			<span class="icon-bar"></span>	
		</button>
		<a class="navbar-brand" href="index.html">mi logo</a>
	</div>
	<div class="navbar-collapse collapse">
		<ul class="nav navbar-nav">
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Redes Sociales<b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li><a href="facebook.html">Facebook</a></li>	
					<li><a href="google.html">Google +</a></li>	
					<li><a href="twitter.html">Twitter</a></li>	
				</ul>
			</li>
		</ul>
	</div>
</nav>
<!-- Navegacion:end -->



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

<!-- Intro:start -->
<div id="intro">
	<div class="container">
		<div class="row">
			<div class="col-xs-3">
				<img class="img-responsive tpad" src="./assets/img/moveMe.png" pagespeed_url_hash="4052286360">
			</div>					
			<div class="col-xs-9">
				<h1>Muevete <span class="texto-claro">tu compañía</span></h1>
				<p class="lead">Lorem Ipsum es simplemente el texto de relleno de las imprentas y archivos de texto. Lorem Ipsum ha sido el texto de relleno estándar de las industrias desde el año 1500, cuando un impresor (N. del T. persona que se dedica a la imprenta) desconocido usó una galería de textos y los mezcló de tal manera que logró hacer un libro de textos especimen. </p>
			</div>					
		</div>
	</div>
</div>
<!-- Intro:end -->

<!--Contenido: Start-->
<div class="container padded">
	<div class="row">
		<div class="col-lg-12"> <h2> CUATRO MODOS</h2><hr></div>
	</div>
	<div class="row">
		<div class="col-sm-6 col-sm-3">
			<img src="./assets/img/speed.jpg" class="img-circle img-responsive">
			<h3>Velocidad</h3>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
			tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
			quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
			consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
			cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
			proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
			<p><a href="#" class="btn btn-default">Ver detalles &raquo;</a></p>
		</div>

		<div class="col-sm-6 col-sm-3">
			<img src="./assets/img/eco.jpg" class="img-circle img-responsive">
			<h3>Ecológico</h3>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
			tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
			quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
			consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
			cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
			proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
			<p><a href="#" class="btn btn-default">Ver detalles &raquo;</a></p>
		</div>

		<div class="clearfix hidden-md hidden-lg"></div>
		
		<div class="col-sm-6 col-sm-3">
			<img src="./assets/img/scenic.jpg" class="img-circle img-responsive">
			<h3>Escénico</h3>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
			tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
			quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
			consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
			cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
			proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
			<p><a href="#" class="btn btn-default">Ver detalles &raquo;</a></p>
		</div>
		<div class="col-sm-6 col-sm-3">
			<img src="./assets/img/safety.jpg" class="img-circle img-responsive">
			<h3>Seguridad</h3>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
			tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
			quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
			consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
			cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
			proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
			<p><a href="#" class="btn btn-default">Ver detalles &raquo;</a></p>
		</div>
	</div>
</div>
<!--Contenido :End-->


<!--Marketing: Start-->
<div class="marketing">
	<div class="container">
		<div class="row">
			<div class="col-sm-6">
				<img class="img-responsive" src="./assets/img/app.png" alt="movil">
			</div>
			<div class="col-sm-6">
				<h3>SIEMPRE A MANO</h3><hr>
				<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Numquam, architecto recusandae quam voluptates ducimus corporis eum error, magni in officiis culpa alias, labore qui temporibus nihil quisquam consequatur nesciunt! Aut!</p>
				<a href="#" class="btn btn-large btn-primary">Quédatelo</a>

			</div>
		</div>
	</div>
</div>
<!--Marketing :End-->

<!-- Panel info: Start -->
<div class="info">
	<div class="container">
		<div class="row">
			<div class="col-sm-6 tabbable">
				<!-- aqui iran tabs -->
				<ul class="nav nav-tabs">
						<li class="active"><a data-toggle="tab" href="#android">android</a></li>
						<li><a data-toggle="tab" href="##bb">Blackberry</a></li>
						<li><a data-toggle="tab" href="#ios">ios</a></li>
						<li><a data-toggle="tab" href="#win">Windows</a></li>
				</ul>
					<div class="tab-content">
						  <div id="android" class="tab-pane fade in active">
						    
						    <p>Android &nbsp <span class="glyphicon glyphicon-star" aria-hidden="true"></span><span class="glyphicon glyphicon-star" aria-hidden="true"></span><span class="glyphicon glyphicon-star" aria-hidden="true"></span><span class="glyphicon glyphicon-star" aria-hidden="true"></span><span class="glyphicon glyphicon-star-empty" aria-hidden="true"></span>
 							<img src="http://jscustom.theoldcomputer.com/images/manufacturers_systems/Cell-Mobile-Phone/HTC-Android/555386android.logo.png" alt=""class="pull-right"></p>

						  </div>
						  <div id="bb" class="tab-pane fade">
						    
						    <p>Blackberry <img src="http://www.userlogos.org/files/logos/pgranados89/sverqews.png" alt="" class="pull-right"></p>
						  </div>
						  <div id="ios" class="tab-pane fade">
						    
						    <p>ios <img src="http://obc1982.hol.es/images/ios.png" alt="" class="pull-right"></p>
						  </div>

						  <div id="win" class="tab-pane fade">
						    
						    <p>Windows <img  src="http://www.securitylab.ru/upload/iblock/8a1/8a1b84d5487147efee5c043466098d61.png" alt="" class="pull-right img-responsive"></p>
						  </div>
					</div>
			</div>

			
			<div class="col-sm-offset-2 col-sm-4">
				<blockquote>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Nobis impedit qui ea labore tenetur in laboriosam, magni magnam doloribus. Ullam quasi cum quos porro fugiat ut voluptates eveniet itaque cumque.</p>
					<small>Kenny Jee, <cite>me gusta</cite> </small>
				</blockquote>
				</div>
			</div>
		</div>
	</div>
</div>
<!-- panel info: End -->
<div class="ftr">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Tame</h3>
						<span class="glyphicon glyphicon-map-marker" aria-hidden="true"></span>Gregorio Gea, 61 <br>
						&nbsp&nbsp&nbsp Mislata <br>
						<a href="mailto:tame@formacion.com"><span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> &nbsp tame@formacion.com</a> <br>	
						<a href="tel: 96 359 72 44"><span class="glyphicon glyphicon-phone-alt" aria-hidden="true"></span> &nbsp 96 359 72 44</a> <br>	
					</address>
				</div>

				<div class="pull-right ft_space">
					<img src="./assets/img/moveMe.png" alt="" class="img-responsive">
					<p>&copy; Mi <b>copyright</b>  2015 casi 16</p>
				</div>

			</footer>
		</div>
	</div>
</div>

<script>
$(function (){
	$('.carousel').carousel({
		interval: 4000
	})
	
})
</script>

</body>
</html>


```