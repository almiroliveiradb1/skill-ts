# TypeScript API Generator Skill

Skill para o chat que auxilia na inicialização de APIs TypeScript com arquitetura, banco de dados e testes.

## Estrutura

- `skill.json`: metadados da skill e caminhos de entrada/saída.
- `input-schema.json`: esquema JSON para os dados de entrada (`userPrompt`, `workspaceRoot`).
- `output-schema.json`: esquema JSON para o estado e variáveis de saída do fluxo.
- `subagents/`
  - `supervisor.prompt.md`: orquestrador principal.
  - `scaffold.prompt.md`: subagente responsável pela estrutura de pastas e arquitetura.
  - `database.prompt.md`: subagente responsável pela configuração de banco de dados e ORM.
  - `tester.prompt.md`: subagente responsável pela configuração de testes.

## Como funciona

1. O `entrypoint` da skill é `subagents/supervisor.prompt.md`.
2. O supervisor roteia a execução para um subagente com base no estado atual:
   - se a arquitetura não estiver definida, chama `scaffold-agent`;
   - se o banco de dados não estiver configurado, chama `database-agent`;
   - se a geração de testes não estiver definida, chama `test-agent`;
   - ao final, encerra com `END`.
3. Cada subagente atualiza o estado e retorna ao supervisor.

## Uso

- Certifique-se de que o skill runtime suporta `node-ts`.
- Use o chat para invocar a skill com uma intenção de geração de API TypeScript.
- O skill recebe `userPrompt` e `workspaceRoot` como entrada.

## Como usar a skill no chat

1. Abra o chat do VS Code.
2. Selecione a skill `TypeScript API Generator` (ID `ts-api-generator`) se ela estiver disponível.
3. Digite um comando claro, por exemplo:
   - `Crie uma API TypeScript com Express, PostgreSQL e testes`
   - `Gere uma aplicação API em TypeScript com rota CRUD e persistência em banco`
4. O runtime usará o `userPrompt` como sua intenção e `workspaceRoot` como o diretório onde os arquivos serão gerados.

## Observações

- O arquivo `skills_ts-api-generator_skill.json` foi removido para evitar duplicação de metadados.
- Os prompts dos subagentes foram renomeados para nomes padrão compatíveis com o runtime.
