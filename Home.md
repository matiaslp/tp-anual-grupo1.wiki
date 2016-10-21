Si se te rompe el proyecto porque te falta .project .classpath o .settings/ ejecuta las siguinetes lineas:

git checkout 2e169748b1c03a53eff809025eb4b3278199821e .settings/*


git checkout 2e169748b1c03a53eff809025eb4b3278199821e .classpath


git checkout 2e169748b1c03a53eff809025eb4b3278199821e .project


git rm -r --cached .classpath


git rm -r --cached .settings


git rm -r --cached .project


