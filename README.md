# Portfólio de Testes Manuais - SauceDemo

Este projeto reúne meus estudos práticos de testes de software realizados no site de treino SauceDemo (https://saucedemo.com). 

Aqui eu pratico o dia a dia de QA: leitura das telas, criação de cenários de teste, execução manual, organização das tarefas no Jira e registro dos erros encontrados.

## O que eu eu usei neste projeto
* Jira (organização das tarefas nas colunas To Do, In Progress, In Review e Done)
* Testes manuais exploratórios e funcionais
* Documentação de Casos de Teste e Reporte de Bugs

## Casos de Teste Executados

| ID | O que foi testado | O que precisa antes | Passo a passo | Resultado esperado | Situação |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT-01 | Login com usuário válido | Ter o usuário standard_user | 1. Abrir o site<br>2. Digitar usuário e senha válidos<br>3. Clicar em Login | Entrar na tela de produtos | Passou |
| CT-02 | Login com usuário bloqueado | Ter o usuário locked_out_user | 1. Abrir o site<br>2. Digitar usuário bloqueado e senha<br>3. Clicar em Login | Mostrar aviso dizendo que o usuário está bloqueado | Passou |
| CT-03 | Colocar produto no carrinho | Estar logado na tela de produtos | 1. Escolher um item<br>2. Clicar em Add to cart | Aparecer o número 1 no ícone do carrinho | Passou |

## Exemplo de Bug Encontrado

* **Problema:** Imagens dos produtos aparecem trocadas ao entrar com o usuário problem_user
* **Onde aconteceu:** Navegador Google Chrome (Windows)
* **Como reproduzir:**
  1. Entrar no site usando o login problem_user e a senha secret_sauce.
  2. Olhar a lista de produtos na tela inicial.
* **O que aconteceu:** Todos os produtos mostram a mesma foto de um cachorro, diferente do nome e da descrição do item.
* **O que deveria acontecer:** Cada produto deveria mostrar a sua própria foto correta.

---

Contato: https://linkedin.com/in/mayara-patricia-vasconcelos-batista-b67b77251/
