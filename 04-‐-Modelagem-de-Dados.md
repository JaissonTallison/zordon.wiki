# 04 - Modelagem de Dados

O ZORDON utiliza banco de dados relacional para garantir consistência e rastreabilidade.

---

##  Entidades Principais

* Produtos
* Vendas
* Análises
* Problemas

---

##  Relacionamentos

* Produto → Vendas (1:N)
* Análise → Problemas (1:N)
* Produto → Problemas (1:N)

---

##  Objetivo

Permitir:

* histórico de análises
* rastreamento de decisões
* análise de impacto

---
