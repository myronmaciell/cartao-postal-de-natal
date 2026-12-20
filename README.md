# Árvore da Comunhão — Igreja Batista Salém

Aplicação web feita especialmente para a **Igreja Batista Salém**:
1. **Sorteio de Nome** — ao entrar, cada pessoa pode informar seu nome (para não sortear a si mesma) e receber um irmão ou irmã sorteado com animação e confete dourado.
2. **Escrever a Cartinha** — um papel de carta em tom creme com tema/sentimento, atalhos de versículos bíblicos, opção de envio em segredo (anônimo) e escolha da **cor e acabamento da bolinha de Natal** com prévia ao vivo.
3. **Árvore de Natal Interativa** — uma árvore iluminada com luzinhas piscando, estrela/chama inspirada na logo da Salém e presentes na base. Cada bolinha representa uma cartinha — ao clicar, abre a mensagem completa com selo de cera.
4. **Mural de Cartinhas** — visualização em grade para leitura rápida e busca por nome ou sentimento.
5. **Modo Telão** — tela limpa em tela cheia para projetar no culto, com destaque automático passando pelas cartinhas.
6. **Configurações da Igreja** (ícone de engrenagem) — edite a lista de nomes, títulos, regras do sorteio, backup em JSON e remoção das cartinhas de exemplo.

## Como abrir

Basta dar um clique duplo no arquivo `index.html` para abrir no seu navegador (Chrome, Edge, Firefox ou Safari).

## Logo oficial (portabilidade)

A aplicação já tenta carregar automaticamente a logo em `assets/logo-salem.jpg`. Se quiser levar a pasta para outro computador ou publicar na internet, crie a pasta `assets/` dentro de `arvore-salem` e salve a imagem da logo da Igreja Batista Salém como `assets/logo-salem.jpg`.

## Próximo passo sugerido (uso em celulares ao vivo)

Atualmente os dados ficam salvos localmente no navegador (`localStorage`), ideal para testar, usar em um único notebook/totem no culto ou fazer backups em JSON. Se quiser que vários irmãos acessem pelo próprio celular e vejam as mesmas cartinhas na árvore em tempo real, o app está estruturado para ser conectado facilmente a um banco em nuvem (como **Supabase** ou **Firebase**).
