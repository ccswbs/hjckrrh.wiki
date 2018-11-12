# Introduction

The following guide can assist you with structuring and styling content on a page using the AODA Drupal Theme. Many of the recommended code snippets are from the Bootstrap Framework. Visit [Bootstrap CSS](http://getbootstrap.com/css/) for a full list of CSS classes.

# Table of Contents

1. [Buttons](#buttons)
    1. [When to use a button vs a link](#when-to-use-a-button-vs-a-link)
    2. [Colours](#colours)
    3. [Sizes](#sizes)
    4. [Expanding and Collapsing Buttons](#expanding-and-collapsing-buttons)
2. [Images](#images)
    1. [Shapes](#shapes)
    2. [Aligning images](#aligning-images)
        1. [Centering Images](#centering-images)
        2. [Floating Images left](#floating-images-left)
        3. [Floating Images Right](#floating-images-right)
        4. [Clearing Floated Images](#clearing-floated-images)
    3. [Images with Captions](#images-with-captions)
    4. [Creating a Responsive Image Grid](#creating-a-responsive-image-grid)
        1. [2 Column Responsive Image Grid](#2-column-responsive-image-grid)
        2. [3 Column Responsive Image Grid](#3-column-responsive-image-grid)
    5. [Icons](#Icons)
3. [Slideshows](#slideshows)
4. [Templates](#templates)
    1. [Two Columns](#two-columns)
    2. [Listing text content with a left-aligned image](#listing-text-content-with-a-left-aligned-image)
    3. [Headings that expand and collapse sections](#headings-that-expand-and-collapse-sections)
    4. [Equal height boxes](#equal-height-boxes)
    5. [Tabbed Layouts](#tabbed-layouts)

# Buttons
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/buttons.jpg)

The following code snippets demonstrate the style classes you would use to style a button or a link so that it looks like a button. You can control the colour and size of each button.

## When to use a button vs a link
If clicking the button causes the user to go to a different page, use a link. 
```HTML
<a href="#" class="btn btn-default>Link styled as a button</a>
```
If clicking the button triggers a change on the page (but does not go to a different page), use a button.
```HTML
<button class="btn btn-default>Button that causes a change on the current page</button>
```

## Colours

### Default / White
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/whiteButton.jpg)

```HTML
<!-- Standard button style -->
<button type="button" class="btn btn-default">Default</button>
<a href="#" class="btn btn-default">Default</a>
```

### Primary / Blue
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/primaryBlueButton.jpg)

```HTML
<!-- Identifies the primary action in a set of buttons -->
<button type="button" class="btn btn-primary">Primary</button>
<a href="#" class="btn btn-primary">Primary</a>
```
### Success / Green
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/successGreenButton.jpg)

```HTML
<!-- Indicates a successful or positive action -->
<button type="button" class="btn btn-success">Success</button>
<a href="#" class="btn btn-success">Success</a>
```

### Info / Grey
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/infoGreyButton.jpg)

```HTML
<!-- Contextual button for informational alert messages -->
<button type="button" class="btn btn-info">Info</button>
<a href="#" class="btn btn-info">Info</a>
```

### Warning / Orange
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/warningOrangeButton.jpg)

```HTML
<!-- Indicates caution should be taken with this action -->
<button type="button" class="btn btn-warning">Warning</button>
<a href="#" class="btn btn-warning">Warning</a>
```

### Danger / Red
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/dangerRedButton.jpg)

```HTML
<!-- Indicates a dangerous or potentially negative action -->
<button type="button" class="btn btn-danger">Danger</button>
<a href="#" class="btn btn-danger">Danger</a>
```

## Sizes

### Large
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/largeButton.jpg)

```HTML
<!-- Large button: This can be done with any of the aforementioned colours  -->
<button type="button" class="btn btn-default btn-lg">Large</button>
<a href="#" class="btn btn-default btn-lg">Large</a>
```

### Small
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/smallButton.jpg)

```HTML
<!-- Smallbutton: This can be done with any of the aforementioned colours  -->
<button type="button" class="btn btn-default btn-sm">Small</button>
<a href="#" class="btn btn-default btn-sm">Small</a>
```

### Full Width
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/fullWidthButton.jpg)

```HTML
<!-- Full Width Button: This can be done with any of the aforementioned colours  -->
<button type="button" class="btn btn-default btn-block">Full-width button</button>
<a href="#" class="btn btn-default btn-block">Full-width button</a>
```

## Expanding and Collapsing Buttons
The following code snippets demonstrates a button toggle that will show or hide the section of text below it. Replace 'uniqueNameForControl' with a unique name for the code snippet. Every time you use this snippet on a page, you will need to provide a different 'uniqueNameForControl' for that particular code snippet (eg. uniqueName1, uniqueName2, uniqueName3, etc.)

```HTML
<h2><button aria-controls="uniqueNameForControl" aria-expanded="false" class="btn btn-primary" data-target="#uniqueNameForControl" data-toggle="collapse" type="button">More Info about Expandable Section</button></h2>
<div aria-expanded="false" class="collapse" id="uniqueNameForControl" role="region">
   <p>Content that will be shown or hidden using the button</p>
</div>

<h2><button aria-controls="uniqueNameForControl2" aria-expanded="false" class="btn btn-primary" data-target="#uniqueNameForControl2" data-toggle="collapse" type="button">More Info about Expandable Section</button></h2>
<div aria-expanded="false" class="collapse" id="uniqueNameForControl2" role="region">
   <p>Content that will be shown or hidden using the button</p>
</div>
```

# Images

## Shapes
### Rounded Images
This demonstrates an image with rounded corners using the img-rounded class.
```HTML
<img src="/link/to/image" class="img-responsive img-rounded" />
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/roundedImage.jpg)

This demonstrates an image with rounded square corners and a border using the img-thumbnail class.
```HTML
<img src="/link/to/image" class="img-responsive img-thumbnail" />
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/thumbnailImage.jpg)

This demonstrates a circular image using the img-circle class.
```HTML
<img src="/link/to/image" class="img-responsive img-circle" />
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/circleImage.jpg)

## Aligning Images

### Centering Images
Avoid using ```<center>``` to center images on the page. Instead, use the "center-block" class.

```HTML
<img src="..." class="img-responsive center-block" alt="Descriptive alt text" />
```

### Floating Images Left
Use the "pull-left" or "pull-right" classes to float images left or right.
```HTML
<img src="..." class="img-responsive pull-left" alt="Descriptive alt text" />
```

### Floating Images Right

```HTML
<img src="..." class="img-responsive pull-right" alt="Descriptive alt text" />
```

### Clearing Floated Images
To clear a float, you can put a "clearfix" class on the parent element.

```HTML
<div class="clearfix"><img src="..." class="img-responsive pull-right" alt="Descriptive alt text" /></div>
```

## Images with Captions

Use the following code to add a formatted caption to your image:

```HTML
<figure class="thumbnail">
    <img alt="" class="img-responsive img-rounded" src="/src/for/your/image" />
    <figcaption class="caption">Your caption text here</figcaption>
</figure>
```

**Note:** the `img-rounded` class is optional. The code above will provide the following effect:

![Image of captioned image](/ccswbs/UoGd7-Training/blob/master/images/image-with-caption.png)

By default, the border expands to fill available width in the area where the image has been placed. If you don't want that much white space on either side, you can either use a larger image or apply the `pull-left` or `pull-right` class to `figure` like so:

`<figure class="thumbnail pull-right">`

...which will give you the following effect instead:

![Image of right-aligned captioned image](/ccswbs/UoGd7-Training/blob/master/images/aligned-image-with-caption.png)

## Creating a Responsive Image Grid

### 2 Column Responsive Image Grid
Use the following code to create one row of a 2 column grid. Repeat for as many rows as you need. Remember to replace each img element with a decorative image that relates to the associated text link.

```HTML
<div class="row">
   <div class="col-md-6 col-lg-6 col-xs-12 col-sm-6">
      <figure class="thumbnail">
         <img alt="" class="img-responsive center-block img-rounded" src="/src/for/your/image" />
         <figcaption class="caption"><a href="#">Name of Link 1</a></figcaption>
      </figure>
   </div>

   <div class="col-md-6 col-lg-6 col-xs-12 col-sm-6">
      <figure class="thumbnail">
         <img alt="" class="img-responsive center-block img-rounded" src="/src/for/your/image" />
         <figcaption class="caption"><a href="#">Name of Link 2</a></figcaption>
      </figure>
   </div>
</div>
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/imageGrid.jpg)

### 3 Column Responsive Image Grid
Use the following code to create one row of a 3 column grid. Repeat for as many rows as you need. Remember to replace each img element with a decorative image that relates to the associated text link.

```HTML
<div class="row">
   <div class="col-md-4 col-lg-4 col-xs-12 col-sm-4">
      <figure class="thumbnail">
         <img alt="" class="img-responsive center-block img-rounded" src="/src/for/your/image" />
         <figcaption class="caption"><a href="#">Name of Link 1</a></figcaption>
      </figure>
   </div>

   <div class="col-md-4 col-lg-4 col-xs-12 col-sm-4">
      <figure class="thumbnail">
         <img alt="" class="img-responsive center-block img-rounded" src="/src/for/your/image" />
         <figcaption class="caption"><a href="#">Name of Link 2</a></figcaption>
      </figure>
   </div>

   <div class="col-md-4 col-lg-4 col-xs-12 col-sm-4">
      <figure class="thumbnail">
         <img alt="" class="img-responsive center-block img-rounded" src="/src/for/your/image" />
         <figcaption class="caption"><a href="#">Name of Link 3</a></figcaption>
      </figure>
   </div>
</div>
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/imageGrid3.jpg)

# Icons
We are currently using the FontAwesome icon library. To use the icons, make sure to put a non-breaking space between the tags, otherwise ckeditor will remove the icon code when you edit it. For example:

![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/ghost.PNG)

```HTML
<i class="fas fa-ghost">&nbsp;</i>
```
Different icons may use a different set of classes (eg. "fab" for brand icons):

![image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/snapchat.png)

```HTML
<i class="fab fa-snapchat">&nbsp;</i>
```
See the official documentation at: https://fontawesome.com/how-to-use/on-the-web/referencing-icons/basic-use

The cheatsheet of all the available icons is at: https://fontawesome.com/cheatsheet


# Slideshows
Use the following code to create an inline paginated slideshow.

```HTML
<div class="carousel slide" data-interval="false" data-keyboard="true" data-wrap="false" id="carousel-name">

	<div class="carousel-table">
		<a class="glyphicon glyphicon-chevron-left" data-slide="prev" href="#carousel-name" role="button"><span class="sr-only">Previous slide</span></a>

		<ul class="carousel-indicators pagination">
			<li class="active"><a data-slide-to="0" data-target="#carousel-name" href="#">1</a></li>
			<li><a data-slide-to="1" data-target="#carousel-name" href="#">2</a></li>
			<li><a data-slide-to="2" data-target="#carousel-name" href="#">3</a></li>
		</ul>
		<a class="glyphicon glyphicon-chevron-right" data-slide="next" href="#carousel-name" role="button"><span class="sr-only">Next slide</span></a>
	</div>

	<div class="carousel-inner" role="listbox">
		<div class="item active"><img alt="Alt text for first image. " class="img-responsive img-rounded" src="...">
			<h2>Heading for the first slide</h2>
			<p>Text for the first slide</p>
		</div>

		<div class="item"><img alt="Alt text for second image." class="img-responsive img-rounded" src="...">
			<h2>Heading for the second slide</h2>
			<p>Text for the second slide</p>
		</div>

		<div class="item"><img alt="Alt text for third image." class="img-responsive img-rounded" src="...">
			<h2>Heading for the third slide</h2>
			<p>Text for the third slide</p>
		</div>
	</div>
</div>
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/slideshow.jpg)

# Templates

## Two Columns
This code snippet demonstrates the method you would use to create two columns.

```HTML
<div class="row">
	<div class="col-sm-4">
		<ul>
			<li>Column 1 List Item 1</li>
			<li>Column 1 List Item 2</li>
			<li>Column 1 List Item 3</li>
		</ul>
	</div>

	<div class="col-sm-4">
		<ul>
			<li>Column 2 List Item 1</li>
			<li>Column 2 List Item 2</li>
			<li>Column 2 List Item 3</li>
		</ul>
	</div>
</div>
```
![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/twoColumn.jpg)

## Listing Text Content with a Left-Aligned Image
This code snippet demonstrates the method you would use to create a listing of content with a left-aligned image with text.

```HTML
 <div class="media-listing-page">
  <article class="row media">
    <div class="col-md-4">
      <div class="media-thumbnail"><img alt="" class="img-responsive img-rounded" src="image link"></div>
    </div>

    <div class="col-md-8">
      <header class="media-header">
        <h2 class="media-heading">heading</h2>
      </header>
  
      <div class="media-summary">
        <p>paragraph text</p>
       </div>
     </div>
  </article>
 </div>
```

### Notes:
- Add more `<article class='row media'>` tags to add new content
- Only need a single "media-listing-page" tag around all article tags
- You may need to use "Full HTML" mode before entering this HTML code. Note that only site managers have access to this mode.

![Image of all bootstrap buttons](/ccswbs/UoGd7-Training/blob/master/images/leftAllignedImage.jpg)

## Headings that expand and collapse sections

Start with content that has a heading, e.g.

```HTML
<h2>Section Title</h2>

<p>Section text here</p>
<p>More text here</p>
```

To make the section collapsible, it needs to be wrapped in `div` tags like this:

```HTML
<div>
<p>Section text here</p>
<p>More text here</p>
</div>
```

After you've put the content in a div, give that div the class name `collapse` and a unique ID:

```HTML
<div class="collapse" id="uniqueID">
<p>Section text here</p>
<p>More text here</p>
</div>
```

Now turn your section title into a link with the following code:

```HTML
<h2><a href="#uniqueName" class="collapsed" data-toggle="collapse">Section Title</a></h2>
```

Note that `href` has to equal the unique ID of the div. This is so the link, when clicked, knows which div it's supposed to expand or collapse. So if you want multiple divs on the page that can be expanded or collapsed, each one must have a unique ID.

**Note:** If you want a section to be expanded by default when a page loads instead of hidden/collapsed, rewrite the link heading code as follows:

```HTML
<h2><a href="#uniqueName" data-toggle="collapse">Section title here</a></h2>
```

That is, remove the code `class=collapsed` (when you include `class=collapsed`, it makes the link show up with a "Plus" icon to indicate the content can be expanded. This "Plus" icon changes to a "Minus" when the content is expanded). You also need to change the section's `div` code from:

```HTML
<div class="collapse">
```
to:

```HTML
<div class="collapse in">
```

Complete working example:

```HTML
<h2><a href="#sec0" data-toggle="collapse">This section expanded by default</a></h2>
<div class="collapse in" id="sec0">
<p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. </p>
</div>

<h2><a href="#sec1" class="collapsed" data-toggle="collapse">Section One</a></h2>
<div class="collapse" id="sec1">
<p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. </p>
</div>

<h2><a href="#sec2" class="collapsed" data-toggle="collapse">Section Two</a></h2>
<div class="collapse" id="sec2">
<p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. </p>
</div>

<h2><a href="#sec3" class="collapsed" data-toggle="collapse">Section Three</a></h2>
<div class="collapse" id="sec3">
<p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. </p>
</div>
```

## Equal Height Boxes

![Image of equal height boxes](/ccswbs/UoGd7-Training/blob/master/images/image.png)

Code for the boxes is structured as follows:

```HTML
<div class="row row-flex row-flex-wrap">
    <div class="col-md-4">
        <div class="flex-col well">
            <ul class="flex-grow list-narrow">
                <li>Lorem ipsum</li>
                <li>Dolor sit amet</li>
                <li>Consectetur adipiscing</li>
                <li>Sed do eiusmod</li>
                <li>Tempor incididunt</li>
                <li>Labore et dolore</li>
            </ul>
            <p class="rtecenter"><a href="#" class="btn btn-info btn-sm">Learn more</a></p>
        </div>
    </div>
</div>
```

Code for the box container is:
```HTML
<div class="row row-flex row-flex-wrap"> ... </div>
```

Code for an individual box is:
```HTML
<div class="col-md-4">
    <div class="flex-col well">
        <ul class="flex-grow list-narrow">
            <li>Lorem ipsum</li>
            <li>Dolor sit amet</li>
            <li>Consectetur adipiscing</li>
            <li>Sed do eiusmod</li>
            <li>Tempor incididunt</li>
            <li>Labore et dolore</li>
        </ul>
        <p class="rtecenter"><a href="#" class="btn btn-info btn-sm">Learn more</a></p>
    </div>
</div>
```

The bootstrap class `col-md-4` means you'll have, if screen space permits, a maximum of 3 boxes in a row. The `flex-col` class ensures the button always appears under the list of items (as opposed to, say, floating right next to it). The `well` class is optional for getting the grey background and border effect.

The `flex-grow` class, applied to the list, pushes the button down to the bottom of the box (as opposed to right beneath the list). The `list-narrow` class is optional, meant for applying a smaller font size and shorter line heights (as opposed to how default body text looks).

## Tabbed Layouts

![Image of tabbed Profile](/ccswbs/UoGd7-Training/blob/master/images/gryphon-tabs.PNG)

These are useful for content-heavy Profile pages. Please note that all sections must be in the *Body* field in order for this to work.

First create a list:

```HTML
<ul>
	<li>Biography</li>
	<li>Research</li>
	<li>Publications</li>
	<li>Awards</li>
</ul>
```

Then turn the list items into anchor links:

```HTML
<ul>
	<li><a href="#bio">Biography</a></li>
	<li><a href="#research">Research</a></li>
	<li><a href="#pub">Publications</a></li>
	<li><a href="#awards">Awards</a></li>
</ul>
```

Now add the classes and other code to turn the list into navigation tabs:

```HTML
<ul class="nav nav-tabs">
	<li class="active"><a data-toggle="tab" href="#bio">Biography</a></li>
	<li><a data-toggle="tab" href="#research">Research</a></li>
	<li><a data-toggle="tab" href="#pub">Publications</a></li>
	<li><a data-toggle="tab" href="#awards">Awards</a></li>
</ul>
```

**Note:** `class="active"` is what you add to the first tab (i.e. the tab that should be active and displayed upon page load). 

For the tabbed content, you need the following structure:

```HTML
<div class="tab-content">
    <div class="tab-pane" id="tab1">
    <div class="tab-pane" id="tab2">
</div>
```

That is, one wrapper div to hold all the tabs, and then inner divs to hold the content for each tab. For the navigation menu above, we'd use the following (please note how div IDs match the anchor links):

```HTML
<div class="tab-content">
    <div class="tab-pane fade in active" id="bio">
        <h3>Biography</h3>
        <p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
        <p>At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.</p>
    </div>
    <div class="tab-pane fade" id="research">
        <h3>Research</h3>
        <p>Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. </p>
    </div>
    <div class="tab-pane fade" id="pub">
        <h3>Publications</h3>
        <ol>
            <li>Lorem</li>
            <li>Ipsum</li>
            <li>Dolor</li>
        </ol>
    </div>
    <div class="tab-pane fade" id="awards">
        <h3>Awards</h3>
        <ul>
            <li>Sit</li>
            <li>Amet</li>
        </ul>
    </div>
</div>
```