# 4R-F integrada — teste local
No Windows com Python instalado, extraia o ZIP, abra o terminal nessa pasta e rode py -m http.server 8000 --bind 127.0.0.1. Abra http://127.0.0.1:8000/ e use Ctrl+C para encerrar. Publicação opcional somente após avaliação.

# Último Gole 4.0R — publicação manual
1. Extraia o ZIP GitHub Pages. Envie index.html, app.js, style.css, .nojekyll, LICENSE-THREE.txt e a pasta assets inteira à raiz do repositório. Não envie o ZIP fechado.
2. Use um repositório de teste ou mantenha uma cópia da versão anterior. Em Settings > Pages, escolha Deploy from a branch > main > /(root).
3. Abra o link publicado e atualize com Ctrl+F5. Não abra por duplo clique: file:// pode impedir o carregamento dos modelos.
4. Confira se assets/textures/oak.jpg, assets/portraits/atlas.png e assets/audio/noite-rural.mp3 respondem sem 404. WebGL 2 é necessário.
5. O progresso da versão 4.0R fica no armazenamento local do navegador. Retomar reinicia a noite salva. Limpar os dados do site apaga as campanhas locais. Noites 6 e 7 ainda não são jogáveis.
Não há backend, CDN nem publicação automática.

4R-F: use Ultimo_Gole_4R_F_GitHub_Pages.zip. Preserve uma cópia do site atual antes de substituir os arquivos. Nenhum deploy remoto foi realizado; a publicação depende do diretor.
