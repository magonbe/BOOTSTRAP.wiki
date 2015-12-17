```html

<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js">
    </script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
   <style type="text/css">
      html,body{
      font-family: 'Lato' ,sans-serif;
      font-weight: 300;
      font-size: 16px;
      line-height: 1.7;
      background-color: #eeefe9;
      }
      .navbar{
        background-color: #BC8F8F;
        color:    #FF1493;
      }
      #intro{
      background-color: #4682B4;
      padding: 80px 20px;
      }
      .titulo{
        color:  #E0FFFF;
      }
      
      #internet{
      background-color: #B0C4DE;
      padding: 70px 20px;
      }
      .pestanas{
        padding: 15px 5px;
      }
      .info{
        background-color: #98FB98;
        padding: 50px 20px;
      }
      .footer{
        background-color: #40E0D0;
        color: #000080;
      }
   </style>
   
</head>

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

<!-- Intro:start -->
<div id="intro">
  <div class="container">
    <div class="row">
      <div class="col-xs-3">
          <img class="pull-left img-responsive tpad" src="http://www.rinso.cl/Resources/Images/cerezo628-185615.png">
        </div>
       <div class="col-xs-9">
         <h2 class="titulo">Mi prueba de navegación</h2><hr> <br>
         <p><b>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Perspiciatis quo, dolorum obcaecati, maxime rem ratione, doloremque, eaque sint praesentium illum omnis cum cumque alias distinctio! Aspernatur nobis, vel labore iste. <br>
         Lorem ipsum dolor sit amet, consectetur adipisicing elit. Illum harum, voluptates esse suscipit quidem, quisquam aliquam ipsum ipsam accusantium sint iure consequuntur eaque voluptas nesciunt numquam hic delectus id sunt.</b></p>
       </div>   
    </div>
  </div>
</div>
<!-- Intro:end -->

<!--Contenido: Start-->
<div class="container">
  <div class="row">
    
  </div>
</div>
<!--Contenido :End-->


<!--Marketing: Start-->
<div id="internet">
  <div class="container">
    <div class="row">
      <div class="col-xs-5">

        <!-- http://static.tumblr.com/84beb84c75637962ee53082049805200/hxhsfts/eRommmpad/tumblr_static_internet.png -->
        <!-- http://www.inphb.edu.ci/40%20ans%20du%20Cpdec/wp-content/themes/cma/icon/Internet.png -->
        <!-- http://paroisses.st.quentin.free.fr/images/lien.png -->
        <div id="myCarousel" class="carousel slide" data-ride="carousel">
  <!-- Indicators -->
  <ol class="carousel-indicators">
    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
    <li data-target="#myCarousel" data-slide-to="1"></li>
    <li data-target="#myCarousel" data-slide-to="2"></li>
    <li data-target="#myCarousel" data-slide-to="3"></li>
  </ol>

  <!-- Wrapper for slides -->
  <div class="carousel-inner" role="listbox">
    <div class="item active">
      <img src="http://static.tumblr.com/84beb84c75637962ee53082049805200/hxhsfts/eRommmpad/tumblr_static_internet.png" alt="Chania">
    </div>

    <div class="item">
      <img src="http://static.tumblr.com/84beb84c75637962ee53082049805200/hxhsfts/eRommmpad/tumblr_static_internet.png" alt="Chania">
    </div>

    <div class="item">
      <img src="http://www.inphb.edu.ci/40%20ans%20du%20Cpdec/wp-content/themes/cma/icon/Internet.png" alt="Flower">
    </div>

    <div class="item">
      <img src="http://paroisses.st.quentin.free.fr/images/lien.png" alt="Flower">
    </div>
  </div>

  <!-- Left and right controls -->
  <a class="left carousel-control" href="#myCarousel" role="button" data-slide="prev">
    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="right carousel-control" href="#myCarousel" role="button" data-slide="next">
    <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
    <span class="sr-only">Next</span>
  </a>
</div>
      </div>
      <div class="col-xs-7">
        <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Praesentium ipsa, distinctio doloribus tempora dignissimos eaque nobis neque delectus, odit quasi, consequatur harum. Adipisci saepe sapiente illum earum rerum consequuntur, neque. <br>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Repellat consectetur nulla eum quibusdam quae obcaecati maxime facere repudiandae provident excepturi, commodi temporibus asperiores voluptatibus hic iusto consequatur esse nihil sit. <br>
          Lorem ipsum dolor sit amet, consectetur adipisicing elit. Adipisci amet velit quas soluta ab non omnis doloremque laboriosam. Maxime quo voluptas incidunt sapiente, perspiciatis quis accusamus non aspernatur reiciendis expedita.
        </p>
      </div>
    </div>
  </div>
</div>
<!--Marketing :End-->

<!-- Panel info: Start -->
<div class="info">
  <div class="container">
    <div class="row">
            <div class="col-sm-8 tabbable" "pestanas">
                <ul class="nav nav-tabs">
                    <li class="active"><a data-toggle="tab" href="#index"><b>Index</b></a></li>
                    <li><a data-toggle="tab" href="##simon"><b>Simón</b></a></li>
                    <li><a data-toggle="tab" href="#tbper"><b>Tabla Periódica</b></a></li>
                    <li><a data-toggle="tab" href="#calculadora"><b>Calculadora</b></a></li>

                </ul>
                <div class="tab-content">
                    <div id="index" class="tab-pane fade in active">
                      <a href="http://indinet.es/codiad/workspace/mjose/index.html"><img src="http://3.bp.blogspot.com/-rnYJ4e0RXkc/UvV2AhKsxrI/AAAAAAAAB2s/DQiDDYFOA1I/s1600/indice.png" alt=""class="pull-left" height="75" class="img-responsive"></a>
                        <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Voluptas, tempore consequatur minus similique consequuntur aperiam laboriosam quae pariatur quidem, dicta maiores repudiandae, voluptatum commodi natus earum incidunt, nesciunt deserunt odio?Lorem ipsum dolor sit amet, consectetur adipisicing elit. Tempore eius, rem porro harum, eum praesentium iusto temporibus? Mollitia rerum fugit beatae pariatur eaque itaque quasi natus perspiciatis repudiandae, optio, esse.</p>
                    </div>

              <div id="simon" class="tab-pane fade">
                <a href="http://indinet.es/codiad/workspace/mjose/ejercicios.html/simon_def.html"><img src="http://synesthesiam.com/assets/img/simon.png" alt="" class="pull-left" height="75" class="img-responsive"></a>
                <p> Lorem ipsum dolor sit amet, consectetur adipisicing elit. Perferendis itaque reiciendis, aperiam unde, alias similique possimus exercitationem odio pariatur! Accusamus doloribus maiores labore, ab, quidem suscipit deserunt commodi odit sint!</p>

              </div>

              <div id="tbper" class="tab-pane fade">
                <a href="http://indinet.es/codiad/workspace/mjose/ejercicios.html/tabla_periodica.html"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a2/Tabla_elementos.svg/250px-Tabla_elementos.svg.png" alt="" class="pull-left" height="75" class="img-responsive"></a>
                <p> Lorem ipsum dolor sit amet, consectetur adipisicing elit. Inventore voluptatem saepe voluptatum esse voluptate. Iste laborum aliquid libero ratione delectus! Eius laboriosam deserunt, dolorem, modi maiores animi nulla expedita dolor.</p>
              </div>

               <div id="calculadora" class="tab-pane fade">

                
                <a href="http://indinet.es/codiad/workspace/mjose/ejercicios.html/calculadora_mariel.html"><img src="http://www.peritacionesarenas.com/Servicios_files/calculadora.png" alt="" class="pull-left" height="75" class="img-responsive"></a>
                <p> Lorem ipsum dolor sit amet, consectetur adipisicing elit. Inventore voluptatem saepe voluptatum esse voluptate. Iste laborum aliquid libero ratione delectus! Eius laboriosam deserunt, dolorem, modi maiores animi nulla expedita dolor.</p>
              </div> 

              <div id="win" class="tab-pane fade">
                
                <p>Windows <img  src="http://www.securitylab.ru/upload/iblock/8a1/8a1b84d5487147efee5c043466098d61.png" alt="" class="pull-right img-responsive"></p>
              </div>
          </div>
      </div>
           <div class="col-sm-4 tabbable">
            <blockquote>
              <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Veniam obcaecati itaque sunt, perspiciatis error! Quibusdam a sequi eligendi eaque. Neque laborum repellat eaque maiores tempora, possimus cum veritatis incidunt libero.</p>
            </blockquote>
             
           </div> 
    </div>
    
  </div>
</div>
<!-- panel info: End -->
<div class="footer">
      <div class="container">
        <div class="row">
          <footer>
            <div class="pull-left ft_space">
          <address>
            <h3>Magonbe</h3>
                <span class="glyphicon glyphicon-map-marker" aria-hidden="true"></span>Fco.Martí i Mora, 63 <br>
                &nbsp&nbsp&nbsp Palma <br>
                <a href="mailto:mjose@formacion.com"><span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> &nbsp mjose@formacion.com</a> <br> 
                <a href="tel: 96 3555555"><span class="glyphicon glyphicon-phone-alt" aria-hidden="true"></span> &nbsp 96 355 55 55</a> <br>  
          </address>
        </div>

          <div class="pull-right ft_space">
              <img class="img-responsive" src="http://www.rinso.cl/Resources/Images/cerezo628-185615.png" alt="" width="75">
              <p>&copy; <b>copyright 2015</b> </p>
               </div>

          </footer>
        </div>
      </div>
</div>
</body>
</html>
```