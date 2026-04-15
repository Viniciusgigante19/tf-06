# escolha do nginx:1.26-alpine por reduzir tamanho da imagem e diminuir superfície de ataque
# curl adicionado para permitir testes simples dentro do container sem depender do host
FROM nginx:1.26-alpine

RUN apk add --no-cache curl && \
    rm -rf /var/cache/apk/*