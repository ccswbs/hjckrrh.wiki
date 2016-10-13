# Button Styles
This code snippet demonstrates the classes you would use to style a button or a link so that it looks like a button. You can control the colour and size of the button.

## When to use a button vs a link
If clicking the button causes the user to go to a different page, use a link. 
<pre>
&lt;a href="#" class="btn btn-default&gt;Link styled as a button&lt;/a&gt;
</pre>
If clicking the button triggers a change on the page (but does not go to a different page), use a button.
<pre>
&lt;button class="btn btn-default&gt;Button that causes a change on the current page&lt;/button&gt;
</pre>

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

## Button Sizes

<pre style="line-height: 20.8px;">
&lt;!-- Large button: This can be done with any of the aforementioned colours  --&gt;
&lt;a href="#" class="btn btn-default btn-lg"&gt;Large&lt;/a&gt;
</pre>

<pre style="line-height: 20.8px;">
&lt;!-- Small button: This can be done with any of the aforementioned colours --&gt;
&lt;a href="#" class="btn btn-default btn-sm"&gt;Small&lt;/a&gt;</pre>

## Examples

This example demonstrates the different button colours &amp; sizes that are available.

[IMAGEINSERT - insert image of button styles]