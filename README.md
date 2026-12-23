# vtsis-plugins

Marketplace de plugins Claude Code do time (repo `vtsis-io/ai-agent-extensions`). Plugins
disponíveis:

- **project-starter** — padrões do time para iniciar projetos: estrutura de repositório com
  o submodule `devops`, convenção `AGENTS.md`, documentação (TRD, ADRs, PRDs, OpenSpec),
  regras invariantes, defaults de plataforma por perfil de deploy e regras para agentes de
  IA. Framework, ORM e
  estrutura interna de pastas ficam no TRD de cada projeto.
- **iac-provision** — provisiona infraestrutura AWS (Terraform + Terragrunt) seguindo os
  padrões já estabelecidos no repositório do projeto (Lambda, API Gateway, SQS, Cognito,
  EventBridge, etc.).
- **uso-geral** — skill `brainstorm`: amadurece a ideia e levanta requisitos antes de
  especificar ou implementar. *(externo)*
- **spec-driven-development** — skills `escrever-prd` (PRDs em `docs/prds/`) e `escrever-trd`
  (TRD em `docs/trd.md` e, no Modo Decision, ADRs em `docs/adrs/`). *(externo)*

Fluxo típico: `brainstorm` → `escrever-prd` → `escrever-trd` (TRD e ADRs) → OpenSpec. As skills
externas citam o `sdd-especificar`, que não faz parte deste marketplace; aqui essa etapa é o
OpenSpec, conforme o `project-starter`.

## Instalação

Em cada máquina:

```
/plugin marketplace add vtsis-io/ai-agent-extensions
/plugin install project-starter@vtsis-plugins
/plugin install iac-provision@vtsis-plugins
/plugin install uso-geral@vtsis-plugins
/plugin install spec-driven-development@vtsis-plugins
```

Depois de instalado, os skills disparam automaticamente quando o Claude Code identificar
um contexto relevante (ex: "quero iniciar um projeto novo", "cria uma lambda nova").

## Estrutura do repo

```
.claude-plugin/
  marketplace.json                # manifesto do marketplace
plugins/
  project-starter/
    .claude-plugin/
      plugin.json                 # manifesto do plugin
    skills/
      project-starter/
        SKILL.md                  # obrigatório (repo, AGENTS.md, docs, regras) + defaults + livre
        references/
          perfis-de-deploy.md     # Lambda TS, Lambda Python, SPA estática, container
          agentes-de-ia.md        # regras para agentes, somadas a qualquer perfil
  iac-provision/
    .claude-plugin/
      plugin.json
    skills/
      iac-provision/
        SKILL.md                  # provisiona AWS via Terraform/Terragrunt
        references/
          module-conventions.md
          terragrunt-template.hcl
        evals/
          evals.json
```

## Plugins externos

`uso-geral` e `spec-driven-development` são de Fabricio Veronez
([harness-publico](https://github.com/fabricioveronez/harness-publico)). O repositório de origem
não declara licença, então o conteúdo não é copiado para cá: o `marketplace.json` aponta para ele
(`git-subdir`) com o commit fixado em `sha`. Para atualizar, revise o diff na origem e troque o
`sha` das duas entradas via PR. Confira se a versão no `plugin.json` de origem também mudou: é ela
que identifica o plugin instalado, e sem mudança as máquinas podem não receber o conteúdo novo.

## Evoluindo os padrões

Mudança de padrão é PR neste repo, com a versão do plugin incrementada em `plugin.json` e no
`marketplace.json` — sem bump de versão as máquinas já instaladas não recebem a atualização.
Perfil de deploy novo só quando exige empacotamento ou pipeline diferente no `devops`;
escolhas de biblioteca ficam nos TRDs dos projetos. Depois do merge, cada máquina recebe a
atualização no próximo `/plugin marketplace update`.
