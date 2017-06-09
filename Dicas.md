### Visualizar projeto em outros dispositivos enquanto implementa
Para isso, basta servir o projeto com a flag --host 0.0.0.0 (substitua os zeros pelo endereço IP do seu computador). Os outros dispositivos devem estar conectados à mesma rede. A partir daí, basta acessar no dispositivo o IP e a porta onde o servidor está rodando. 

Exemplo:

(no computador, ao servir) ng serve --host 192.168.0.4

(no outro dispositivo, acessar) 192.168.0.4:4200 

### Ao fazer pull request pelo site, é necessário atualizar o respositório local, usando o seguinte comando:
$ git branch --set-upstream-to=origin/<branch-remota> <branch-local>
$ git pull 
