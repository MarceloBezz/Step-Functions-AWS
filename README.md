# Desafio Step Functions - Bootcamp AWS DIO

Este repositório é parte de um desafio do bootcamp de AWS da DIO. O objetivo aqui é registrar anotações, prints de aulas e uma representação em diagrama de uma Step Function criada durante o estudo.

## Conteúdo do repositório

- `anotacoes/`: contém anotações sobre conceitos do bootcamp, como ECS, EKS, Lambda, SNS, SQS e Step Functions.
- `imagens/`: pasta para armazenar imagens auxiliares ou prints das aulas.
- `Fluxo Step Functions.png`: diagrama em destaque que mostra a Step Function criada por mim.

## Descrição da Step Function

A imagem `Fluxo Step Functions.png` representa uma máquina de estados do AWS Step Functions com o seguinte fluxo:

1. **Start**: o fluxo inicia.
2. **Lambda: Invoca Valida Pedido**: uma função Lambda é executada para validar os dados de um pedido.
3. **Choice state: Pedido Validado?**: o fluxo verifica se o pedido foi considerado válido.
   - Se `validado == true`, o fluxo segue para um estado paralelo.
   - Caso contrário, o fluxo vai para um estado de falha.
4. **Parallel state: Paralelo**: quando o pedido é válido, duas ações são executadas em paralelo:
   - **SNS: Publish / Avisar Cliente de Sucesso**: publica uma notificação para avisar o cliente sobre o sucesso do pedido.
   - **DynamoDB: PutItem / Persistir Pedido**: grava os dados do pedido em uma tabela DynamoDB.
5. **End**: o fluxo termina após as ações paralelas ou em caso de falha.

## Observações

- A imagem do fluxo mostra claramente a lógica de validação e as ações subsequentes para pedidos válidos.
- O repositório serve como registro pessoal do estudo e da implementação do conceito de Step Functions no bootcamp.
