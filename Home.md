# App My UFMS

## Introdução

My UFMS é uma rede social da interna da UFMS para postagem de assuntos internos, reclamações e avaliações. A aplicação conta com uma APIRest na arquitetura de micro serviços.

## Informações

As documentações do código estão sendo escritas diretamente no código através do padrão JSDoc e a documentação da API se encontra na pasta documentation na raiz do projeto junto ao modelo do banco de dados, informações sobre o projeto e descrição estão no wiki do próprio Github. Informações de como abrir e executar o projeto estão no README da raiz do projeto.

## Tecnologias 

* Docker com Docker Swarm
* Typescript
* Javascript
* NodeJs
* PostgreSQL
* RestAPI

# Micro Serviços

### Autenticação e usuários

Micro serviço responsável pelo gerenciamento de todas as informações do usuários. Possui funções de cadastro e login do usuário, assim como a autenticação.

### Gerenciar Publicações

Micro serviço responsável por gerenciar, criar e fazer todas a relações de uma publicação com os usuários que estão interagindo.