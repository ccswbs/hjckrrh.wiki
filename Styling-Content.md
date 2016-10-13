# Table of Contents

1. Buttons
2. Columns
3. Images


# Buttons
The following code snippets demonstrate the style classes you would use to style a button or a link so that it looks like a button. You can control the colour and size of each button.

### When to use a button vs a link
If clicking the button causes the user to go to a different page, use a link. 
<pre>
&lt;a href="#" class="btn btn-default&gt;Link styled as a button&lt;/a&gt;
</pre>
If clicking the button triggers a change on the page (but does not go to a different page), use a button.
<pre>
&lt;button class="btn btn-default&gt;Button that causes a change on the current page&lt;/button&gt;
</pre>

### Colours
<pre>
&lt;!-- Standard button style --&gt;
&lt;a href="#" class="btn btn-default"&gt;Default&lt;/a&gt;

&lt;!-- Provides extra visual weight and identifies the primary action in a set of buttons --&gt;
&lt;a href="#" class="btn btn-primary"&gt;Primary&lt;/a&gt;

&lt;!-- Indicates a successful or positive action --&gt;
&lt;a href="#" class="btn btn-success"&gt;Success&lt;/a&gt;

&lt;!-- Contextual button for informational alert messages --&gt;
&lt;a href="#"class="btn btn-info"&gt;Info&lt;/a&gt;

&lt;!-- Indicates caution should be taken with this action --&gt;
&lt;a href="#" class="btn btn-warning"&gt;Warning&lt;/a&gt;

&lt;!-- Indicates a dangerous or potentially negative action --&gt;
&lt;a href="#" class="btn btn-danger"&gt;Danger&lt;/a&gt;
</pre>

### Sizes

<pre>
&lt;!-- Large button: This can be done with any of the aforementioned colours  --&gt;
&lt;a href="#" class="btn btn-default btn-lg"&gt;Large&lt;/a&gt;
</pre>

<pre>
&lt;!-- Small button: This can be done with any of the aforementioned colours --&gt;
&lt;a href="#" class="btn btn-default btn-sm"&gt;Small&lt;/a&gt;</pre>

<pre>
&lt;!-- Full-width buttons: This can be done with any of the aforementioned colours --&gt;
&lt;a href="#" class="btn btn-default btn-lg btn-block"&gt;Full-width button&lt;/a&gt;</pre>

### Colour and Size Examples

The following image demonstrates the different button colours &amp; sizes that are available.

>[IMAGEINSERT - insert image of button styles]

## Expanding and Collapsing Buttons

#Columns

This code snippet demonstrates the method you would use to create two columns.

```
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


# Images

### Corners
### Aligning Images
### Creating a Responsive Image Grid