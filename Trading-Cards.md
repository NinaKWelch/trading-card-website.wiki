# Guide to transferring card designs to the card template

**All cards in this project need to have the same HTML elements and CSS selectors. This way cards can easily be switched from one style to another by clicking on them.**

***  

![](http://res.cloudinary.com/ninaw/image/upload/v1516249718/wiki_cards_1_zvtj9q.png)![](http://res.cloudinary.com/ninaw/image/upload/v1516249721/wiki_cards_2_dxzxho.png)

***

**Just follow these 4 easy steps to make a card [responsive](https://www.w3schools.com/html/html_responsive.asp) and ready for the website.**

NOTE! If you are kindly doing someone else's card, first reply to their post in the [Forum](https://discussions.udacity.com/t/paw-prints-paw-prints-animal-trading-card-project-for-everyone-to-take-part-in-paw-prints-paw-prints/523110) by saying something like "I'm doing this card!" so everyone knows and no two people are doing the same job! When the card is ready, add another reply with a link to the new card.

### Step 1

Access the card template form [Codepen](https://getbootstrap.com/docs/4.0/components/card/) or [Github](https://github.com/NinaKWelch/trading-card-template) and Fork it. The template contains HTML & CSS documents.


### Step 2

Transfer the card content to this section of the HTML document: 


```
<!-- Add your card content here-->
  <h2 class="card-title">Card title<!-- leave br and small classes, if you have a second line in the card title, if not, remove them --><br><small class="second-title"></small><!----></h2>
    <img class="card-img" src="http://placehold.it/700x500" alt="Card image cap">
    <div  class="card-body">
      <h3 class="card-subtitle">Your interesting fact goes here!</h3>
      <ul class="card-list-group">
        <li><span class="card-list-group-item">Scientific Name</span>: Perspiciatis</li>
        <li><span class="card-list-group-item">Average Lenght</span>: Quos quisquam</li>
        <li><span class="card-list-group-item">Average Lifespan</span>: Vero vel quam</li>
        <li><span class="card-list-group-item">Habitat</span>: Temporibus necessitatibus</li>
      </ul>
      <p class="card-text">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Itaque earum nostrum suscipit 
       ducimus nihil provident, perferendis rem illo, voluptate atque, sit eius in voluptates.</p>
      <p class="card-link"><a href="#">Link</a></p><!-- if you have a link in your card, add it here, if not
        remove this line -->
    </div><!-- /.card-body -->
  </a><!-- /.card-switch -->
</div><!-- /.card -->
```

Remember to replace the placeholder image and alt tag with your own. 

Some cards may have a **second line in the title**, so there is an option for that. If there is no second title, just remove this bit:

`<!-- leave br and small classes, if you have a second line in the card title, if not, remove them --><br><small class="second-title"></small><!---->`

Other cards may have a **link at the bottom**, so there is an option for that too. If there is no link, remove this bit:

`<!----><p class="card-link"><a href="#">Link</a></p><!-- if you have a link in your card, add it here, if not, remove this line -->`

Please **do not make any other changes** to the HTML document. If in doubt, just [ask for advice](https://discussions.udacity.com/t/paw-prints-paw-prints-animal-trading-card-project-for-everyone-to-take-part-in-paw-prints-paw-prints/523110).


### Step 3

Before your add any styles, the card will look something like this:

***

![](http://res.cloudinary.com/ninaw/image/upload/v1516895275/wiki_cards_4_k1puvr.png)

***

If you adjust the size of your browser window, you will notice that the size of the card will change too. 

This is why it is important that you **do not have** any `width` or `height` declarations in the styles here. So leave those out completely.

When you are ready to start, scroll down to the part of the document with `#card-100` selector (see below). Add your styles **only** there. 

IMPORTANT: **Do not add or remove any selectors**. 
If you have nothing to add, just leave the declaration block empty. 
If you think there is a special case and you really need to add a selector, post about it in the [forum](https://discussions.udacity.com/t/paw-prints-paw-prints-animal-trading-card-project-for-everyone-to-take-part-in-paw-prints-paw-prints/523110/9) and we can have look at the options.

```
#card-100.card {
  font-family: ;
}

#card-100 .card-title {
  padding: ;
  font-size: ;
}

/* if you have a second line on the card title,
use this class */
#card-100 .second-title {

}

#card-100 img.card-img {

}

#card-100 .card-body {
  padding: ;
  font-size: ;
  line-height: ;
}

#card-100 .card-subtitle {
  font-size: ;
}

#card-100 .card-list-group {
  padding: ;
}

#card-100 .card-list-group span {

}

#card-100 .card-text {
  
}

/* If you have a link in your card, add the styles here. If you don't have a link, leave it as it is */
#card-100 .card-link {
 display: none;
}


```



You may have to repeat some declarations. For example, if you have the same border style in 2 or 3 places, there is no separate class for that, so you just have to add it to each selector separately.

You will most likely have to add `padding`, `margins`, `font-size` and `line-height` properties, because some [default CSS values for HTML elements](https://www.w3schools.com/cssref/css_default_values.asp) have been removed.

For guidance, I have added empty declaration to places where this is most likely. You can remove them, no problem.


### Step 4

Once you are happy with how the card looks, post a link to it in to the [Forum](https://discussions.udacity.com/t/paw-prints-paw-prints-animal-trading-card-project-for-everyone-to-take-part-in-paw-prints-paw-prints/523110). Hunky-dory!
