# 📚 Sistema de Gerenciamento de Biblioteca

Sistema web desenvolvido com Python e Django para gerenciamento de uma biblioteca. O projeto permite organizar o acervo, controlar exemplares físicos, cadastrar clientes e funcionários e gerenciar empréstimos e reservas de livros.

## 🎨 Prévia do projeto

![Página inicial](./screenshots/tela-inicial.png)

![Gerenciamento de livros](./screenshots/livros.png)

![Controle de empréstimos](./screenshots/emprestimos.png)

![Gerenciamento de reservas](./screenshots/reservas.png)

## ✨ Funcionalidades

- **Gerenciamento de livros:** cadastro e organização de livros com título, autor, editora, gênero e imagem de capa.
- **Controle de exemplares:** registro de cópias físicas com ISBN, ano e status de disponibilidade.
- **Gerenciamento de clientes:** cadastro de usuários da biblioteca.
- **Gerenciamento de funcionários:** registro dos responsáveis pelo atendimento e controle dos empréstimos.
- **Controle de empréstimos:** registro de retiradas, datas previstas para devolução e devoluções.
- **Sistema de reservas:** registro de reservas de exemplares e datas previstas para retirada.
- **Gerenciamento de coleções:** organização de coleções comunitárias e exclusivas.
- **Livros em destaque:** seleção de livros para exibição na página inicial.
- **Painel administrativo:** gerenciamento dos dados por meio da interface administrativa do Django.

## 💻 Tecnologias

- Python
- Django 6
- SQLite
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

## ⚙️ Como executar localmente

**Pré-requisitos:** Python e pip instalados.

Clone o repositório:

```bash
git clone https://github.com/triciaaalves/biblioteca-digital.git
```

Entre na pasta do projeto:

```bash
cd biblioteca-digital
```

Crie um ambiente virtual:

```bash
python -m venv venv
```

Ative o ambiente virtual:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux ou macOS:**
```bash
source venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Aplique as migrações do banco de dados:

```bash
python manage.py migrate
```

Crie um usuário administrador:

```bash
python manage.py createsuperuser
```

Inicie o servidor:

```bash
python manage.py runserver
```

Acesse a aplicação no navegador:

```text
http://127.0.0.1:8000/
```

Para acessar o painel administrativo do Django:

```text
http://127.0.0.1:8000/admin/
```

## 🗂️ Organização do projeto

O projeto está dividido em aplicações Django, cada uma responsável por uma parte do sistema:

| Aplicação | Responsabilidade |
|---|---|
| `biblioteca` | Configurações principais do projeto |
| `home` | Página inicial e painel |
| `livros` | Cadastro e organização de livros |
| `copias` | Controle dos exemplares físicos |
| `clientes` | Cadastro de clientes |
| `secretarios` | Cadastro de funcionários |
| `emprestimos` | Controle de empréstimos e devoluções |
| `reservas` | Gerenciamento de reservas |
| `colecoes` | Organização das coleções |

## 🗄️ Banco de dados

O projeto utiliza SQLite para armazenar as informações. Os modelos do Django organizam os dados e seus relacionamentos, conectando livros, exemplares, clientes, funcionários, empréstimos, reservas e coleções.
