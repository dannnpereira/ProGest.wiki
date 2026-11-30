# ProGest

Sistema de vendas e gestão da **Amaral Alambrados**, fábrica de telas para alambrado em Sorocaba/SP.

O cliente simula o orçamento e faz o pedido pelo **site**. A equipe da fábrica aprova, produz, entrega e controla o financeiro pelo **painel ProGest (ERP)**. Os dois usam a mesma **API**.

```
Site (cliente) ──┐
                 ├──► API Spring Boot ──► Banco (H2 local / PostgreSQL no Supabase)
ERP (fábrica) ───┘
```

| Site da Amaral | Painel ProGest (ERP) |
|---|---|
| ![Página inicial do site](imagens/site-01-inicio.png) | ![Aprovação no ERP](imagens/erp-02-aprovacao.png) |

## No ar

| | Endereço |
|---|---|
| Site | http://3.131.112.22/ |
| ERP | http://3.131.112.22/erp/ |

EC2 da AWS com Docker Compose (Nginx + API + H2 em volume). Detalhes em [[Deploy]].

## Páginas da wiki

| Página | Conteúdo |
|---|---|
| [[Arquitetura]] | Componentes, tecnologias e organização das pastas |
| [[Funcionalidades]] | O que o site e o ERP fazem, com os prints das telas |
| [[Ciclo do pedido]] | Status do pedido, do site até a entrega e o pagamento |
| [[API]] | Rotas da API, autenticação e perfis |
| [[Banco de dados]] | Tabelas, relacionamentos e como o schema é criado |
| [[Rodar localmente]] | Como subir API, site e ERP no computador |
| [[Deploy]] | EC2, Render, Vercel e Supabase; variáveis de ambiente |
| [[CI CD]] | GitHub Actions: testes e publicação das imagens no Docker Hub |
| [[Como contribuir]] | Issues, branches, commits e pull requests |

## Equipe

- Danilo Pereira da Silva ([@dannnpereira](https://github.com/dannnpereira))
- Livia Ghirardi do Amaral ([@liviaghirardi](https://github.com/liviaghirardi))
