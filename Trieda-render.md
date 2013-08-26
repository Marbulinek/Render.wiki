# Render
Spravili ste si (X)HTML šablónu Vašej webovej stránky a potrebujete vygenerovať rýchlo menu?
Trieda Render sa o to automaticky postará.. Dokonca, okrem generovania menu sa Vám postará o vytvorenie navigácie..

## Implementácia
index.php - hlavná stránka

Inicializujem triedu Render.php
`include_once "Render.php";`
`$Render = new Render();`
  
Inicializacia dodatočných nastavení
  `$Render->nastavBazu("page");`  //definuje sa baza v url adrese, ktorá bude prenášať jednotlivé stránky

  `$Render->nastavPriecinokStranok("stranky");`  //priečinok na disku, v ktorom sú uložené stránky potrebné na načítavanie

  `$Render->nastavStrankuChyby("chyba");` //stránka definovaná ako chybná, musí byť tiež umiestnená medzi ostatnými stránkami
  
  //vygenerujem linky stranky
  `$Render->vytvorLink("O jídelně");`
  `$Render->vytvorLink("Provozní řád");`
  `$Render->vytvorLink("Ceník stravování");`
  `$Render->vytvorLink("Jídelníček");`
  `$Render->vytvorLink("Kontakt");`
  
  //vygenerujem navigator  A)
  `$Render->renderNavigator();`
  
  //ALEBO PRE PODPORU .HTACCESS (napr. 'http://example.eu/o-nas') B) 
  `$Render->renderSEONavigator();`
  
  //vygenerujem menu
  `$Render->renderMenu();`
  
  //uistite sa, ze mate vytvoreny priecinok stranky a vnom subory (napr. chyba.php, domov.php, atd...)