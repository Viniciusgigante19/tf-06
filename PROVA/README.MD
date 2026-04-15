[AVALIACAO CLOUD] - VINICIUS GIGANTE DE OLIVEIRA - 6324558

Respostas questoes teoricas

## 1 questao
A diferenca entre uma VM e um conteiner docker e que o conteiner compartilha do kernel
do SO do host enquanto a VM utiliza kernel proprio.
O Docker funciona com imagens em camadas tipo uma pilha, só que essas camadas são read-only. 
se acontecer alguma mudança, não mexe nas camadas antigas, ele usa COW, ou seja, so cria uma nova camada quando precisa escrever algo.
quando você dá um docker rm, essa writable layer e apagada junto com o container, por isso ele é considerado efêmero 
se você não colocou em volume, perdeu tudo que foi alterado ali dentro.

## 2 questao

A diferenca principal e que a rede bridge customizada possui um DNS 
para resolucao de nomes/IPs dos servicos, enquanto a bridge por padrao 
nao a possui.
A rede padrao e mais fragil, pois ela nao gerencia bem os servicos e se eles usam IP fixo
quando um muda a conexao pode quebrar. Por isso a bridge customizada ajuda mais na escalabilidade.

## 3 questao

Os volumes nomeados sao isolados e gerenciados pelo Docker, ficarao disponiveis para o container
mas nao dependem de um caminho especifico do host. O bind mount possui um caminho do host
apontado para dentro do docker.
A vantagem do volume nomeado e que ele persiste os dados mesmo se o container for removido
além de ficar mais organizado e menos dependente do host.


# Secao 2 Praticas


### INICIAR SERVICOS EM SEGUNDO PLANO
```sh
docker compose up -d --build
```

se o modelo do docker for antigo:

```sh
docker-compose up -d --build
```

### LOGS EM TEMPO REAL
```sh
docker compose logs -f
```

### CONTEINERES ATIVOS
```sh
docker ps
```
### EVIDENCIA
img\docker_ps.png



### LIMPEZA DOS SERVICOS

```sh
docker compose down -v
```


## TESTES DE CONEXAO E ATIVIDADE DOS SERVICOS DOCKER

### conexao com servico web
docker exec -it servico-web ping -c 2 servico-db
### EVIDENCIA
img\ping_c.png


### conexao com servidor nginx
curl http://localhost:80

### conexao com banco
docker exec -it servico-db psql -U appuser -d appdb -c "SELECT 1;"
