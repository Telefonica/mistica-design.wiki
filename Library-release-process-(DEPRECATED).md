## Recordemos

production = Producción (lo que actualmente usan los diseñadores / diseñadoras)  
develop = versión en desarrollo con cambios que saldrán en la próxima release

# Nueva branch release
Cada vez que vayamos a hacer una release, sea un hotfix o sea de una nuevo componente a integrar tendremos que crear en Kactus una nueva rama que se llame `name-description` por ejemplo `iceballos-hotfix-changeSuccessColor`

Ésta será la rama dónde se trabajarán los nuevos cambios a _relesear_

# Release con Kactus
## 1. Colocate en la branch que quieres integrar en production
## 2. Asegurarte que está todo correcto para hacer la release
* Que se han solucionado correctamente los cambios que vas a implementar (en caso de hotfix)  
* Que al haber cambiado de branch los sketch se han generado bien y no se han mezclado sketches de una branch y otra. (para esto, siempre es bueno asegurarte y darle a regenerate sketch file)  

## 3. Hacer pull request
Cuando ya está todo correcto, simplemente tendremos que hacer una pull request de la branch a relesear > a production (o develop si no se pretende hacer un hotfix).

Para hacer la pull request sitúate en la branch que quieres hacer pull request y luego `Branch > Create Pull Request` en Kactus. Esto te llevará a la web de Github y tendrás que asegurarte de que haces la pull request a la rama indicada. (production o develop)

Una vez hecha la pull request está automatizado para que los cambios lleguen a dropbox, esto tarda menos de 5 minutos.

## 5. Mandar la release a los equipos externos (este paso solo lo podrá hacer gente con acceso a Dropbox de Mística)

Ahora falta hacer que a los diseñadores les llegue la nueva release. Para esto, en la ruta `Dropbox > Design Core > System > Libraries > RSS` encontrarás 1 archivo .xml por cada librería.

Selecciona todos y ábrelo con tu editor de código favorito.

En estos archivos tendrás que cambiar el día y el mes en la `línea 14` y la versión en la `linea 15` en cada uno de los archivos. La versión, la que toque según el tipo de release. (mira como funciona el [semantic versioning](https://semver.org/lang/es/))

Guarda cada archivo.

## 6. Changelog
[En este paper de Dropbox](https://paper.dropbox.com/doc/Changelog-Mistica-Design-System-il1pWXaGur0Nm88P831X2), copia el primer changelog que hay y lo pegas abajo, en el listado de changelog anteriores. Cambia la versión del primer changelog y añade las cosas que han cambiado.

Para saber qué cosas han cambiando, puedes ir a los commits de la branch que has releaseado y verás que cada commit explica que ha pasado, no hace falta que pongas cada commits sino los más importantes.

Por último, escribe en #designsystem del Slack de Novum y del Slack de Telefonica un pequeño texto con el enlace de dropbox. (para generar el enlace, en el documento arriba hay una cadenita que te lo genera)


Listo! Ya habrías hecho una release.





