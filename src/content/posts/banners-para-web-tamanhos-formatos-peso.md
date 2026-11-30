---
title: "Como preparar banners para web: tamanhos, formatos e peso"
seoTitle: "Banners para web: tamanhos, formatos e peso ideal"
description: "Que tamanho exportar, qual formato usar e quantos KB um banner pode ter. O passo a passo que eu sigo para o banner ficar nítido sem deixar o site lento."
date: 2026-11-30
category: web
tags: ["Banners","Imagens","Performance"]
cover: ../../assets/covers/banners-para-web-tamanhos-formatos-peso.webp
coverAlt: "Um banner de site em três versões, desktop, tablet e celular, cada uma com a medida em pixels e o peso em KB"
draft: true
---

O banner é a primeira coisa que aparece no site e, quase sempre, o arquivo mais pesado da página. Quando ele é exportado do jeito errado, acontece uma de duas coisas: fica borrado na tela do celular ou deixa o site lento. Às vezes as duas.

A boa notícia é que preparar um banner bem feito não depende de ferramenta cara. Depende de acertar três coisas antes de exportar: **o tamanho, o formato e o peso**.

## 1. Comece pelo espaço, não pelo arquivo

O erro mais comum é abrir o arquivo e exportar "do tamanho que está". O ponto de partida é outro: **qual a largura em que o banner aparece na tela?**

Para um banner de topo (o *hero*), as referências que eu uso:

| Onde aparece | Largura na tela | Exportar com (2×) | Proporção comum |
|---|---|---|---|
| Desktop, largura total | até 1440 px | 2880 px | 16:9 ou 21:9 |
| Desktop, dentro do container | 1200 px | 2400 px | 16:9 ou 3:1 |
| Tablet | 768 px | 1536 px | 4:3 ou 16:9 |
| Celular | 390 px | 780 px | 4:5 ou 1:1 |

A coluna do **2×** é o que deixa a imagem nítida em telas retina, que hoje são quase todos os celulares e boa parte dos notebooks. Exportar com o dobro da largura e deixar o navegador reduzir é o que evita o banner "lavado".

Acima de 2×, você só está pagando peso sem ganhar nitidez que o olho perceba.

## 2. Um banner só não serve para todas as telas

Um banner horizontal de 16:9 vira uma faixa fininha no celular, com o texto ilegível. Por isso, o banner principal quase sempre precisa de **duas versões de arte**: uma horizontal para desktop e uma mais vertical para o celular, com o texto maior e a composição reorganizada.

No HTML, isso se resolve com a tag `<picture>`, que troca a imagem conforme a largura da tela:

```html
<picture>
  <source media="(max-width: 767px)"
          srcset="banner-mobile.webp" width="780" height="975">
  <img src="banner-desktop.webp" width="2400" height="1350"
       alt="Coleção de verão com 30% de desconto"
       fetchpriority="high">
</picture>
```

Repare em três detalhes:

- **`width` e `height`** no HTML reservam o espaço da imagem antes de ela carregar. Sem isso, o conteúdo "pula" para baixo quando o banner aparece, e o Google mede isso como CLS (falei disso no post sobre [por que o site fica lento](/blog/site-lento-5-causas/)).
- **`fetchpriority="high"`** avisa o navegador que essa imagem é prioridade. O banner de topo costuma ser o maior elemento da tela, e é ele que define o LCP.
- **Nada de `loading="lazy"` no banner de topo.** O carregamento preguiçoso é ótimo para imagens mais abaixo na página, mas no primeiro banner ele atrasa justamente o que a pessoa vê primeiro.

## 3. Deixe uma área segura para o texto

Mesmo com versões separadas, o banner vai ser cortado de formas diferentes conforme a tela. Um carrossel que preenche a largura num monitor ultrawide corta em cima e embaixo; num notebook pequeno, corta nas laterais.

A solução é desenhar com uma **área segura**: manter o texto, o logo e o produto no centro, com uma margem de pelo menos 10% em cada lado, e deixar as bordas só com fundo, que pode ser cortado sem prejuízo.

E, sempre que der, **não coloque o texto principal dentro da imagem**. Título e botão em HTML por cima do banner ficam nítidos em qualquer tela, podem ser lidos pelo Google e por leitores de tela, e dá para trocar a oferta sem reexportar a arte.

## 4. Formato: WebP por padrão

Para banner de site, o formato padrão é **WebP**. Ele fica bem mais leve que JPG e PNG com a mesma aparência e é lido por todos os navegadores atuais. Expliquei os detalhes no post sobre [WebP, PNG ou JPG](/blog/webp-png-ou-jpg/), mas o resumo para banners é:

- **Banner com foto ou degradê:** WebP com qualidade entre 75% e 85%.
- **Banner com fundo transparente** (produto recortado, por exemplo): WebP com transparência, nunca PNG de foto.
- **Elementos gráficos simples** (ícones, selos, logo): SVG, separado da imagem.
- **Banner de email:** aqui a regra muda, porque o Outlook não lê WebP. Use JPG.

## 5. A meta de peso

Peso é onde a maioria dos banners erra feio. Já vi banner de topo com 3 MB, exportado direto do Photoshop em PNG. As metas que eu uso como referência:

| Tipo de banner | Peso máximo |
|---|---|
| Banner de topo, desktop | 200 KB |
| Banner de topo, celular | 100 KB |
| Banner secundário, no meio da página | 100 KB |
| Miniatura ou card | 30 KB |
| Anúncio de imagem enviado ao Google Ads | 150 KB, limite da plataforma |

Se o banner passou da meta depois de exportar, tente nesta ordem:

1. **Confira a largura.** Está maior que o 2× da tabela? Reduza.
2. **Baixe a qualidade aos poucos.** De 85% para 75% a diferença quase não aparece.
3. **Simplifique a arte.** Ruído, granulado e texturas finas pesam muito na compressão. Um fundo liso ou um degradê suave comprime bem melhor.

Num carrossel, a conta é somada: cinco banners de 200 KB são 1 MB só no topo da página. Mais um motivo para ser rigoroso com o peso de cada um.

## 6. Tamanhos de anúncio, se o banner for mídia

Se o banner for para mídia paga ou para um espaço de anúncio em portal, os tamanhos seguem um padrão do mercado. Os que mais aparecem:

- **300 × 250** (retângulo médio): o mais usado, cabe no desktop e no celular.
- **728 × 90** (leaderboard): faixa horizontal no topo, só desktop.
- **320 × 50** e **320 × 100**: faixas para celular.
- **300 × 600** (meia página): lateral, com bastante espaço para a mensagem.
- **970 × 250** (billboard): topo de página em portais.

Nesses formatos o espaço é pequeno, então a regra é ainda mais dura: uma mensagem, um botão e o logo. Se precisa ler duas vezes, tem texto demais.

Dois cuidados se o destino for o Google Ads. Quando você envia o banner pronto, como anúncio de imagem, o limite é de **150 KB por arquivo**, e os formatos aceitos são **JPG, PNG ou GIF sem animação**. O WebP não entra aqui. Já nos anúncios responsivos, em que você envia as imagens soltas e o Google monta as peças, o limite de peso é bem maior, mas vale a mesma meta de leveza deste post.

## 7. Nome do arquivo também conta

Um detalhe que pouca gente cuida: `banner-final-v3-AGORA-VAI.png` não ajuda ninguém. Um nome descritivo, em minúsculas e com hífens, ajuda o Google a entender a imagem e ajuda o time a achar o arquivo depois:

`colecao-verao-30-off-desktop.webp`
`colecao-verao-30-off-mobile.webp`

E, se você trocar um banner sem mudar o nome, lembre que o navegador pode continuar mostrando a versão antiga guardada em cache. Nome novo resolve.

## Checklist antes de subir um banner

- [ ] Exportado com o dobro da largura em que aparece na tela.
- [ ] Versão separada para o celular, com o texto legível.
- [ ] Texto e logo dentro da área segura, longe das bordas.
- [ ] Título e botão em HTML sempre que possível.
- [ ] WebP no site, JPG no email.
- [ ] Peso dentro da meta (topo abaixo de 200 KB no desktop e 100 KB no celular).
- [ ] `width`, `height` e `fetchpriority="high"` no banner de topo, sem `loading="lazy"`.
- [ ] Nome de arquivo descritivo.

## Comprimindo vários banners de uma vez

Fazer isso banner por banner cansa, principalmente quando a campanha tem dezenas de peças em vários tamanhos. Foi por isso que criei o [Kompres](https://kompres.com.br/): você arrasta os banners, escolhe WebP, PNG ou JPG, define a qualidade ou um **peso máximo em KB**, e ele devolve tudo comprimido num ZIP, com o processamento feito no próprio navegador, sem enviar as imagens para nenhum servidor. Se quiser saber como ele nasceu, [o case está aqui](/projetos/sites/kompres/).
