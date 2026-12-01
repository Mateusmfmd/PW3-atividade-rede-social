# instantâneo — Mini rede social

Atividade prática da disciplina **Programação Web 3 (PW3)**: uma mini rede social para compartilhar fotos, interagir no feed e conversar em tempo real.

Cada publicação tem visual de foto instantânea, com a legenda na faixa inferior.

![Python 3.12](https://img.shields.io/badge/Python-3.12-1F2340)
![Flask 3](https://img.shields.io/badge/Flask-3-1F2340)
![Flask-SocketIO 5](https://img.shields.io/badge/Flask--SocketIO-5-1F2340)
![SQLite](https://img.shields.io/badge/SQLite-SQLAlchemy-1F2340)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-1F2340)

## Índice

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Contas de demonstração](#contas-de-demonstração)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Rotas principais](#rotas-principais)
- [Eventos do chat](#eventos-do-chat)
- [Modelo de dados](#modelo-de-dados)
- [Observações de segurança](#observações-de-segurança)
- [Autor](#autor)

## Funcionalidades

- Cadastro, login, logout e páginas protegidas para usuários autenticados.
- Feed de fotos com legendas, curtidas, comentários e exclusão das próprias publicações.
- Perfis com foto, biografia, publicações e opção de edição.
- Explorar pessoas e publicações.
- Stories exibidos no feed por até 24 horas.
- Chat coletivo em tempo real com Socket.IO, histórico recente, usuários online, indicador de digitação e seletor de emojis.
- Temas claro e escuro, upload de imagem com prévia e layout responsivo para computador e celular.
- Dados de demonstração carregados na primeira execução.

## Tecnologias

**Python 3.12**, Flask, Flask-SQLAlchemy, SQLite, Flask-SocketIO, Jinja2, HTML, CSS, Bootstrap 5, Bootstrap Icons e JavaScript.

## Como executar

É necessário ter **Python 3.12** instalado.

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/Mateusmfmd/PW3-atividade-rede-social.git
   cd PW3-atividade-rede-social
   ```

2. (Recomendado) Crie e ative um ambiente virtual.

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **Linux ou macOS:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Instale as dependências e inicie a aplicação:

   ```bash
   python -m pip install -r requirements.txt
   python app.py
   ```

4. Abra [http://localhost:5000](http://localhost:5000) no navegador.

Na primeira execução, a aplicação cria o banco SQLite em `models/rede_social.sqlite3`, prepara as pastas de upload e carrega os dados de demonstração. Para testar o chat em tempo real, entre com contas diferentes em dois navegadores ou em uma janela normal e outra anônima.

Para iniciar sem dados de demonstração, altere `CARREGAR_EXEMPLOS = True` para `False` em `app.py` antes de iniciar a aplicação.

## Contas de demonstração

Todas as contas abaixo usam a senha `123456`.

| E-mail | Senha |
|---|---|
| `carla@exemplo.com` | `123456` |
| `ana@exemplo.com` | `123456` |
| `bruno@exemplo.com` | `123456` |
| `bia@exemplo.com` | `123456` |
| `lucas@exemplo.com` | `123456` |
| `joao@exemplo.com` | `123456` |

## Estrutura do projeto

O código está organizado em uma estrutura inspirada no padrão MVC:

```text
PW3-atividade-rede-social/
├── app.py                     # Inicialização do Flask, banco de dados e Socket.IO
├── requirements.txt           # Dependências Python
├── models/
│   ├── database.py             # Modelos SQLAlchemy e inicialização do banco
│   └── exemplos.py             # Dados de demonstração
├── controllers/
│   ├── routes.py               # Rotas HTTP da aplicação
│   └── chat.py                 # Eventos do chat em tempo real
├── static/
│   ├── css/style.css           # Estilos e temas
│   ├── exemplos/               # Imagens usadas nos dados de demonstração
│   └── uploads/                # Imagens enviadas pelos usuários
└── views/                      # Templates Jinja2 (páginas e componentes)
```

## Rotas principais

| Rota | Métodos | Acesso | Descrição |
|---|---|---|---|
| `/` | GET | Público | Redireciona para o feed ou para o login. |
| `/cadastro` | GET, POST | Público | Cria uma conta. |
| `/login` | GET, POST | Público | Autentica um usuário. |
| `/logout` | GET | Autenticado | Encerra a sessão. |
| `/feed` | GET | Autenticado | Exibe o feed de publicações. |
| `/upload` | POST | Autenticado | Publica uma foto. |
| `/curtir/<id>` | POST | Autenticado | Curte ou descurte uma publicação. |
| `/comentar/<id>` | POST | Autenticado | Adiciona um comentário. |
| `/excluir/<id>` | POST | Autenticado | Exclui uma publicação própria. |
| `/explorar` | GET | Autenticado | Exibe pessoas e publicações. |
| `/perfil/<id>` | GET | Autenticado | Exibe o perfil de um usuário. |
| `/perfil/editar` | GET, POST | Autenticado | Edita o próprio perfil. |
| `/chat` | GET | Autenticado | Abre o chat coletivo. |

## Eventos do chat

| Evento | Direção | Finalidade |
|---|---|---|
| `join` | Navegador → servidor | Participa do chat. |
| `status` | Servidor → clientes | Informa quando alguém entra. |
| `online` | Servidor → clientes | Atualiza a lista de usuários online. |
| `msg` | Navegador → servidor | Envia uma mensagem. |
| `showmsg` | Servidor → clientes | Distribui a mensagem para o chat. |
| `digitando` | Navegador → servidor → clientes | Indica que alguém está digitando. |

## Modelo de dados

```mermaid
erDiagram
    USUARIO ||--o{ POST : publica
    USUARIO ||--o{ CURTIDA : faz
    USUARIO ||--o{ COMENTARIO : escreve
    USUARIO ||--o{ MENSAGEM : envia
    POST ||--o{ CURTIDA : recebe
    POST ||--o{ COMENTARIO : recebe
```

As entidades principais são `Usuario`, `Post`, `Curtida`, `Comentario` e `Mensagem`. As senhas são armazenadas como hash; as imagens de publicação recebem nomes únicos antes de serem salvas.

## Observações de segurança

Este projeto foi feito para fins didáticos e execução local. As contas e senhas desta seção são dados de demonstração. **Não use a chave secreta padrão, o modo de depuração ou essas credenciais em produção.** Antes de publicar a aplicação, configure uma chave secreta segura, desative o modo debug e revise as configurações de sessão, uploads e acesso ao banco de dados.

## Autor

**Mateus Pena** — [@Mateusmfmd](https://github.com/Mateusmfmd)
