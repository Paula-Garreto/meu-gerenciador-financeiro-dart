# Meu Gerenciador Financeiro

**Trilha:** Desenvolvimento Mobile  
**Integrante(s):** Paula Garreto  
**Linguagem:** Dart

## Descrição
Aplicação de terminal para registrar e consultar receitas e despesas, acompanhar o saldo e visualizar os gastos agrupados por categoria. Os dados ficam armazenados em memória durante a execução.

## Funcionalidades
- Cadastro de receitas e despesas com ID único.
- Listagem de movimentações.
- Filtro por tipo ou categoria.
- Remoção por identificador.
- Resumo de receitas, despesas, saldo e gastos por categoria.
- Validação de entradas e tratamento de erros.
- Carregamento assíncrono do resumo com `Future`, `async`, `await` e `Future.delayed`.

## Tecnologias e conceitos
Dart, classes, construtores, enum, `List`, `Map`, funções, condicionais, laços de repetição, validação, `try/catch` e programação assíncrona.

## Como executar
1. Instale o Dart SDK.
2. Abra o terminal dentro da pasta `gerenciador_financeiro`.
3. Execute:

```bash
dart pub get
dart run
```

## Testes sugeridos
1. Cadastre uma receita de R$ 2.000,00 na categoria Salário.
2. Cadastre uma despesa de R$ 350,00 na categoria Alimentação.
3. Cadastre uma despesa de R$ 100,00 na categoria Transporte.
4. Consulte a lista e filtre por tipo e categoria.
5. Consulte o resumo: receitas R$ 2.000,00, despesas R$ 450,00 e saldo R$ 1.550,00.
6. Remova uma despesa pelo ID e confira se o resumo foi atualizado.
7. Teste valor inválido, descrição vazia, categoria vazia, opção inválida e ID inexistente.

## Uso de inteligência artificial
A IA foi utilizada como apoio para planejar a estrutura do projeto, elaborar uma primeira versão do código e revisar os requisitos do desafio. O código foi organizado em arquivos separados e deve ser executado e testado pelo participante. Durante a adaptação, confira os nomes, personalize as mensagens e categorias e certifique-se de compreender as classes, os métodos e os cálculos. Os testes descritos acima ajudam a verificar o comportamento esperado.

## Observação
As movimentações são mantidas somente em memória. Ao encerrar o programa, os dados cadastrados são perdidos, conforme permitido no desafio.
