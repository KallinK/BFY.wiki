## Navigation Bars [Default]

We wanted to be able to add a simple navigation bar to our BFY pages so this was among the first projects we developed. The navigation bar below utilizes BFY's style sheets to format itself and is mobile responsive (sort of). It also includes target=new so users remain on the tournament page and links open in a new tab. We also included a reference to a font awesome so users can see how it is incorporated. 
 
    <!-- Nav Bar -->
    <nav class="navbar navbar-default">
    <div class="container-fluid">
    <!-- Collect the nav links, forms, and other content for toggling -->
    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
      <ul class="nav navbar-nav">
        <li><a href="http://randomcs.com/index" target="new">RCS Website</a></li>
        <li><a href="http://randomcs.com/About" target="new">About the RCS</a></li>
        <li class="dropdown">
          <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-expanded="false">Tournaments <span class="caret"></span></a>
          <ul class="dropdown-menu" role="menu">
            <li> </li>
            <li><a href="http://randomcs.com/1v1" target="new">1v1</a></li>
            <li><a href="http://randomcs.com/ARAM" target="new">Aram</a></li>
            <li><a href="http://randomcs.com/ARAM-Mini" target="new">Aram Mini</a></li>
            <li><a href="http://randomcs.com/Elo-Legends" target="new">Elo Legends</a></li>
            <li><a href="http://randomcs.com/Platinum-Blitz" target="new">Platinum blitz</a></li>
            <li><a href="http://randomcs.com/Gold-Knights" target="new">Gold Knights</a></li>
            <li><a href="http://randomcs.com/Heroes-Calling" target="new">Heroes Calling</a></li>
            <li class="divider"></li>
            <li><a href="http://randomcs.com/rules" target="new">Rules</a></li>
            
          </ul>
        </li>
        <li><a href="http://randomcs.com/contact.php" target="new">Register</a></li>
            <li><a href="http://randomcs.com/live" target="new"><i class="fa fa-twitch"></i> Stream</a></li>
      </ul>
      
      
     </div><!-- /.navbar-collapse -->
     </div><!-- /.container-fluid -->
     </nav>
     <!-- Nav Bar End -->

####  Simple Nav with out Dropdown

Here is a nav bar without the drop down feature. Replace all of the # with the desired URLs and paste this into your code section. 

    <nav class="navbar navbar-default">
    <div class="container-fluid">
    <!-- Collect the nav links, forms, and other content for toggling -->
    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
      <ul class="nav navbar-nav">
        <li><a href="#" target="new">Page Name</a></li>
        <li><a href="#" target="new">Goku</a></li>
        <li><a href="#" target="new">Vegeeta</a></li>
        <li><a href="#" target="new">Krillen</a></li>
      </ul>  
     </div><!-- /.navbar-collapse -->
     </div><!-- /.container-fluid -->
     </nav>
     <!-- Nav Bar End -->

### Using Font Awesome

Font awesome can be incorporated into your nav bar with the following tag

         <i class="fa fa-#"></i>

You can replace the # with any of the available font awesome icons. A comprehensive list can be found [here](http://fortawesome.github.io/Font-Awesome/icons/). 

example

          <a href="http://randomcs.com/live" target="new"><i class="fa fa-twitch"></i> Stream</a>

Be sure to include a space after the closing </i> tag because font awesome icons are treated like a character. 