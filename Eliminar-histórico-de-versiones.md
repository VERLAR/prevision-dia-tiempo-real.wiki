En esta wiki se explicará brevemente cómo eliminar el histórico de versiones guardados mediante `git`. Se ha aplicado en este repositorio para poder liberarlo y no mostrar todo el histórico previo de versiones.

El proceso que se ha seguido se ha copiado de la siguiente url:

[https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github](https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github)

**NOTA IMPORTANTE:** este proceso borrará todo el histórico `git` y no se podrá recuperar.

## Pasos a seguir

Deleting the .git folder may cause problems in your git repository. If you want to delete all your commit history but keep the code in its current state, it is very safe to do it as in the following:

 1. Checkout

 `git checkout --orphan latest_branch`

 2. Add all the files

 `git add -A`

 3. Commit the changes

 `git commit -am "commit message"`

 4. Delete the branch

 `git branch -D master`

 5. Rename the current branch to master

 `git branch -m master`

 6. Finally, force update your repository

 `git push -f origin master`

