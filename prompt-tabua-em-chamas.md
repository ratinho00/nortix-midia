# Site da Tábua em Chamas (Olinda, Bairro Novo)

## 1. Objetivo
Crie o site da Tábua em Chamas, hamburgueria no Bairro Novo, Olinda-PE, em UM único arquivo `index.html`, com todo o CSS e todo o JavaScript dentro do próprio arquivo e todas as imagens embutidas em base64. Nenhum arquivo externo além das fontes do Google Fonts. O arquivo tem que funcionar só com upload na Hostinger ou arrastando para o Netlify.

Meta do site: quem acha a Tábua em Chamas no Google, no Instagram ou nos apps de delivery entende em 10 segundos onde fica, vê o cardápio com fotos e faz o pedido (ou reserva a mesa) direto no WhatsApp, sem passar por app.

## 2. Dados da empresa

### Confirmados (use exatamente assim)
- Nome: Tábua em Chamas (com acento em "Tábua").
- Tipo: hamburgueria, com salão e delivery (aparece no Rappi e no iFood).
- Endereço: R. José Augusto da Silva Braga, 20, Bairro Novo, Olinda-PE, CEP 53030-080 (é o endereço do Google Maps e de cadastros públicos).
- Coordenadas do Google Maps: -8.0040974, -34.8453936.
- WhatsApp: +55 81 99988-2130 (link: https://wa.me/5581999882130).
- Instagram: https://instagram.com/tabuaemchamas (@tabuaemchamas).
- No Google, clientes elogiam as batatas e os molhos da casa (use isso só como tom do texto, nunca como depoimento nem como citação).

### [CONFIRMAR] (não invente; deixe o marcador visível no lugar até o João preencher)
- [CONFIRMAR] Endereço atual: um cadastro antigo do Rappi e um vídeo de 2023 citam R. Prof. José Cândido Pessoa, 985, Bairro Novo. Use o da R. José Augusto da Silva Braga, 20 até o João confirmar.
- [CONFIRMAR] Cardápio completo: nomes dos hambúrgueres, ingredientes, batatas, molhos, combos, bebidas e sobremesas. Hoje NÃO há item confirmado.
- [CONFIRMAR] Preços. Se o João não mandar, não mostre preço nenhum.
- [CONFIRMAR] Se os hambúrgueres são feitos na brasa/carvão (um vídeo de terceiros descreve a casa como "especializada em carnes na brasa"). Enquanto não confirmar, não escreva "na brasa" como fato; use "fogo" e "chapa quente" só como linguagem visual.
- [CONFIRMAR] Horário de funcionamento por dia.
- [CONFIRMAR] Formas de atendimento: salão, delivery próprio, retirada; taxa e área de entrega.
- [CONFIRMAR] Se aceita reserva de mesa e para quantas pessoas (aniversários, grupos).
- [CONFIRMAR] Estilo do ambiente (há menções a decoração com referências de várias épocas, ambiente amplo e aconchegante; o João confirma com as fotos).
- [CONFIRMAR] Formas de pagamento.
- [CONFIRMAR] Ponto de referência do endereço.
- [CONFIRMAR] Cores oficiais da marca (a paleta abaixo é aproximada).
- [CONFIRMAR] Nota e número de avaliações do Google na data da publicação (em 22/12/2026 o Google mostrava 4,6 com 901 avaliações; só use se o João confirmar o número atual).
- [CONFIRMAR] Avaliações reais de clientes para a seção de depoimentos.

## 3. Arquivos que o João vai anexar
Use SOMENTE os arquivos anexados. Não baixe imagens da internet, não use banco de imagens, não gere imagens por IA e não redesenhe nem recrie a logo. Converta cada anexo para base64 e embuta no HTML (comprima antes: JPG/WebP, largura máxima 1600 px, qualidade ~78).

- Logo (PNG/SVG): header, último quadro da intro e rodapé.
- Foto de um hambúrguer em destaque, de preferência servido na tábua: último quadro do hero.
- Fotos de cada hambúrguer, batata e combo: cards do Cardápio e "Monte seu pedido".
- Fotos dos molhos da casa: card "Molhos da casa" nos Diferenciais.
- Foto da fachada: seção Localização.
- Fotos do salão e da decoração: seção Sobre e Galeria.
- Fotos da chapa/grelha/cozinha com fogo, se houver: fundo da faixa de CTA.

Onde faltar arquivo, deixe um bloco escuro com borda tracejada fina na cor âmbar e o texto "FOTO: [descrição do que entra aqui]" centralizado. Nada de imagem genérica no lugar. Se não vier a logo, escreva "Tábua em Chamas" com a fonte de títulos e marque `<!-- LOGO: substituir -->`.

## 4. Direção visual
Escuro e premium, com cheiro de fogo: madeira de tábua de corte, carvão, brasa alaranjada, fumaça e um pouco de nostalgia de bar de bairro. Nada de "lanchonete de template" com fundo amarelo e vermelho, hambúrguer de clip-art ou letreiro neon genérico.

Paleta (APROXIMADA, ajustar quando o João confirmar as cores da marca):
- Fundo principal (carvão): #0D0B0A
- Fundo de seção alternada (madeira queimada): #1A1310
- Superfície de card (tábua escura): #241A14
- Destaque principal (brasa): #E8541E
- Destaque secundário (âmbar/chama): #F2A33A
- Madeira clara (detalhes, linhas de veio): #B98A5E
- Texto principal (osso): #F3EBE1
- Texto secundário: #A99B8D
- Linhas e bordas: rgba(242,163,58,0.18)

Fontes (Google Fonts): títulos em "Bricolage Grotesque" (peso 700/800, levemente condensado com `font-stretch` quando disponível); texto em "Inter Tight" (400/500/700). Rótulos e números pequenos em "Inter Tight" 700, caixa alta, espaçamento 0.14em.

Conceito: "Da tábua para o fogo". O nome junta duas coisas: a tábua (onde a comida chega, madeira, mesa de amigos) e as chamas (a chapa, o calor, a pressa boa de comer). O site é montado como uma tábua sendo servida: seções com cantos arredondados de 28 px como tábuas, um veio de madeira bem sutil (SVG de linhas finas curvas em #B98A5E a 6% de opacidade) no fundo dos cards, e o fogo aparecendo só nos momentos de ação (botões, CTA, hover). Assinatura visual: uma "marca de grelha" (3 riscas diagonais curtas em brasa) ao lado de cada título H2.

Textura: grão sutil sobre o fundo (canvas ou SVG noise com opacidade 0.05) e brilho quente vindo de baixo nas seções de destaque (gradiente radial #E8541E a 10%).

## 5. Intro de palavras rolando
Ao abrir, tela cheia carvão. Palavras grandes em Bricolage Grotesque passam uma a uma no centro, de baixo para cima, cada uma ~360 ms, com leve desfoque de movimento e um brilho alaranjado por baixo:
"Pão." → "Carne." → "Queijo." → "Batata." → "Molho da casa." → "Bairro Novo." → "Tábua em Chamas."
Na última palavra, as letras "esquentam" (cor vai de osso para âmbar e brasa, de baixo para cima, como fogo subindo), a logo anexada aparece por cima com fade e a tela inteira "queima" de baixo para cima (máscara com borda irregular animada que revela o hero, com uma linha de brasa na borda). Duração total máx. 3 s. Botão "Pular" discreto em pílula no canto. Só mostra na primeira visita da sessão (sessionStorage dentro de try/catch). Com prefers-reduced-motion: sem intro, entra direto no hero.

## 6. Hero com efeito de scroll (obrigatório)
O hero é uma seção presa (sticky) com altura de 320vh, controlada por JavaScript (requestAnimationFrame lendo a posição do scroll; não use CSS animation-timeline nem scroll-timeline). Progresso p de 0 a 1:

- Quadro 1 (p = 0 a 0,15): fundo carvão. No centro, uma tábua de madeira desenhada em SVG inline vista de cima (retângulo com cantos arredondados, alça com furo à direita, veios em traço fino #B98A5E, sem preenchimento chapado). Acima, o rótulo pequeno "HAMBURGUERIA · BAIRRO NOVO · OLINDA". Indicação "role" com uma seta fina pulsando.
- Quadro 2 (p = 0,15 a 0,35): por baixo da tábua acendem brasas: pontos alaranjados no canvas de partículas ficam mais intensos e começam a subir faíscas. A borda da tábua ganha um contorno de luz âmbar que corre em volta dela (stroke-dashoffset controlado pelo scroll).
- Quadro 3 (p = 0,35 a 0,60): o hambúrguer é montado em camadas sobre a tábua, cada camada caindo de cima com leve quique ligado ao scroll: pão de baixo → carne → queijo derretendo (forma que escorre) → alface/tomate → pão de cima. Camadas desenhadas em SVG simples e estilizado (formas planas nas cores da paleta, não ilustração fotográfica). Uma fumacinha sobe da carne (3 curvas SVG com opacidade animada).
- Quadro 4 (p = 0,60 a 0,82): a tábua com o hambúrguer em SVG dá zoom e faz crossfade para a FOTO real do hambúrguer em destaque (anexada), que começa com zoom 1.2 e desfocada e vai para zoom 1.0 e nítida, com overlay escuro de 50% e brilho quente de baixo. Entra o título palavra por palavra:
  "Chega quente. Sai com vontade de voltar."
  e o subtítulo: "Hambúrguer, batata e os molhos da casa no Bairro Novo, em Olinda. Peça pelo WhatsApp ou venha para a mesa."
- Quadro 5 (p = 0,82 a 1): os dois botões em pílula sobem com fade: "Fazer meu pedido" (brasa, abre o WhatsApp) e "Ver o cardápio" (contorno âmbar, rola até o Cardápio). As faíscas diminuem.
No celular: mesma sequência com altura de 230vh, tábua menor e título em 3 linhas. Com prefers-reduced-motion: mostrar direto o quadro 5 estático (foto + título + botões), sem sticky. Se a foto do hambúrguer não for anexada, o quadro 4 mantém o hambúrguer em SVG e mostra ao lado o placeholder tracejado "FOTO: hambúrguer da casa na tábua".

## 7. Seções e textos (use estes textos)

### Header
Transparente sobre o hero; ao rolar 80 px vira sólido #0D0B0A com 92% de opacidade e blur. Logo à esquerda; links: Cardápio, Monte seu pedido, A casa, Galeria, Dúvidas, Onde fica; botão pílula "Pedir agora" à direita. No celular, menu hambúrguer que abre em tela cheia.

### Sobre ("A casa")
Título: "Hamburgueria de bairro, feita para dividir a mesa"
Texto: "A Tábua em Chamas fica no Bairro Novo, em Olinda, a poucos passos da beira-mar. É o lugar para sentar com os amigos, pedir um hambúrguer caprichado, dividir a batata e ainda discutir qual é o melhor molho da casa. Se preferir ficar em casa, é só pedir que a gente leva."
Obs.: "a poucos passos da beira-mar" e "a gente leva" dependem de confirmação (distância real e entrega própria); se o João não confirmar, troque por "no coração do Bairro Novo" e "Se preferir ficar em casa, peça pelo WhatsApp".
Ao lado, 2 fotos do salão sobrepostas com leve rotação (-3° e 2°), com cantos de 28 px.

### Cardápio
Título: "Da chapa para a sua tábua"
Subtítulo: "Escolha, chame no WhatsApp e o pedido sai do jeito que você pediu."
Abas em pílula por categoria: "Hambúrgueres", "Batatas", "Combos", "Bebidas", "Sobremesas" (mostrar só as categorias que existirem no array). Cards com foto, nome, ingredientes, preço (só se confirmado) e botão pílula "Quero esse". Todo o cardápio vem de um array JS no topo do script, para o João editar fácil:
`const CARDAPIO = [{ categoria: "Hambúrgueres", nome: "[CONFIRMAR]", descricao: "[CONFIRMAR ingredientes]", preco: null, foto: null }, ...]`
Preencha com 4 hambúrgueres, 2 batatas e 2 combos de exemplo, todos com nome "[CONFIRMAR item]". Se `preco` for null, o preço não aparece.

### Diferenciais
Título: "Por que o pedido se repete"
- "Batata que some primeiro" — "A porção que chega na mesa e acaba antes de todo mundo decidir quem pega a última."
- "Molhos da casa" — "Feitos aqui, para passar na batata, no hambúrguer e no que mais couber." ([CONFIRMAR] quais são os molhos e se são feitos na casa; sem confirmação, use só "Molhos da casa" como título e "Peça para provar." como texto.)
- "Salão para a turma" — "Espaço para chegar com os amigos, a família ou comemorar o aniversário." ([CONFIRMAR] se aceita reserva para grupos.)
- "No Bairro Novo" — "Na Rua José Augusto da Silva Braga, fácil para quem está em Olinda ou vem do Recife."

### Galeria
Título: "Saiu da cozinha"
Mosaico de fotos (anexadas) com 2 alturas diferentes, cantos de 20 px. Clique abre lightbox simples com setas e swipe no celular. Sem fotos anexadas: 6 placeholders tracejados "FOTO: hambúrguer/batata/salão da Tábua em Chamas".

### Depoimentos
SÓ inclua esta seção se o João fornecer avaliações reais (texto, primeiro nome e fonte, ex.: Google). Sem elas, OMITA a seção inteira, inclusive do menu. Nunca escreva depoimento de exemplo. Se houver, título: "Quem já pediu conta", cards com aspas grandes em brasa e a fonte "Avaliação no Google".
Nota do Google: só exiba "4,6 no Google" (ou o número atual) e o total de avaliações se o João confirmar.

### FAQ (acordeão)
Título: "Antes de pedir"
- "Vocês entregam?" — "[CONFIRMAR se tem entrega própria, área e taxa]. Pelo WhatsApp a gente confirma na hora."
- "Qual o horário?" — "[CONFIRMAR horário]"
- "Dá para comer aí?" — "Dá. A casa tem salão no Bairro Novo. [CONFIRMAR se aceita reserva]"
- "Onde fica?" — "R. José Augusto da Silva Braga, 20, Bairro Novo, Olinda-PE. [CONFIRMAR ponto de referência]"
- "Quais formas de pagamento?" — "[CONFIRMAR]"

### Faixa de CTA
Fundo carvão com brilho de brasa vindo de baixo, partículas de faísca e, se anexada, a foto da chapa com overlay de 65%.
Título: "Bateu a fome? A chapa já está quente."
Texto: "Manda o pedido no WhatsApp e a gente confirma o tempo de preparo."
Botão pílula brasa: "Pedir pelo WhatsApp" (pulsando).

### Localização e horário
Título: "Onde fica"
Endereço completo, horário [CONFIRMAR], referência [CONFIRMAR], foto da fachada e mapa do Google Maps embutido por iframe com lazy loading (`https://www.google.com/maps?q=-8.0040974,-34.8453936&z=17&output=embed`), com cantos de 24 px. Botões pílula: "Abrir no Google Maps" (`https://www.google.com/maps/search/?api=1&query=-8.0040974,-34.8453936`) e "Chamar no WhatsApp".

### Rodapé
Logo, endereço, WhatsApp, Instagram (ícone SVG inline com link), "© 2026 Tábua em Chamas" e, por último, centralizado e discreto: "Desenvolvido por Nortix" com link para https://nortixtec.com (target="_blank" rel="noopener").

## 8. Movimento (tudo em JavaScript, compatível com iPhone/Safari)
- Marquee contínuo entre Sobre e Cardápio com: "HAMBÚRGUER · BATATA · MOLHO DA CASA · BAIRRO NOVO · OLINDA · TÁBUA EM CHAMAS ·" em Bricolage Grotesque, letras só com contorno âmbar; velocidade ligada ao scroll (acelera levemente quando rola). transform translate3d com requestAnimationFrame.
- Brilho em texto: um reflexo de brasa para âmbar passa pela palavra destacada de cada título a cada ~6 s (gradiente em background-clip:text, posição animada por JS).
- Partículas: faíscas subindo no hero e na faixa de CTA (canvas; máx. 45 no desktop, 20 no celular), alaranjadas, apagando ao subir. Pausar quando a seção sai da tela (IntersectionObserver).
- Hover nos cards do cardápio: leve inclinação 3D (máx. 6°) seguindo o mouse, a foto dá zoom 1.05 e a borda acende em âmbar. Só em `(hover: hover) and (pointer: fine)`.
- Barra de progresso de leitura de 2 px no topo, gradiente brasa → âmbar.
- CTA pulsando: o botão da faixa de CTA e o botão flutuante do WhatsApp fazem um anel que se expande e some a cada 2,5 s.
- Revelação ao rolar: títulos, textos e cards entram com fade + translateY(24px) via IntersectionObserver, em sequência de 80 ms.
- Header transparente que fica sólido (item 7).
- NÃO use CSS animation-timeline, scroll-timeline nem view-timeline.
- Respeite `prefers-reduced-motion: reduce`: sem intro, sem sticky do hero, sem partículas, sem marquee em movimento, sem tilt; só fades curtos.

## 9. Interação que gera contato: "Monte seu pedido"
Seção logo depois do Cardápio, e também aberta pelos botões "Quero esse" (já com o item marcado).
Título: "Monte seu pedido e mande pronto"
1. Itens: lista vinda do array `CARDAPIO`, cada um com seletor de quantidade em pílula (− 0 +).
2. Observação por item, opcional (campo em pílula): "sem cebola", "ponto da carne" etc.
3. Molhos: chips em pílula vindos de `const MOLHOS = ["[CONFIRMAR]"]` (seleção múltipla; se o array estiver vazio, a etapa some).
4. Como quer receber: "Entrega" ou "Retirar no balcão" ou "Comer no salão" (mostrar só as opções confirmadas em `const ATENDIMENTO = [...]`; enquanto não confirmar, mostre as três). Se "Entrega", aparecem os campos Endereço e Bairro.
5. Nome (campo em pílula).
6. Resumo fixo embaixo (no celular, barra presa no rodapé da tela): "3 itens" e, só se todos os itens escolhidos tiverem preço confirmado, "Total estimado: R$ X" com o aviso "Taxa de entrega confirmada no WhatsApp".
Botão pílula "Enviar pedido no WhatsApp": monta a mensagem e abre `https://wa.me/5581999882130?text=` com encodeURIComponent:
"Olá, Tábua em Chamas! Meu nome é {nome}. Quero fazer um pedido:
{quantidade}x {item} ({observação})
...
Molhos: {molhos}
{Entrega no endereço: {endereço}, {bairro} | Vou retirar no balcão | Vou comer no salão}
Pode confirmar o valor e o tempo?"
Validação simples (pelo menos 1 item e nome obrigatórios; endereço obrigatório se Entrega) com aviso inline, sem alert().

## 10. WhatsApp
Número: 5581999882130. Todos os links no formato `https://wa.me/5581999882130?text=` + mensagem codificada com encodeURIComponent. Mensagens:
- Header "Pedir agora" e hero "Fazer meu pedido": "Olá, Tábua em Chamas! Vi o site e quero fazer um pedido."
- Card "Quero esse" (quando o usuário não usa o montador): "Olá, Tábua em Chamas! Quero pedir {nome do item}. Pode me passar o valor e o tempo?"
- Faixa de CTA: "Olá, Tábua em Chamas! Bateu a fome. O que tem de bom hoje?"
- FAQ/salão: "Olá, Tábua em Chamas! Queria reservar uma mesa para {n} pessoas. Tem lugar?" (só se reserva for confirmada; senão use a mensagem do botão flutuante.)
- Localização: "Olá, Tábua em Chamas! Estou indo aí. Pode me passar uma referência para chegar?"
- Botão flutuante: "Olá, Tábua em Chamas! Vim pelo site e queria tirar uma dúvida."
- "Monte seu pedido": mensagem do item 9.
Botão flutuante redondo do WhatsApp (único elemento circular permitido, por ser ícone) no canto inferior direito, 56 px, com ícone SVG inline. Ele SOME (fade + scale) quando qualquer outro botão de WhatsApp estiver visível na tela (IntersectionObserver em todos os elementos com `data-wa`), durante a intro, o hero e enquanto a barra de resumo do "Monte seu pedido" estiver na tela. Respeitar `env(safe-area-inset-bottom)` no iPhone.

## 11. Botões, campos e celular
- Todo botão, chip, aba, seletor de quantidade, campo de texto e select em formato pílula (border-radius: 999px). Nenhum botão quadrado ou com canto reto.
- Celular perfeito: nada pode estourar a largura (`overflow-x: hidden` no body só como garantia; corrija a causa). Teste nomes longos de itens e os placeholders [CONFIRMAR].
- Toque: sem hover grudado. Todos os efeitos de hover dentro de `@media (hover: hover) and (pointer: fine)`. Área de toque mínima de 44 px.
- Fonte base 16 px nos campos (evita zoom no iPhone). Use `100svh`/`100dvh` com fallback no hero.
- `-webkit-tap-highlight-color: transparent` e estados :active visíveis.
- Imagens com width/height definidos para não pular layout.

## 12. SEO local (só com dados confirmados)
- `<html lang="pt-BR">`
- Title: "Tábua em Chamas | Hamburgueria no Bairro Novo, Olinda"
- Meta description: "Hamburgueria no Bairro Novo, em Olinda: hambúrguer, batata e molhos da casa. Salão para a turma e pedido direto pelo WhatsApp. R. José Augusto da Silva Braga, 20."
- Open Graph: og:title igual ao title, og:description igual à description, og:type "website", og:locale "pt_BR", og:image = foto do hambúrguer em destaque (se anexada).
- Canonical: deixar `<!-- CANONICAL: preencher com o domínio final -->`.
- JSON-LD tipo "Restaurant" com servesCuisine "Hambúrguer", name, address (PostalAddress: streetAddress "R. José Augusto da Silva Braga, 20", addressLocality "Olinda", addressRegion "PE", postalCode "53030-080", addressCountry "BR"), geo (-8.0040974, -34.8453936), telephone "+5581999882130", sameAs [Instagram]. NÃO inclua openingHours, priceRange, menu, acceptsReservations nem aggregateRating até serem confirmados (deixe comentado no código onde entram).
- Um único H1 (o título do hero), H2 por seção.

## 13. Rodapé Nortix
Última linha do rodapé: "Desenvolvido por Nortix", com link para https://nortixtec.com.

## 14. Testes antes de entregar
- Abra o arquivo com Playwright e tire prints em 360, 390, 768, 1024 e 1440 px de largura (página inteira e o hero em 3 posições de scroll: início, meio, fim).
- Verifique: nenhuma rolagem horizontal em nenhuma largura; intro, hero com scroll, abas do cardápio e menu funcionando; todos os links wa.me abrindo com a mensagem certa; "Monte seu pedido" gerando a mensagem certa nas três formas de atendimento; total só aparece com preços confirmados; Google Maps, Instagram e link da Nortix corretos.
- Console sem nenhum erro nem aviso.
- Teste com prefers-reduced-motion ativado.
- Corrija tudo o que estiver errado e só então entregue, com a lista dos [CONFIRMAR] que ainda estão no site.

## 15. Não faça
- Não invente item do cardápio, ingrediente, preço, horário, taxa de entrega, depoimento, nota, número de clientes nem ano de fundação.
- Não cite preço da Nortix em lugar nenhum.
- Não use visual genérico de lanchonete (fundo amarelo e vermelho, hambúrguer de clip-art, neon de template).
- Não use botão quadrado.
- Não baixe imagens da internet nem recrie a logo.
- Não coloque links para Rappi ou iFood como botão principal: o pedido do site vai para o WhatsApp.
- Prévia: se o site for mostrado antes de o cliente fechar, coloque no topo uma faixa fina fixa "Prévia criada pela Nortix. Não é o site oficial." e `<meta name="robots" content="noindex, nofollow">`, ambos marcados com `<!-- PREVIA: remover ao publicar -->` para serem fáceis de apagar depois. A faixa não pode cobrir o header (empurre o layout).
