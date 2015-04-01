We built the slide show using twitter bootstrap so the features would be in line with battleFY's style sheets. 

Please note: In order for images to render correctly they must be hosted somewhere. We have included absolute links as a reference. 

### Complete Slider
     <!-- Slider -->
     <div id="carousel-example-generic" class="carousel slide" data-ride="carousel">
      <!-- Indicators -->
    <ol class="carousel-indicators">
    <li data-target="#carousel-example-generic" data-slide-to="0" class="active"></li>
    <li data-target="#carousel-example-generic" data-slide-to="1"></li>
    <li data-target="#carousel-example-generic" data-slide-to="2"></li>
    </ol>

       <!-- Wrapper for slides -->
       <div class="carousel-inner" role="listbox">
       <div class="item active">
         <img    src="http://1.bp.blogspot.com/-2xTCWj7JAr0/U_5StmzpzdI/AAAAAAAAWlw/obJOKhLFmMM/s1600/Akali_Splash_0.jpg" alt="...">
        <div class="carousel-caption">
			<h1><font color="white">RandomCS</font></h1>
			<p>
				<a class="btn btn-lg btn-primary" href="http://RandomCS.com" target="_new" role="button">Visit our Site</a>
			</p>
		</div>
       </div>
      <div class="item">
      <img src="http://i.imgur.com/tqTS1sd.jpg" alt="...">
      <div class="carousel-caption">
       
       </div>
      </div>
     <div class="item">
      <img src="http://ddragon.leagueoflegends.com/cdn/img/champion/splash/Annie_8.jpg" alt="RCS Annie">
      <div class="carousel-caption">
       
       </div>
      </div>
      
     </div>

    <!-- Controls -->
    <a class="left carousel-control" href="#carousel-example-generic" role="button" data-slide="prev">
    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
    </a>
    <a class="right carousel-control" href="#carousel-example-generic" role="button" data-slide="next">
     <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
     <span class="sr-only">Next</span>
    </a>
    </div>
    <!-- End Slider -->

## Controls

The controls for the slider are optional and can be removed. Note that the controls excerpt does not include the final div tag

      <!-- Controls -->
	   <p>
		<a class="left carousel-control" href="#carousel-example-generic" role="button" data-slide="prev">
		<span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
		<span class="sr-only">Previous</span>
		</a>
		<a class="right carousel-control" href="#carousel-example-generic" role="button" data-slide="next">
		<span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
		<span class="sr-only">Next</span>
		</a>
	   </p>
     <!-- End Controls -->

## Images

In order to use custom images you must upload them somewhere on the internet then reference them in the html tag

     <img src="#" alt="#">

## Captions

Captions can be used to overlay text onto the slide. BattleFY's default text color is Grey but a font tag workaround will allow users to choose a variety of colors for the text 

      <div class="carousel-caption">
			<h1><font color="white">RandomCS</font></h1>
			<p>
				<a class="btn btn-lg btn-primary" href="http://RandomCS.com" target="_new" role="button">Visit our Site</a>
			</p>
		</div>

A button can also be added to any desired slide, in the example above btn-primary will appear BattleFY pink. 