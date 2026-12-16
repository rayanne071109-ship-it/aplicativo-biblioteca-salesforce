# aplicativo-biblioteca-salesforce

> **Projeto de curso — em andamento.**
> Projeto prático do curso Salesforce (Corporação SF), em andamento. Não é um projeto profissional concluído, não representa experiência de emprego e não indica certificação ADM-201.

## Objetivo do aplicativo

Criar, no Salesforce, um aplicativo **Biblioteca** para gerenciar livros, clientes e empréstimos, organizando o cadastro, a disponibilidade dos exemplares, o controle dos empréstimos e o acompanhamento dos clientes.

## Objetos e campos principais

### Livro

Objeto para o cadastro dos livros do acervo.

- Título
- Autor
- Quantidade disponível / controle de estoque
- Status de disponibilidade

### Cliente

Objeto para o cadastro das pessoas que utilizam a biblioteca.

- Nome
- Dados de contato
- Status do cliente (ativo, suspenso ou inativo, conforme as regras do projeto)

### Empréstimo

Objeto que registra cada empréstimo realizado.

- Livro emprestado
- Cliente que realizou o empréstimo
- Data do empréstimo
- Data prevista de devolução
- Data de devolução
- Status do empréstimo
- Valor total do empréstimo (quando aplicável no projeto)

## Relacionamentos e objeto de junção

- **Livro** e **Cliente** se relacionam por meio do objeto **Empréstimo**.
- O **Empréstimo** funciona como **objeto de junção** entre Livro e Cliente: cada empréstimo liga um livro a um cliente, permitindo registrar vários empréstimos de um mesmo livro ao longo do tempo e vários empréstimos de um mesmo cliente.
- Os relacionamentos do projeto são configurados no Salesforce conforme o modelo de dados do curso, com os campos de relacionamento entre Livro, Cliente e Empréstimo.

## List views

List views criadas no projeto para facilitar a consulta e o acompanhamento, por exemplo:

- Livros disponíveis
- Empréstimos em andamento
- Empréstimos atrasados
- Últimos empréstimos
- Clientes ativos, suspensos e inativos

> As list views exatas e seus filtros seguem o projeto prático do curso e podem ser ajustadas durante o desenvolvimento.

## Layouts

- Page layouts organizados por objeto (Livro, Cliente e Empréstimo), com os campos principais, as listas relacionadas e as informações necessárias para o cadastro e o acompanhamento.
- Layouts pensados para facilitar o registro de empréstimos e a consulta rápida da disponibilidade dos livros.

## Relatórios e painéis

Relatórios e painéis do projeto para acompanhar, por exemplo:

- Livros e disponibilidade/estoque
- Empréstimos realizados e empréstimos atrasados
- Clientes e status
- Últimos empréstimos

> Os relatórios e painéis exatos seguem o projeto prático do curso e estão em construção/ajuste durante o andamento do projeto.

## Flows

Automações do projeto, em Flows do Salesforce:

- **Quantidade Disponível de Livros** — controle da quantidade disponível dos livros.
- **Empréstimos Atrasados** — identificação/acompanhamento dos empréstimos atrasados.
- **Suspender Cliente** — suspensão de cliente conforme as regras do projeto.
- **Valor Total do Empréstimo** — cálculo/atualização do valor total do empréstimo.
- **Conta inativa** — tratamento de conta/cliente inativo.
- **Últimos empréstimos** — acompanhamento dos empréstimos mais recentes.
- **Refazer Empréstimo** — refazer/reprocessar um empréstimo.
- **Controle de Estoque** — controle do estoque de livros.

> Os Flows estão em desenvolvimento/ajuste como parte do projeto de curso, em andamento.

## Regras de validação

Regras de validação do projeto para garantir a consistência dos dados, por exemplo:

- Não permitir empréstimo de livro sem quantidade disponível.
- Não permitir empréstimo para cliente suspenso ou inativo.
- Validar datas e campos obrigatórios do empréstimo.

> As regras exatas seguem o projeto prático do curso e podem ser ajustadas durante o desenvolvimento.

## Tipos de registro

Tipos de registro configurados no projeto para organizar os registros dos objetos, conforme as necessidades do aplicativo Biblioteca do curso.

## Perfis e permissões

- Perfis e permissões configurados conforme o projeto do curso, para controlar quem pode visualizar, criar, editar e excluir registros de livros, clientes e empréstimos.
- O acesso às automações, aos relatórios e aos painéis também segue as permissões definidas no projeto.

## Status do projeto

- **Status:** projeto de curso, em andamento.
- **Curso:** Salesforce (Corporação SF).
- **Certificação ADM-201:** não obtida / não afirmada neste projeto.
- Este repositório documenta o projeto prático em construção; conteúdos, campos, Flows, relatórios e permissões podem mudar à medida que o curso avança.

