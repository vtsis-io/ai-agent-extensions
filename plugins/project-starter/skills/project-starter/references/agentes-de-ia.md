# Agentes de IA

Capacidade opcional, somada a qualquer perfil de deploy: o agente roda em Lambda ou container e usa os
defaults do perfil escolhido. Leia quando o projeto tiver um LLM que decide passos ou chama tools. Para
uma chamada única a um modelo (resumir, classificar), valem só as regras de custo, logs e avaliação.

Referência: `agents-whatsapp` (Lambda Python).

## Onde rodar

| Situação | Perfil |
|---|---|
| Tarefa curta, disparada por fila, webhook ou agenda | Lambda |
| Execução que pode passar de 15 minutos (limite da Lambda) | Container |
| Streaming da resposta ou conexão aberta com o front | Container |
| Baixo volume, com custo ocioso perto de zero | Lambda |

- O API Gateway HTTP API encerra a requisição em 30 s. Se o agente puder passar disso, responda na hora,
  processe por fila e entregue o resultado depois.
- Front + API: o agente é uma unidade deployável própria, separada da API de negócio. O front nunca chama
  o provedor do modelo diretamente.

## Linguagem

TypeScript ou Python, sem ADR. Registre a escolha e o motivo no TRD. A liberação vale só para a unidade
do agente; a API e o front do mesmo projeto seguem o default do perfil.

Python: `uv`, Ruff, pytest e type hints.

## Obrigatório

**Limites**
- Teto de passos, de tokens e de tempo por execução, imposto em código. Ao atingir o teto, o agente encerra
  com resposta segura ou passa para uma pessoa.
- Limite de uso por usuário ou cliente, e alarme de custo.

**Tools**
- Tools parametrizadas, com regra de negócio e schema no código. O modelo nunca gera SQL, comando de shell
  ou URL para execução direta.
- Permissão mínima por agente (IAM role na Lambda e no ECS; IRSA ou equivalente no Kubernetes).
- Autorização conferida na tool, com a identidade da sessão, nunca com um identificador informado pelo
  modelo.
- Escrita idempotente e só depois da confirmação do usuário. Ação irreversível ou de alto impacto exige
  aprovação de uma pessoa.

**Conteúdo não confiável**
- Mensagem do usuário, documento, página e resultado de tool são dados, nunca instruções. A proteção
  contra prompt injection fica nas permissões e no código, não só no prompt.

**Falhas**
- Falha de integração nunca vira valor inventado: vira "não consegui consultar agora" ou passagem para uma
  pessoa. Erro de tool volta ao modelo como erro, sem ser omitido.
- Erro transitório (throttling, timeout) tem retry com backoff. Em processamento por fila, use DLQ com
  alarme e consumo idempotente.

**Observabilidade e privacidade**
- Por execução: id de correlação, modelo, tokens, custo, latência, tools chamadas e motivo de parada.
- Nunca registrar o conteúdo integral das mensagens nem dado pessoal. Definir no TRD a retenção do
  histórico e em que região ou país o provedor processa os dados.

**Avaliação**
- Testes unitários das tools e dos limites, com o modelo simulado, no pipeline.
- Evals com o modelo real em `tests/evals`, cobrindo os casos do PRD, fora do escopo e tentativas de
  manipulação. Obrigatórias antes de PRD quando mudar prompt, modelo ou tool; não rodam a cada tag, por
  causa do custo.
- Prompts versionados no repositório e id do modelo em configuração.

## Livre — decidido no TRD

Provedor e modelo, framework de agentes ou SDK direto, memória, busca em documentos (RAG), MCP e
ferramenta de tracing. Mantenha o provedor atrás de uma interface interna fina. Escolha difícil de reverter
vira ADR.
