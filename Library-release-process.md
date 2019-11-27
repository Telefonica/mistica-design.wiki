## Recordemos

Master = Producción  
Release-X.X.X = Versión en desarrollo  

# Nueva branch release
Cada vez que vayamos a hacer una release, sea un hotfix o sea de una nuevo componente a integrar tendremos que crear en Kactus una nueva rama que se llame `release-1.20.5` (siendo los números la versión a la que corresponda esa rama.

Ésta será la rama dónde se trabajarán los nuevos cambios a _relesear_

Justo después, una vez creada, modifica el archivo readme.md que hay en la raiz de la carpeta de Kactus (con tu editor de código favorito) y simplemente tienes que cambiar en la `línea 17` el número de versión que hay, por el de tu nueva versión.

# Release con Kactus
## 1. Colocate en la branch que quieres _relesear_
## 2. Asegurarte que está todo correcto para hacer la release
* Que al abrir un archivo que ya usa Mística, siguen los componentes enlazados a esta nueva release.  
* Que se han solucionado correctamente los cambios que vas a implementar (en caso de hotfix)  
* Que al haber cambiado de branch los sketch se han generado bien y no se han mezclado sketches de una branch y otra. (para esto, siempre es bueno asegurarte y darle a regenerate sketch file)  

## 3. Hacer pull request
Cuando ya está todo correcto, simplemente tendremos que hacer una pull request de la branch a relesear >a  master. Así la master será la de producción.

Para hacer la pull request sitúate en la branch que quieres hacer pull request y luego `Branch > Create Pull Request` en Kactus. Esto te llevará a la web de Github y tendrás que asegurarte de que haces la pull request a la rama indicada. 

Una vez hecha la pull request, ya podríamos exportar los archivos para pasarlos a Dropbox.

## 4. Pasar los archivos a Dropbox
En dropbox están los archivos que se instalan los diseñadores a la hora de usar Mística.

¿Por qué están en Dropbox? Básicamente necesitamos que los archivos estén alojados en algún sitio y nos permita un enlace de descarga directa, sin problemas de seguridad.

Colocados en la branch que queremos releasear, y comprobado que todo esté correcto, nos vamos a la carpeta de Kactus en el Finder.

En esta carpeta encontraremos los archivos de sketch con carpetas que se llaman igual que cada archivo.

**PARA.**

Quédate aquí, pero abre otra ventana del finder y te vas a Dropbox, haz una **copia** _(importante lo de copiar! nunca cortar)_ de los archivos actuales de la librería `Dropbox > Design Core > System > Libraries` y los pegas dentro de Old versions, creando una carpeta correspondiente a la versión. En dropbox no hacemos copia de absolutamente todas las versiones, sino de la versión más reciente de cada Minor version. Así tendremos un backup por versiones y no habrá peligro.

Una vez hecha la copia, volvemos a la otra ventana de Finder y copiamos los archivos de sketch de Kactus a su correspondiente ruta en dropbox. Nos preguntará si queremos reemplazar los archivos existentes, dile que SI. (haciendo la copia anterior no pasa nada)

Una vez copiado todas las librerías y reemplazadas, si nos fijamos en el tamaño de las librerías resulta que pesan muchísimo, y esto es culpa de Kactus, que hace que duplique incluso triplique el peso de una librería, pero tiene muy fácil solución.

Simplemente abre todas las librerías de dropbox (las que acabas de reemplazar) y haz alguna acción en el documento (por ejemplo, crear un rectángulo y borrarlo) y guarda. Esto ya hará que el peso del archivo se reduzca muchísimo! Es importante para que la gente no tenga librerías mega pesadas en sus ordenadores.

## 5. Mandar la release a los equipos externos

Ahora falta hacer que a las diseñadores y diseñadores les llegue la nueva release. Para esto, en la ruta `Dropbox > Design Core > System > Libraries > RSS` encontrarás 1 archivo .xml por cada librería.

Selecciona todos y ábrelo con tu editor de código favorito.

En estos archivos tendrás que cambiar el día y el mes en la `línea 14` y la versión en la `linea 15` en cada uno de los archivos. La versión, la que toque según Kactus.

Guarda cada archivo.

## 6. Changelog
[En este paper de Dropbox](https://paper.dropbox.com/doc/Changelog-Mistica-Design-System-il1pWXaGur0Nm88P831X2), copia el primer changelog que hay y lo pegas abajo, en el listado de changelog anteriores. Cambia la versión del primer changelog y añade las cosas que han cambiado.

Para saber qué cosas han cambiando, puedes ir a los commits de la branch que has releaseado y verás que cada commit explica que ha pasado, no hace falta que pongas cada commits sino los más importantes.

Por último, escribe en #designsystem del Slack de Novum y del Slack de Telefonica un pequeño texto con el enlace de dropbox. (para generar el enlace, en el documento arriba hay una cadenita que te lo genera)


Listo! Ya habrías hecho una release.





