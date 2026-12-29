# Último Gole 4.0R — C11 + Noite 6 · 6.3 — teste local
* A edição HTML único pode ser aberta diretamente em Chrome/Edge. WebGL 2 obrigatório. Se o navegador bloquear algum recurso, use a edição GitHub Pages com servidor local.
* Windows 11: extraia o ZIP GitHub Pages para uma pasta nova; com Python instalado, abra o terminal nessa pasta e rode `py -m http.server 8000 --bind 127.0.0.1`. Abra http://127.0.0.1:8000/; Ctrl+C encerra o servidor.
* Para desenvolvimento: extraia o ZIP Fonte, instale Node.js, rode `npm ci`, `npm run build` e `npm run serve`.
* Debug no menu inicial: ensaios separados dos saves. Veja docs/4rg/DEBUG.md no pacote de documentação.
* Não apague os dados do site nem sobrescreva sua versão aprovada antes de avaliar. O save do jogo reinicia no início da noite. Um save anterior não contém os novos vínculos já realizados e não é uma campanha nova.
* GitHub Pages: após aprovação, envie o conteúdo do ZIP Pages (index.html, app.js, style.css, assets, .nojekyll e licença), não o ZIP fechado, à raiz do repositório escolhido. Nenhuma alteração remota foi feita.
* A versão narrativa em desenvolvimento da Noite 6 está no menu inicial em “Noite 6 · testar O Primeiro Acorde 6.3”, sem alterar salvamentos ou o desbloqueio original. Use WASD, mouse livre (clique uma vez se o navegador solicitar captura), Tab para liberar e retomar, E para interagir, 1–3 para responder sem soltar a câmera, Shift para correr, Q para largar, F para lanterna, G para empurrar, R para repetir uma fala e Esc/P para pausar. A expansão é exclusiva para PC; as cinco noites originais mantêm mobile. A revisão 6.3 inclui refinamentos do ato final, interações opcionais e áudio; Noite 7 permanece futura.

* Se houver falha no carregamento, o novo inicializador identifica erro de script, recursos ou WebGL. O botão Tentar novamente não limpa salvamentos. Use Ctrl+F5 após concluir a publicação.
