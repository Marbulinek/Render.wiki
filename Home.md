# Render
Spravili ste si (X)HTML šablónu Vašej webovej stránky a potrebujete vygenerovať rýchlo menu?
Trieda Render sa o to automaticky postará.. Dokonca, okrem generovania menu sa Vám postará o vytvorenie navigácie..

## Implementation
index.php - main page

Prvý krok - vytvorenie inštancie triedy Render
```php
<?php
include_once "Render.php";
$Render = new Render();
?>
```

## Voliteľné nastavenie


```php
<?php

//definuje sa baza v url adrese, ktorá bude prenášať jednotlivé stránky
$Render->nastavBazu("page"); 

//priečinok na disku, v ktorom sú uložené stránky potrebné na načítavanie
$Render->nastavPriecinokStranok("stranky"); 

//stránka definovaná ako chybná, musí byť tiež umiestnená medzi ostatnými stránkami
$Render->nastavStrankuChyby("chyba"); 
 

//vygenerujem linky stranky
$Render->vytvorLink("O jídelně");
$Render->vytvorLink("Provozní řád");
$Render->vytvorLink("Ceník stravování");
$Render->vytvorLink("Jídelníček");
$Render->vytvorLink("Kontakt");
  
//vygenerujem navigator  A)
$Render->renderNavigator();
  
//ALEBO PRE PODPORU .HTACCESS (napr. 'http://example.eu/o-nas') B) 
$Render->renderSEONavigator();
  
//vygenerujem menu
$Render->renderMenu();

?>
```