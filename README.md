# 🧪 Portfólio de Testes Manuais — SauceDemo

Este repositório reúne meus estudos práticos de **Quality Assurance (QA)** aplicados na plataforma de e-commerce fictícia [SauceDemo](https://saucedemo.com). O objetivo é demonstrar a organização de fluxos ágeis, escrita de cenários de teste e reporte estruturado de defeitos.

---

## 🛠️ Ferramentas e Metodologias Utilizadas
* **Gestão e Agilidade:** Jira (fluxo Kanban: *To Do, In Progress, In Review, Done*)
* **Testes Funcionais:** Mapeamento de cenários e execução manual
* **Documentação:** Casos de Teste (CTs) e Relatórios de Bugs

---

## 📋 Cenários e Casos de Teste (Exemplos)

| ID | Cenário | Pré-condição | Passo a Passo | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Login com sucesso | Usuário válido cadastrado (`standard_user`) | 1. Acessar o site<br>2. Inserir usuário e senha válidos<br>3. Clicar em *Login* | Redirecionar para a página inicial de produtos (`/inventory.html`) | ✅ Passou |
| **CT-02** | Login com usuário bloqueado | Usuário bloqueado (`locked_out_user`) | 1. Acessar o site<br>2. Inserir usuário bloqueado e senha<br>3. Clicar em *Login* | Exibir mensagem de erro informando que o usuário está bloqueado | ✅ Passou |
| **CT-03** | Adicionar produto ao carrinho | Usuário logado na vitrine | 1. Escolher um produto<br>2. Clicar em *Add to cart* | O ícone do carrinho deve atualizar exibindo a quantidade `1` | ✅ Passou |

---

## 🐞 Exemplo de Reporte de Bug

* **Título:** [BUG-01] Usuário `problem_user` visualiza imagens de produtos trocadas na vitrine
* **Severidade:** Média | **Prioridade:** Alta
* **Ambiente:** Google Chrome / Windows 11
* **Passos para reproduzir:**
  1. Fazer login utilizando o usuário `problem_user` e senha `secret_sauce`.
  2. Observar a listagem de produtos na tela principal.
* **Resultado Atual:** Todos os produtos exibem a mesma foto (de um cachorro), não correspondendo ao nome e descrição do item.
* **Resultado Esperado:** Cada produto deve exibir sua respectiva imagem oficial.

---

👩‍💻 **Contato:** [Meu LinkedIn](https://linkedin.com)

