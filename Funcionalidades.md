# Funcionalidades

![Casos de uso](https://raw.githubusercontent.com/dannnpereira/ProGest/main/docs/diagramas/casos-de-uso.png)

## Site da Amaral (cliente)

- **Configurador de alambrado:** arame, malha, tratamento e medidas, com preço em tempo real
- **Frete** pela distância do CEP (endereço pelo ViaCEP) ou retirada na fábrica
- **Ficha técnica e orçamento em PDF**
- **Cadastro por CPF**, login, pedido e acompanhamento das etapas (aprovação, pagamento, produção e entrega)
- **"Esqueceu a senha?":** link de uso único por e-mail para criar uma senha nova

| Início | Configurador |
|---|---|
| ![](imagens/site-01-inicio.png) | ![](imagens/site-02-configurador.png) |

| Entrar | Cadastrar | Recuperar senha |
|---|---|---|
| ![](imagens/site-03-entrar.png) | ![](imagens/site-04-cadastrar.png) | ![](imagens/site-05-recuperar-senha.png) |

| Acompanhar pedido | Meu perfil |
|---|---|
| ![](imagens/site-06-acompanhar-pedido.png) | ![](imagens/site-07-meu-perfil.png) |

| Celular: início | Celular: entrar |
|---|---|
| ![](imagens/site-08-celular-inicio.png) | ![](imagens/site-09-celular-entrar.png) |

## Painel ProGest (ERP)

| Tela | O que faz | Perfil |
|---|---|---|
| **Aprovação** | Fila dos pedidos do site, aprovação em lote, recusa com motivo e prévia técnica | Administrador |
| **Produção e Entregas** | Quadro A fazer → Em produção → Entregue, com alerta de atraso | Administrador e Funcionário |
| **Novo orçamento** | Orçamento pelo ERP com cliente por CPF e PDF; gera o link de nova senha do cliente | Administrador |
| **Produtos e Valores** | Produtos do site, tabela de preços por combinação e regras de desconto/parcelas | Administrador |
| **Financeiro** | Contas a receber, compras de material, saídas, fluxo de caixa e comparativo mensal | Administrador |
| **Configurações** | Dados da conta e da sessão | Administrador |

| Login | Aprovação (cartões) | Aprovação (tabela) |
|---|---|---|
| ![](imagens/erp-01-login.png) | ![](imagens/erp-02-aprovacao.png) | ![](imagens/erp-03-aprovacao-tabela.png) |

| Prévia técnica | Produção e Entregas | Novo orçamento |
|---|---|---|
| ![](imagens/erp-04-previa-tecnica.png) | ![](imagens/erp-05-producao.png) | ![](imagens/erp-06-novo-orcamento.png) |

| Produtos e Valores | Financeiro: visão geral | Contas a receber |
|---|---|---|
| ![](imagens/erp-07-produtos-e-valores.png) | ![](imagens/erp-08-financeiro-visao-geral.png) | ![](imagens/erp-09-financeiro-contas-a-receber.png) |

| Compras | Saídas | Configurações |
|---|---|---|
| ![](imagens/erp-10-financeiro-compras.png) | ![](imagens/erp-11-financeiro-saidas.png) | ![](imagens/erp-12-configuracoes.png) |

| Funcionário (só Produção) | Celular: Produção |
|---|---|
| ![](imagens/erp-13-funcionario-producao.png) | ![](imagens/erp-14-celular-producao.png) |

Os prints usam os dados de demonstração (`progest.demo.ativo=true` ou `DEMO_DADOS`).
