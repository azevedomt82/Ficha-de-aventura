# Ficha de Aventura

Ficha de aventura digital para jogar livros-jogo da colecção **Fighting Fantasy / Aventuras Fantásticas** sem lápis nem folha à parte.

Não inclui texto, mapas nem ilustrações dos livros. Só tens as ferramentas; o livro continua a ser teu.

## O que faz

- **Dados** com animação: 1 ou 2 dados, Testar a Sorte, Testar a Fé (com modificador).
- **Abanar para lançar**: liga o botão 📳 e abana o telemóvel para repetir o último lançamento.
- **Personagem**: atributos lançados com as regras do livro (Perícia, Força, Sorte, Fé), com limites ao valor inicial.
- **Criação de personagem** automática ou passo a passo, com os dados lançados um atributo de cada vez.
- **Nomes sorteados** ao estilo de cada livro (listas em `NOMES`).
- **Combate** assalto a assalto, com vários inimigos, uso da Sorte e fuga.
- **Mochila**: provisões, ouro, equipamento, tesouro, feitiços e aflições, com sugestões do que já escreveste.
- **Parágrafo actual** e histórico, para voltares atrás.
- **Mapa do percurso**: regista as ligações entre parágrafos, as saídas por explorar e as mortes (☠). O mapa é guardado por livro e mantém-se entre personagens.
- **Momentos**: marca um parágrafo como momento-chave, morte súbita, monstro, comerciante, armadilha, achado (tesouro, inventário ou arma) ou pista, com texto teu; ao voltares lá, abre um pop-up com ações. Ficam só no aparelho e desligam-se por perfil.
  Um momento pode combinar pontos em vários atributos, combate, objectos e o parágrafo para onde vais se venceres.
- **Fim da aventura**: ecrã próprio de cada livro, com botão "Morri aqui".
- **Cenário vivo**: cada livro tem efeitos próprios; na Montanha de Fogo a lava desce à medida que exploras, na Mansão o ecrã escurece com o Medo, no Vampiro a vela segue a Fé e na Cidade acendem-se janelas à medida que exploras. Desliga-se por perfil.
- **Cemitério**: uma campa por herói caído, com nome, parágrafos andados e causa da morte.
- **Notas**, **diário** automático e **desfazer**.
- **Perfis**: várias pessoas no mesmo aparelho, cada uma com as suas partidas, sem palavra-passe.
- **Ajuda** em seis passos, que aparece na primeira vez de cada perfil.
- **Computador**: a partir de 1000 px de largura, dados e parágrafo ficam numa coluna fixa e os pontos sempre à vista. Atalhos: `1`, `2`, `S`, `F`, `A`, `P` e `Ctrl+Z`.
- **Estante** na primeira visita de cada perfil, para escolher o livro.
- **Cópia de segurança**: exportar/importar um ficheiro `.json` para mudar de aparelho, com todos os livros do perfil ou só o actual.
- Funciona **sem rede** e pode ser **instalada no ecrã inicial** (PWA).

Os dados ficam só no browser do aparelho (localStorage), a não ser que o jogador ligue a nuvem.

## Nuvem (opcional)

Cada perfil pode sincronizar entre aparelhos, por **conta Google** ou no **modo aventureiro**, só com um código de 20 caracteres (ou QR), sem email nem nome. Usa Firebase Authentication e Firestore; as regras de acesso estão em `firestore.rules` e têm de estar publicadas na consola. Se o mesmo livro avançar em dois aparelhos, a ficha pergunta qual fica. "Apagar da nuvem" remove as partidas e deixa apenas um marcador vazio, para os outros aparelhos se desligarem.

O QR usa [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), de Kazuhiko Arase (MIT).

## Acrescentar um livro

No `index.html`, junta uma entrada ao objecto `BOOKS`:

```js
'id-do-livro': {
  n: 9, // número na colecção; ordena a lista
  t: 'Título do livro',
  at: { hab: [1, 6], ene: [2, 12], sor: [1, 6] }, // [n.º de dados, soma]; junta fe: [1, 3] para Fé ou med: [1, 6] para Medo
  prov: 10,
  equip: ['Espada', 'Armadura de couro', 'Lanterna']
}
```

Opcionais: `pocoes: true` (escolha de poção com duas doses; `doses: 1` para uma só), `listas` (que listas da mochila mostrar), `termos` (nomes próprios da edição), `parte` (pontos de partida diferentes do inicial), `armas` (registo de arma com bónus de Perícia), `semProv` e `semOuro` (esconder provisões e moedas) e `cor` (cor da barra do telemóvel). As cores de cada livro estão no CSS, em `:root[data-livro=id-do-livro]`.

Depois de alterar ficheiros, muda a versão `V` no `sw.js` para os telemóveis receberem a actualização.

Um endereço com `?livro=1` abre a ficha já nesse número da colecção, sem passar pela estante, enquanto o aparelho não tiver outra escolha guardada.

## Publicar

Settings → Pages → *Deploy from a branch* → `main` / `(root)`.

## Direitos

© 2026 João Azevedo. Todos os direitos reservados. O código está à vista, mas não é de uso livre: ver `LICENSE`.

Projecto de fã, sem ligação oficial à colecção. Os títulos dos livros e a marca Fighting Fantasy pertencem aos respectivos donos.
