# Recordemos

Master = Producción  
Release-X.X.X = Versión en desarrollo  

Una vez ya sabes cuándo va a salir la nueva versión, es decir, cuando se va a sustituir la master por la nueva versión, los pasos que tienes que seguir son los siguientes.

1. Colocate en la branch que quieres _relesear_
2. Asegurarte que está todo correcto para hacer la release
— Que al abrir un archivo que ya usa Mística, siguen los componentes enlazados a esta nueva release.
— Que se han solucionado correctamente los cambios que vas a implementar (en caso de hotfix)
— Que al haber cambiado de branch los sketch se han generado bien y no se han mezclado sketches de una branch y otra. (para esto, siempre es bueno asegurarte y darle a regenerate sketch file)

3. Hacer pull request
Cuando ya está todo correcto, simplemente tendremos que hacer una pull request de la branch a relesear >a  master. Así la master será la de producción.

Una pull request necesita de aprobación de @yayo

Una vez hecha la pull request, ya podríamos exportar los archivos para pasarlos a Dropbox.

4. Pasar los archivos a Dropbox
En dropbox están los archivos que se instalan los diseñadores a la hora de usar Mística.

¿Por qué están en Dropbox? Básicamente necesitamos que los archivos estén alojados en algún sitio y nos permita un enlace de descarga directa, sin problemas de seguridad.

Colocados en la branch que queremos releasear, y comprobado que todo esté correcto, nos vamos a la carpeta de Kactus en el Finder.

En esta carpeta encontraremos los archivos de sketch con carpetas que se llaman igual que cada archivo.

PARA.

Quédate aquí, pero abre otra ventana del finder y te vas a Dropbox, haz una copia de los archivos actuales de la librería `Dropbox > Design Core > System > Libraries` y los pegas dentro de Old versions, creando una carpeta correspondiente a la versión. En dropbox no hacemos copia de absolutamente todas las versiones, sino de la versión más reciente de cada Minor version.




