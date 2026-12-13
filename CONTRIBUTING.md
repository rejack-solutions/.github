# Como trabalhamos na REJACK Solutions

Este guia vale para **todos os repositórios** da organização: `mesa-livre-frontend`, `mesa-livre-backend`, `reservaki-frontend`, `reservaki-backend`, `contexto` e este `.github`. As regras de cada produto (comandos, testes, definição de pronto) ficam no `AGENTS.md` e no `README.md` do repositório.

O contexto da empresa (quem somos, os produtos, o fluxo completo, a infraestrutura e as decisões) fica no repositório [`contexto`](https://github.com/rejack-solutions/contexto), que é privado. Regra ou decisão nova da empresa é registrada lá; o padrão de branches abaixo é a decisão E0003.

## Branches

O padrão foi fechado em 13/12/2026. Só existem estas branches:

| Branch | Para que serve |
|---|---|
| `main` | Produção. Só recebe a `dev`, num PR de release, quando os sócios decidem publicar. |
| `dev` | Integração do time. Só recebe PR das branches dos sócios. |
| `dev-jadson` | O trabalho do Jadson Rocha. |
| `dev-redivo` | O trabalho do Pedro Redivo. |
| `dev-fleck` | O trabalho do Pedro Fleck. |

```
main  ←  dev  ←  dev-jadson
              ←  dev-redivo
              ←  dev-fleck
```

- **Não existem outras branches.** Nada de branch por tarefa ou por correção (`dev-jadson-f15-1`, `feature/...`, `fix/...`, `claude/...`).
- Todo trabalho, de pessoa ou de agente de IA, vai na branch do sócio que pediu e segue por PR para a `dev`.
- Cada sócio cria a própria branch, a partir da `dev`. Ninguém cria a branch de outro sócio.
- A única exceção são as branches que o Dependabot abre sozinho para atualizar dependências.

## Passo a passo

```bash
git checkout dev-jadson && git pull         # a sua: dev-jadson, dev-redivo ou dev-fleck
git fetch origin && git merge origin/dev    # sempre parta da dev atualizada
# ... trabalha, commita ...
git push                                    # e abre PR para dev
```

Na primeira vez, crie a sua a partir da `dev`:

```bash
git checkout -b dev-redivo origin/dev && git push -u origin dev-redivo
```

## Regras

- Ninguém commita direto na `main` nem na `dev`: tudo entra por PR.
- Nunca `push --force`.
- Commits pequenos, em português: `feat: ...`, `fix: ...`, `docs: ...`, `build: ...`.
- App e API do mesmo produto sobem juntos, com a mesma versão (SemVer), e a API entra antes do app.
