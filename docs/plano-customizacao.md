# Plano: roadmap-builder como ferramenta de gestão do processo PIAU

## Diagnóstico
- **processo:** 5 fases, 23 atividades, 15 artefatos, decisões P.G1–P.G4 (avançar, ajustar, encerrar), retornos e proporcionalidade. Os BPMN em `bpmn/fases/piau/` ainda não estão consolidados.
- **roadmap-builder:** cria milestones, labels, issues e Project v2; tem login GitHub e dashboards. É um provisionador com leitura, sem motor de processo.
- **Template:** é a base do repositório de código de cada solução (F2.DS1, F3.DS1).

## Lacunas e riscos no código atual
- O backlog (43 issues, M1–M5) segue o processo antigo, não os 23 quadros do PIAU.
- Não há estados de fase, decisões do Comitê, artefatos, papéis do PIAU nem perfil de cliente.
- As issues são identificadas pelo título, o que quebra com renomeações e novos ciclos.
- A atualização de datas lê só os 100 primeiros itens do Project; os dashboards, até 300 issues.
- Cada projeto só é visível em detalhe para quem o criou.

## Arquitetura proposta
- **GitHub:** fonte da verdade de tarefas, responsáveis, status, datas e PRs.
- **Banco do app (PostgreSQL):** definição versionada do processo, instâncias, decisões, papéis, auditoria e cache.
- **Interface de provedor:** isola o GitHub. No GitLab Free faltam épicos, iterações e dependências com bloqueio (confirmar na versão escolhida), então a regra do processo fica no app.
- **Sincronização:** GitHub App, webhooks e reconciliação periódica, no lugar de PAT individual e cache de 60 s.
- **Mapeamento:** um repositório e um Project por projeto; atividade = issue; itens do backlog = sub-issues; fase e gate = campos do Project.

## Etapas
1. **Fundação:** matriz processo → funcionalidade → recurso GitHub/GitLab; decisões abaixo; provas de conceito da API.
2. **Processo como dados:** YAML versionado com fases, atividades, entradas, saídas, critérios, papéis e gates.
3. **Plataforma:** interface de provedor, GitHub App, webhooks, identificadores estáveis e acesso por papel.
4. **Fluxo completo:** abrir demanda (inicializando repositório e Project a partir do Template), liberar atividades, concluir por critérios, decidir nos gates, iterar e encerrar.
5. **Artefatos:** estado, versão, aprovação e vínculo com a atividade que os produz e as que os usam.
6. **Visões:** para gestores e tech leads, o estágio de todos os projetos no processo (fase, atividade, gate, atrasos e bloqueios); além de minhas atividades, quadro do projeto, backlog da Fase III, painel do Comitê e indicadores.
7. **Piloto:** um projeto real, ajustes e migração dos roadmaps existentes.

A primeira entrega útil é a Fase I completa, com o gate P.G1, atravessando as etapas 2 a 6.

## Decisões para você comentar (com minha sugestão)
- **Contas no GitHub (definido):** clientes terão conta. Issues poderão ser atualizadas direto no GitHub, por preferência do dev, e o app refletirá a mudança; gestores e tech leads acompanham pelo app o estágio de todos os projetos no processo. A definir: que permissão o cliente terá nos repositórios.
- **Preenchimento dos artefatos (definido):** formulários no app, com PDF e cópia versionada no repositório; o LaTeX vira modelo de saída. Em versão posterior, um agente no repositório poderá apoiar o preenchimento.
- **Mudanças feitas direto no GitHub (definido):** o roadmap-builder sincroniza; aceita as de tarefas comuns e sinaliza divergência em gates e conclusões.
- **Tecnologia (definido):** manter e evoluir FastAPI e React, revendo a hospedagem (frontend na Vercel, backend no Render) por causa de webhooks, tarefas em segundo plano e GitLab on-premise.
- **Criação do repositório (definido):** na Fase I, a partir do Template, para a demanda ter onde registrar issues. O roadmap-builder integra o Template e inicializa o projeto em alto nível: repositório, Project, campos, labels, milestones e issues.
- **Repositório do roadmap-builder (definido):** hoje o remoto é `SERG-UFPI/roadmap-builder`; futuramente haverá fork.

## Base desta análise
Leitura do código e dos documentos, com o frontend e os testes vistos só em parte; nada foi executado.
