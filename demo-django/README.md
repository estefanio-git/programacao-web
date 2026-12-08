
# Projeto Django – Roteiro Parte 6
## Edição e remoção de mensagens (CRUD)

## Identificação

- **Nome:** Estefanio Miko Engonga Bindang
- **Curso:** Ciência da Computação
- **Instituição:** Universidade Federal de Ouro Preto (UFOP)
- **Disciplina:** Programação Web

## Descrição do projeto

Este projeto faz parte da evolução da aplicação `demo-django`, desenvolvida
com o framework Django e executada utilizando Docker.

Na Parte 6, foram implementadas as funcionalidades de edição e remoção
de mensagens, completando o ciclo CRUD da aplicação.

## Funcionalidades implementadas

- Criação de mensagens por meio de formulário público.
- Listagem das mensagens cadastradas.
- Exibição de título, conteúdo, autor, categoria e tags.
- Edição de mensagens já existentes.
- Formulário de edição preenchido com os dados atuais.
- Atualização das tags associadas às mensagens.
- Remoção de mensagens com página de confirmação.
- Exclusão realizada por requisição POST.
- Proteção CSRF nos formulários.
- Tratamento de mensagens inexistentes utilizando `get_object_or_404`.
- Notificações de sucesso após edição e remoção.

## Tecnologias utilizadas

- Python
- Django 5.1
- SQLite
- HTML
- Tailwind CSS
- Docker
- Docker Compose

## Estrutura e conceitos do Django utilizados

- **Models:** representação das mensagens, categorias e tags.
- **Forms:** utilização do `MensagemForm` para criação e edição.
- **Views:** processamento das operações de criação, consulta, edição e remoção.
- **URLs:** utilização de parâmetros de rota para identificar cada mensagem.
- **Templates:** páginas HTML para listagem, edição e confirmação de remoção.
- **ORM:** consulta, atualização e exclusão de registros no banco de dados.

## Como executar o projeto

Entre na pasta `demo-django`:

```bash
cd demo-django
```

Execute o projeto:

```bash
docker compose up --build
```

Acesse pelo navegador:

http://localhost:8000

Para parar a execução, pressione `Ctrl + C` no terminal.

Também é possível parar os containers com:

```bash
docker compose down
```

## Imagens do sistema em execução (as imagens do roteiro6 encontram-se na pasta imagens do projeto)


## Resultado

Com a implementação da Parte 6, a aplicação passou a permitir que
os usuários criem, visualizem, editem e removam mensagens pela interface
pública, completando as quatro operações fundamentais do CRUD.
