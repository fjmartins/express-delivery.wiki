Galera, para não haver problemas no desenvolvimento do projeto com as branches vamos fazer da seguinte forma:

* Primeiramente clone o projeto.
* Antes de começar a codar rode

```
git pull origin master
```

* Faça suas alterações e as adicione na Staging Area

```
git add .
```

* Faça seus commits:

```
git commit -m 'mensagem que remete às suas alterações'
```

* Coloque suas alterações no HEAD:

```
git pull -r
```

* Envie seus commits:

```
git push origin master
```

*OBS.: Sempre antes de qualquer comando git rode o 
```
git status
```
para visualizar a situação do repositório.

Qualquer dúvida só é perguntar ... ;)
