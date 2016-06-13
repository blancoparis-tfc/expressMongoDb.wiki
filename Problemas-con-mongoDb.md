#Al iniciar la shell no sale un error **transparent_hugepage**

El aviso, es que mongodb, se lleva mal con el sistema de gestion de paginas grandes (THP) de linus.

##Error

Al abrir la consola nos sale el siguiente error:
```
Server has startup warnings: 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-06-13T16:25:43.547+0200 I CONTROL  [initandlisten] 

```
## Solución:

Esta solución la hemos aplicado en un ubuntu 15, y la documentación oficial de mongodb.

##Referencias:

En la documentación oficial nos dan la siguiente solución (https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/#transparent-huge-pages-thp-settings).