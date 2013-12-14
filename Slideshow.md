##### Table of contents
* [How to use it](#howto) 
* [To improve](#improve) 
* [Video](#video) 
* [Bug](#bug)

<a name="howto"/>
## How to use it

You should activate the functionality by going to: Administration -> Appearance -> themes -> Archaius

![activate slideshow](http://dmuneras.webfactional.com/lectures/images/slideshow/activateslideshow.png)

After that the slideshow is going to be in your frontpage, if it is empty it is going to looks like:

![empty slideshow](http://dmuneras.webfactional.com/lectures/images/slideshow/emptyslideshow.png)

If you click **Add new slide**, a normal HTML form is going to be displayed. You have to specify the position and the content of the slide. 
* **Position:** The slide position must be >=1, **0 is not a valid position** and if write 0 or leave the field blank you are going to receive an exception (It is not very user friendly). the following image show the form and the Exception (the exception is on the left corner).

![form to create a slideshow](http://dmuneras.webfactional.com/lectures/images/slideshow/slideform.png)

Slides are going to be ordered by position (descendant) and it doesn't matter if they are consecutive or not.

* **Content:** It is HTML, you can put images and everything that is available using Rich HTML editors, you can put links to pages if you want, because the options to navigate trough the slides allow you to click links inside the slides.

![slideshow](http://dmuneras.webfactional.com/lectures/images/slideshow/slideshow1.png)

If you click **Settings**

![slideshow2](http://dmuneras.webfactional.com/lectures/images/slideshow/slideshow2.png)

As you can see the options to manage the slides are there, you can edit, delete and create slides (as you want).

***

<a name="improve"/>
## To improve

* Better form validations -> Done!
* Improve stylesheets to build a waterproof slideshow.
* Solve bug related to region-center-pre -> Done!
***

<a name="video"/>
## Video

If you still having problems to use slideshow you can see this short [Video](http://dmuneras.webfactional.com/lectures/images/slideshow/playingWithSlides.swf) , maybe it could help you a bit.


<a name="bug"/>
## Bug

If you are using blocks in **region-center-pre** it is necessary that you put a CSS rule in custom css option (it is available in Archaius settings page: Administration -> Appearance -> themes -> Archaius ) to specify the min-height of **home-page**, which is the slideshow container.

`#region-center-pre,#reion-center-post{clear:both;}` 

Everything is going to be OK in next version.



