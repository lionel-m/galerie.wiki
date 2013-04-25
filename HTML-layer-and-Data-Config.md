Avec Galleria, vous pouvez associer du contenu HTML à chacune de vos images.

Vous avez le choix entre deux options :

## HTML layer
Cette option vous permet d'ajouter du contenu HTML au-dessus de chaque image mais vous ne pouvez pas définir sa position dans la structure de votre diaporama.

Éditez ou créez une image et ajouter votre code HTML dans la zone de texte de l'option _HTML Layer_.

## Data config
Cette option vous permet également d'ajouter du contenu HTML et vous pouvez définir sa position dans la structure de votre diaporama.

[Exemple 1](http://jsfiddle.net/lionel/ZgEwP/) : _Le paragraphe en-dessous de chaque image est intégré en tant que description._

[Exemple 2](http://jsfiddle.net/lionel/ZgEwP/3/) : _Le paragraphe en-dessous de chaque image est ajouté au-dessus de l'image._

### With Contao

**Étape 1** :  
Dans les paramètres de votre galerie, ajoutez le code ci-dessous dans la zone de texte `Data config` :

```{.php}
dataConfig: function(img) {
    return {
        layer: $(img).next('p').html()
    }
}
```

**Étape 2** :  
Modifiez le modèle `ce_galerie.html5` et ajoutez `$pictures['dataConfig']` à la ligne 28 :

```HTML
echo '<a href="'.$pictures['imageSRC'].'"><img src="'.$pictures['thumbnailSRC'].'" alt="'.$pictures['alt'].'" ' . ($pictures['alt'] ? 'data-description="'.$pictures['alt'].'" ' : '') . ($pictures['title'] ? 'data-title="'.$pictures['title'].'" ' : '') . ($pictures['imageUrl'] ? 'data-link="'.$pictures['imageUrl'].'" ' : '') . ($pictures['imageFullscreenSRC'] ? ' data-big="'.$pictures['imageFullscreenSRC'].'" ' : '') . ($pictures['layer'] ? 'data-layer="'.$pictures['layer'].'" ' : '') . '/>'.$pictures['dataConfig'].'</a>' . "\n";
```
Évidemment, la position de la variable dans la structure concorde avec vos instructions `$(img).next('p').html()`.

**Étape 3** :  
Ajoutez le code HTML que vous aimeriez voir apparaître dans votre diaporama. Éditez ou créez une image et dans la zone de texte de l'option _HTML with dataConfig_, ajoutez votre code :

```HTML
<p>A beautiful <strong>landscape</strong></p>
```
