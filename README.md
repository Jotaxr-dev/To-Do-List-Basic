# Lista de Tarefas (Todo App)

Aplicação de lista de tarefas (to-do list) construída com **React + Vite**. Permite criar, concluir, remover, pesquisar, filtrar e ordenar tarefas por categoria e status.

## O que o projeto faz

- **Adicionar tarefas**: crie tarefas com título e categoria (Trabalho, Pessoal ou Estudos).
- **Concluir tarefas**: marque tarefas como concluídas (com riscado no texto).
- **Remover tarefas**: exclua tarefas da lista.
- **Pesquisar**: filtre tarefas pelo texto digitado.
- **Filtrar por status**: veja "Todas", "Completas" ou "Incompletas".
- **Ordenar**: organize as tarefas em ordem alfabética ascendente (Asc) ou descendente (Dsc).

## Estrutura do projeto

```
src/
├── App.jsx              # Estado principal e lógica das tarefas
├── main.jsx             # Ponto de entrada do React
├── App.css              # Estilos da aplicação
└── components/
    ├── Todo.jsx         # Exibe uma tarefa individual
    ├── Todoform.jsx     # Formulário para criar tarefas
    ├── Search.jsx       # Campo de pesquisa
    └── Filter.jsx       # Filtro por status e ordenação
```

## Pré-requisitos

- **Node.js** (versão 18 ou superior) instalado.
- Gerenciador de pacotes **npm** (já vem com o Node.js).

## Como usar

1. Clone ou baixe este repositório e acesse a pasta do projeto:

```bash
cd todo
```

2. Instale as dependências:

```bash
npm install
```

3. Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

4. Abra no navegador o endereço exibido no terminal (geralmente `http://localhost:5173`).

## Scripts disponíveis

- `npm run dev` — inicia o servidor de desenvolvimento com hot reload.
- `npm run build` — gera a versão de produção na pasta `dist`.
- `npm run preview` — serve a versão de produção localmente para teste.
- `npm run lint` — executa o ESLint para verificar o código.

## Tecnologias utilizadas

- [React 19](https://react.dev/)
- [Vite 8](https://vite.dev/)
- ESLint para padronização de código

## Como funciona

Toda a lógica de estado fica no `App.jsx` usando `useState`. As tarefas são armazenadas em um array de objetos com `id`, `text`, `category` e `isCompleted`. Os componentes `Todoform`, `Search` e `Filter` recebem funções e estados via props para atualizar a lista em tempo real.
# To-Do-List-Basic
