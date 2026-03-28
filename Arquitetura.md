# 02 - Arquitetura

O ZORDON segue o modelo de **monolito modular**, no qual o sistema é estruturado em módulos independentes dentro de uma única aplicação.

---

##  Camadas do Sistema

### Interface

Responsável pela interação com o usuário.

### API

Responsável pela comunicação e exposição dos serviços.

### Core

Contém a lógica principal:

* engine de decisão
* motor de regras
* análise de dados

### Data Layer

Responsável pela persistência e organização dos dados.

---

##  Organização

* zordon-api → processamento e lógica
* zordon-data → banco de dados
* zordon-interface → frontend
* zordon-infra → infraestrutura

---

##  Justificativa

A escolha por monolito modular reduz complexidade e facilita desenvolvimento, mantendo possibilidade de evolução futura.
