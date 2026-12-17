# Matriz processo → roadmap-builder → GitHub/GitLab

Primeira versão, para revisão. Complementa o [plano](plano-customizacao.md).

**Fontes** (repositório `processo`): quadros de atividades (`documento-principal/chapters/anexo-quadros-atividades.tex`) e fluxos em `bpmn/fases/piau/`, ainda não consolidados. As colunas de ferramenta são **propostas**; os recursos do GitHub e do GitLab ainda precisam ser confirmados nas provas de conceito.

## Regras gerais

- Cada atividade é uma issue com identificador estável (ex.: `F1.A3`) e ciclo (1, 2, ...), e não é reconhecida pelo título.
- Um retorno no fluxo abre um novo ciclo da atividade, preservando o histórico do anterior.
- Uma atividade só é concluída quando os critérios do quadro estão marcados no app, com evidência quando houver.
- Fechar a issue no GitHub sem os critérios atendidos gera divergência, não conclusão.
- Gates e decisões são registrados no app; o GitHub recebe o reflexo (campo e comentário).
- Artefatos: formulário no app, com PDF e cópia versionada no repositório.
- "Responsável" é o papel que responde pela atividade. Com `*`, o quadro não o nomeia de forma explícita e a indicação é proposta.

## Equivalência de recursos

| Conceito | GitHub | GitLab (Free on-premise, a confirmar) |
|---|---|---|
| Projeto de solução | repositório + Project v2 | projeto + board |
| Atividade | issue | issue |
| Item de backlog | sub-issue | task ou issue vinculada |
| Fase | milestone + campo do Project | milestone + label |
| Situação, gate, ciclo | campos do Project | labels (campos e labels com escopo são pagos) |
| Dependência | dependência entre issues | link simples; o bloqueio fica no app |
| Portfólio | Projects consultados pelo app | grupo consultado pelo app |
| Revisão e evidência | pull request, Actions | merge request, CI |
| Ambientes e versões | environments, releases | environments, releases |

## Atividades

### Fase I – Exploração

| Atividade | Responsável | No app | No GitHub | Saída |
|---|---|---|---|---|
| F1.A1 Registrar a demanda e constituir o Comitê Gestor | Patrocinador | abertura da demanda, membros do Comitê e equipe | cria repositório (Template), Project e issues da fase | F1.DO1 |
| F1.A2 Realizar oficina de exploração | Coordenador | registro de participantes e oportunidades | issue | F1.DO2 (início) |
| F1.A3 Analisar dados, ganho potencial e riscos | Eng. de Dados | ganho, dados, complexidade e riscos por oportunidade | issue | F1.DO2 |
| F1.A4 Priorizar oportunidades com o cliente | Patrocinador | priorização e validação do mapa | issue | F1.DO2 |
| F1.A5 Detalhar o problema prioritário | Coordenador | formulário e validação do cliente | issue | F1.DO3 |

### Fase II – Viabilidade e Concepção

| Atividade | Responsável | No app | No GitHub | Saída |
|---|---|---|---|---|
| F2.A1 Realizar Rapid Review e planejar experimentos | Eng. de ML | formulário e lista de experimentos | issue; sub-issue por experimento | F2.DO1, F2.DO2 (início) |
| F2.A2 Analisar e preparar os dados | Eng. de Dados | seção de dados do relatório | issue, pull requests | F2.DO2, dados versionados |
| F2.A3 Conduzir experimentos de viabilidade | Eng. de ML | resultado de cada experimento | sub-issues, pull requests | F2.DO2 |
| F2.A4 Especificar a solução | Coordenador e Eng. de Software | formulário e anexos de mockups | issue | F2.DO3 |
| F2.A5 Validar a concepção com o cliente | Patrocinador* | validação e ajustes classificados | issue, comentários | F2.DO3 |
| F2.A6 Consolidar evidências e riscos | Coordenador | conclusão de viabilidade e registro de riscos | issue | F2.DO2, F2.DO3 |
| F2.A7 Planejar o MVP | Coordenador | escopo, critérios de aceite e dependências do cliente | issue | F2.DO4 |

F2.A2–A3 (viabilidade) e F2.A4–A5 (concepção) correm em paralelo depois de F2.A1.

### Fase III – Desenvolvimento do MVP

| Atividade | Responsável | No app | No GitHub | Saída |
|---|---|---|---|---|
| F3.A1 Preparar ambiente e refinar backlog | Coordenador (backlog), MLOps (ambientes) | configuração do backlog e checklist de ambiente | sub-issues, iterações, Actions | F3.DO1, F3.DS1–DS3 |
| F3.A2 Construir incremento do MVP | Equipe técnica* | backlog e andamento da iteração | sub-issues, pull requests, Actions | incremento, F3.DO2 |
| F3.A3 Validar incremento com o cliente | Coordenador* | aceite ou ajuste por item, com data | sub-issues atualizadas | F3.DO1 |
| F3.A4 Verificar qualidade e fechar o MVP | Coordenador | checklist com evidências e aceite | release candidata, environment de homologação | F3.DO2, F3.DO3, F3.DS4 |

### Fase IV – Piloto Controlado

| Atividade | Responsável | No app | No GitHub | Saída |
|---|---|---|---|---|
| F4.A1 Planejar e preparar o piloto | Coordenador | plano, linha de base e critérios de interrupção | issue, environment de piloto | F4.DO1, F4.DS1, F4.DS2 |
| F4.A2 Executar e monitorar o piloto | Eng. de MLOps | indicadores e incidentes | issues de incidente e correção | F4.DS2, F4.DS3 |
| F4.A3 Analisar resultados e validar com o cliente | Coordenador | relatório e validação | issue | F4.DO2 |

### Fase V – Entrega e Habilitação Técnica

| Atividade | Responsável | No app | No GitHub | Saída |
|---|---|---|---|---|
| F5.A1 Preparar liberação e plano de operação | Eng. de MLOps | plano de operação e teste de reversão | release | F5.DO1 |
| F5.A2 Implantar a solução em produção | Operação do cliente* | verificações pós-implantação | deployment em produção | F5.DS1, F5.DO2 (início) |
| F5.A3 Conduzir operação assistida e medir o ganho | Eng. de MLOps (ganho: Coordenador) | ganho apurado e incidentes em aberto | issues de incidente | F5.DS2, F5.DO2 |
| F5.A4 Transferir conhecimento e formalizar o aceite | Coordenador | capacitações, lições e aceite do Patrocinador | issue; encerra o Project | F5.DO2 |

## Gates das fases

| Gate | Sim | Não |
|---|---|---|
| F1.G1 Há oportunidade priorizável? | F1.A5 | demanda encerrada com justificativa |
| F1.G2 Detalhamento validado pelo cliente? | P.G1 | novo ciclo de F1.A5 |
| F2.G1 Evidências suficientes e consistentes? | F2.A7 | insuficientes: novo ciclo a partir de F2.A1; inviável: recomendação de encerramento ao Comitê |
| F3.G1 Incremento validado e escopo concluído? | F3.A4 | novo ciclo de F3.A2 |
| F3.G2 Critérios de qualidade e aceite atendidos? | P.G3 | volta a F3.A2 |
| F4.G1 Critério de interrupção acionado? | pausa e volta a F4.A1 | F4.A3 |
| F4.G2 Ajustes pontuais necessários? | volta a F4.A2 | P.G4 |
| F5.G1 Solução estável e transferência aceita? | projeto encerrado | volta a F5.A3 |

## Decisões do Comitê Gestor (P.DO1)

Os três grupos (PIAU, Coordenador e cliente) precisam se manifestar. O app registra decisão, justificativa e condicionantes, e só então libera a fase seguinte.

| Ponto | Avançar | Ajustar | Encerrar |
|---|---|---|---|
| P.G1 | Fase II | Fase I | projeto encerrado com justificativa |
| P.G2 | Fase III | Fase II | idem |
| P.G3 | Fase IV | Fase III | idem |
| P.G4 | Fase V | novo ciclo na Fase III | idem |

No P.G1 o Comitê também calibra a proporcionalidade (porte e risco), revista a cada ponto. Projeto de natureza analítica pode ser concluído ao fim da Fase II.

## Cobertura dos artefatos

Os 15 artefatos: P.DO1; F1.DO1–DO3; F2.DO1–DO4; F3.DO1–DO3; F4.DO1–DO2; F5.DO1–DO2. O F3.DO1 é o próprio backlog; o app guarda só sua configuração.

## A definir

1. **Permissão do cliente nos repositórios.** Sugestão: papel *Read*, que já permite ler e comentar issues; validações e votos ficam no app.
2. **Organização do GitHub** onde os projetos serão criados, e uma de teste para as provas de conceito.
3. **Demandas encerradas na Fase I:** arquivar ou manter o repositório criado.
4. **Proporcionalidade:** o que o Coordenador pode simplificar sem decisão do Comitê.
