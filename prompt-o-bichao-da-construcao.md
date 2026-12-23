# Site d'O Bichão da Construção (Cabo de Santo Agostinho, Centro)

## 1. Objetivo
Crie o site d'O Bichão da Construção, loja de material de construção no Centro do Cabo de Santo Agostinho-PE, em UM único arquivo `index.html`, com todo o CSS e todo o JavaScript dentro do próprio arquivo e todas as imagens embutidas em base64. Nenhum arquivo externo além das fontes do Google Fonts. O arquivo tem que funcionar só com upload na Hostinger ou arrastando para o Netlify.

Meta do site: quem está reformando ou construindo no Cabo e acha O Bichão no Google ou no Instagram entende em 10 segundos onde fica a loja, vê o que ela vende (do piso ao telhado) e manda a lista de orçamento pronta no WhatsApp.

## 2. Dados da empresa

### Confirmados (use exatamente assim)
- Nome: O Bichão da Construção (no Google Maps aparece como "O Bichão da Construção (Cabo Centro)"; no site use "O Bichão da Construção" e, onde falar da loja, "Loja Cabo Centro").
- Tipo: loja de material de construção.
- Endereço: Av. Pres. Getúlio Vargas, 280, Centro, Cabo de Santo Agostinho-PE, CEP 54510-430 (número do Google Maps; ver [CONFIRMAR] abaixo).
- Coordenadas do Google Maps: -8.2866618, -35.0380495.
- WhatsApp: +55 81 99416-7218 (link: https://wa.me/5581994167218).
- Instagram: https://www.instagram.com/obichao.daconstrucao/ (@obichao.daconstrucao).
- Produtos citados por clientes em avaliações públicas no Google: cerâmicas (o mais citado, sempre pela variedade), telhas, PVC, pavers e janelas. Use estas 5 categorias como base do catálogo. Os elogios à variedade de cerâmicas são só tom de voz do texto: nunca escreva como depoimento ou citação.

### [CONFIRMAR] (não invente; deixe o marcador visível no lugar até o João preencher)
- [CONFIRMAR] Número do endereço: o Google Maps mostra 280; o cadastro da empresa na Receita mostra 284. Use 280 até o João confirmar.
- [CONFIRMAR] Outras unidades: existe uma empresa registrada como "O Bichão da Construção 2", na Av. Gov. Agamenon Magalhães, 726, Cavaleiro, Jaboatão dos Guararapes. Só crie a seção "Nossas lojas" com essa unidade se o João confirmar que é a mesma marca e que está funcionando. Sem confirmação, o site fala só da loja Cabo Centro.
- [CONFIRMAR] Lista completa de categorias e marcas além das 5 citadas (ex.: cimento, argamassa, tintas, louças, metais, elétrica, hidráulica, ferramentas, porcelanato, portas).
- [CONFIRMAR] Preços. Se o João não mandar, não mostre preço nenhum.
- [CONFIRMAR] Horário de funcionamento por dia.
- [CONFIRMAR] Se faz entrega, para quais bairros/cidades, e se cobra frete.
- [CONFIRMAR] Se vende no atacado (para construtoras, pedreiros, mestres de obra) além do varejo.
- [CONFIRMAR] Formas de pagamento e parcelamento.
- [CONFIRMAR] Ponto de referência do endereço e se tem estacionamento.
- [CONFIRMAR] Se tem showroom/área de exposição de cerâmicas.
- [CONFIRMAR] Cores oficiais da marca (a paleta abaixo é aproximada).
- [CONFIRMAR] Nota e número de avaliações do Google na data da publicação (em 23/12/2026 o Google mostrava 4,9 com 226 avaliações; só use se o João confirmar o número atual).
- [CONFIRMAR] Avaliações reais de clientes para a seção de depoimentos.

## 3. Arquivos que o João vai anexar
Use SOMENTE os arquivos anexados. Não baixe imagens da internet, não use banco de imagens, não gere imagens por IA e não redesenhe nem recrie a logo. Converta cada anexo para base64 e embuta no HTML (comprima antes: JPG/WebP, largura máxima 1600 px, qualidade ~78).

- Logo (PNG/SVG): header, último quadro da intro e rodapé.
- Foto da fachada da loja: último quadro do hero e seção Onde fica.
- Fotos do interior da loja (corredores, prateleiras, exposição de cerâmicas): seção Sobre e Galeria.
- Fotos de cerâmicas e revestimentos (de preferência pisos aplicados ou peças lado a lado): card "Cerâmicas" do catálogo e fundo do bloco "Variedade" nos Diferenciais.
- Fotos de telhas, PVC (forros/tubos), pavers e janelas: um card do catálogo para cada.
- Foto de caminhão/entrega carregada, se houver e se a entrega for confirmada: card "Entrega" nos Diferenciais.

Onde faltar arquivo, deixe um bloco escuro com borda tracejada fina na cor amarelo-obra e o texto "FOTO: [descrição do que entra aqui]" centralizado. Nada de imagem genérica no lugar. Se não vier a logo, escreva "O Bichão" com a fonte de títulos e marque `<!-- LOGO: substituir -->`.

## 4. Direção visual
Escuro e premium, com peso de obra: concreto, ferro, cerâmica esmaltada e o amarelo de sinalização de canteiro. A loja se chama "Bichão": o visual tem que ser grande, firme e confiante, com tipografia pesada e blocos sólidos. Nada de template de "home center" com fundo branco e banner de oferta, capacete de clip-art, martelo cruzado ou faixa zebrada amarela e preta em todo lugar (a faixa zebrada só aparece uma vez, fininha, na faixa de CTA).

Paleta (APROXIMADA, ajustar quando o João confirmar as cores da marca):
- Fundo principal (asfalto): #0E0E0D
- Fundo de seção alternada (concreto escuro): #1A1A18
- Superfície de card (cimento queimado): #24231F
- Destaque principal (amarelo-obra): #F2B21B
- Destaque secundário (terracota de telha): #C2562B
- Cerâmica clara (detalhes, linhas de rejunte): #D9CFC1
- Texto principal: #F2EEE6
- Texto secundário: #A39D92
- Linhas e bordas: rgba(242,178,27,0.18)

Fontes (Google Fonts): títulos em "Archivo" largura expandida (use a família "Archivo" com `font-stretch: 125%` e peso 800; se o navegador não suportar, peso 800 normal); texto em "IBM Plex Sans" (400/500/700). Rótulos, números do catálogo e medidas (m², un.) em "IBM Plex Mono" 500, caixa alta, espaçamento 0.12em.

Conceito: "Do chão ao telhado". Os produtos que os clientes mais citam formam uma casa inteira: paver no chão de fora, cerâmica no piso de dentro, PVC e janelas nas paredes, telha no alto. O site é organizado como uma obra subindo: o catálogo vai de baixo para cima (Pavers → Cerâmicas → PVC → Janelas → Telhas), e cada seção tem um rótulo técnico em mono no canto, como etiqueta de planta baixa ("01 · PISO EXTERNO", "02 · PISO INTERNO" etc.). Assinatura visual: uma grade de rejunte (linhas finas #D9CFC1 a 6% formando quadrados de 48 px, como piso cerâmico visto de cima) no fundo das seções, que acende em amarelo-obra perto do cursor no desktop.

Textura: grão sutil sobre o fundo (canvas ou SVG noise com opacidade 0.05) e uma leve aspereza de concreto nos cards (SVG noise com opacidade 0.04).

## 5. Intro de palavras rolando
Ao abrir, tela cheia asfalto. Palavras grandes em Archivo expandida passam uma a uma no centro, de baixo para cima, cada uma ~360 ms, com leve desfoque de movimento:
"Paver." → "Cerâmica." → "PVC." → "Janela." → "Telha." → "Cabo." → "O Bichão."
Cada palavra entra "assentada": surge de baixo, passa um pouco do ponto e desce 4 px, como peça colocada na argamassa. Na última ("O Bichão."), a palavra fica parada, a logo anexada aparece por cima com fade e a tela se abre como um piso sendo levantado: a tela se divide numa grade de 6×4 placas que viram e somem em sequência diagonal, revelando o hero. Duração total máx. 3 s. Botão "Pular" discreto em pílula no canto. Só mostra na primeira visita da sessão (sessionStorage dentro de try/catch). Com prefers-reduced-motion: sem intro, entra direto no hero.

## 6. Hero com efeito de scroll (obrigatório)
O hero é uma seção presa (sticky) com altura de 320vh, controlada por JavaScript (requestAnimationFrame lendo a posição do scroll; não use CSS animation-timeline nem scroll-timeline). Progresso p de 0 a 1. A cena é uma casinha em SVG inline montada em camadas, em traço fino e blocos chapados da paleta (estilizada, não fotográfica):

- Quadro 1 (p = 0 a 0,15): fundo asfalto com a grade de rejunte. No centro, só uma linha de chão em amarelo-obra e o rótulo pequeno em mono "MATERIAL DE CONSTRUÇÃO · CENTRO · CABO DE SANTO AGOSTINHO". Indicação "role" com uma seta fina pulsando.
- Quadro 2 (p = 0,15 a 0,32): o chão é assentado: pavers (retângulos em espinha de peixe) entram da esquerda para a direita na calçada, um por um, ligados ao scroll; em seguida, o piso interno é coberto por placas de cerâmica quadradas que aparecem em sequência diagonal. Etiqueta mono que troca: "01 · PAVER" → "02 · CERÂMICA".
- Quadro 3 (p = 0,32 a 0,50): as paredes sobem do chão (retângulos crescendo de baixo para cima), um forro de PVC (linhas horizontais finas) desliza por dentro, e duas janelas encaixam nas paredes com um pequeno quique. Etiqueta: "03 · PVC" → "04 · JANELA".
- Quadro 4 (p = 0,50 a 0,68): o telhado é montado: fileiras de telhas em terracota #C2562B caem de cima, fileira por fileira, da beirada para a cumeeira. Ao fechar a última fileira, uma luz amarela acende dentro das janelas. Etiqueta: "05 · TELHA".
- Quadro 5 (p = 0,68 a 0,86): a casinha dá zoom para trás e faz crossfade para a FOTO da fachada da loja (anexada), que começa com zoom 1.2 e desfocada e vai para zoom 1.0 e nítida, com overlay escuro de 55%. Entra o título palavra por palavra:
  "Do chão ao telhado, sai tudo daqui."
  e o subtítulo: "O Bichão da Construção tem cerâmica, telha, PVC, paver e janela no Centro do Cabo. Monte a sua lista e receba o orçamento pelo WhatsApp."
- Quadro 6 (p = 0,86 a 1): os dois botões em pílula sobem com fade: "Pedir orçamento" (amarelo-obra com texto asfalto, abre o WhatsApp) e "Ver os produtos" (contorno amarelo-obra, rola até o Catálogo).
No celular: mesma sequência com altura de 230vh, casinha menor e título em 3 linhas. Com prefers-reduced-motion: mostrar direto o quadro 6 estático (foto + título + botões), sem sticky. Se a foto da fachada não for anexada, o quadro 5 mantém a casinha montada em SVG e mostra ao lado o placeholder tracejado "FOTO: fachada da loja".

## 7. Seções e textos (use estes textos)

### Header
Transparente sobre o hero; ao rolar 80 px vira sólido #0E0E0D com 92% de opacidade e blur. Logo à esquerda; links: Produtos, Monte seu orçamento, A loja, Dúvidas, Onde fica; botão pílula "Orçamento" à direita. No celular, menu hambúrguer que abre em tela cheia.

### Sobre ("A loja")
Título: "Loja de bairro com tamanho de Bichão"
Texto: "O Bichão da Construção fica na Avenida Presidente Getúlio Vargas, no Centro do Cabo. É onde quem está reformando a casa ou tocando uma obra encontra do piso ao telhado num lugar só: cerâmicas para escolher com calma, telhas, PVC, pavers e janelas. Chegou com a medida, sai com a lista resolvida."
Obs.: "sai com a lista resolvida" é tom de voz; se o João achar exagerado, troque por "a gente ajuda a fechar a lista".
Ao lado, 2 fotos do interior da loja sobrepostas com leve rotação (-3° e 2°), cantos de 24 px.

### Catálogo ("Produtos")
Título: "Do chão ao telhado"
Subtítulo: "Escolha a categoria, veja as fotos e peça o orçamento do que precisa."
Cards na ordem da obra, cada um com a etiqueta mono, foto, nome, uma linha de descrição e botão pílula "Quero orçamento":
- "01 · Pavers" — "Para calçada, garagem e área externa."
- "02 · Cerâmicas" — "Muita opção de piso e revestimento para escolher na loja." (card maior, ocupando 2 colunas no desktop, porque é o que os clientes mais citam)
- "03 · PVC" — "[CONFIRMAR se é forro, tubos e conexões, ou os dois]."
- "04 · Janelas" — "[CONFIRMAR materiais e modelos: alumínio, vidro, madeira]."
- "05 · Telhas" — "[CONFIRMAR tipos: cerâmica, fibrocimento, colonial]."
Depois, uma linha de chips em pílula "Também temos:" vinda de `const OUTRAS_CATEGORIAS = []` (vazia até o João confirmar; se vazia, a linha some).
Todo o catálogo vem de um array JS no topo do script, para o João editar fácil:
`const CATALOGO = [{ id: "pavers", etiqueta: "01 · PISO EXTERNO", nome: "Pavers", descricao: "...", foto: null, unidade: "m²" }, ...]`
Sem preço em nenhum card (a loja trabalha com orçamento; só inclua preço se o João mandar).

### Diferenciais
Título: "Por que o pessoal volta para o Bichão"
- "Variedade de cerâmica" — "Opção para a sala, a cozinha, o banheiro e a área de fora, para comparar lado a lado." ([CONFIRMAR] se há área de exposição; sem confirmação, tire "para comparar lado a lado".)
- "Do piso ao telhado" — "Paver, cerâmica, PVC, janela e telha na mesma loja, sem rodar a cidade atrás de cada item."
- "No Centro do Cabo" — "Na Getúlio Vargas, fácil de chegar para quem mora ou tem obra no Cabo de Santo Agostinho."
- "Entrega na obra" — "[CONFIRMAR área e frete]." (Só inclua este card se a entrega for confirmada.)
- "Para obra grande também" — "Preço de quantidade para construtora, mestre de obra e pedreiro." (Só inclua se a venda no atacado for confirmada.)

### Galeria
Título: "Por dentro da loja"
Mosaico de fotos (anexadas) com 2 alturas diferentes, cantos de 20 px. Clique abre lightbox simples com setas e swipe no celular. Sem fotos anexadas: 6 placeholders tracejados "FOTO: loja / cerâmicas / telhas do Bichão".

### Depoimentos
SÓ inclua esta seção se o João fornecer avaliações reais (texto, primeiro nome e fonte, ex.: Google). Sem elas, OMITA a seção inteira, inclusive do menu. Nunca escreva depoimento de exemplo. Se houver, título: "Quem já levou daqui", cards com aspas grandes em amarelo-obra e a fonte "Avaliação no Google".
Nota do Google: só exiba "4,9 no Google" (ou o número atual) e o total de avaliações se o João confirmar.

### FAQ (acordeão)
Título: "Antes de vir à loja"
- "Vocês entregam?" — "[CONFIRMAR se entrega, área e frete]. Mande o endereço da obra no WhatsApp e a gente confirma."
- "Qual o horário?" — "[CONFIRMAR horário]"
- "Como peço orçamento?" — "Monte a lista aqui no site ou mande uma foto da lista no WhatsApp. A resposta vem pelo próprio WhatsApp."
- "Vendem em quantidade para obra?" — "[CONFIRMAR atacado]"
- "Onde fica?" — "Av. Pres. Getúlio Vargas, 280, Centro, Cabo de Santo Agostinho-PE. [CONFIRMAR ponto de referência]"
- "Quais formas de pagamento?" — "[CONFIRMAR]"

### Faixa de CTA
Fundo amarelo-obra com texto asfalto, uma faixa zebrada fininha (8 px) em cima e embaixo e a grade de rejunte em asfalto a 8%.
Título: "Tem obra começando? Manda a lista."
Texto: "Pode ser escrita à mão, foto ou só a medida do cômodo. A gente responde com o orçamento."
Botão pílula asfalto com texto amarelo-obra: "Mandar minha lista" (pulsando).

### Onde fica e horário
Título: "Onde fica"
Endereço completo, horário [CONFIRMAR], referência [CONFIRMAR], foto da fachada e mapa do Google Maps embutido por iframe com lazy loading (`https://www.google.com/maps?q=-8.2866618,-35.0380495&z=17&output=embed`), cantos de 24 px. Botões pílula: "Abrir no Google Maps" (`https://www.google.com/maps/search/?api=1&query=-8.2866618,-35.0380495`) e "Chamar no WhatsApp".
Se o João confirmar a unidade de Jaboatão, transforme em "Nossas lojas" com duas abas em pílula (Cabo Centro / Cavaleiro); sem confirmação, só Cabo Centro.

### Rodapé
Logo, endereço, WhatsApp, Instagram (ícone SVG inline com link), "© 2026 O Bichão da Construção" e, por último, centralizado e discreto: "Desenvolvido por Nortix" com link para https://nortixtec.com (target="_blank" rel="noopener").

## 8. Movimento (tudo em JavaScript, compatível com iPhone/Safari)
- Marquee contínuo entre Sobre e Catálogo com: "CERÂMICA · TELHA · PVC · PAVER · JANELA · CENTRO DO CABO · O BICHÃO ·" em Archivo expandida, letras só com contorno amarelo-obra; velocidade ligada ao scroll (acelera levemente quando rola). transform translate3d com requestAnimationFrame.
- Brilho em texto: um reflexo branco-quente passa pela palavra destacada de cada título a cada ~6 s, como luz batendo em cerâmica esmaltada (gradiente em background-clip:text, posição animada por JS).
- Partículas: no hero e na faixa de CTA, poeira fina de obra (canvas; máx. 40 no desktop, 18 no celular), pontinhos cinza-claro e alguns amarelos flutuando devagar. Pausar quando a seção sai da tela (IntersectionObserver).
- Hover nos cards do catálogo: leve inclinação 3D (máx. 6°) seguindo o mouse, a foto dá zoom 1.05, a borda acende em amarelo-obra e a etiqueta mono desliza 4 px. Só em `(hover: hover) and (pointer: fine)`.
- Grade de rejunte que acende perto do cursor (item 4), só em `(hover: hover) and (pointer: fine)`.
- Barra de progresso de leitura de 2 px no topo, gradiente amarelo-obra → terracota.
- CTA pulsando: o botão da faixa de CTA e o botão flutuante do WhatsApp fazem um anel que se expande e some a cada 2,5 s.
- Revelação ao rolar: títulos, textos e cards entram com fade + translateY(24px) via IntersectionObserver, em sequência de 80 ms (no catálogo, de baixo para cima, seguindo a ordem da obra).
- Header transparente que fica sólido (item 7).
- NÃO use CSS animation-timeline, scroll-timeline nem view-timeline.
- Respeite `prefers-reduced-motion: reduce`: sem intro, sem sticky do hero, sem partículas, sem marquee em movimento, sem tilt, sem grade que acende; só fades curtos.

## 9. Interação que gera contato: "Monte seu orçamento"
Seção logo depois do Catálogo, e também aberta pelos botões "Quero orçamento" (já com a categoria marcada).
Título: "Monte sua lista e mande pronta"
Subtítulo: "Não precisa saber o nome técnico. Escolha, coloque a medida e a gente responde com o orçamento."
1. Categoria: chips em pílula vindos do `CATALOGO` (seleção múltipla). Cada categoria escolhida abre uma linha própria.
2. Para Pavers e Cerâmicas: calculadora de área. Campos em pílula "Comprimento (m)" e "Largura (m)" do cômodo ou área, botão "+ outro cômodo" para somar áreas, e checkbox "Somar 10% para cortes e perdas" (marcado por padrão). Mostra em tempo real: "Área: 12,0 m² · Com folga: 13,2 m²". Campo opcional "Onde vai: sala, cozinha, banheiro, área externa..." e "Modelo/cor que viu (opcional)".
3. Para Telhas: campos "Comprimento do telhado (m)" e "Largura (m)" e mostra a área em m², com o aviso "A quantidade de telhas depende do modelo: a loja calcula no orçamento." (não calcule número de telhas).
4. Para PVC e Janelas: campo de texto livre em pílula "O que precisa (medida e quantidade)".
5. Entrega: "Vou retirar na loja" ou "Quero entrega" (controle por `const FAZ_ENTREGA = null` no topo do script: `true` mostra as duas opções; `false` mostra só "Vou retirar na loja"; `null`, enquanto não confirmado, mostra as duas opções e um comentário `<!-- CONFIRMAR entrega -->` no código). Se "Quero entrega", aparecem Bairro e Cidade.
6. Nome (campo em pílula).
7. Resumo fixo embaixo (no celular, barra presa no rodapé da tela): "3 itens na lista".
Botão pílula "Enviar lista no WhatsApp": monta a mensagem e abre `https://wa.me/5581994167218?text=` com encodeURIComponent:
"Olá, Bichão da Construção! Meu nome é {nome}. Queria um orçamento:
- Cerâmica: {área com folga} m² ({onde vai}; {modelo})
- Paver: {área} m²
- Telha: telhado de {área} m²
- PVC: {texto}
- Janela: {texto}
{Vou retirar na loja | Entrega em {bairro}, {cidade}}
Pode me passar o valor?"
(Só as linhas das categorias escolhidas.) Validação simples (pelo menos 1 categoria com medida ou texto, e nome obrigatório; bairro obrigatório se entrega) com aviso inline, sem alert(). Números no formato brasileiro (vírgula decimal) na tela e na mensagem.

## 10. WhatsApp
Número: 5581994167218. Todos os links no formato `https://wa.me/5581994167218?text=` + mensagem codificada com encodeURIComponent. Mensagens:
- Header "Orçamento" e hero "Pedir orçamento": "Olá, Bichão da Construção! Vi o site e queria um orçamento."
- Card "Quero orçamento" (quando o usuário não usa o montador): "Olá, Bichão da Construção! Queria orçamento de {categoria}. Pode me ajudar?"
- Faixa de CTA "Mandar minha lista": "Olá, Bichão da Construção! Tenho uma obra começando e vou mandar minha lista para orçamento."
- Onde fica: "Olá, Bichão da Construção! Estou indo na loja do Centro. Pode me passar uma referência?"
- Botão flutuante: "Olá, Bichão da Construção! Vim pelo site e queria tirar uma dúvida."
- "Monte seu orçamento": mensagem do item 9.
Botão flutuante redondo do WhatsApp (único elemento circular permitido, por ser ícone) no canto inferior direito, 56 px, com ícone SVG inline. Ele SOME (fade + scale) quando qualquer outro botão de WhatsApp estiver visível na tela (IntersectionObserver em todos os elementos com `data-wa`), durante a intro, o hero e enquanto a barra de resumo do "Monte seu orçamento" estiver na tela. Respeitar `env(safe-area-inset-bottom)` no iPhone.

## 11. Botões, campos e celular
- Todo botão, chip, aba, campo de texto, campo numérico e select em formato pílula (border-radius: 999px). Nenhum botão quadrado ou com canto reto. Os cards podem ter cantos de 20–28 px; botões e campos, sempre pílula.
- Celular perfeito: nada pode estourar a largura (`overflow-x: hidden` no body só como garantia; corrija a causa). Teste o nome longo "O Bichão da Construção", os títulos em Archivo expandida (reduza o font-stretch no celular se quebrar feio) e os placeholders [CONFIRMAR].
- Campos de medida com `inputmode="decimal"` e aceitando vírgula.
- Toque: sem hover grudado. Todos os efeitos de hover dentro de `@media (hover: hover) and (pointer: fine)`. Área de toque mínima de 44 px.
- Fonte base 16 px nos campos (evita zoom no iPhone). Use `100svh`/`100dvh` com fallback no hero.
- `-webkit-tap-highlight-color: transparent` e estados :active visíveis.
- Imagens com width/height definidos para não pular layout.

## 12. SEO local (só com dados confirmados)
- `<html lang="pt-BR">`
- Title: "O Bichão da Construção | Material de construção no Centro do Cabo"
- Meta description: "Loja de material de construção no Centro do Cabo de Santo Agostinho: cerâmicas, telhas, PVC, pavers e janelas. Av. Pres. Getúlio Vargas, 280. Orçamento pelo WhatsApp."
- Open Graph: og:title igual ao title, og:description igual à description, og:type "website", og:locale "pt_BR", og:image = foto da fachada (se anexada).
- Canonical: deixar `<!-- CANONICAL: preencher com o domínio final -->`.
- JSON-LD tipo "HardwareStore" com: name "O Bichão da Construção", address (PostalAddress: streetAddress "Av. Pres. Getúlio Vargas, 280", addressLocality "Cabo de Santo Agostinho", addressRegion "PE", postalCode "54510-430", addressCountry "BR"), geo (-8.2866618, -35.0380495), telephone "+5581994167218", sameAs [Instagram]. NÃO inclua openingHours, priceRange, aggregateRating nem a unidade de Jaboatão até serem confirmados (deixe comentado no código onde entram).
- Um único H1 (o título do hero), H2 por seção.

## 13. Rodapé Nortix
Última linha do rodapé: "Desenvolvido por Nortix", com link para https://nortixtec.com.

## 14. Testes antes de entregar
- Abra o arquivo com Playwright e tire prints em 360, 390, 768, 1024 e 1440 px de largura (página inteira e o hero em 4 posições de scroll: início, chão assentado, telhado montado, fim).
- Verifique: nenhuma rolagem horizontal em nenhuma largura; intro, hero com scroll e menu funcionando; calculadora somando cômodos e aplicando os 10% certo (ex.: 3 × 4 = 12,0 m² → 13,2 m²), aceitando vírgula; "Monte seu orçamento" gerando a mensagem certa com retirada e com entrega; todos os links wa.me abrindo com a mensagem certa; Google Maps, Instagram e link da Nortix corretos.
- Console sem nenhum erro nem aviso.
- Teste com prefers-reduced-motion ativado.
- Corrija tudo o que estiver errado e só então entregue, com a lista dos [CONFIRMAR] que ainda estão no site.

## 15. Não faça
- Não invente produto, marca, preço, horário, frete, área de entrega, depoimento, nota, número de clientes, ano de fundação nem unidade.
- Não cite preço da Nortix em lugar nenhum.
- Não use visual genérico de home center (fundo branco com banner de oferta, capacete ou martelo de clip-art, zebrado por todo lado).
- Não use botão quadrado.
- Não baixe imagens da internet nem recrie a logo.
- Não calcule quantidade de telhas, sacos de argamassa ou caixas de cerâmica: o site só calcula área; a quantidade vem no orçamento da loja.
- Prévia: se o site for mostrado antes de o cliente fechar, coloque no topo uma faixa fina fixa "Prévia criada pela Nortix. Não é o site oficial." e `<meta name="robots" content="noindex, nofollow">`, ambos marcados com `<!-- PREVIA: remover ao publicar -->` para serem fáceis de apagar depois. A faixa não pode cobrir o header (empurre o layout).
