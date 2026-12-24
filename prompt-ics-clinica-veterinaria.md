# Site da IC's Clínica Veterinária (Camaragibe, Bairro Novo do Carmelo)

## 1. Objetivo
Crie o site da IC's Clínica Veterinária, clínica veterinária no Bairro Novo do Carmelo, em Camaragibe-PE, em UM único arquivo `index.html`, com todo o CSS e todo o JavaScript dentro do próprio arquivo e todas as imagens embutidas em base64. Nenhum arquivo externo além das fontes do Google Fonts. O arquivo tem que funcionar só com upload na Hostinger ou arrastando para o Netlify.

Meta do site: o tutor que acha a IC's no Google entende em 10 segundos que é uma clínica veterinária no Carmelo, em que dias ela atende, e chama no WhatsApp para marcar a consulta do seu cão ou gato.

## 2. Dados da empresa

### Confirmados (use exatamente assim)
- Nome: IC's Clínica Veterinária (escreva sempre "IC's", com apóstrofo; no texto corrido pode usar "a IC's"). Não explique o que significa a sigla.
- Tipo: clínica veterinária.
- Endereço: Rua Maria Adélia Collier, 120, Bairro Novo do Carmelo, Camaragibe-PE, CEP 54759-430.
- Coordenadas do Google Maps: -8.0175314, -34.9828377.
- WhatsApp: +55 81 99466-3266 (link base: https://wa.me/5581994663266).
- No Google, a clínica tem nota 5,0 e os tutores elogiam o cuidado no pós-operatório (por isso cirurgia e pós-operatório entram no site como serviço real). NÃO escreva nota, número de avaliações nem estrelas no site.

### [CONFIRMAR] (não invente; deixe o marcador visível no lugar até o João preencher)
- Horário. Um diretório público (fonte secundária, pode estar desatualizado) mostra: terça, quinta, sexta e sábado das 9h às 17h; segunda, quarta e domingo fechado. Use esse horário no site, mas com a etiqueta pequena "[CONFIRMAR]" ao lado da tabela, e deixe o horário num único objeto JavaScript (`HORARIO`) fácil de trocar, que alimenta a tabela, o selo "aberto agora/fechado agora" e os dias do formulário.
- Lista completa de serviços além de consulta clínica e cirurgia com acompanhamento pós-operatório (ex.: vacinas, castração, exames, internamento, banho e tosa, farmácia). Nenhum desses entra como confirmado.
- Se atende urgência ou emergência. Por enquanto o site NÃO diz que atende emergência.
- Espécies atendidas (cães e gatos são o óbvio; outros animais só se confirmados).
- Se a consulta é com hora marcada ou por ordem de chegada.
- Instagram da clínica (há indício de que publica vídeos lá; endereço do perfil não confirmado).
- Nome do(s) veterinário(s) e CRMV, se a clínica quiser mostrar.
- Formas de pagamento, ponto de referência e estacionamento.
- Cores oficiais e logo (ver seção 3).
- Preços: nenhum. Não publique preço de nada.
- Avaliações reais para depoimentos (o João vai mandar, com o primeiro nome do tutor).

## 3. Arquivos que o João vai anexar
Use SOMENTE as imagens anexadas. Não baixe imagem da internet, não use banco de imagens, não gere foto de animal e não recrie a logo. Onde faltar arquivo, deixe um espaço com borda tracejada em pílula e o texto "Foto a enviar: <qual>".
- `logo` (PNG ou SVG): header, intro (último quadro) e rodapé. Sem logo, escreva "IC's" em texto na fonte de títulos, sem desenhar símbolo.
- `fachada`: seção "Onde fica" e og:image.
- `recepcao` / `ambiente`: seção "Sobre".
- `consultorio` e `centro-cirurgico` (se houver): cards de serviços e galeria.
- `pacientes` (fotos de cães e gatos atendidos, com autorização do tutor): galeria e faixa de CTA.
- `equipe` (opcional): "Sobre", só se o João mandar e confirmar nomes.
Converta tudo para base64 dentro do HTML, redimensionando para no máximo 1600 px no lado maior e comprimindo (WebP ou JPEG qualidade 80) para o arquivo não passar de ~3 MB.

## 4. Direção visual
- Escuro e premium, calmo como uma sala de espera à noite, nada de pet shop colorido.
- Paleta (aproximada, cores da marca não confirmadas; troque pelas da logo se vier):
  - Fundo noite: #0B1214
  - Superfície grafite: #121C1F
  - Verde-clínico (destaque principal): #3FB8A4
  - Menta clara (brilhos, linhas): #A8E6D6
  - Âmbar (CTA secundário, calor): #F2B45A
  - Texto: #EEF3F1 / texto secundário: #9FB3AE
- Fontes: "Fraunces" (títulos, peso 600, um pouco de itálico em palavras-chave) + "Manrope" (texto e botões, 400/600). Google Fonts com `display=swap`.
- Conceito: "O cuidado não termina quando a cirurgia acaba." A ideia visual é a linha de batimento (traço de monitor cardíaco) em menta, que atravessa o site como um fio: ela desenha a pata no hero, separa seções e pulsa devagar no CTA. É a assinatura da IC's: atenção contínua, do primeiro exame até a alta.
- Cantos generosos (cards 24 px), sombras suaves com leve brilho verde, muito espaço em branco (escuro).

## 5. Intro de palavras rolando
Tela cheia, fundo #0B1214, ao abrir o site (dura no máximo 2,4 s, tem botão "Pular" em pílula e só aparece uma vez por sessão; com prefers-reduced-motion, pule direto para o hero).
Palavras, uma por vez, subindo de baixo e saindo por cima, em Fraunces grande, centralizadas:
1. "Consulta."
2. "Cirurgia."
3. "Pós-operatório."
4. "Carmelo."
5. "IC's." (em verde-clínico, com a logo se anexada)
No fim, a linha de batimento cruza a tela da esquerda para a direita e "abre" a intro como uma cortina (a tela se divide ao longo da linha), revelando o hero.

## 6. Hero com efeito de scroll (obrigatório)
Hero preso (sticky) por ~250vh de rolagem, animado por JavaScript conforme o progresso do scroll (0 a 1), com requestAnimationFrame. Desenho em SVG feito no código (não é imagem).
- Quadro 1 (0–0,2): fundo escuro, título visível. Uma linha reta fina em menta atravessa a tela na altura de 60%.
- Quadro 2 (0,2–0,45): a linha ganha os picos de um batimento (traço de ECG), desenhado com stroke-dashoffset da esquerda para a direita; um ponto brilhante corre na ponta.
- Quadro 3 (0,45–0,7): o último pico se curva e se fecha no contorno de uma pata (almofada central e quatro dedos), no centro-direita da tela; o resto da linha se apaga.
- Quadro 4 (0,7–0,9): a pata se preenche de verde-clínico com brilho suave e pulsa uma vez, devagar; aparece a linha "Terça, quinta, sexta e sábado, das 9h às 17h [CONFIRMAR]" (puxada do objeto `HORARIO`).
- Quadro 5 (0,9–1): os dois botões do hero sobem e ficam fixos; o hero solta e a página continua.
No celular, a pata fica abaixo do título, menor, e o hero ocupa 200vh. Com prefers-reduced-motion: mostre direto o quadro final, sem sticky.

## 7. Seções e textos (use estes textos)

### Header
Transparente sobre o hero, fica sólido (#0B1214 com 92% de opacidade e desfoque) depois de 80 px de rolagem. Esquerda: logo. Direita (desktop): "Serviços", "Como marcar", "Onde fica", e botão em pílula "Marcar consulta" (WhatsApp). Celular: menu em gaveta com os mesmos itens.

### Hero
- Sobretítulo: "Clínica veterinária no Bairro Novo do Carmelo, Camaragibe"
- H1: "Do primeiro exame ao último ponto, *a gente acompanha.*" (itálico em verde-clínico no trecho final)
- Texto: "Consulta, cirurgia e um pós-operatório de perto, do jeito que os tutores contam no Google. Fale com a IC's pelo WhatsApp e marque o atendimento do seu cão ou gato."
- Botão principal: "Marcar consulta no WhatsApp"
- Botão secundário (contorno): "Ver como chegar" (rola até "Onde fica")
- Selo pequeno: "Aberto agora" / "Fechado agora · abre <dia> às 9h" calculado pelo objeto `HORARIO` no fuso America/Recife, com "[CONFIRMAR]" enquanto o horário não for confirmado.

### Sobre ("A clínica")
- H2: "Uma clínica de bairro que não solta a mão depois da alta."
- Texto: "A IC's Clínica Veterinária fica na Rua Maria Adélia Collier, no Bairro Novo do Carmelo. É aqui que o tutor de Camaragibe traz o cão ou o gato para consultar, operar e, principalmente, ser acompanhado depois. Quem já passou por uma cirurgia com a gente costuma lembrar disso: as orientações claras para casa, o retorno combinado e a atenção até o bichinho voltar ao normal."
- Espaço para a foto `recepcao` e, se vier, `equipe` com nome e CRMV [CONFIRMAR].

### Serviços
- H2: "O que a IC's faz"
- Card 1 (confirmado): "Consulta clínica": "Avaliação completa do seu animal, conversa sem pressa e um plano claro do que fazer a seguir."
- Card 2 (confirmado): "Cirurgia com pós-operatório acompanhado": "Do preparo à recuperação: você sai sabendo os cuidados em casa e quando voltar. Os tutores da IC's destacam justamente esse acompanhamento."
- Cards 3 a 6: deixe 4 cards no mesmo estilo com título "[CONFIRMAR] Serviço" e texto "Serviço a confirmar com a clínica." Comente no código os candidatos para o João escolher (vacinas, castração, exames, internamento, retorno pós-cirúrgico, banho e tosa), mas NÃO publique nenhum deles como texto final.
- Cada card tem o link "Perguntar no WhatsApp" com a mensagem pronta daquele serviço (seção 10).

### Diferenciais
- H2: "Por que tutores voltam"
- 1. "Pós-operatório de perto": "Orientação para casa e retorno combinado. É o que mais aparece nas avaliações da clínica."
- 2. "No seu bairro": "No Bairro Novo do Carmelo, em Camaragibe, sem atravessar a cidade com o animal no colo."
- 3. "Fala direto pelo WhatsApp": "Tira dúvida, marca e confirma o horário pelo mesmo número."
- 4. "[CONFIRMAR]": espaço para um quarto diferencial que a clínica informar (ex.: hora marcada, estacionamento). Sem confirmação, mostre só 3.

### Galeria
- H2: "Por dentro da IC's"
- Grade irregular (masonry) com `consultorio`, `centro-cirurgico`, `ambiente` e `pacientes`; toque abre em tela cheia com setas e fechar em pílula. Sem fotos, mostre 6 espaços tracejados "Foto a enviar".

### Depoimentos
Só com avaliações reais que o João anexar (texto exato e primeiro nome). Sem elas, OMITA a seção inteira (não deixe título vazio). Não mostre nota nem estrelas.

### FAQ (acordeão)
- "Como marco uma consulta?" → "Pelo WhatsApp (81) 99466-3266. Diga o nome e a espécie do animal e o que está acontecendo, e a clínica confirma o dia e o horário."
- "Em que dias a clínica atende?" → texto gerado do objeto `HORARIO` + "[CONFIRMAR]".
- "Vocês fazem cirurgia?" → "Sim. E o acompanhamento depois da cirurgia faz parte do atendimento: você recebe as orientações para casa e combina o retorno."
- "Atendem emergência?" → "[CONFIRMAR] Em caso de urgência, chame no WhatsApp antes de sair de casa para saber se a clínica pode receber o seu animal na hora."
- "Quais animais vocês atendem?" → "[CONFIRMAR] Cães e gatos." 
- "Quais as formas de pagamento?" → "[CONFIRMAR]"

### Faixa de CTA
- Fundo grafite com a linha de batimento passando devagar.
- Título: "Seu animal merece ser acompanhado, não só atendido."
- Botão pulsando: "Chamar a IC's no WhatsApp"

### Onde fica e horário
- H2: "Onde fica"
- Endereço completo, foto `fachada`, mapa do Google embutido por iframe com as coordenadas (-8.0175314, -34.9828377) e carregamento lazy, botão "Abrir no Google Maps" (https://www.google.com/maps/search/?api=1&query=-8.0175314,-34.9828377) e botão "Chamar no WhatsApp".
- Ponto de referência: "[CONFIRMAR]".
- Tabela de horário com os 7 dias gerada pelo `HORARIO`, dia de hoje destacado, e a etiqueta "[CONFIRMAR]".

### Rodapé
Logo, endereço, WhatsApp, Instagram "[CONFIRMAR]" (não coloque link enquanto não for confirmado), horário resumido, "© 2026 IC's Clínica Veterinária". Última linha: "Desenvolvido por Nortix" (seção 13).

## 8. Movimento (tudo em JavaScript, compatível com iPhone/Safari)
Não use CSS `animation-timeline` nem `scroll-timeline`. Use IntersectionObserver, requestAnimationFrame e listeners de scroll passivos.
- Marquee: faixa fina entre o hero e "A clínica" com "Consulta · Cirurgia · Pós-operatório · Bairro Novo do Carmelo · Camaragibe ·", rolando devagar, pausando ao tocar.
- Brilho em texto: reflexo de luz passando no trecho em itálico do H1 e no título da faixa de CTA, a cada 6 s.
- Partículas: poucos pontos de luz menta (no máximo 30 no desktop, 12 no celular) subindo devagar no fundo do hero, em canvas, pausando fora da tela.
- Hover nos cards: leve elevação, borda acendendo em verde-clínico e a pequena linha de batimento do card se desenhando. Só em `@media (hover: hover)`.
- Barra de progresso de leitura no topo, 3 px, em gradiente verde-clínico → menta.
- CTA pulsando: o botão da faixa de CTA e o flutuante pulsam suavemente (escala 1 → 1,04) a cada 3 s.
- Revelação ao rolar: títulos e cards sobem 24 px e aparecem, em sequência, uma vez só.
- Header transparente que fica sólido (seção 7).
- Divisores: a linha de batimento se desenha entre as seções quando entra na tela.
- prefers-reduced-motion: desligue intro, sticky do hero, partículas, marquee em movimento, pulsos e brilho; mostre tudo no estado final.

## 9. Interação que gera contato: "Prepare a consulta"
Seção própria logo depois de "Serviços" (H2: "Prepare a consulta em 30 segundos"), também acessível pelo menu "Como marcar".
- Campos (todos em pílula):
  1. Espécie: botões "Cão", "Gato", "Outro" (se "Outro", aparece campo "Qual?").
  2. Nome do animal (texto).
  3. Idade aproximada (texto livre, ex.: "3 anos").
  4. Motivo: "Consulta", "Retorno de cirurgia", "Avaliação para cirurgia", "Outro motivo" (os serviços de [CONFIRMAR] entram aqui depois de confirmados).
  5. Conte rapidinho o que está acontecendo (área de texto opcional, até 300 caracteres).
  6. Dia preferido: só os dias abertos do objeto `HORARIO`, a partir de hoje, os próximos 6.
  7. Período: "Manhã" ou "Tarde".
- Botão "Mandar no WhatsApp" abre wa.me com a mensagem montada, por exemplo:
  "Oi, IC's! Quero marcar um atendimento. Animal: Thor (cão), 3 anos. Motivo: retorno de cirurgia. O que está acontecendo: está com os pontos vermelhos. Prefiro sábado, 27/12, de manhã. Pode me confirmar o horário?"
- Validação simples (espécie, nome e motivo obrigatórios), mensagem de erro em português, nada é enviado para servidor.
- Abaixo do botão, aviso pequeno: "O horário só fica marcado depois que a clínica confirmar pelo WhatsApp."

## 10. WhatsApp
Número: 5581994663266. Use `encodeURIComponent` em todas as mensagens.
- Header, hero e flutuante: "Oi, IC's! Vi o site e quero marcar uma consulta para o meu animal."
- Card "Consulta clínica": "Oi, IC's! Quero marcar uma consulta clínica. Quais horários vocês têm?"
- Card "Cirurgia com pós-operatório": "Oi, IC's! Queria saber sobre cirurgia e como funciona o acompanhamento pós-operatório."
- Cards [CONFIRMAR]: "Oi, IC's! Queria saber sobre <serviço>." (gerado a partir do título do card quando for confirmado).
- "Onde fica": "Oi, IC's! Estou indo até a clínica. Tem algum ponto de referência?"
- Faixa de CTA: "Oi, IC's! Quero marcar um atendimento para o meu animal."
- "Prepare a consulta": mensagem da seção 9.
- Botão flutuante redondo-pílula no canto inferior direito, com ícone do WhatsApp em SVG e o texto "Marcar consulta" no desktop; some (fade) quando qualquer outro botão de WhatsApp ou a seção "Prepare a consulta" estiver visível na tela (IntersectionObserver), e volta quando sair. Respeita a área segura do iPhone (`env(safe-area-inset-bottom)`).

## 11. Botões, campos e celular
- Todos os botões, campos, seletores, chips e o botão de pular da intro em pílula (border-radius 999px). Nenhum botão quadrado.
- Celular perfeito em 360 px: nada estoura a largura (`overflow-x: clip` no body como segurança, mas sem esconder erro real), textos com `clamp()`, áreas de toque de no mínimo 44 px, campos com fonte de 16 px (iPhone não dá zoom).
- Sem hover grudado no toque: efeitos de hover só dentro de `@media (hover: hover) and (pointer: fine)`; no toque use estado `:active` curto.
- `100svh` em vez de `100vh` no hero; `-webkit-tap-highlight-color: transparent`.

## 12. SEO local (só com dados confirmados)
- `<html lang="pt-BR">`.
- Title: "IC's Clínica Veterinária | Bairro Novo do Carmelo, Camaragibe-PE"
- Meta description: "Clínica veterinária no Bairro Novo do Carmelo, em Camaragibe. Consulta e cirurgia com pós-operatório acompanhado. Marque pelo WhatsApp (81) 99466-3266."
- Open Graph: og:title igual ao title, og:description igual à description, og:type "website", og:locale "pt_BR", og:image = foto da fachada (se anexada).
- Canonical: deixar `<!-- CANONICAL: preencher com o domínio final -->`.
- JSON-LD tipo "VeterinaryCare" com: name "IC's Clínica Veterinária", address (PostalAddress: streetAddress "Rua Maria Adélia Collier, 120", addressLocality "Camaragibe", addressRegion "PE", postalCode "54759-430", addressCountry "BR"), geo (-8.0175314, -34.9828377), telephone "+5581994663266". NÃO inclua openingHours, sameAs (Instagram), priceRange nem aggregateRating até serem confirmados (deixe comentado no código onde entram).
- Um único H1 (o título do hero), H2 por seção.

## 13. Rodapé Nortix
Última linha do rodapé: "Desenvolvido por Nortix", com link para https://nortixtec.com.

## 14. Testes antes de entregar
- Abra o arquivo com Playwright e tire prints em 360, 390, 768, 1024 e 1440 px de largura (página inteira e o hero em 4 posições de scroll: início, batimento desenhado, pata formada, fim).
- Verifique: nenhuma rolagem horizontal em nenhuma largura; intro (e botão "Pular"), hero com scroll e menu do celular funcionando; selo "aberto agora/fechado agora" correto em America/Recife (teste simulando uma terça às 10h e uma segunda às 10h); "Prepare a consulta" mostrando só dias abertos e gerando a mensagem certa; todos os links wa.me abrindo com a mensagem certa; Google Maps e link da Nortix corretos; botão flutuante sumindo e voltando.
- Console sem nenhum erro nem aviso.
- Teste com prefers-reduced-motion ativado.
- Corrija tudo o que estiver errado e só então entregue, com a lista dos [CONFIRMAR] que ainda estão no site.

## 15. Não faça
- Não invente serviço, preço, horário, atendimento de emergência ou 24h, espécie atendida, nome de veterinário, CRMV, depoimento, nota, número de clientes, número de cirurgias nem ano de fundação.
- Não cite preço da Nortix em lugar nenhum.
- Não use visual genérico de pet shop (fundo branco, osso e patinha de clip-art espalhados, cores de bala) nem foto de banco de imagens.
- Não use botão quadrado.
- Não baixe imagens da internet nem recrie a logo.
- Não dê orientação médica no site (dose, remédio, diagnóstico); o site só encaminha para a clínica.
- Prévia: se o site for mostrado antes de o cliente fechar, coloque no topo uma faixa fina fixa "Prévia criada pela Nortix. Não é o site oficial." e `<meta name="robots" content="noindex, nofollow">`, ambos marcados com `<!-- PREVIA: remover ao publicar -->` para serem fáceis de apagar depois. A faixa não pode cobrir o header (empurre o layout).
