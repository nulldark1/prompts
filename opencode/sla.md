# IMPLEMENTAÇÃO: ECC + MASTER ORCHESTRATOR NO OPENCODE

Quero transformar meu OpenCode em um ambiente avançado de desenvolvimento multiagente, utilizando como base principal o repositório:

https://github.com/affaan-m/ECC

O ECC (Everything Claude Code) será nossa principal referência e base de implementação. Ele já possui agentes, skills, comandos, hooks, memória, workflows e mecanismos de aprendizado contínuo.

Não quero recriar funcionalidades que já existem nesse projeto.

## ETAPA 1 — AUDITORIA DO ECC

Analise profundamente o repositório oficial:

https://github.com/affaan-m/ECC

Priorize os seguintes diretórios e documentos:

- `.opencode/`
- `agents/`
- `skills/`
- `commands/`
- `hooks/`
- `rules/`
- `.opencode/MIGRATION.md`
- `.opencode/README.md`
- `README.md`

Identifique exatamente quais funcionalidades possuem implementação compatível com OpenCode e quais dependem de adaptações.

Não confunda suporte a Claude Code com suporte nativo a OpenCode.

## ETAPA 2 — INSTALAÇÃO COMPLETA DO ECC

Configure o ECC no meu ambiente OpenCode utilizando o procedimento oficial mais atualizado.

Avalie a instalação completa pelo target OpenCode, incluindo:

- Agentes especializados.
- Skills.
- Commands.
- Instructions.
- Plugin.
- Hooks.
- Ferramentas personalizadas.
- Workflows.
- Memória e aprendizado contínuo, quando suportados.

Considere o procedimento oficial de build do plugin antes da instalação completa.

Não utilize somente a instalação npm do plugin como se ela disponibilizasse automaticamente todos os agentes e comandos.

Preserve minhas configurações atuais e faça backup antes de modificá-las.

## ETAPA 3 — MASTER ORCHESTRATOR

Depois de integrar o ECC, crie um agente principal chamado `master-orchestrator`.

Esse agente deverá funcionar como coordenador inteligente de toda a equipe.

Sua função será:

1. Analisar cada solicitação.
2. Elaborar um plano de execução.
3. Identificar os agentes ECC adequados.
4. Delegar tarefas aos subagentes.
5. Executar atividades independentes em paralelo.
6. Coordenar tarefas que dependem umas das outras.
7. Avaliar os resultados.
8. Solicitar correções quando necessário.
9. Executar testes e verificações.
10. Entregar o resultado consolidado.

Aproveite o comando `/orchestrate` do ECC e sua infraestrutura existente. Não crie um segundo sistema de orquestração redundante.

## ETAPA 4 — INTELIGÊNCIA NA DELEGAÇÃO

O orquestrador deverá escolher os agentes conforme a natureza da tarefa.

Exemplos:

- Arquitetura: architect.
- Planejamento: planner.
- Desenvolvimento: agentes especializados disponíveis.
- Revisão: code-reviewer.
- Segurança: security-reviewer.
- Testes: tdd-guide e e2e-runner.
- Banco de dados: database-reviewer.
- Correção de compilação: build-error-resolver.
- Documentação: doc-updater.

Utilize os agentes realmente existentes no catálogo instalado. Não invente nomes ou capacidades.

Não invoque todos os agentes em todas as tarefas.

## ETAPA 5 — PESQUISA DE REPOSITÓRIOS COMPLEMENTARES

Além do ECC, pesquise outros projetos relevantes no GitHub.

Procure especialmente:

- Sistemas avançados de orquestração multiagente.
- Agent Teams.
- Sistemas de memória persistente.
- Skills especializadas em programação.
- Agentes de pesquisa e desenvolvimento.
- Sistemas de revisão independente de código.
- Ferramentas de automação e verificação.

Avalie se algum projeto oferece funcionalidades realmente superiores ou complementares ao ECC.

Não instale recursos redundantes.

## ETAPA 6 — CONFIGURAÇÃO E INTEGRAÇÃO

Utilize os mecanismos oficiais do OpenCode.

Verifique:

- `opencode.json`.
- Configuração de agentes.
- Configuração de comandos.
- Diretórios de skills.
- Plugins.
- Permissões.
- Instruções globais e locais.
- Compatibilidade entre versões.

Não substitua configurações existentes indiscriminadamente.

Não fixe modelos de terceiros nos agentes sem necessidade. Preserve a seleção de modelo e provedor já configurada no OpenCode, permitindo que os subagentes utilizem modelos compatíveis com a configuração disponível.

## ETAPA 7 — TESTES

Faça testes reais:

- Inicialização do ECC.
- Reconhecimento dos agentes.
- Carregamento das skills.
- Execução dos comandos.
- Funcionamento dos hooks.
- Delegação de tarefas.
- Orquestração entre agentes.
- Execução paralela.
- Revisão e validação de código.

Corrija os problemas encontrados.

## ETAPA 8 — RESULTADO FINAL

Entregue um relatório contendo:

1. O que foi instalado.
2. Quais agentes estão disponíveis.
3. Quais skills foram integradas.
4. Quais comandos estão funcionando.
5. Como utilizar o MASTER ORCHESTRATOR.
6. Quais funcionalidades dependem de limitações do OpenCode.
7. Quais recursos complementares foram adicionados.
8. Resultado dos testes.

IMPORTANTE:

Não quero apenas recomendações ou instruções de como fazer.

Execute a implementação diretamente no meu ambiente OpenCode.

Priorize o ECC como infraestrutura principal, aproveite seus recursos nativos, evite duplicações e crie o MASTER ORCHESTRATOR como camada inteligente de coordenação.

Não declare a instalação concluída sem verificar o funcionamento real dos componentes.
