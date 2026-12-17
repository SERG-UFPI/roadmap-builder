# Plano de implementação da Entrega 1: Fase I completa com o gate P.G1

Complementa `docs/plano-customizacao.md` e `docs/matriz-processo.md`. Itens marcados **(proposta)** são escolhas novas desta versão e podem ser discutidas pela equipe.

## 1. Resultado esperado

Um projeto real percorre no app: abertura da demanda, F1.A1 a F1.A5, gates F1.G1 e F1.G2, artefatos F1.DO1–DO3, decisão P.G1 e P.DO1, com issues sincronizadas no GitHub e gestores vendo o estágio de todos os projetos.

Fora da Entrega 1: atividades das Fases II a V, GitLab, agente de preenchimento e indicadores de prazo além da data prevista.

## 2. Ponto de partida (verificado no código)

- Backend FastAPI, SQLAlchemy e Alembic; os 46 testes existentes passam (Python 3.12).
- Frontend React 19 e Vite 8, que exige Node 20.19+ ou 22.12+.
- O `frontend/vercel.json` encaminha `/api` para o Render: frontend na Vercel, backend no Render.
- Push em `main` publica em produção na Vercel.
- `scripts/roadmap_builder.py` concentra o acesso ao GitHub; a CLI deve continuar funcionando.
- `SESSION_SECRET` tem valor padrão inseguro e as dependências Python não têm versão fixada.

## 3. Regras de trabalho

- **Branch de integração (proposta):** `develop`, com um branch por tarefa e pull request revisado; `main` só recebe versões validadas.
- **Funcionalidade nova** atrás da variável `PROCESS_ENABLED`; telas atuais continuam como legado.
- **Pronto** significa: critérios da tarefa atendidos, testes do backend sem chamadas reais ao GitHub, migração Alembic quando houver mudança de modelo, lint do frontend e documentação atualizada.
- **Segurança:** toda rota de projeto verifica o papel do usuário naquele projeto; há teste de acesso negado para cada uma; segredos só em variáveis de ambiente.

## 4. Desenho técnico (proposta)

### 4.1 Módulos novos em `backend/app`
- `process/`: carrega a definição e executa o motor, sem acessar rede.
- `providers/`: interface e adaptadores `github` e `fake` (testes).
- `sync/`: webhooks, fila e reconciliação.
- `artifacts/`: esquemas, versões, PDF e publicação.

### 4.2 Interface do provedor
- `create_repository(nome, arquivos)`
- `create_board(repo, campos)`
- `create_issue(repo, titulo, corpo, fase)` e `update_issue(ref, ...)`
- `set_board_fields(item, valores)`
- `grant_access(repo, login, permissao)`
- `commit_files(repo, arquivos, mensagem)`
- `list_changes(repo, desde)`

As referências guardadas são identificadores do provedor, nunca títulos.

### 4.3 Definição do processo (`process/piau/0.1.0.yaml`)
```yaml
version: 0.1.0
phases:
  - id: F1
    name: Exploração
    activities:
      - id: F1.A4
        name: Priorizar oportunidades com o cliente
        owner: patrocinador
        requires: [F1.A3]
        outputs: [F1.DO2]
        criteria:
          - id: c1
            text: Critérios de priorização e classificação registrados
        gate: F1.G1
    gates:
      - id: F1.G1
        answered_by: patrocinador
        options:
          sim: {release: [F1.A5]}
          nao: {close_project: true, require_justification: true}
```
Cada projeto guarda a versão com que nasceu.

### 4.4 Banco (PostgreSQL)
- `process_project`: cliente, repositório, board, versão do processo, situação, porte e risco. Tabela nova, sem alterar a `projects` legada.
- `project_member`: usuário ou login convidado, papel.
- `activity_instance`: código, ciclo, situação, referência da issue, data prevista; única por projeto, código e ciclo.
- `criterion_check`: critério, autor, data, evidência.
- `opportunity`: dor, ganho, dados, complexidade, riscos, pontuação, ordem.
- `artifact_version`: código, versão, conteúdo JSON, situação, commit.
- `gate_answer`, `committee_vote` e `committee_decision`.
- `audit_event`, `webhook_delivery`, `divergence` e `job`.

### 4.5 Estados
- **Atividade:** bloqueada, disponível, em andamento, aguardando validação, concluída, cancelada.
- **Projeto:** Fase I, aguardando P.G1, Fase II, encerrado. Na Entrega 1, a Fase II é só o estado, sem atividades.
- Retorno no fluxo cria o ciclo seguinte; o anterior não é apagado.

### 4.6 Papéis e permissões
- **Gestor e tech lead:** leem todos os projetos; são papéis do app, não do processo.
- **Coordenador:** abre projeto, gere equipe, conclui atividades, registra a decisão do Comitê.
- **Equipe técnica:** edita atividades e artefatos dos seus projetos.
- **Patrocinador:** preenche a demanda, prioriza, valida e vota.
- **Especialista de Domínio:** comenta e preenche o que lhe for atribuído.
- **Representante do PIAU:** vota no Comitê.

### 4.7 API (`/api/process`)
- `POST /projects`, `GET /projects`, `GET /projects/{id}`
- `PUT /projects/{id}/members`
- `GET /projects/{id}/activities`, `POST /activities/{id}/start` e `/complete`
- `PUT /activities/{id}/criteria/{criterio}`
- `GET` e `PUT /projects/{id}/artifacts/{codigo}`, `POST .../validate`
- `POST /projects/{id}/gates/{gate}`
- `POST /projects/{id}/decisions/P.G1/votes` e `POST .../decisions/P.G1`
- `GET /portfolio`, `GET /me/activities`
- `POST /api/webhooks/github`

### 4.8 No GitHub
- Um repositório privado e um Project por projeto, em organização configurável.
- Uma issue por atividade e ciclo, com identificador oculto no corpo.
- Campos do Project: Fase, Atividade, Ciclo, Situação, Responsável do processo, Data prevista.
- Artefatos em `docs/processo/<código>/`, com o JSON e o PDF.

## 5. Tarefas

### Onda 0: preparação
- **T01 Ambiente de desenvolvimento.** Fixar versões de Python e Node, dependências e `docker compose` com PostgreSQL. Aceite: um dev novo sobe o app e roda os testes seguindo o README.
- **T02 Integração contínua.** Testes, lint e build em cada pull request. Aceite: falha bloqueia o merge.
- **T03 Organização de teste e GitHub App** (precisa de administrador). Aceite: app instalado, permissões documentadas e chave fora do repositório.

### Onda 1: três frentes paralelas
Frente GitHub (depende de T03):
- **T11 Prova: autenticação.** Login e token de instalação, sem PAT. Aceite: cria e lê issue na organização de teste.
- **T12 Prova: inicialização.** Gerar o Template com cookiecutter no servidor, em revisão fixada **(proposta)**, pois o gerador de repositório do GitHub não preenche as variáveis. Aceite: repositório gerado passa nos testes do próprio Template; Project com os campos criado.
- **T13 Prova: sincronização.** Webhooks de issues e itens do Project. Aceite: relatório do que gera evento e do que exige consulta.

Frente processo (sem dependência do GitHub):
- **T21 Esquema e validador do YAML.** Aceite: rejeita referência inexistente, ciclo de pré-requisitos e gate sem saída.
- **T22 Definição da Fase I e P.G1.** Aceite: nomes e critérios iguais aos quadros do repositório `processo`.
- **T23 Motor de estados.** Aceite: testes para cada saída de F1.G1, F1.G2 e P.G1, incluindo novos ciclos.

Frente aplicação:
- **T31 Modelo de dados e migrações** (4.4). Aceite: sobe e desce em PostgreSQL; dados legados intactos.
- **T32 Papéis e convites** (4.6). Aceite: matriz de permissões coberta por testes, inclusive acesso negado.
- **T33 Fila de tarefas em PostgreSQL** com processo separado **(proposta)**. Aceite: tarefa repetida não duplica efeito.

### Onda 2: integração
- **T41 Provedor GitHub e provedor falso** (T11, T12). Aceite: mesmos testes de contrato nos dois.
- **T42 Abrir demanda** (T23, T31, T32, T41). Cria projeto, equipe, repositório, Project e issues da Fase I em tarefa retomável. Aceite: falha no meio e nova execução não duplicam nada.
- **T43 Sincronização** (T13, T41). Verificar assinatura, ignorar entrega repetida e reconciliar periodicamente. Aceite: issue fechada sem critérios gera divergência; evento perdido é recuperado.
- **T44 API de atividades e gates** (T23, T31, T32). Aceite: conclusão sem critérios marcados é recusada.

### Onda 3: telas e artefatos
- **T51 Portfólio:** projetos, fase, atividade atual, atraso e divergências (T42).
- **T52 Projeto:** linha do processo, atividades por ciclo e equipe (T44).
- **T53 Atividade:** critérios, evidências, ações e link para a issue; inclui "minhas atividades" (T44).
- **T54 F1.DO1:** dor, afetados, impacto, evidências, resultado esperado, sistemas, bases, participantes e Comitê.
- **T55 F1.DO2:** registro da oficina, uma linha por oportunidade, critérios com peso, ordem e problema prioritário.
- **T56 F1.DO3:** problema, linha de base, hipótese, perspectivas PerSpecML, riscos e incertezas.
- **T57 Versões, validação e publicação.** Aceite: versão validada é imutável e tem commit no repositório.
- **T58 PDF a partir do LaTeX.** Entrada do usuário escapada, sem `shell-escape`, em processo isolado. Aceite: caracteres especiais não quebram nem executam comandos.
- **T59 Comitê e P.DO1:** evidências com versão, votos, justificativa, condicionantes com responsável e prazo, porte e risco. Aceite: sem os três grupos não há decisão.

T54 a T56 dependem de T31 e T44; T57 também de T41; T59 de T57.

### Onda 4: colocar em uso
- **T61 Implantação:** backend, processo de tarefas, PostgreSQL com backup, HTTPS e recusa de iniciar com segredo padrão.
- **T62 Teste de ponta a ponta** na organização de teste, pelos caminhos de avançar, ajustar e encerrar.
- **T63 Piloto** com um projeto real e registro dos ajustes.

## 6. Decisões que o processo não define (com proposta)

- **Quem abre a demanda?** O Coordenador abre e convida o Patrocinador, que preenche o F1.DO1.
- **Votos divergentes no Comitê?** Os três grupos se manifestam, o Coordenador registra a decisão e as ressalvas; confirmar se há veto.
- **P.G1 "Ajustar" volta a qual atividade?** O Coordenador escolhe, e as posteriores são reabertas.
- **Demanda encerrada?** Repositório arquivado.
- **Permissão do cliente?** *Read*.
- **Roadmaps antigos?** Somente consulta, sem migração na Entrega 1.

## 7. Dependências externas

Administrador da organização de teste, hospedagem do worker e do PostgreSQL, e acesso dos devs a `SERG-UFPI/roadmap-builder` e ao Template.

## 8. Entregas seguintes (a detalhar ao fim da anterior)

- **E2:** Fase II e P.G2, com paralelismo e experimentos.
- **E3:** Fase III e P.G3, com backlog, iterações e pull requests.
- **E4:** Fases IV e V, P.G4, incidentes e releases.
- **E5:** GitLab on-premise e agente de preenchimento.
