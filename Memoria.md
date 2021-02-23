# Introducción a git   

Copiamos la plantilla de curso a partir de https://jj.github.io/curso-tdd/temas/git

Además está basado en el curso de desarrollo ágil: 
https://jj.github.io/curso-tdd/

Clonamos el repo. 

Creamos ramo propia `git branch NOMBRE-RAMA-NUEVA`  
Cambiamos a esa rama `git checkout NOMBRE-DE-ESA-RAMA`

Para actualizar recomienda `git pull --rebase`

Subimos de manera usual. 

Desde la página de github del repo pedimos pull request desde la web y fin. 


Para tagger, se crea una rama ligera: 

`git tag -a v0.0.1 -m "First release"`

Recordar subir con 
Los tags se hacen con `git tag`, y para hacer push de los mismos se tendrá que hacer, adicionalmente al normal, `git push --tags`


