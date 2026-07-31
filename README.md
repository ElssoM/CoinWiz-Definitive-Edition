# CoinWiz 📈

Plataforma web de educação em investimentos, ambientada no banco fictício **Liberty City National (LCN)**. Reúne biblioteca de livros, acompanhamento de ativos, notícias de mercado e área de cadastro em uma interface única.

## Funcionalidades

| Página | O que faz |
| :--- | :--- |
| `index.html` | Tela principal da plataforma |
| `biblioteca.html` | Biblioteca de livros sobre investimentos, com capas |
| `AAPL.html` | Página de acompanhamento de um ativo |
| `i.html` | Feed de notícias de mercado, consumindo a NewsAPI |
| `lista.html` | Índice de troca — cotações do LCN |
| `cadastro.html` / `login.html` | Cadastro e autenticação de usuários |
| `apresentar.html` | Página de apresentação do projeto |

## Tecnologias

`HTML` · `CSS` · `JavaScript`

Sem frameworks e sem etapa de build — tudo roda direto no navegador.

## Como rodar

```bash
git clone https://github.com/ElssoM/CoinWiz-Definitive-Edition.git
```

Abra `html,css/index.html` no navegador.

> **Nota:** o feed de notícias usa a [NewsAPI](https://newsapi.org/). Para que funcione, informe sua própria chave, obtida gratuitamente no site deles.

## Estrutura

```
html,css/
├── index.html          Tela principal
├── biblioteca.html     Biblioteca de livros
├── AAPL.html           Página de ativo
├── i.html              Notícias de mercado
├── lista.html          Índice de troca
├── cadastro.html       Cadastro
├── login.html          Login
├── IMG capas/          Capas dos livros
└── IMGGGS homepage/    Imagens da página inicial
```
