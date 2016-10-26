### Como arreglar .project

Si se te rompe el proyecto porque te falta .project .classpath o .settings/.

1) Borra el projecto    
2) Clonalo del repo.    
3) Ejecuta las siguientes lineas:    
    git checkout 2e169748b1c03a53eff809025eb4b3278199821e .settings/*    
    git checkout 2e169748b1c03a53eff809025eb4b3278199821e .classpath    
    git checkout 2e169748b1c03a53eff809025eb4b3278199821e .project    
    git rm -r --cached .classpath    
    git rm -r --cached .settings    
    git rm -r --cached .project    

4) Ejecuta mvn eclipse:eclipse    
5) Importa el proyecto en eclipse    
6) Click derecho en el proyecto, configure, configure as maven project    
7) Click derecho en el proyecto, java build path, library add JARs, agrega las JARs que se encuentra en WEBContent/WEB-INF/lib    
8) Revisar que en java build path, project no figure nada    
9) Revisar que utilice java 1.8 en java compiler    
10) Revisar que en project facets este seleccionado javaServer Faces    
11) En Server seleccionar tu instancia de Tomcat    