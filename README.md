![Canal de Denúncias](preview.jpg)

# Canal de Denúncias

**Relatar sem se identificar e acompanhar até o fim.**

Em uso no programa de compliance. [Ver a página](https://arturgabriel153.github.io/Canal-de-Denuncias-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

Sem um canal próprio, quem via algo errado precisava falar com o chefe ou se calar. E relato recebido por mensagem não tem sigilo, prazo nem registro.

## A solução

Um site aberto, sem login, em que a pessoa relata e recebe um protocolo. Com ele acompanha o andamento. Do outro lado, um painel restrito organiza a apuração.

| 0 | 24 |
|:---:|:---:|
| cadastros para relatar | meses até a anonimização |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Página inicial do canal">

*Página inicial do canal*

<img src="imagens/02.jpg" alt="Formulário guiado">

*Formulário guiado*

<img src="imagens/03.jpg" alt="Acompanhamento pelo protocolo">

*Acompanhamento pelo protocolo*

<img src="imagens/04.jpg" alt="Painel de tratamento">

*Painel de tratamento*

<img src="imagens/05.jpg" alt="No celular" width=260>

*No celular*

## O que ele faz

- **Anônimo de verdade.** Sem conta e sem login. O protocolo é a única chave.
- **Formulário guiado.** Tipo, data, local, frequência e pessoas envolvidas, com anexos.
- **Acompanhamento.** Cada mudança de etapa aparece com uma mensagem para quem relatou.
- **Painel de tratamento.** Filtros por período, setor, tipo e situação.
- **Retenção automática.** Passado o prazo, os dados pessoais são anonimizados.
- **Segundo fator.** O acesso administrativo pede código do autenticador.

## O caminho

```mermaid
flowchart LR
    e0["Relato enviado"] --> e1
    e1["Protocolo gerado"] --> e2
    e2["Análise"] --> e3
    e3["Investigação"] --> e4
    e4["Conclusão registrada"]
```

## Decisões de projeto

### Fora do login único

O Hub da empresa tem apenas um atalho para ele. O canal nunca recebe a identidade de quem clicou.

### O texto público é outro

Quem relatou lê a etapa em linguagem simples, sem as anotações internas da apuração.

### Prazo de guarda no sistema

A LGPD pede fim para o dado. Aqui a anonimização é rotina automática, não tarefa de alguém.

## Tecnologias

React, Vite, Node.js, Express, PostgreSQL, TOTP, Docker.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
