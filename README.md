# 🧠 Super Simulado (Simulab)

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)

Painel web para **montar simulados, importar provas e praticar por matéria**. Você escolhe matéria, nível e quantidade, faz a prova, vê o gabarito comentado alternativa por alternativa e **refaz só o que errou**.

![Demonstração](docs/demo.gif)

| Montar o simulado | Fazer a prova | Gabarito comentado |
|---|---|---|
| ![Início](docs/inicio.png) | ![Prova](docs/prova.png) | ![Resultado](docs/resultado.png) |

## Funcionalidades
- Filtro por matéria, nível (básico, médio, avançado) e quantidade de questões
- Correção na hora, com explicação de cada alternativa e botão **Reforçar erros**
- Gráfico de temas que mais precisam de reforço, por matéria
- Importação de provas `.txt`/`.csv` (o servidor converte o texto em questões) e editor em lote
- Exportação das questões em `.txt`
- Tema claro/escuro e senha para criar e remover simulados

## Como rodar
Requisito: Node.js 18+.

```bash
npm install
npm start          # abre em http://localhost:3000
```
No Windows, `start.bat` faz os dois passos.

Crie um `.env` (não versionado) para definir porta e senhas:
```
PORT=3000
CREATE_PASSWORD=defina-uma-senha
DELETE_PASSWORD=defina-uma-senha
```

## Estrutura
- `public/` — interface (HTML, CSS e JavaScript puro)
- `server.js` — API Express
- `subjects/` — banco de questões por matéria (JSON)
- `prompt.txt` — modelo de prompt para gerar provas no formato de importação

## Stack e decisões
Sem banco externo: as questões ficam em arquivos JSON por matéria, o que torna o projeto fácil de rodar e de versionar. A interface é JavaScript puro, sem framework.
