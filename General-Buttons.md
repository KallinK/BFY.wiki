### Button overview

Buttons have a lot of implications and are among the most useful and versatile features. We will provide examples of different button colors, button usage, and button groups

Using buttons is fairly straight forward, begin with an 'a' tag and format the button using classes. 

Color can be controlled by changing the btn-primary class. 

Size can be controlled with the btn class.

Note: 

In the examples we have included links with the http:// because it is necessary to specify an absolute link.

We have also included target="_new" so pages will open in new browser tags.
 
### Button Groups 

Button groups are similar to nav bars but less code intensive and more reliable in BFY subsequent sections.

[![](http://randomcs.com/img/btngroup.jpg)](http://randomcs.com/img/btngroup.jpg)

      <!-- Btn Group -->
      <div class="btn-group" role="group" aria-label="...">
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 1</a>
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 2</a>
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 3</a>
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 4</a>
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 5</a>
      <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Btn 6</a>
      </div>
      <!-- End Btn Group -->

### Button Colors 

[![](http://randomcs.com/img/btncolors.jpg)](http://randomcs.com/img/btncolors.jpg)

White btn-default

        <a type="button" class="btn btn-default" href="http://RandomCS.com" target="_new">White</a>

Pink [BattleFY Pink] btn-primary

        <a type="button" class="btn btn-primary" href="http://RandomCS.com" target="_new">Pink</a>

Green  btn-success

        <a type="button" class="btn btn-success" href="http://RandomCS.com" target="_new">Green</a>

Yellow  btn-warning

        <a type="button" class="btn btn-warning" href="http://RandomCS.com" target="_new">Yellow</a>

Blue btn-info

        <a type="button" class="btn btn-info" href="http://RandomCS.com" target="_new">Blue</a>

Red btn-danger

        <a type="button" class="btn btn-danger" href="http://RandomCS.com" target="_new">Red</a>

### Sizes

[![](http://randomcs.com/img/btnsizes.jpg)](http://randomcs.com/img/btnsizes.jpg)

Extra Small: btn-xs

Small: btn-sm

Default: btn

Large: btn-lg
       
       <!-- Btn Sizes-->
      
      <a type="button" class="btn-xs btn-info" href="http://RandomCS.com" target="_new">Extra Small</a>

      <a type="button" class="btn-sm btn-info" href="http://RandomCS.com" target="_new">Small</a>
       
      <a type="button" class="btn btn-info" href="http://RandomCS.com" target="_new">Default</a>

      <a type="button" class="btn-lg btn-info" href="http://RandomCS.com" target="_new">Large</a>

     
      <!-- End Btn Sizes -->

### Button Drop-down 

[![](http://randomcs.com/img/btndropdown.jpg)](http://randomcs.com/img/btndropdown.jpg)

Drop-down buttons can be implemented into any button. 

     <!-- Drop-down button -->
     <div class="btn-group">
     <button type="button" class="btn btn-primary dropdown-toggle" data-toggle="dropdown" aria-expanded="false">
      Action  <i class="fa fa-sort-down"></i>
      </button>
      <ul class="dropdown-menu" role="menu">
      <li><a href="http://RandomCS.com" target="_new">RCS Home</a></li>
      <li><a href="#" target="_new">Another action</a></li>
      <li><a href="#" target="_new">Something else here</a></li>
      <li class="divider"></li>
      <li><a href="#" target="_new">Separated link</a></li>
      </ul>
      </div>

      <!-- End Drop-down button -->


- The ul tag starts the drop-down buttons. 
- The li tags are the drop-down buttons.
- The divider class creates a separated button.

### Using Font Awesome

Font awesome can be incorporated into your buttons with the following tag

         <i class="fa fa-#"></i>

You can replace the # with any of the available font awesome icons. A comprehensive list can be found [here](http://fortawesome.github.io/Font-Awesome/icons/). 

example

          <a type="button" class="btn btn-info" href="#" target="_new"><i class="fa fa-twitch"></i> Live Stream</a>

Be sure to include a space after the closing </i> tag because font awesome icons are treated like a character. 