## APK Sprint 3
En en el siguiente enlace encuentra el APK de la tercera iteración de la aplicación vinilos comprimido en formato ZIP:
[app-vinilos-sprint3.apk.zip](https://github.com/hvaron83/MISW-4203-Moviles-EquipoDinamita/files/7658017/app-vinilos-sprint3.apk.zip)
## Demo app
[Ver videos demostración](https://uniandes.sharepoint.com/:f:/s/Equipo-IngdeSoftwareparalaNube/EgvRGxKWdOpOu7FSAuOvr8EBq0Aj0d812VvrkS-gPqKsfA?e=qim6z3)

## Diseño arquitectónico
En el presente documento se establece la estrategia de arquitectura para el desarrollo de la aplicación vinilos Mobile. Para ver el documento completo haga clic en el siguiente [enlace](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/ER6nOYreEb9GmtCvgDJC0J4BPF_4l7DdcXpnhAm8woHaIA?e=YfhQuz)

## Demostración de la aplicación
A continuación presentamos el video de la demostración de la aplicación en algunos dispositivos móviles

## Estrategia de pruebas
Por medio de pruebas de interfaz gráfica se busca detectar defectos, tanto a nivel funcional como de interfaz de usuario; en la aplicación Vinilos Mobile versión v1.1.0. 
[Documento estrategia de pruebas](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/Eb8ywoGcFy5AgZ-TVrH8f9IBSXuwf3eclDrDzh9kN3pXOQ?e=9hwWaf)

### Inventario de pruebas
Para ver el detalle del inventario de cada tipo de pruebas puede visualizarlo en los siguientes enlaces:

[Inventario pruebas manuales](https://uniandes.sharepoint.com/:x:/s/Equipo-IngdeSoftwareparalaNube/Eez1OrlTzYhOubFo8VK3IckB8ikE--wP0JVS89m4T0mMCg?e=7GIAyJ)

[Inventario pruebas E2E](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/Eb2s_Q5MzXNNgY7tDbzdS7wBf7XADiEWaNMvk4NmHwqO_Q?e=CWxKZi)

## Estrategia de pruebas accesibilidad
Para las pruebas de accesibilidad los escenarios que se definieron son los siguientes:

- Navegar por todas las pantallas grabando con la aplicación Test accesibilidad para encontrar posibles issues.
- Navegar por todas las pantallas haciendo uso del Talkback de Android y documentando el proceso.

## Resultados de las pruebas

### Pruebas de reconocimiento

* Pruebas aleatorias
Se ejecutan este tipo de pruebas para interactuar con interfaz grafica de la aplicación mediante eventos aleatorios que permitan explorar diferentes escenarios a los contemplados en la otras pruebas.

La ejecución de las pruebas aleatorias se realizo con la siguiente parametrización: .\adb shell monkey -p com.uniandes.vinilo -v 3000 -pct-appswitch

| ID | Descripción| Url |
| -- | -- | -- |
| EM1 |:Sending Flip keyboardOpen=false Got IOException performing flipjava.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied) | [Issue github](https://github.com/hvaron83/MISW-4203-Moviles-EquipoDinamita/issues/122 ) |
| EM2 |:Sending Flip keyboardOpen=true Got IOException performing flipjava.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied)  | [Issue github](https://github.com/hvaron83/MISW-4203-Moviles-EquipoDinamita/issues/123 ) |

Se encontraron dos errores para los cuales se crea su respectivo issue en GitHub. Puede consultar [documento](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/EfGa_EHrbLxOmF-o8DcUbawB0GHHXYl3TMWr3FaTXrtLdg?e=ZkumgL) y el [log](https://uniandes.sharepoint.com/:u:/s/Equipo-IngdeSoftwareparalaNube/EdIqXBPsXXNNlj9MDNuQljsBzbWkBLaps8NGhHYp4h9GKw?e=FCa2vy) completo haciendo click en el enlace respectivo.


* Pruebas sistemáticas
[Evidencia firebase](https://uniandes.sharepoint.com/:u:/s/Equipo-IngdeSoftwareparalaNube/ESe0kQi2fsFBgM8zMR3V9OkB2HCIsheqg5OfIwXyTGtFRQ?e=BEhIre)

### Pruebas de desempeño
* Reporte code analizer
* [Resultado final perfilamiento sprint3 aplicacion vinilos](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/EcdTd6z8qfJJtgsaR1HZEeYBWUuaNsOYpYvj5NyjVrr1Gg?e=L9a6xv)

### Pruebas de accesibilidad
[Para ver el reporte detallado puede visualizarlo en el siguiente enlace](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/EYMU4efilD9CnE1EnHti-rEBUW8O1Fr37cL-tMx4UZKEhA?e=u0SMgc)

### Pruebas E2E
Se ejecutan pruebas E2E con espresso en dispositivo PIXEL 3 XL API 28 conversión de Android donde se cubren las historias de usuario desde la HU01 hasta la HU08. [Para ver el reporte detallado puede visualizarlo en el siguiente enlace](
https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/EVh1y60quA9Hp4kdbMhCF8kBsqsmHW4Vk5t0RODdv8Lh2w?e=4Fxk62)

## Optimizaciones de desempeño
En esta sección se relacionan las acciones aplicadas para favorecer el desempeño de la aplicación, para consultar el documento completo haga clic [aquí.](https://uniandes.sharepoint.com/:w:/s/Equipo-IngdeSoftwareparalaNube/EdeD6whG799DrhtqOq9oZZkB1a7Y1eZqcb9_QsHxOoeuCw?e=EWply0)

El siguiente fragmento de código corresponde al llamado de los servicios del API de álbumes al cual se le pueden realizar varias optmizaciones:

![MicroOptimizacion redundancia objetos](https://user-images.githubusercontent.com/78881056/144733144-cea32e67-3155-4cfa-92e9-0cb1ad914135.png)

En primer lugar, la variable “item” esta dentro de la iteración del for lo que redunda en la creación de objetos en memoria que pueden impactar el rendimiento y aún mas cuando la lista de objetos recuperados es de cientos. Otro inconveniente detectado es la asignación de datos en la clase Album que no son usados desde la pantalla. Para recordar en nuestra pantalla solo ocupamos mostrar el cover y la descripción, puesto que el detalle del álbum se vuelve a consultar desde la API una vez se ingresa al detalle. 