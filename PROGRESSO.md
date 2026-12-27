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

# Etapa 1.3 — 27/12/2026
## Checkpoint 1: exterior, janela e gato
Base: ZIP fonte CP4 da 1.2B verificado pelo CRC/SHA-256 b31fde41c0ed00cf699130c3a0396ade5d3477d08e8432b2802ded596e25623e. Extraído em pasta de trabalho separada; originais intactos.
- Exterior contínuo atrás da porta e janela: terreno, estrada com textura, cercas com passagem, árvores, horizonte e rancho. Vidro com sujeira/reflexo translúcido discreto. Posições de eventos originais mantidas.
- Material unlit para cores noturnas, sombra de contato do gato e íris/pupilas felinas. Corrigida a emissão branca indevida. Novo solo e vidro renderizados em Chromium WebGL2; capturas em docs/etapa13.
- Pendentes no CP1: revisão facial/capilar e revalidação integrada (CP2 e CP3). Nenhuma alteração na lógica de atendimento.

## Checkpoint 2: padronização dos 53 NPCs
- Atlas facial original de 16 bases, remapeamento UV e paletas determinísticas por ID, 53 mapas individuais exportados em PNG (todos distintos por SHA-256). O jogo usa a fonte compartilhada para gerar mapas próprios e atualizar olhos/anomalias em tempo real.
- Retrabalho dos cabelos procedurais com contorno contínuo e mechas; material facial com normal genérico desativado e resposta de sombra suavizada. Mantidos acessórios, morfologias, roupas e anomalias do elenco, incluindo malha GLB de Arlindo.
- Revisadas duas iterações de renderização; corrigidos olhos duplicados e aberturas no couro cabeludo observados no primeiro ensaio.
- Auditoria Chromium/WebGL: 53/53 personagens; 106 capturas reais de rosto e corpo, 53 PNGs neutros e uma captura de investigação anômala. Registro sem exceções JS ou HTTP. Capturas e metadados em docs/etapa13.
- Pendência: regressão integrada e embalagem final do CP3. A Etapa 2 permanece bloqueada.

## Checkpoint 3: revisão final, regressão e entrega
- Revisão dos 53 retratos e corpos por folhas de contato. Encontrado efeito do Caminhoneiro do Farol Alto com emissão estourada, corrigido para íris laranja, centro âmbar e pupila escura, mantendo a anomalia original. Nova captura de rosto e corpo validada com zero erros JS/HTTP.
- Regressão integrada (antes da alteração localizada do efeito laranja, que foi retestada separadamente): cinco noites inicializáveis, documento, interação direta com bebida, estoque e receita, despejo, coqueteleira, entrega e pagamento R$45→R$54, pedido errado, anomalia, chegada real de Arlindo, reposição, avanço noite 1→2, viewport móvel e 53 modelos. DONE [] [].
- Sintaxe validada no código fonte alterado e no bundle ES2020; distribuição com Three.js empacotado, .nojekyll, 8 GLBs, 56 texturas e atlas original 1.3, caminhos relativos. Os 53 mapas exportados e as imagens de auditoria ficam no ZIP fonte, não são transferidos ao navegador como parte do jogo.
- Limitações: 16 bases faciais originais com variações parametrizadas por ID, não 53 esculturas inteiramente independentes; roupas e anatomia de base herdadas. Não foi realizada campanha completa em tempo real, cobertura total das ramificações, nem testes em computadores e celulares físicos. Exterior cenográfico, não novo mapa explorável.
- Candidata à aprovação artística do usuário. Etapa 2 não iniciada.

# Etapa 2 — Anatomia, animações e imersão (27/12/2026)
Base recuperada: CP3 1.3 previamente salvo na Biblioteca (SHA-256 9ab652c863933202051149f8c5a097ff7b114e6627eb39031c12e5157feb2240, CRC íntegro); versão anterior intacta. Aprovada com ressalva de corpos quadrados e dentes.
## Checkpoint 2.1 — anatomia/dentição
- Perfis contínuos de torso, quadril, saias, coxas, panturrilhas, sapatos, mangas, pescoço e membros; variação determinística de ombro, cintura, quadril, espessura e biotipo por ID. Eliminados volumes excessivamente cúbicos e cilindros empilhados de Carol. Material de roupa com trama, pregas modeladas, gola, botões e cinto; acessórios originais mantidos.
- Arcadas superiores e inferiores 3D, gengivas, cavidade, língua, dentes separados e mandíbula inferior articulada. Variações de tom/idade e ausência de dentes prevista na definição; presas e sangue nas anomalias mantidos. A primeira revisão mostrou duplicação de dentes pintados; corrigida a camada facial. A boca é um conjunto articulado sobre a malha da cabeça, não uma escultura intraoral completa nem deformação contínua da mandíbula da cabeça.
- Hierarquia de articulações do motor preservada e referências explícitas de pescoço, cabeça, mandíbula, ombro, cotovelo, punho, dedos, quadril, joelho e tornozelo (rig procedural de peças, sem esqueleto SkinnedMesh com pesos contínuos).
- Auditoria real em Chromium WebGL2: 53/53 NPCs, 159 capturas (rosto/corpo/dentição), caso anômalo adicional; revisão das folhas de contato de corpo e dentes. Zero erros JS/HTTP. Código original de mecânicas não modificado nesta subetapa.
- Pendências: animação e imersão, testes integrados, avaliação do usuário em aparelhos físicos.

## Checkpoint 2.2 — animação, expressões e roda punk
- Caminhada personalizada por biotipo, articulação dos tornozelos, respiração, pequenos movimentos de dedos, piscadas e visemas estimados em função do texto do diálogo. Preservados os estados e poses de movimento/atendimento originais.
- Mão do atendente acompanha a posição e inclinação da garrafa na animação original de despejo. As ações, receitas e objetos clicáveis continuam ligados às rotinas originais.
- Roda punk durante o show existente: sete participantes com órbitas variáveis, repulsão, gestos e preservação das saídas para o balcão; três músicos originais. Não é simulação física de colisões.
- Testes reg22.log e audit22.log: roteiro guiado integrado (5 noites inicializáveis, atendimento, loja, progressão, viewport móvel), poses renderizadas e evento real rockStart com quatro instantes da roda. Zero erros JS/HTTP nos roteiros. Capturas em docs/etapa2/animacoes.
- Limitações: visemas aproximados por texto, não fonemas alinhados a vozes; rig de peças; várias animações originais preservadas, não substituídas individualmente. Campanha em tempo real e aparelhos físicos pendentes.

## Checkpoint 2.3 — integração e imersão
- Checkpoint 2.1 salvo na Biblioteca: Ultimo_Gole_Etapa_2_Checkpoint_2_1.zip (159 capturas).
- Checkpoint 2.2 salvo na Biblioteca: Ultimo_Gole_Etapa_2_Checkpoint_2_2.zip (animações/roda e regressão).
- Som espacial Web Audio (PannerNode) do balcão, portas, passos, TV, jukebox, show, intrusos. Loop rural original 17,5 s, áudio local; código preserva efeitos e músicas originais. A mídia ausente não trava o jogo. WAV fonte e licença/documentação no ZIP fonte.
- Exterior: movimento discreto em 30 copas, gato com inclinação leve, microgestos de cabeça apenas em anomalias, correções artísticas 1.3 preservadas. 
- Roteiro completo integrado reg23.log: cinco noites inicializáveis, 53 modelos, documento, clique na bebida, receita, estoque, despejo, UI de coqueteleira, entrega R$45→54, pedido errado, inspeção, chegada natural, loja, reposição, avanço noite 1→2, viewport móvel. DONE [] [].
- audit23-r2.log: áudio decodificado, contexto running, cinco panners amostrados, quatro capturas de imersão; DONE [] []. Tentativa inicial expirou no clique do botão auxiliar de QA; repetição com autoplay permitido no Chromium de teste. mini2.log: Blackjack uma rodada, pênalti por arrasto, troca de faixa, silenciamento e TV habilitada; DONE [] [].
- Arquivos: src/game.js, src/anatomy21.js, src/faces13.js, assets/audio/, assets/audio-source/, tools/audit21.mjs, audit22.mjs, audit23.mjs, test-mini2.mjs, build.mjs, README.md, package.json/lock, docs/etapa2. Fonte preserva as evidências e relatórios da Etapa 1.3.
- Relatório de testes e limitações em docs/etapa2/RELATORIO.md. Catálogo visual separado: 53 NPCs, 212 capturas (inclui 53 anteriores).
- Pendências para aprovação: campanha completa nas cinco noites, testes físicos PC Windows 11/8 GB e celulares, todas as ramificações dos eventos/minijogos, qualidade artística e colisões durante todo o jogo. Rig de segmentos, não skinning contínuo; visemas por texto, sem novas vozes; nem toda animação original foi substituída. 
- Estado: candidata à aprovação. Etapa 3 não iniciada e bloqueada até nova autorização.

# Etapa 2R — revisão solicitada pelo jogador
Base: checkpoint 2.3 Fonte recuperado da cópia local vinculada à Biblioteca, SHA-256 1d8b974cb08ae99d2bbfa475ea0b0ff82f13c93ee0f29949482875722cdbea30, CRC íntegro. PROGRESSO_Etapa_2.md e relatório consultados. GDD autônomo não encontrado na busca; os requisitos integrais de Etapa 2 e revisão presentes na conversa são a referência.
## Checkpoint 2R-A — diagnóstico e implementação inicial
- Auditoria de costas da base: 53/53 NPCs. Identificados blocos do capuz de Bridelas/Matheus, véu retangular da Noiva, corpo retangular da guitarra do Kleiton e lâmina da pá do Coveiro. Remodelados sem retirar os adereços.
- Corrigida a emissão incorreta das criaturas, que tornava a silhueta branca. Sete variantes (0–5 e Pete) renderizadas com corpo negro e três máscaras de arte 2D inédita, com recorte transparente e tinta gráfica; veias de Pete mantidas em cinza contrastante, detalhes escarlates das criaturas preservados discretamente.
- Boca: abertura alfa na textura efetiva do rosto, cavidade côncava recuada, arcadas curvas e geometria de dentes com articulação inferior. Duas iterações visuais de amostra, com ajustes para reduzir a aparência de peças sobre o rosto. Rig ainda segmentado.
- Mão em primeira pessoa: reconstrução da pegada com falanges em torno do recipiente e pulso/antebraço/manga ancorados na projeção da câmera; teste de imagem ainda em andamento. Mãos durante caminhada passam a ter flexão relaxada e rotação do pulso.
- Animações de vida: agendador real com 11 famílias de gestos; ensaio automático inicial viu 5 ações em 24 s de relógio controlado. Capturas de sequência e teste de regressão ainda em andamento.
- CP de trabalho recuperável, não aprovação final. Etapa 3 bloqueada.

## Checkpoint 2R-B — integração, auditoria e candidato final
- Último checkpoint de implementação: 2R-B (candidato à aprovação). 2R-A já salvo na Biblioteca; 2R-B empacotado separadamente, preservando os checkpoints 2.3, 2R-A e as versões anteriores.
- Arquivos: src/game.js, src/faces13.js, tools/audit-back2r.mjs, audit2r.mjs, demo2r.mjs, grip2r.mjs, test2r.mjs, report2r.py, documentação, package.json/lock.
- Correções: sete criaturas predominantemente negras, três artes de máscara 2D montadas em geometria, remodelagem de capuzes/véu/guitarra/pá, abertura de boca real na textura com cavidade volumétrica, dentição curva, mandíbula, pegada de cinco dedos e braço conectado à câmera; mãos em caminhada e 11 famílias de movimentos de vida que são acionadas pelo loop normal.
- Auditoria: 53×3 vistas (corpo, rosto e dentição), 53 costas antes/53 depois, sete criaturas. Testes reais de projeção PC/celular: 12 quadros por viewport com âncora fora da tela; manga visível até a borda inferior. Perspectiva móvel ainda alonga o braço. Onze sequências de gestos de oito quadros e uma sequência de caminhada; teste de agendamento espontâneo deu cinco ações, quatro tipos, em 24 s de relógio controlado.
- Regressão: cinco noites, documento, clique direto, despejo, receita, coqueteleira, pagamento, reclamação, anomalia, inspeção, chegada com diálogo, estoque/loja, avanço, viewport móvel, 53 modelos. Blackjack, pênalti, jukebox e TV; roda punk 7+3 e poses animadas. Rotinas passaram sem erros JS/HTTP. Logs completos em docs/etapa2r. Campanha integral, todos os ramos e aparelhos físicos não testados.
- GDD independente não localizado; utilizados requisitos integrais da conversa e o relatório/PROGRESSO da base. Rig segmentado, não skinning/IK completo. Visemas por texto; não novas vozes; mão direita, aproximações geométricas. Auditoria de imagens não substitui aprovação artística.
- Próximo passo: publicar ZIP Pages em repositório de teste e executar checklist do relatório. Não iniciar Etapa 3.

# Etapa 2R.2 — 27/12/2026
Base recuperada: Ultimo_Gole_Etapa_2R_Checkpoint_B_Fonte.zip (Biblioteca), SHA-256 1354ab873d68055d506da363a8c0cef2964ebf69fdc8ace3ce08566cf9e0c16a; CRC íntegro. GDD original separado não localizado; requisitos da conversa e histórico recuperado usados, sem reconstrução do jogo.
- **2R.2A**: checkpoint A arquivado na Biblioteca, ID libfile_fde3_f-de9681f392c081919f3db749a9c762b4_d1ef23ae5c0c8191821dafa6e3ef8d19. Atendimento pela esquerda, garrafa animada, fluxo e nível, balde e três cubos manipulados, cuia/bomba/erva e térmica, cavidade bucal e gestos. 
- **2R.2B**: checkpoint B arquivado na Biblioteca, ID libfile_fde3_f-41901deee3d881919e43f9be37b11f3e_d1ef23ae5c0c8191821dafa6e3ef8d19. Sequências visuais de combate, ameaça ao equipar, saída pela porta, assaltante iniciando fuga, reações de testemunhas.
- **2R.2C**: versão integrada candidata; fonte, estilo, ferramentas QA, documentação e capturas atualizados. Cartas/cédulas fictícias estilizadas, HUD, patas articuladas e movimentos do cachorro, foley procedural original com dinâmica/espacialização. 159 imagens reais dos 53 NPCs, catálogo e sequências de gameplay controlada.
- Testes guiados Chromium/WebGL2: 5 noites inicializadas separadamente; atendimento direto, receita, nível de copo, 3 cubos no copo, consumo de chimarrão, entrega e pagamento, pedido errado, documentos, loja e reposição, progressão 1→2, Blackjack com aposta, pênalti, controles da TV/jukebox, disparo das duas armas, fuga do assaltante, saída pela porta. Viewport 390x844 e 1100x720. Os testes usam o relógio acelerado e alguns estados preparados via QA; não equivalem a uma campanha.
- Limitações: não há teste em hardware Windows/telefone real nem campanha integral; sem IK completa, sem simulação física de refração/derretimento, sem preparo tradicional completo da cuia por NPC, sem todo o conjunto de novas gravações e condições ambientais; detalhes no relatório. Nenhum trabalho da etapa 3.
- Complemento de validação: testes de saída, sete máscaras, dentição pontuda, aposta de Blackjack, vida espontânea, cigarro e roda punk controlada (7 dançarinos, 3 integrantes) concluídos sem erros JS/HTTP. Contadores Web Audio confirmaram chamadas de despejo, gelo, mate, porta, rugido, papéis, dinheiro e roupa. Capturas e logs em docs/etapa2r2. A validação física e a campanha completa continuam pendentes.
