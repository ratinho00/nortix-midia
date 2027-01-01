# Site da Pousada Nossa Ilha (Ilha de Itamaracá, Praia de São Paulo)

## 1. Objetivo
Crie o site da Pousada Nossa Ilha, pousada pé na areia na Praia de São Paulo, Ilha de Itamaracá-PE, em UM único arquivo `index.html`, com todo o CSS e todo o JavaScript dentro do próprio arquivo e todas as imagens embutidas em base64. Nenhum arquivo externo além das fontes do Google Fonts. O arquivo tem que funcionar só com upload na Hostinger ou arrastando para o Netlify.

Meta do site: quem procura "pousada em Itamaracá" no Google, ou já viu a pousada no Booking, encontra uma página própria, vê em poucos segundos que ela fica de frente para o mar, com piscina, jardim e café da manhã elogiado, olha os quartos e manda um pedido de reserva já montado (datas, número de pessoas, tipo de quarto) direto para a pousada, sem intermediário. Público principal: casais e famílias de Recife e da Região Metropolitana que querem um fim de semana de descanso na ilha, e turistas de fora que preferem falar direto com quem recebe.

## 2. Dados da empresa

### Confirmados (use exatamente assim)
- Nome: Pousada Nossa Ilha.
- O que é: pousada à beira-mar (pé na areia), com acesso direto à praia (Google Maps, Kayak e Trip.com concordam).
- Endereço: Rua Araponga, s/n, Praia de São Paulo, Ilha de Itamaracá-PE, CEP 53900-000.
- Telefone fixo: (81) 3544-3199 (Google Maps, Kayak e Trip.com). Link de ligação: `tel:+558135443199`.
- Estrutura citada por mais de uma fonte: piscina, piscina infantil, jardim, Wi-Fi gratuito, estacionamento gratuito, quartos com ar-condicionado, banheiro privativo e TV.
- Café da manhã servido pela pousada e elogiado pelos hóspedes ("muito diversificado", segundo avaliação publicada). Se está incluso na diária: [CONFIRMAR].
- Reputação (Google Maps, visto em 01/01/2027): nota 4,7 com 319 avaliações; hóspedes elogiam o café da manhã, o nascer do sol, a limpeza e a equipe atenciosa. Use isso só como TOM do texto. Não mostre nota, número de avaliações nem estrelas até o João confirmar os números atuais (ver Depoimentos).

### [CONFIRMAR] (não invente; deixe o marcador visível no lugar até o João preencher)
- [CONFIRMAR] Número de WhatsApp para reservas. O único número público é o fixo (81) 3544-3199, e não sabemos se ele tem WhatsApp. Ver regra do item 10.
- [CONFIRMAR] Tipos de quarto, quantos de cada, quantas pessoas cabem em cada um e o que cada um tem (vista para o mar, varanda, frigobar). Um diretório cita 9 quartos, quarto "deluxe", quartos família, frigobar e varanda: nada disso vai para o site sem o João confirmar.
- [CONFIRMAR] Se o café da manhã está incluso na diária e o horário dele. Um guia cita chá da tarde de cortesia: só entra se confirmado.
- [CONFIRMAR] Horário de check-in e check-out (as fontes divergem: 12h30 ou 14h para entrada).
- [CONFIRMAR] Política de crianças (idade que não paga, cama extra) e de pets (um diretório diz que não aceita).
- [CONFIRMAR] Formas de pagamento, sinal para reserva e política de cancelamento.
- [CONFIRMAR] Distâncias a pontos conhecidos (Forte Orange, Praia do Forno da Cal, Praia de Jaguaribe, Coroa do Avião). As fontes divergem; não escreva metros nem minutos sem confirmação.
- [CONFIRMAR] Ponto de referência para chegar na Rua Araponga.
- [CONFIRMAR] Instagram e e-mail (só o Facebook foi localizado: https://m.facebook.com/pages/Pousada-Nossa-Ilha/299365830573283, e não abriu nesta pesquisa).
- [CONFIRMAR] Logo e cores oficiais (a paleta abaixo é aproximada).
- [CONFIRMAR] Ano de abertura (não escreva "há X anos").
- [CONFIRMAR] Avaliações reais de hóspedes para a seção de depoimentos.
- Preços: NÃO coloque diária nem "a partir de R$" no site. A pousada não publica preço próprio; os valores que aparecem em Booking e Kayak são de terceiros e mudam por data.

## 3. Arquivos que o João vai anexar
Use SOMENTE os arquivos anexados. Não baixe imagens da internet (nem do Booking, Google ou Facebook), não use banco de imagens, não gere imagens por IA e não redesenhe nem recrie a logo. Converta cada anexo para base64 e embuta no HTML (comprima antes: JPG/WebP, largura máxima 1600 px, qualidade ~78).

- Logo (PNG/SVG): header, último quadro da intro e rodapé.
- Foto da praia em frente à pousada (de preferência no nascer do sol): quadro 4 do hero e imagem do Open Graph.
- Foto da fachada / entrada: seção Como chegar.
- Fotos da piscina e do jardim: seção A pousada e Galeria.
- Fotos de cada tipo de quarto (cama, banheiro, varanda se houver): cards da seção Quartos (uma foto por card; a primeira do array de cada quarto é a capa).
- Fotos da mesa do café da manhã: seção Café da manhã.
- Outras fotos (áreas comuns, detalhes, vista): Galeria.

Onde faltar arquivo, deixe um bloco escuro com borda tracejada fina na cor areia e o texto "FOTO: [descrição do que entra aqui]" centralizado. Nada de imagem genérica de praia no lugar. Se não vier a logo, escreva "Pousada" em caixa alta pequena (Outfit 600, letter-spacing 0.2em) e, embaixo, "Nossa Ilha" em Cormorant Garamond itálico 600, com um pequeno sol em SVG (semicírculo coral sobre uma linha) à esquerda, e marque `<!-- LOGO: substituir -->`.

## 4. Direção visual
Escuro e premium, com a luz da hora mais bonita da ilha: o céu de antes do amanhecer. Fundo azul-petróleo quase preto (o mar ainda escuro), um coral quente de sol nascendo como destaque principal, areia clara para linhas finas e números, e um verde-mar discreto para detalhes. Pousada de praia acolhedora e bem cuidada, nada de "resort genérico". Proibido: coqueiro em clip-art, prancha de surf, ondinhas de desenho, turquesa-neon, foto de banco de imagem de praia caribenha, fonte manuscrita de "verão".

Paleta (APROXIMADA, ajustar quando o João confirmar as cores da marca):
- Fundo principal (mar antes do amanhecer): #0A1317
- Fundo de seção alternada: #0F1C21
- Superfície de card: #15272D
- Destaque principal (sol nascendo, coral): #F2A46B
- Destaque secundário (areia, usar em linhas finas, números, rótulos): #E6D5B8
- Verde-mar (detalhes, ícones): #5FB0A4
- Luz (brilhos e halos): #FFF3E3
- Texto principal: #EEF3F1
- Texto secundário: #93A7A9
- Linhas e bordas: rgba(230,213,184,0.16)

Fontes (Google Fonts): títulos em "Cormorant Garamond" (500/600, itálico nas palavras de destaque, títulos grandes com letter-spacing -0.01em); texto em "Outfit" (400/500/600). Rótulos pequenos em caixa alta Outfit 600 com letter-spacing 0.16em.

Conceito: "Primeira luz na Praia de São Paulo". O site inteiro acompanha o amanhecer visto da varanda da pousada: começa escuro como o mar às 5h e, conforme a pessoa rola, a luz coral sobe. Elemento-assinatura: a linha do horizonte, uma linha fina areia (1 px) que atravessa a tela e aparece sob cada H2; sobre ela, um pequeno semicírculo de sol coral que "nasce" (sobe de trás da linha) quando o título entra na tela. O gradiente de fundo das seções esquenta de leve do topo para o rodapé (do #0A1317 puro no topo para um toque de coral a 4% na faixa de CTA). Cards com cantos de 24 px, borda areia a 16% e reflexo de água bem sutil na base (gradiente coral a 5%).

## 5. Intro de palavras rolando
Ao abrir, tela cheia #0A1317 com a linha do horizonte no centro. Palavras grandes em Cormorant Garamond itálico sobem uma a uma acima da linha, cada uma ~380 ms, com leve desfoque de movimento:
"Maré." → "Primeira luz." → "Café na mesa." → "Pé na areia." → "Pousada Nossa Ilha."
Na última, o sol coral nasce de trás da linha do horizonte, a luz se espalha pela tela como um amanhecer acelerado e a linha se abre revelando o hero. A logo anexada aparece com fade quando o sol termina de subir. Duração total máx. 3 s. Botão "Pular" discreto em pílula no canto. Só mostra na primeira visita da sessão (sessionStorage dentro de try/catch). Com prefers-reduced-motion: sem intro, entra direto no hero.

## 6. Hero com efeito de scroll (obrigatório)
O hero é uma seção presa (sticky) com altura de 300vh, controlada por JavaScript (requestAnimationFrame lendo a posição do scroll; não use CSS animation-timeline nem scroll-timeline). Progresso p de 0 a 1:

- Quadro 1 (p = 0 a 0,15): céu escuro #0A1317 com poucos pontos de estrela bem fracos. No terço de baixo, a linha do horizonte e, abaixo dela, o mar desenhado em SVG com 3 faixas de ondulação suave (paths que se movem devagar em JS). Em cima, o rótulo pequeno "POUSADA PÉ NA AREIA · PRAIA DE SÃO PAULO · ILHA DE ITAMARACÁ". Indicação "role" com seta fina pulsando.
- Quadro 2 (p = 0,15 a 0,35): o sol coral nasce de trás do horizonte ligado ao scroll (translateY de 100% a 0), o céu faz gradiente do petróleo para um coral-areia suave perto da linha, as estrelas somem, e um reflexo de luz em faixas quebradas aparece no mar sob o sol.
- Quadro 3 (p = 0,35 a 0,55): sobre o céu que clareia, entram uma de cada vez três palavras curtas em Cormorant itálico: "acordar" · "descer" · "mergulhar". Cada palavra nasce da linha do horizonte e sobe.
- Quadro 4 (p = 0,55 a 0,75): as palavras sobem e somem; o desenho faz crossfade para a FOTO real da praia em frente à pousada (anexada), que começa com zoom 1.2 e desfocada e vai para zoom 1.0 e nítida, com overlay #0A1317 a 55% na metade de baixo. A linha do horizonte continua visível e vira a linha de base do título.
- Quadro 5 (p = 0,75 a 0,9): entra o título palavra por palavra, com "de frente para o mar" em itálico coral:
  "Acordar de frente para o mar na Praia de São Paulo."
  e o subtítulo: "Pousada pé na areia na Ilha de Itamaracá, com piscina, jardim e café da manhã que os hóspedes não esquecem. Escolha as datas e fale direto com a gente."
- Quadro 6 (p = 0,9 a 1): aparecem dois botões em pílula: "Pedir minha reserva" (coral sólido, pulsando de leve; rola até o formulário do item 9) e "Ver os quartos" (contorno areia, rola até Quartos). Embaixo, uma linha pequena: "Rua Araponga, s/n · Praia de São Paulo · Itamaracá-PE".

Sem foto anexada da praia: no quadro 4 o céu do amanhecer desenhado fica e o título aparece sobre ele (sem bloco tracejado no hero). No celular, mesma sequência com altura de 240vh e sol menor. Com prefers-reduced-motion: mostrar direto o estado final do quadro 6, sem seção presa.

## 7. Seções e textos (já escritos; use como estão)
Header transparente sobre o hero, que vira sólido (#0A1317 a 92% com blur) depois de 60 px de scroll. Logo à esquerda; à direita, links "A pousada", "Quartos", "Café da manhã", "Como chegar" e botão pílula "Reservar" (rola até o formulário do item 9). No celular, menu em gaveta com os mesmos itens.

**Hero:** ver item 6.

**Faixa marquee** (logo abaixo do hero, rolando devagar, Outfit caixa alta, separador "·" em coral):
"Pé na areia · Praia de São Paulo · Piscina e jardim · Café da manhã · Ilha de Itamaracá · Reserva direto com a pousada"

**A pousada / Sobre** (H2: "Uma pousada pequena, com a praia no quintal.")
"A Pousada Nossa Ilha fica na Rua Araponga, na Praia de São Paulo, com acesso direto à areia. É daquelas pousadas em que você acorda cedo sem querer, só para ver o sol nascer sobre o mar, desce para o café e passa o resto do dia entre a praia, a piscina e a sombra do jardim. Os hóspedes voltam falando do café da manhã, da limpeza e do jeito atencioso de quem recebe."
Ao lado: foto da piscina ou do jardim (ou bloco "FOTO: piscina e jardim").
Abaixo, 6 ícones pequenos em traço fino verde-mar com rótulo (só o que é confirmado): "Pé na areia", "Piscina", "Piscina infantil", "Jardim", "Wi-Fi", "Estacionamento gratuito". Ar-condicionado e TV ficam na seção Quartos.

**Quartos** (H2: "Escolha onde você vai acordar.")
Cards montados a partir de um array `QUARTOS` no topo do script, para o João editar. Cada item: `{ nome, pessoas, itens: [], fotos: [], confirmado: false }`. Enquanto `confirmado` for false, o card mostra a etiqueta pequena "[CONFIRMAR]". Sugestão inicial (TODOS [CONFIRMAR], nomes provisórios):
1. "Quarto casal" — pessoas: "[CONFIRMAR]" — itens: "Ar-condicionado", "Banheiro privativo", "TV".
2. "Quarto família" — pessoas: "[CONFIRMAR]" — itens: "Ar-condicionado", "Banheiro privativo", "TV".
Nunca mostre preço no card. Cada card tem carrossel das fotos do quarto (arrastar no celular) e um botão pílula "Quero este quarto", que rola até o formulário do item 9 e já deixa aquele quarto marcado no passo 2. Quando o João confirmar, ele ajusta nomes, capacidade e itens (frigobar, varanda, vista para o mar só se confirmados).

**Café da manhã** (H2: "O café que vira assunto na volta para casa.")
"Tem hospedagem em que o café é só um detalhe. Aqui ele aparece em quase toda avaliação: mesa farta, variada, com cara de casa. Depois é só atravessar para a areia."
Linha pequena abaixo: "Café da manhã incluso: [CONFIRMAR] · Horário: [CONFIRMAR]".
Foto da mesa do café em destaque largo (ou bloco "FOTO: mesa do café da manhã"). Não liste itens do cardápio (tapioca, frutas etc.) até o João confirmar.

**Diferenciais** (H2: "Por que reservar direto com a gente.")
4 cards, números em Cormorant areia:
1. "Pé na areia de verdade." — "Da pousada para a praia, sem atravessar rua." [o João confirma a frase "sem atravessar rua"; se não for assim, troque por "Acesso direto à praia."]
2. "Piscina para os dias de maré cheia." — "E piscina infantil para as crianças brincarem perto de você."
3. "Fale com quem recebe." — "Tire suas dúvidas e combine a reserva direto com a pousada."
4. "Estacionamento gratuito." — "Venha de carro do Recife sem se preocupar com onde deixar."

**Galeria** (H2: "Um pouco da ilha antes de você chegar.")
Grade em mosaico das fotos anexadas (praia, piscina, jardim, quartos, café), leve zoom no hover (só desktop) e abertura em tela cheia ao tocar, com setas e arrastar para o lado no celular.

**Depoimentos**
Só entra se o João enviar avaliações reais (texto, nome como aparece no Google e data). Se vierem, use um array `DEPOIMENTOS` e mostre em carrossel com o título "Quem já acordou aqui." e, abaixo, o link "Ver todas as avaliações no Google" para o Google Maps. Sem avaliações enviadas, OMITA a seção inteira (não crie cards vazios nem texto de exemplo). Não mostre nota nem número de avaliações sem confirmação.

**FAQ** (H2: "Perguntas antes de fazer a mala.") — acordeão, num array `FAQ` para editar fácil:
- "A pousada fica mesmo na beira da praia?" — "Sim. A Pousada Nossa Ilha tem acesso direto à areia da Praia de São Paulo, na Ilha de Itamaracá."
- "O café da manhã está incluso?" — "[CONFIRMAR]"
- "Qual o horário de check-in e check-out?" — "[CONFIRMAR]"
- "Tem estacionamento?" — "Tem, e é gratuito para hóspedes."
- "Posso levar crianças? Até que idade não paga?" — "Crianças são bem-vindas e temos piscina infantil. Idade e valores: [CONFIRMAR]"
- "Aceitam pet?" — "[CONFIRMAR]"
- "Como faço a reserva e como pago?" — "Preencha o pedido de reserva aqui no site e envie. A pousada responde com a disponibilidade e as formas de pagamento. [CONFIRMAR sinal e cancelamento]"
- "Como chegar do Recife?" — "A pousada fica na Rua Araponga, na Praia de São Paulo, Ilha de Itamaracá. Use o botão do Google Maps na seção Como chegar. [CONFIRMAR rota recomendada e ponto de referência]"
Enquanto a resposta tiver "[CONFIRMAR]", a pergunta fica visível com o marcador (para o João ver o que falta).

**Faixa de CTA** (fundo com o sol grande nascendo atrás da linha do horizonte e partículas de luz):
Título: "O sol nasce todo dia aqui. Escolha o seu."
Texto: "Diga as datas e quantas pessoas vêm. A gente responde com a disponibilidade."
Botão pílula pulsando: "Pedir minha reserva" (rola até o formulário do item 9).

**Como chegar** (H2: "Na Praia de São Paulo, Ilha de Itamaracá.")
Endereço completo, telefone (81) 3544-3199 com link `tel:`, botão pílula "Abrir no Google Maps" (https://www.google.com/maps/search/?api=1&query=Pousada+Nossa+Ilha+Rua+Araponga+Praia+de+S%C3%A3o+Paulo+Itamarac%C3%A1), mapa embutido com iframe do Google Maps (mesma busca, `loading="lazy"`), foto da fachada (ou bloco "FOTO: fachada e entrada da pousada").
Linhas: "Check-in e check-out: [CONFIRMAR]" · "Ponto de referência: [CONFIRMAR]" · "Perto de: [CONFIRMAR distâncias ao Forte Orange e às praias vizinhas]".

**Rodapé**
Logo, endereço, telefone, links das redes (Facebook: https://m.facebook.com/pages/Pousada-Nossa-Ilha/299365830573283; Instagram "[CONFIRMAR]"), link "Pedir reserva". Última linha: "Desenvolvido por Nortix" (item 13).

## 8. Movimento (todo em JavaScript, compatível com iPhone/Safari)
- Marquee: faixa do item 7, translateX contínuo via requestAnimationFrame, pausa quando fora da tela (IntersectionObserver).
- Brilho em texto: uma faixa de luz quente (#FFF3E3) passa devagar sobre o trecho em itálico coral do H1 e do título da faixa de CTA (background-clip: text com gradiente animado por JS; com prefixo -webkit-).
- Partículas: canvas leve no hero e na faixa de CTA, 40 pontos no desktop e 18 no celular, cores #FFF3E3 e #F2A46B em baixa opacidade, como reflexos de sol na água, subindo e cintilando devagar. Pausar quando fora da tela.
- Ondulação do mar em SVG no hero (paths animados em JS).
- Sol que nasce sob cada H2 ao entrar na tela (item 4).
- Hover nos cards: sobe 4 px, borda coral a 40% e o reflexo da base fica mais forte (só `@media (hover: hover) and (pointer: fine)`).
- Barra de progresso de leitura: 2 px no topo, gradiente verde-mar → coral (o "dia" avançando).
- CTA pulsando: os botões principais com um anel coral que expande e some a cada 2,4 s.
- Revelação ao rolar: seções e cards entram com fade + translateY 24 px (IntersectionObserver).
- Header transparente que fica sólido (item 7).
- Não use CSS animation-timeline nem scroll-timeline. Tudo com transform e opacity.
- prefers-reduced-motion: desligar intro, hero preso, partículas, ondulação, marquee (vira texto parado), brilho e pulso; manter só fades curtos.

## 9. Interação que gera contato: "Monte seu pedido de reserva"
Seção logo depois de Quartos (id `reserva`, H2: "Monte seu pedido de reserva."). Formulário em 4 passos curtos, com chips e campos em pílula, e uma prévia viva da mensagem ao lado (balão estilo WhatsApp) que atualiza a cada escolha:
1. "Quando você quer vir?" — dois campos de data (Chegada e Saída, `type="date"`, fonte 16 px, data mínima = hoje pelo fuso America/Recife; a saída não pode ser antes da chegada). Embaixo, calculado: "{n} noite(s)". Chips rápidos opcionais: "Fim de semana", "Feriado", "Ainda não sei as datas" (este desativa os campos de data e a mensagem diz "datas flexíveis").
2. "Qual quarto?" — chips gerados do array `QUARTOS` + "Vocês me indicam". Se veio do botão "Quero este quarto", já vem marcado.
3. "Quem vem?" — contadores em pílula (– / +): Adultos (mínimo 1, começa em 2) e Crianças (começa em 0). Para cada criança, aparece um seletor de idade em pílula (0 a 17). Chip opcional: "É uma comemoração" (abre um campo curto "O que vão comemorar?").
4. "Seu nome" — campo de texto opcional, pílula, fonte 16 px.
Botão final pílula: "Enviar pedido de reserva". A mensagem montada é:
"Olá! Vim pelo site da Pousada Nossa Ilha. [Meu nome é {nome}.] Gostaria de saber a disponibilidade para {chegada dd/mm/aaaa} a {saída dd/mm/aaaa} ({n} noites) [ou: datas flexíveis], quarto: {quarto}, {adultos} adulto(s) [e {crianças} criança(s) de {idades} anos]. [Vamos comemorar: {texto}.] Pode me passar os valores e as condições?"
(As partes entre colchetes só entram se preenchidas.) Botão desabilitado até ter datas válidas (ou "Ainda não sei as datas") e um quarto escolhido. Sem preço em lugar nenhum. O envio segue a regra do item 10.

## 10. WhatsApp e contato
No topo do script: `const WHATSAPP_NUMERO = ""; // [CONFIRMAR] só dígitos, ex.: 5581999999999` e `const TELEFONE_FIXO = "+558135443199";`.
- Quando `WHATSAPP_NUMERO` estiver preenchido, todo botão de contato abre `https://wa.me/${WHATSAPP_NUMERO}?text=` + encodeURIComponent(mensagem), com `target="_blank" rel="noopener"`.
- Enquanto estiver vazio: o botão do formulário vira "Copiar pedido e ligar": copia a mensagem montada para a área de transferência (navigator.clipboard dentro de try/catch, com fallback de seleção de texto), mostra o aviso "Pedido copiado. Ligue para (81) 3544-3199 ou cole a mensagem no WhatsApp da pousada." e abre `tel:+558135443199`. Os outros botões de WhatsApp viram "Ligar para a pousada" com `tel:`. Não crie link wa.me para o número fixo sem o João confirmar que ele tem WhatsApp.
Mensagens de cada botão (para quando o WhatsApp estiver confirmado):
- Header "Reservar" e hero "Pedir minha reserva": rolam até o formulário (não abrem WhatsApp).
- Botão "WhatsApp" do menu em gaveta e do rodapé: "Olá! Vim pelo site da Pousada Nossa Ilha e queria tirar uma dúvida."
- FAQ (link "Perguntar para a pousada" no fim do acordeão): "Olá! Vim pelo site da Pousada Nossa Ilha e tenho uma pergunta antes de reservar."
- Seção Café da manhã (link pequeno "Perguntar sobre o café"): "Olá! Vim pelo site da Pousada Nossa Ilha. O café da manhã está incluso na diária?"
- Formulário: item 9.
Botão flutuante redondo (ícone do WhatsApp em SVG inline quando o número estiver confirmado; ícone de telefone enquanto não), fundo coral, canto inferior direito, 56 px, respeitando `env(safe-area-inset-bottom)`, com a mensagem do rodapé. Ele SOME (fade e desce) sempre que o hero, a seção de reserva, a faixa de CTA ou o rodapé estiverem visíveis (IntersectionObserver), para nunca ficar em cima de outro botão de contato.

## 11. Botões, campos e celular
- TODO botão, chip, contador, campo de texto, campo de data e link com cara de botão em formato pílula (border-radius: 999px). Nenhum botão quadrado ou com canto reto.
- Celular perfeito: nada pode estourar a largura (sem rolagem horizontal em 360 px). `overflow-x: clip` no body como segurança, mas resolva a causa. Títulos com `clamp()`; o H1 em 360 px não pode passar de 4 linhas. Chips quebram em várias linhas; os dois campos de data ficam um embaixo do outro abaixo de 420 px.
- Toque: sem hover grudado. Todos os efeitos de hover dentro de `@media (hover: hover) and (pointer: fine)`. Área de toque mínima de 44 px.
- Fonte base 16 px em todos os campos (evita zoom no iPhone). Estilize o `input[type=date]` no Safari (appearance, altura mínima, cor do texto). Use `100svh`/`100dvh` com fallback no hero.
- `-webkit-tap-highlight-color: transparent` e estados :active visíveis.
- Imagens com width/height definidos para não pular layout.

## 12. SEO local (só com dados confirmados)
- `<html lang="pt-BR">`
- Title: "Pousada Nossa Ilha | Pousada pé na areia na Praia de São Paulo, Itamaracá-PE"
- Meta description: "Pousada pé na areia na Praia de São Paulo, Ilha de Itamaracá-PE, com piscina, jardim, estacionamento e café da manhã. Monte seu pedido de reserva e fale direto com a pousada."
- Open Graph: og:title igual ao title, og:description igual à description, og:type "website", og:locale "pt_BR", og:image = foto da praia ou da piscina (se anexada).
- Canonical: deixar `<!-- CANONICAL: preencher com o domínio final -->`.
- JSON-LD tipo "LodgingBusiness" com name "Pousada Nossa Ilha", address (PostalAddress: streetAddress "Rua Araponga, s/n, Praia de São Paulo", addressLocality "Ilha de Itamaracá", addressRegion "PE", postalCode "53900-000", addressCountry "BR"), telephone "+558135443199", amenityFeature (LocationFeatureSpecification, value true) só para: "Piscina", "Piscina infantil", "Wi-Fi gratuito", "Estacionamento gratuito", "Jardim", "Acesso direto à praia". NÃO inclua checkinTime, checkoutTime, petsAllowed, numberOfRooms, priceRange, starRating, geo, sameAs do Instagram nem aggregateRating até serem confirmados (deixe comentado no código onde entram).
- Um único H1 (o título do hero), H2 por seção.

## 13. Rodapé Nortix
Última linha do rodapé: "Desenvolvido por Nortix", com link para https://nortixtec.com.

## 14. Testes antes de entregar
- Abra o arquivo com Playwright e tire prints em 360, 390, 768, 1024 e 1440 px de largura (página inteira e o hero em 3 posições de scroll: início, meio, fim).
- Verifique: nenhuma rolagem horizontal em nenhuma largura; intro e botão "Pular"; hero com scroll nos 6 quadros; menu em gaveta; acordeão do FAQ; carrossel dos quartos e galeria em tela cheia no toque; formulário do item 9 (datas válidas e inválidas, contagem de noites, "Ainda não sei as datas", 0 e 2 crianças com idades, com e sem nome, botão "Quero este quarto" marcando o quarto, prévia do balão atualizando); com `WHATSAPP_NUMERO` vazio, o modo "Copiar pedido e ligar" e os links `tel:`; com um número de teste preenchido, todos os links wa.me com a mensagem certa (depois volte a deixar vazio); botão flutuante sumindo quando outro CTA está visível; seção Depoimentos ausente enquanto `DEPOIMENTOS` estiver vazio; Google Maps, Facebook e link da Nortix corretos.
- Console sem nenhum erro nem aviso.
- Teste com prefers-reduced-motion ativado.
- Corrija tudo o que estiver errado e só então entregue, com a lista dos [CONFIRMAR] que ainda estão no site.

## 15. Não faça
- Não invente tipo de quarto, capacidade, comodidade, horário, política, preço, depoimento, nota, número de hóspedes, distância nem ano de abertura.
- Não coloque diária, "a partir de R$" ou preço de Booking/Kayak. Não cite preço da Nortix em lugar nenhum.
- Não prometa o que não foi confirmado ("vista para o mar de todos os quartos", "a melhor pousada da ilha", "café incluso").
- Não use visual genérico de praia (coqueiro de clip-art, turquesa-neon, foto de banco de imagem, fonte de "verão").
- Não use botão quadrado.
- Não baixe imagens da internet nem recrie a logo.
- Prévia: se o site for mostrado antes de o cliente fechar, coloque no topo uma faixa fina fixa "Prévia criada pela Nortix. Não é o site oficial." e `<meta name="robots" content="noindex, nofollow">`, ambos marcados com `<!-- PREVIA: remover ao publicar -->` para serem fáceis de apagar depois. A faixa não pode cobrir o header (empurre o layout).
