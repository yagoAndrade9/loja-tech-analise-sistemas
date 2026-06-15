# 🖥️ Loja Tech — Sistema de Gestão para Loja de Tecnologia

> Projeto em grupo desenvolvido na disciplina **Análise e Desenvolvimento de Sistemas (ADO)** — Senac São Paulo (2026)  
> **Função exercida: Product Owner**

📄 **[Ver documentação completa (PDF) →](./ADO2_Loja_Tech.pdf)**

---

## 📌 Sobre o projeto

Sistema interno desenvolvido para uma loja de computadores e hardware com duas unidades (Guaianases e Parelheiros). O objetivo foi substituir o controle manual feito por planilhas e e-mails por um sistema centralizado que organiza vendas, orçamentos, estoque, financeiro, montagem e logística.

**Integrantes:** Daniel Presley, Oliver Lane, Yago Andrade, Leonardo Angotti, Felipe Resende e Henrique Francisco

---

## 🎯 Problema identificado

A equipe precisava consultar planilhas extensas durante ligações com clientes, o que gerava erros e lentidão no atendimento. Não havia controle de versão nos orçamentos, e peças incompatíveis em PCs personalizados só eram detectadas na montagem — depois da venda.

---

## 👥 Atores do sistema

| Ator | Responsabilidade |
|------|-----------------|
| Vendedor | Atendimento, orçamentos, consulta de produtos |
| Financeiro | Confirmação de pagamentos e liberação de pedidos |
| Montagem | Montagem de PCs e validação de peças |
| Logística | Transferência de produtos entre unidades |
| Gestor | Aprovações, relatórios e visão geral do negócio |
| Estoquista | Controle e cadastro de produtos |

---

## 📋 Escopo do levantamento de requisitos

**69 requisitos levantados** distribuídos em 6 módulos:

| Módulo | Requisitos |
|--------|-----------|
| Produtos e Estoque | RF01–RF13 |
| Orçamentos | RF14–RF24 |
| Configurador de PC | RF25–RF30 |
| Financeiro | RF31–RF36 |
| Logística e Montagem | RF37–RF42 |
| Gestão e Dashboards | RF43–RF58 |
| Clientes (PF/PJ) | RF59–RF69 |
| **Requisitos Não Funcionais** | RNF01–RNF11 |

### Destaques funcionais

- **Versionamento de orçamentos** — cada alteração gera uma nova versão rastreável
- **Bloqueio automático de margem negativa** — propostas abaixo do limite vão para aprovação do gestor
- **Configurador de PC com validação de compatibilidade** — bloqueia peças incompatíveis em tempo real
- **Dashboards por perfil** — cada usuário vê apenas o que é relevante para sua função
- **Controle de estoque por unidade** — alertas automáticos ao atingir estoque mínimo

---

## 🖼️ Protótipo — 24 telas no Figma

| # | Tela | Perfil |
|---|------|--------|
| 1 | Login com redirecionamento por perfil | Todos |
| 2 | Dashboard do Gestor | Gestor |
| 3 | Catálogo de Produtos | Vendedor / Gestor |
| 4 | Listagem de Clientes | Vendedor / Gestor |
| 5 | Formulário de Novo Cliente | Vendedor |
| 6 | Aprovação de Propostas | Gestor |
| 7 | Financeiro — Confirmação de Pagamentos | Financeiro |
| 8 | Controle de Estoque | Gestor |
| 9 | Dashboard do Vendedor | Vendedor |
| 10 | Criar Orçamento | Vendedor |
| ... | + 14 telas adicionais | Estoque / Montagem / Logística |

---

## 📊 Diagrama de Casos de Uso

O diagrama cobre todos os 6 perfis com seus respectivos fluxos e relacionamentos, incluindo `<<include>>` para compatibilidade automática de peças.

---

## 🛠️ Stack técnica definida

> *Definição realizada como parte do escopo acadêmico*

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)

---

## 📚 Entregas do projeto

- ✅ Descrição do problema e contexto de negócio
- ✅ Levantamento de 69 requisitos funcionais e não funcionais
- ✅ Diagrama de casos de uso com 6 perfis
- ✅ Mapeamento entre requisitos e casos de uso
- ✅ 24 telas prototipadas no Figma
- ✅ Definição de fora do escopo (o que não entra na V1)

---

## 👨‍💻 Autor

**Yago Andrade Oliveira** — Product Owner do projeto  
Estudante de Gestão de TI — Senac São Paulo  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yago-andrade-355473292/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-000?style=flat&logo=github&logoColor=white)](https://yagoandrade9.github.io/Portifolio/)
