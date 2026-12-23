# Perfis de deploy

Defaults de plataforma por perfil. Cobrem só o que o `devops` precisa saber para construir, empacotar e
publicar; frameworks e bibliotecas ficam no TRD do projeto. Infra e pipeline de todos os perfis ficam no
submodule `devops/`.

## Lambda TypeScript

**Quando:** API HTTP ou job serverless (API Gateway HTTP API, SQS, EventBridge Scheduler).

- Runtime: Node.js na versão LTS suportada pela Lambda (`nodejs24.x`), arm64
- Artefato: zip com bundle esbuild
- Testes e lint: Vitest; ESLint + Prettier
- Logger: Powertools for AWS Lambda (TypeScript)
- Referências: `backoffice-clients`, `backoffice-gerencial` (API)

## Lambda Python

**Quando:** agentes de IA (sem ADR; ver `agentes-de-ia.md`). Nos demais casos, só com ADR justificando a
exceção ao TypeScript (ex.: SDK ou ecossistema disponível apenas em Python).

- Runtime: versão de Python mais recente suportada pela Lambda, arm64
- Dependências e ambiente: `uv`
- Artefato: zip
- Testes e lint: pytest; Ruff (lint e formatação)
- Logger: Powertools for AWS Lambda (Python)
- Referência: `agents-whatsapp` (ADR 010)

## SPA estática

**Quando:** front-end servido como arquivos estáticos, sem renderização no servidor.

- Build: Vite; TypeScript strict
- Artefato: diretório estático publicado em S3 + CloudFront (sync + invalidação)
- Testes: Vitest; Playwright para ponta a ponta
- Referências: `backoffice-clients`, `backoffice-gerencial` (front)

Precisa de SSR? Não use este perfil — S3 + CloudFront não executa código de servidor. Use o perfil
container ou registre um perfil novo.

## Container

**Quando:** API ou processo de longa duração, SSR, streaming, ou carga que não cabe nos limites da Lambda.

- Artefato: imagem a partir de `Dockerfile` multi-stage, publicada no ECR
- Destinos: ECS ou Kubernetes. Os dois são aceitos; o TRD registra qual e por quê, e o
  `devops/AGENTS.md` define como publicar
- Imagem: base com versão fixa, usuário não root, só dependências de produção, tag igual à da release
  (nunca `latest`) e nenhum segredo no build
- Linguagem: TypeScript em Node.js LTS. Python nas mesmas condições do perfil Lambda Python, com `uv`,
  Ruff e pytest
- Logger: JSON estruturado em stdout; a biblioteca fica no TRD (Powertools é para Lambda)
- Saúde: um endpoint de liveness, sem dependências externas, e um de readiness, que indica se a instância
  pode receber tráfego
- Encerramento: tratar `SIGTERM`, parar de aceitar trabalho e concluir o que está em andamento dentro do
  prazo do orquestrador (30 s por padrão no ECS e no Kubernetes)
- Escala: sem estado no processo nem em disco local; CPU e memória definidas; em PRD, ao menos 2
  instâncias, ou o motivo de usar 1 no TRD
- Permissões AWS: task role no ECS; IRSA ou equivalente no Kubernetes. Sem chave estática quando a
  plataforma permitir

| | ECS | Kubernetes |
|---|---|---|
| Health check | target group do ALB e health check do container | `livenessProbe` e `readinessProbe` |
| Segredos (origem no SSM) | `secrets` da task definition | Secret criado no deploy ou por operador |
| Escala | Service Auto Scaling | HorizontalPodAutoscaler |
| Definição | Terraform no `devops` | Kustomize (base + overlay por ambiente) no `devops` |

Os defaults acima ainda não foram validados em um projeto novo: o primeiro a usar este perfil deve
revisar esta seção.
