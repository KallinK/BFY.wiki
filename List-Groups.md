### List Groups

List groups can be used for a wide rand of purposes. They can include formatted text, images, badges, font awesome and much more. In addition to content versatility list groups can also be formatted with classes to control color and behavior.  

### Default | Vanilla List Group

[![](http://randomcs.com/img/lgv.jpg)](http://randomcs.com/img/lgv.jpg)

The vanilla list group below contains several notable features including: an active class, hyperlinks, badges, and font awesome examples.  

     <!-- Vanilla List Group -->
     <div class="list-group">
     <a href="#" class="list-group-item active">
      Active Item
     </a>
     <a href="http://RandomCS.com" class="list-group-item" target="new">RandomCS</a>
     <a href="http://RandomCS.com/live" class="list-group-item" target="new"><i class="fa fa-twitch"></i> Live Stream</a>
     <a href="#" class="list-group-item" target="new"><span class="badge" >Badge</span> Item with a badge</a>
     <a href="#" class="list-group-item" target="new">Item</a>
     </div>
     <!-- End Vanilla List Group -->

Badges are automatically pulled to the right.

### Using Font Awesome

Font awesome can be incorporated into your buttons with the following tag

         <i class="fa fa-#"></i>

You can replace the # with any of the available font awesome icons. A comprehensive list can be found [here](http://fortawesome.github.io/Font-Awesome/icons/). 

example

          <a href="http://RandomCS.com/live" class="list-group-item" target="new"><i class="fa fa-twitch"></i> Live Stream</a>

Be sure to include a space after the closing </i> tag because font awesome icons are treated like a character. 

### Colored List Groups 

[![](http://randomcs.com/img/lgc.jpg)](http://randomcs.com/img/lgc.jpg)

Similar to buttons you may use css classes to control the color of the list group on your BattleFY page.

Default | class: list-group-item

     <li class="list-group-item list-group-item">Default</li>

Green | class: list-group-item-success

     <li class="list-group-item list-group-item-success">Green</li>

Blue | class: list-group-item-info

      <li class="list-group-item list-group-item-info">Blue</li>
 
Yellow | class: list-group-item-warning

      <li class="list-group-item list-group-item-warning">Yellow</li>

Red | class: list-group-item-danger

     <li class="list-group-item list-group-item-danger">Red</li>

### Formatting your List Group

[![](http://randomcs.com/img/lgh.jpg)](http://randomcs.com/img/lgh.jpg)

Below are examples of different ways to format the size of your list group headings.

     <div class="list-group">
     <a href="http://RandomCS.com" class="list-group-item">
     <h4 class="list-group-item-heading">H4 heading </h4>
     <p class="list-group-item-text">text about heading</p>
     </a>
     <a href="#" class="list-group-item">
     <h3 class="list-group-item-heading">H3 heading</h3>
     <p class="list-group-item-text">text about heading</p>
     </a>
     <a href="#" class="list-group-item">
     <h2 class="list-group-item-heading">H2 heading</h2>
     <p class="list-group-item-text">text about heading</p>
     </a>
     <a href="#" class="list-group-item">
     <h1 class="list-group-item-heading">H1 heading</h1>
     <p class="list-group-item-text">text about heading</p>
     </a>
    </div>