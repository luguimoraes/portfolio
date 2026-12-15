# Regras deste repositório

## Repositório público: nada de dado de cliente

Este repositório e o site são públicos, e o histórico do Git também é: o que entra num commit continua visível mesmo depois de apagado.

- **Nunca** adicione dado de cliente: nome de cliente, de ambiente ou de pessoa do cliente, consulta SQL, tabela interna, print de sistema, planilha ou número de contrato. Case entra só com texto escrito para o público, sem identificar o cliente sem autorização dele.
- **Nunca** adicione segredo (senha, token, chave, string de conexão) nem dado pessoal de terceiros (e-mail, telefone, CPF).
- Não copie arquivos do repositório privado de trabalho para cá: reescreva o conteúdo para o público.
- Na dúvida, não publique e pergunte ao dono antes.
- Uma auditoria semanal confere todas as versões de todos os arquivos deste repositório.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
