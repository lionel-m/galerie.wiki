## HTML layer
This option allows you to add HTML content above each image.

1. Edit or create an image.
2. Add your HTML code in the text area of the "_html Layer_" option.

## Data config
This option also allows you to add HTML content and you can set its position in the HTML structure of your slideshow.

[Example 1](http://jsfiddle.net/lionel/ZgEwP/) : _Each paragraph is included as a description._

[Example 2](http://jsfiddle.net/lionel/ZgEwP/3/) : _Each paragraph is added on top of the image._

### With Contao

**Step 1** :  
In the settings of your gallery, add the code below into the text area `Data config` :

```{.php}
dataConfig: function(img) {
    return {
        layer: $(img).next('p').html()
    }
}
```

**Step 2** :  
Edit the template `ce_galerie.html5` and add `$pictures['dataConfig']` on line 28 :

```HTML
echo '<a href="'.$pictures['imageSRC'].'"><img src="'.$pictures['thumbnailSRC'].'" alt="'.$pictures['alt'].'" ' . ($pictures['alt'] ? 'data-description="'.$pictures['alt'].'" ' : '') . ($pictures['title'] ? 'data-title="'.$pictures['title'].'" ' : '') . ($pictures['imageUrl'] ? 'data-link="'.$pictures['imageUrl'].'" ' : '') . ($pictures['imageFullscreenSRC'] ? ' data-big="'.$pictures['imageFullscreenSRC'].'" ' : '') . ($pictures['layer'] ? 'data-layer="'.$pictures['layer'].'" ' : '') . '/>'.$pictures['dataConfig'].'</a>' . "\n";
```
The position of the variable in the HTML structure must match with your instruction in JavaScript `$(img).next('p').html()`.


**Step 3** :

1. Edit or create an image.
2. Add your HTML code in the text area of the "_HTML with dataConfig_" option.


For example :

```HTML
<p>A beautiful <strong>landscape</strong></p>
```