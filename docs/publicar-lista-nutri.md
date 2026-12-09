# Publicar a página /lista/ com a Lista da Nutri

Mudança: só `lista/index.html`. Ramo novo `#nutri` (resposta com `categoria: "nutri"`); a lista escolar segue o mesmo código.
Também mudou o `<title>` e a `description` estáticos para um texto neutro ("Lista compartilhada · ShopNow"), porque é o que a pré-visualização do WhatsApp lê (antes dizia "material escolar").

## Ordem para o dono

1. Revisar o diff e abrir uma lista escolar real em `https://shopnowapp.com.br/lista/?t=...` depois do push (deve estar igual).
2. `git push` da branch para o `main` do site (GitHub Pages publica sozinho). **Primeiro a página.**
3. Conferir no ar: com a flag ainda desligada não existe link da Nutri; use um token de teste criado com `listaNutriHabilitado` no seu usuário (`usuarios/{uid}`), abra `/lista/?t=...` no celular e no computador.
4. Só depois ligar `config/listaNutri.habilitadoParaTodos` no Console (a flag é do dono; esta sessão não criou nem ligou nada).

## Comportamento a saber

- Link revogado e link vencido voltam 410 sem categoria: a página mostra "Este link não vale mais" nos dois casos. Inexistente (404): "Lista não encontrada".
- iPhone: "Abrir no app" tenta o app (`meuappcompras:///lista/?t=`), copia o link e, se a página seguir visível em 1,5 s, vai para a App Store; o "Colar" do app aceita o link. Android: `intent://` com fallback para o Play (com referrer do token).
- Computador: "Baixar o app" e App Store / Google Play (sem "Abrir no app").
- Contador: igual ao da escolar (visita e cliques, com o código curto derivado do link); sem cookie, sem armazenamento, sem terceiros, nenhum dado da lista é enviado.
- Não testado em aparelho real nem contra a função em produção (testes com respostas simuladas).
