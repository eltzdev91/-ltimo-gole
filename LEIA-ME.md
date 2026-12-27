# Último Gole — 3.0 RC2 | Etapa 3R

Candidata corretiva da RC1 consolidada. Restauração das mãos dos NPCs a partir da 2R.3, preservação da mão do atendente e das animações aprovadas, Charadeiro humano inquietante, sete coreografias de jumpscare, visibilidade de sangue na boca e botão de ação. Mantém o jogo completo em Three.js. Não há distribuição comercial nem publicação automática. Teste no PC e celular reais antes da aprovação.

## Publicar o ZIP GitHub Pages (sem instalar nada)
1. Descompacte o ZIP de publicação. **Não publique o ZIP fechado.** A pasta extraída contém index.html, app.js, style.css, .nojekyll, assets e documentos.
2. Crie um repositório de teste separado do jogo atual. No GitHub, Add file > Upload files.
3. Arraste a pasta **assets inteira** do Explorador de Arquivos, além de todos os arquivos na raiz. Em assets devem existir as subpastas models (8 GLB) e textures (56 imagens), além de portraits (atlas.png) e audio (noite-rural.mp3). Confira na lista Code antes de publicar. Se o navegador não enviar pastas, use GitHub Desktop ou Git; não coloque os recursos na raiz.
4. Settings > Pages > Deploy from a branch > main > /(root). Salve e aguarde o link.
5. Teste /assets/textures/oak.jpg no endereço publicado. Se der 404, a pasta não chegou ao repositório corretamente. Teste também /assets/portraits/atlas.png e /assets/audio/noite-rural.mp3. A mensagem do jogo identifica o recurso com falha.
6. Abra o link do jogo, depois Ctrl+F5. Teste primeiro no computador. Evite abrir index.html com duplo clique (file:// bloqueia o carregamento de modelos).

Nenhum servidor backend, CDN, API ou instalação é necessário no GitHub Pages. As dependências de execução foram empacotadas em app.js. É necessário WebGL 2.

## Desenvolvimento local
- Instale Node.js e Python, extraia o ZIP Fonte.
- Execute `npm ci`, depois `npm run build`.
- Execute `npm run serve` e abra http://localhost:8000.
- `npm run test` executa o roteiro Chromium headless em Linux (Playwright Core/Chromium empacotado); usa estados controlados para verificar a lógica sem esperar todas as animações em tempo real. O subconjunto loja e celular pode ser repetido no Linux com `UG_SHOP_ONLY=1 npm run test`. Os logs reais estão em `docs/`.

## Arquitetura
- `src/game.js`: lógica completa, dados, NPCs, eventos, minijogos, UI e sistema de animações da Etapa 1.1, com integração dos assets 1.2A.
- `src/bridge.js`: conversão direta das malhas e matriz de cena legada para BufferGeometry e InstancedMesh, câmera Three.js, materiais físicos, iluminação e gestão de lotes.
- `src/art.js`, `room.js`, `data.js`: biblioteca de modelos, etiquetas, materiais e composição aprovada na 1.2A.
- `assets/`: 8 modelos GLB, 56 imagens, normais e rugosidade. O elenco ainda combina modelos procedurais individualizados com recursos compartilhados (Arlindo usa a cabeça GLB e acessórios).
- `style.css`: estilos estáticos extraídos da versão antiga; estilos dinâmicos fazem parte do código de jogo.
- `tools/models.py`, `tools/textures.py`: ferramentas de geração dos assets da 1.2A.
- `tools/build.mjs`, `tools/test.mjs`: compilação e teste.
- `PROGRESSO.md`: registro dos checkpoints e limitações.

## Controle de qualidade
O motor mantém o sistema original de cenas e animações. A qualidade alta habilita sombras dinâmicas; use leve em dispositivos lentos. A estética original também usa textura, filtragem, opções de resolução e efeitos. A quantização/distorção de vértices do antigo shader não foi portada literalmente. O desempenho em aparelhos físicos precisa de validação.

## Créditos
Three.js 0.170.0 sob MIT, licença incluída. Recursos e lógica base provêm do projeto fornecido pelo usuário e da demonstração aprovada, sem novas músicas. Esta versão mantém o áudio existente na fonte do usuário, com espacialização e ambiente rural original adicional. 

## Histórico anterior — Etapa 1.3 — retratos e exterior
- `src/faces13.js`: criação de mapa individual a partir de atlas original, variação por ID, olhos e expressões dinâmicos.
- `assets/portraits/atlas.png`: fonte compartilhada de 16 bases. Os 53 PNGs exportados em `assets/portraits/individual/` são evidências de autoria e variantes editáveis para auditoria; não são necessários em dist, pois o motor gera seus equivalentes em tempo real.
- `docs/etapa13/elenco/`: capturas reais de rosto e corpo (106), além de metadados e registros de execução.
- `node tools/audit13.mjs` e `node tools/test-env13.mjs`: auditoria renderizada em Chromium WebGL2. Executar após npm run build.
- Vidro translúcido, terreno externo, porta com fundo visível, sombra de contato do gato, material facial suavizado e cabelo revisado. O efeito laranja do Boitatá é intencional.
- As alterações posteriores de anatomia e animação estão descritas abaixo. Testar no PC e telefone reais antes de aprovar.


## Etapa 2
- src/anatomy21.js: perfis anatômicos e variações determinísticas de proporções. A construção de malhas e a hierarquia articulada ficam em src/game.js.
- Arcadas 3D e mandíbula articulada: boca procedural com variações e pistas sobrenaturais preservadas. Sem pesos contínuos de skinning.
- Roda punk no show original do Kleiton, movimento individual e repulsão local.
- Áudio espacial Web Audio e nova ambiência rural original, carregada após a ativação de áudio pelo jogador. O arquivo WAV de origem fica somente no ZIP fonte.
- Auditoria: tools/audit21.mjs, tools/audit22.mjs, tools/audit23.mjs; consulte docs/etapa2. Visemas estimados pelo texto; não há novas vozes gravadas nem campanha integral certificada.
- A Etapa 3 permanece bloqueada até autorização.

## Auditoria 2R
- Os scripts tools/audit2r.mjs, audit-back2r.mjs, demo2r.mjs, grip2r.mjs e test2r.mjs reproduzem os ensaios; logs e capturas reais em docs/etapa2r.
- Para voltar ao jogo aprovado, publique novamente os arquivos do ZIP anterior; nunca misture app.js ou assets de versões diferentes.

## Etapa 2R.2 — publicação e teste
Publique **o conteúdo inteiro** da pasta dist (ou extraia o ZIP GitHub Pages) na raiz do repositório, incluindo assets/ e .nojekyll. Não publique apenas index.html e app.js. Em Pages selecione Deploy from a branch, main, / (root). Aguarde o deploy. Para ensaio local com Node já instalado: npm ci; npm run build; npm run serve; abra http://localhost:8000. Não é necessário backend na publicação. O ZIP fonte contém os recursos, código, QA e evidências. A versão integrada é candidata a aprovação, ainda não validada em campanha e aparelhos físicos.

## Etapa 2R.3 — revisão corretiva
Publicação estática: extraia o ZIP Pages; envie todo o conteúdo incluindo assets/ e .nojekyll para a raiz do repositório de teste. Selecione main / (root) nas configurações do GitHub Pages. Não publique apenas index.html/app.js. Não substitua a versão aprovada antes do checklist. A distribuição não exige backend nem CDN. O código-fonte usa npm ci e npm run build; a pasta dist resultante é publicável. Abrir por servidor HTTP local ou GitHub Pages, não por file://.

## Etapa 3 — versão candidata final
A versão 3.0.0-rc.1 continua o jogo 2R.3C. Novas correções de pegadas, poses e arte do cenário, catálogo, efeitos e interface. Não substitui a validação física e campanha para distribuição comercial. Execute os ensaios após npm run build com node tools/audit3.mjs depois, node tools/extra3.mjs depois, node tools/hands3.mjs depois, node tools/reg3.mjs. As pastas de capturas são docs/3/antes e docs/3/depois. Para recriar os catálogos: python tools/catalog3.py (criar antes ../release3). 
