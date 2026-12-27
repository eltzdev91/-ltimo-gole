# Último Gole — Etapa 1.3 | Correção e padronização artística

Versão de revisão artística derivada do checkpoint 4 da 1.2B, com correção facial e ambiental. A versão antiga não é substituída automaticamente. Nenhuma etapa 2 foi iniciada.

## Publicar o ZIP GitHub Pages (sem instalar nada)
1. Descompacte o ZIP de publicação. **Não publique o ZIP fechado.** A pasta extraída contém index.html, app.js, style.css, .nojekyll, assets e documentos.
2. Crie um repositório de teste separado do jogo atual. No GitHub, Add file > Upload files.
3. Arraste a pasta **assets inteira** do Explorador de Arquivos, além de todos os arquivos na raiz. Em assets devem existir as subpastas models (8 GLB) e textures (56 imagens), além de portraits (atlas.png). Confira na lista Code antes de publicar. Se o navegador não enviar pastas, use GitHub Desktop ou Git; não coloque os recursos na raiz.
4. Settings > Pages > Deploy from a branch > main > /(root). Salve e aguarde o link.
5. Teste /assets/textures/oak.jpg no endereço publicado. Se der 404, a pasta não chegou ao repositório corretamente. Teste também /assets/portraits/atlas.png. A mensagem do jogo identifica o recurso com falha.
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
Three.js 0.170.0 sob MIT, licença incluída. Recursos e lógica base provêm do projeto fornecido pelo usuário e da demonstração aprovada, sem novas músicas. Esta versão mantém o áudio existente na fonte do usuário. 

## Etapa 1.3 — retratos e exterior
- `src/faces13.js`: criação de mapa individual a partir de atlas original, variação por ID, olhos e expressões dinâmicos.
- `assets/portraits/atlas.png`: fonte compartilhada de 16 bases. Os 53 PNGs exportados em `assets/portraits/individual/` são evidências de autoria e variantes editáveis para auditoria; não são necessários em dist, pois o motor gera seus equivalentes em tempo real.
- `docs/etapa13/elenco/`: capturas reais de rosto e corpo (106), além de metadados e registros de execução.
- `node tools/audit13.mjs` e `node tools/test-env13.mjs`: auditoria renderizada em Chromium WebGL2. Executar após npm run build.
- Vidro translúcido, terreno externo, porta com fundo visível, sombra de contato do gato, material facial suavizado e cabelo revisado. O efeito laranja do Boitatá é intencional.
- Não houve remodelagem completa de todo o corpo ou animações da Etapa 2. Testar no PC e telefone reais antes de aprovar.
