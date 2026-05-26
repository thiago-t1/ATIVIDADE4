# Alunos App

Projeto Angular desenvolvido para consumir uma API de alunos. A aplicação permite listar alunos, ver detalhes, consultar disciplinas e editar os dados de um aluno.

# Autor

```THIAGO XAVIER RA:240108```

## Como Rodar

Instale as dependências:

```bash
npm install
```

Inicie o projeto:

```bash
npm.cmd start
```

Depois acesse:

```text
http://localhost:4200/alunos
```

## API Utilizada

A API principal está hospedada em:

```text
https://two0261-frontend.onrender.com
```

No Angular, as chamadas usam `/api` porque existe um proxy configurado no arquivo `proxy.conf.json`. Isso evita problema de CORS durante o desenvolvimento.

Endpoints usados:

```text
GET /alunos
GET /alunos/:ra
GET /alunos/:ra/disciplinas
PUT /alunos/:ra
```

## Rotas

As rotas ficam em `src/app/app.routes.ts`.

```ts
{ path: 'alunos', component: AlunoListaComponent }
{ path: 'alunos/:ra', component: AlunoDetalheComponent }
{ path: 'alunos/:ra/disciplinas', component: AlunoDisciplinasComponent }
{ path: 'alunos/:ra/editar', component: AlunoEditarComponent }
```

O `:ra` é um parâmetro da URL. Por exemplo, `/alunos/1` abre os detalhes do aluno com RA 1.

## Serviço

O serviço fica em `src/app/services/aluno.service.ts`.

Ele centraliza as chamadas para a API:

```ts
obterTodos()
obterPorRa(ra)
obterDisciplinas(ra)
atualizar(ra, dados)
```

Os componentes não chamam a API diretamente. Eles usam o `AlunoService`.

## Interfaces

As interfaces ficam em `src/app/models/aluno.model.ts`.

Elas definem o formato dos dados usados no projeto:

```ts
export interface Aluno {
  _id?: string;
  ra: string;
  nome: string;
  disciplinas: Disciplina[];
}
```

```ts
export interface Disciplina {
  codigo: string;
  nome: string;
  professor: string;
}
```

## Componentes

Os componentes ficam em `src/app/components`.

- `aluno-lista`: mostra todos os alunos usando `GET /alunos`.
- `aluno-detalhe`: mostra os dados de um aluno usando `GET /alunos/:ra`.
- `aluno-disciplinas`: mostra as disciplinas usando `GET /alunos/:ra/disciplinas`.
- `aluno-editar`: possui formulário para alterar aluno usando `PUT /alunos/:ra`.

## Variáveis Importantes

Nos componentes existem variáveis para controlar a tela:

```ts
carregando = true;
erro = '';
alunos: Aluno[] = [];
```

`carregando` controla a mensagem de carregamento.

`erro` guarda mensagens caso a API falhe.

`alunos`, `aluno` e `disciplinas` guardam os dados recebidos da API.

