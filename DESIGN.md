---
name: Encontro dos Arcanjos — Céu de Luz
version: 1.0.0
description: Identidade visual do site do Encontro dos Arcanjos. Mobile-first (~90% no celular). Toda edição visual segue este arquivo; mudança de regra só com o ok do Jordy.
colors:
  ceu-fundo: "#eaf3fb"
  tinta: "#173a5e"
  dourado: "#c9a227"
  dourado-suave: "#e8d9a0"
  vidro: "rgba(255,255,255,0.55)"
  vidro-borda: "rgba(201,162,39,0.35)"
typography:
  leitura:
    fontFamily: "Source Sans 3"
    fontSize: 18px
    lineHeight: 1.55
    minSize: 16px
    maxSize: 28px
  interface:
    minFontSize: 14px
rounded:
  card: 20px
  pill: 999px
---

# Encontro dos Arcanjos — DESIGN.md

## Visão geral
"Céu de Luz": céu claro, vidro translúcido com reflexos, dourado só nos detalhes finos.
Menos é mais: texto redundante sai, controle fino e compacto, nada pula de posição ao trocar de tela.
Mobile primeiro; desktop só a partir de 1100px (estilo Facebook) e nunca altera o mobile.

## Cores
- Fundo de céu claro; tinta azul-marinho para texto.
- Dourado discreto: bordas finas, ícones, detalhes — nunca fundo pesado nem amarelo demais.
- Cada força tem a cor da sua vela como destaque (anel, brilho, véu de conclusão). Anjo da Guarda: dourado #fab30b (destaque, não é cor de vela confirmada). Tsadkiel: azul royal, destaque #2d6cbb.
- Cards da tela inicial: vidro em tinta suave por card (azul, âmbar pálido, verde-água, lilás), efeito Lucent só nesses 4 cards.

## Tipografia
- Leitura (orações, terços, banhos): Source Sans 3, 18px, entrelinha 1,55, A−/A+ entre 16–28px, tela cheia, etapas numeradas.
- Interface: nunca abaixo de 14px; tudo cabe numa tela sem baixar a fonte.
- Palavras das rezas nunca mudam; só organização.

## Layout
- Linha/card inteiro clicável; estrela só favorita.
- Sem pulo de layout: espaço reservado para medalhas/emblemas e carregamentos.
- Selos só para exceção (NOVO, número no sino, pontinho de comando novo, anel do próximo dia, visto dos dias feitos). Sem cadeados, percentuais ou etiquetas decorativas.
- Abas e filtros finos e na mesma posição entre telas (Orações/Terços; Todas/Favoritas → Todos/Favoritos).
- Barra inferior de 6 itens em vidro fosco claro, anel de brilho no selecionado.

## Componentes
- Botões principais: vidro simplificado com reflexos e detalhes dourados + liquid glass discreto (brilho seguindo o dedo, tilt leve; respeitar prefers-reduced-motion/transparency).
- Botão "Ver os ciclos e começar": vidro azul-marinho, borda dourada fina, sem arco-íris.
- Ciclos: dias desbloqueiam só em ordem; Segundo Comando (7 dias) só aparece após concluir os 21 — antes, bolha discreta e fina no fim da tela: "Ao concluir os 21 dias, o Segundo Comando de 7 dias será liberado · Já concluí" (tocar abre confirmação).
- Conclusão dos 21 dias: véu de luz na cor da força, raios atrás da medalha, sem argola; ao fechar, 21 some e fica o Segundo Comando; botão compacto amarelo clarinho "Reiniciar os 21 dias".
- Textos de botão dos Ciclos: "Continuar — dia N", "Continuar", "Começar ciclo"; a palavra "site" não aparece na tela de Ciclos; em Banhos, "Abrir o ciclo do Saquiel".

## Faça / Não faça
- Faça: mostrar antes/depois no chat e publicar só com o ok do Jordy; conferir ao vivo depois de publicar.
- Faça: fato da instituição só confirmado; o que falta, marcar "a confirmar".
- Não faça: usar a palavra "ritual" (retirada do site inteiro); escrever "Arcanjo Metatron" (é só "Metatron"); grafia é "Tsadkiel".
- Não faça: vitral pesado, amarelo demais, modal dentro de modal, texto de ajuda redundante.
- Não faça: mudança de desktop tocar no mobile; pedido com textos nomeados muda só aqueles textos.
