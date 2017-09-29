### Requisitos Funcionais
* Realizar buscas;
* Procurar no chat, slides, títulos, thumbnails, metadados, participantes;
* Aplicativo deve ser web;
* Tirar os vídeos de uma pasta do hd (servidor);
  * Sem banco de dados
  * Questão: onde fixar os dados? R: Postgree/Elastic
    * Quando acessar o sistema, todos os vídeos já estarão indexados de forma **local**.
* Visual: algo estilo youtube (Mconf docs).

### Requisitos Não Funcionais
* Fazer busca por **palavras**;
* Exibir resultados;
  * Escrever algo na busca e resultar em gravações.
* Fazer uma interface separada: mais fácil para acoplar a API.

### Ideias Extras
* Transcrição de áudio;
* Possibilidade de API;
* Integrar com o Mconf e possibilitar o login inicial.


