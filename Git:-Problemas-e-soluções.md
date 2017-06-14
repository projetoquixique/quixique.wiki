### Ao fazer pull request pelo site, é necessário atualizar o respositório local, usando o seguinte comando:

    $ git branch --set-upstream-to=origin/<branch-remota> <branch-local>

    $ git pull

### Se desejar remover todas as alterações e commits locais, recupere o histórico mais recente da branch desejada no servidor e aponte para sua branch

    $ git fetch origin

    $ git reset --hard origin/<branch-local>

### Ao fazer push se obtiver o erro: fatal: The remote end hung up unexpectedly executar o comando

    $ git config http.postBuffer 524288000

    $ git push origin <branch remota>

