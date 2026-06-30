# 🌵 Projeto Raízes do Nordeste - Backend API

API REST desenvolvida para o **Projeto Multidisciplinar** da disciplina de **Back-End** do curso de **Análise e Desenvolvimento de Sistemas – UNINTER**.

Desenvolvido por **Israel Farias**.

---

# 📖 Sobre o Projeto

O **Raízes do Nordeste** é o backend de uma rede de lanchonetes nordestinas projetada para atender múltiplos canais de venda (**Aplicativo, Totem, Balcão, Pickup e Web**).

A API foi desenvolvida para gerenciar todo o fluxo operacional da aplicação, incluindo:

* Autenticação segura de usuários;
* Cadastro e gerenciamento de pedidos;
* Controle de estoque por unidade;
* Registro do canal de origem do pedido;
* Simulação de pagamentos (Mock);
* Registro de consentimento LGPD;
* Programa de fidelização;
* Atualização automática do status dos pedidos.

O projeto segue os requisitos propostos no Projeto Multidisciplinar da UNINTER, priorizando boas práticas de desenvolvimento, organização em camadas e documentação da API.

---

# 🏛 Arquitetura

O projeto foi estruturado utilizando o conceito de **Arquitetura em Camadas (Clean Architecture)**, promovendo baixo acoplamento e alta organização.

```
API
│
├── Controllers
├── Swagger/OpenAPI
│
Application
│
├── Services
├── Casos de Uso
│
Domain
│
├── Entidades
├── Regras de Negócio
├── Enums
│
Infrastructure
│
├── Banco de Dados
├── Repositórios
├── Segurança JWT
├── Configurações
```

Cada camada possui uma responsabilidade específica, facilitando manutenção, testes e evolução do sistema.

---

# 🚀 Tecnologias Utilizadas

* Python 3.10+
* FastAPI
* Pydantic
* SQLAlchemy
* SQLite
* PyJWT
* Swagger/OpenAPI
* Uvicorn

---

# ⚙️ Como executar o projeto

## 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/raizes-do-nordeste-api.git

cd raizes-do-nordeste-api
```

---

## 2. Criar ambiente virtual

### Windows

```bash
python -m venv venv

.\venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

---

## 4. Executar a aplicação

```bash
uvicorn main:app --reload
```

---

## 5. Documentação Swagger

Após iniciar a aplicação, acesse:

```
http://127.0.0.1:8000/docs
```

---

# 🔐 Autenticação

A API utiliza autenticação baseada em **JWT (JSON Web Token)**.

Após realizar o login, o usuário recebe um token que deverá ser enviado em todas as rotas protegidas.

Exemplo:

```
Authorization: Bearer <seu_token>
```

---

# 🧪 Plano de Testes

A coleção **Postman** acompanha o projeto contendo os testes exigidos pela atividade.

### Fluxos Positivos

* ✅ T01 – Login com sucesso
* ✅ T02 – Criar Pedido
* ✅ T03 – Consultar Pedidos
* ✅ T04 – Registro do Consentimento LGPD
* ✅ T05 – Pagamento Mock Aprovado
* ✅ T06 – Atualização do Status do Pedido

### Fluxos Negativos

* ❌ T07 – Acesso sem Token (401)
* ❌ T08 – Campo Obrigatório Ausente (422)
* ❌ T09 – Formato de Dados Inválido (422)
* ❌ T10 – Unidade Inexistente (404)

Todos os testes podem ser executados diretamente através da coleção **Postman** disponibilizada no repositório.

---

# 🔒 Segurança e LGPD

Para atender aos requisitos da atividade, foram implementadas as seguintes medidas:

* Autenticação utilizando JWT;
* Hash de senha para armazenamento seguro;
* Controle de acesso por autenticação;
* Registro do consentimento do usuário conforme a LGPD;
* Validação automática dos dados recebidos pela API;
* Respostas padronizadas para tratamento de erros.

---

# 📂 Estrutura do Projeto

```
raizes-do-nordeste-api

├── api
├── application
├── domain
├── infrastructure
├── database
├── schemas
├── routers
├── tests
├── main.py
├── requirements.txt
└── README.md
```

---

# 👨‍💻 Desenvolvedor

**Israel Farias**

Estudante de Análise e Desenvolvimento de Sistemas – UNINTER

Apaixonado por desenvolvimento Back-End, Arquitetura de Software e Engenharia de Software.

GitHub:
https://github.com/Israelfariass

LinkedIn:
https://www.linkedin.com/in/israel-farias01/
---

# 📄 Licença

Este projeto foi desenvolvido exclusivamente para fins acadêmicos, como requisito do Projeto Multidisciplinar do curso de Análise e Desenvolvimento de Sistemas da UNINTER.
