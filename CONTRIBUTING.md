# Guia de contribuição

1. Abra uma issue com objetivo e critérios de aceite.
2. Atualize main (`git switch main` e `git pull --ff-only`).
3. Crie uma branch (`git switch -c feat/nome-da-tarefa`).
4. Revise o diff, execute as verificações locais disponíveis e faça commits pequenos.
5. Envie a branch e abra um pull request vinculando a issue.
6. Solicite revisão quando houver colaboradores e aguarde o CI disponível antes do merge.

## Convenções

Branches: `feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.

Conventional Commits: `tipo(escopo opcional): descrição`. Tipos: feat, fix, docs, refactor, test, chore, ci, build, style. Exemplo: `feat(auth): adicionar validação de login`.

## Critérios de conclusão

- Critérios de aceite atendidos e verificações disponíveis aprovadas.
- Documentação atualizada quando necessário.
- PR descreve mudanças, validações e limitações.
- Nenhuma credencial ou dado pessoal publicado. Reporte vulnerabilidades privadamente.
