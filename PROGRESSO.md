# Último Gole — Etapa 1.2B
## Checkpoint 1 — integração do motor e lógica de atendimento
- Base funcional: HTML da Etapa 1.1 (preservado). Base artística: Etapa 1.2A (preservada).
- A lógica original foi transposta integralmente, com troca do renderer WebGL direto por Three.js. Permanecem receitas, ações, estoque, animações de preparo, entrega e estados de jogo.
- Compilação passou; inicialização em Chromium WebGL 2 confirmou repertório de 53 personagens. Testes funcionais e validação visual ainda em andamento.
- Biblioteca Three.js e recursos locais incluídos no pacote. Erros de assets agora informam o caminho.
## Próximo
- Aplicar GLBs e materiais aprovados sobre os objetos existentes, sem alterar dados de investigação.
- Verificar cenário, interações, minijogos e progressão das noites.

## Checkpoint 2 — personagens e investigação
- Todos os personagens da versão funcional continuam usando a definição individual de corpo, pele, cabelo, roupa e seus estados de pose.
- Integração de mapas de material de pele, cabelo, tecidos e denim. Cabeça GLB aprovada de Arlindo adaptada à escala do personagem e à textura dinâmica das pistas.
- Mantidas as mãos articuladas e suas variações de número de dedos, fotos de RG renderizadas e anomalias originais.
- Garrafas GLB com rótulos individuais ligadas ao movimento de preparo original. Clicabilidade restaurada com alvos projetados.
- Início da integração de estante e materiais da demonstração.
- Teste de inicialização passou na base; primeiro ensaio em tempo real excedeu o limite de espera para a chegada do cliente no renderizador por software. Novo teste guiado em andamento.

## Checkpoint 3 — ambientes, conteúdo e progressão
- Integração da estante Three.js aprovada com a câmera traseira e o estado original de intrusos atrás do balcão.
- Materiais PBR separados no salão, piso, paredes, bancada, fachada e loja. Decoração do Internacional restaurada; quadros, bandeiras, sinuca, jukebox, TV e itens originais mantidos.
- Menu da Etapa 1.1, cardápio ilustrado, estados de loja e noites, minijogos, economia, diálogos, eventos e fluxos mantidos da fonte funcional.
- Verificações guiadas em Chromium passaram: inicialização de cinco noites, clique sobre garrafa, consumo do estoque, despejo, carta, RG, anomalia, criação dos 53 modelos, viewport móvel e zero erros JS/HTTP na rodada anterior.
- A primeira captura do rosto revelou erro de seleção da malha (cabelo), corrigido. Refinamentos de chapéu, mechas e olhos integrados; nova validação em curso.
- CSS estático separado, caminhos relativos e aviso de recurso ausente. A qualidade alta habilita sombras dinâmicas opcionais, sujeitas a desempenho.
## Pendências da validação final
- Confirmar entrega/pagamento e pedido incorreto, coqueteleira, loja e modelo revisado na compilação final.
- Teste integral das cinco noites em tempo real e dispositivos físicos ainda pendente.

## Checkpoint 4 — retomada, compilação e validação integrada (26/12/2026)
- Retomada a partir do checkpoint 3 efetivamente salvo na Biblioteca. Os três ZIPs anteriores foram verificados com CRC; não houve reconstrução de arquivos ausentes.
- Recuperadas as correções locais posteriores ao checkpoint 3, inclusive link de CSS relativo, lockfile, compilador, roteiro de testes e README de publicação. Não se reiniciou a migração.
- Confirmado no teste guiado anterior: 53 personagens, cinco noites inicializáveis, garrafa clicável, receitas, estoque, despejo, entrada na coqueteleira, entrega com pagamento (R$ 45 → R$ 54), queixa por erro, investigação, loja e viewport móvel. Zero erros JS ou HTTP nesse roteiro.
- Recompilação completa com Three.js empacotado, ativos separados, caminhos relativos e .nojekyll. O código-fonte e a versão compilada são entregues separadamente, preservando os três checkpoints anteriores e as versões 1.1/1.2A.
- Capturas reais e relatório documentam a versão, inclusive comparação da estante com 1.2A. A malha GLB de Arlindo foi adaptada à lógica de investigação; os 52 demais continuam usando suas definições individuais procedurais com materiais atualizados.
- Limitações: não foi realizada uma campanha completa em tempo real, nem todos os ramos de eventos/minijogos foram testados. O desempenho e o controle por toque precisam de ensaio em aparelhos físicos. A Etapa 2 está bloqueada até aprovação do usuário.
- Retomada testada: a chegada real de Seu Arlindo completou roteiro de caminhada, pose, pedido e fala com relógio acelerado.
- Reposição de Cachaça de 1 para 4 unidades cobrou R$ 9 (R$ 100 → R$ 91), inclusive por clique na loja. Corrigido contraste das etiquetas projetadas e capturado o resultado.
- Teste de avanço por botão real "Abrir a próxima noite" (acionado pelo DOM): noite 1 → 2, fase play; zero erros JS/HTTP. Os primeiros ensaios da loja falharam por seletores do roteiro de QA que não correspondiam à interface 3D atual, não por uma exceção do jogo. Seletores corrigidos. Os registros brutos foram preservados.
- Status: checkpoint 4 é a versão integrada candidata a teste e aprovação. Não afirmar paridade total sem campanha real e testes complementares.
