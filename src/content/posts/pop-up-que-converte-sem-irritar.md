---
title: "Pop-up que converte sem irritar: quando, onde e como mostrar"
seoTitle: "Pop-up que converte sem irritar: quando e como usar"
description: "O problema raramente é o pop-up, é a hora em que ele aparece. Como escolher o gatilho, a frequência e o layout para oferecer algo sem expulsar quem chegou."
date: 2026-12-15
category: crm
tags: ["Pop-up","CRM","Conversão","UI"]
cover: ../../assets/covers/pop-up-que-converte-sem-irritar.webp
coverAlt: "Janela de um site com um pop-up de desconto de 10% e botão de fechar visível, ao lado de um card com as regras de exibição: rolagem de 50%, uma vez por visita e pausa de 14 dias"
draft: true
---

Você abre um site para ler uma coisa e, antes da primeira linha, aparece uma janela pedindo o seu email. Você ainda nem sabe se gosta daquele site. Fecha sem ler e, se o X estiver escondido, fecha a aba.

Esse pop-up não falhou por ser um pop-up. Ele falhou porque pediu algo antes de entregar qualquer coisa. A mesma oferta, mostrada para quem já leu metade da página, teria outra recepção.

## Antes de tudo: precisa ser um pop-up?

O pop-up interrompe, e toda interrupção tem um custo. Ele se justifica quando a mensagem é útil para a pessoa naquele momento: um cupom para quem está escolhendo um produto, um aviso de prazo que muda a decisão de compra, um material que completa o que ela acabou de ler.

Para o resto, existem formatos mais leves:

| A mensagem é... | Use |
|---|---|
| Um aviso geral (frete grátis, horário de fim de ano) | Barra fina no topo |
| Um convite que pode esperar (newsletter, novidade) | Card no canto da tela ou bloco no meio da página |
| Uma oferta que ajuda a decidir agora | Pop-up |
| Uma confirmação importante (excluir, sair sem salvar) | Janela do próprio sistema, sem promoção junto |

## Quando mostrar

O gatilho é a decisão que mais pesa. Os quatro mais comuns:

- **Na entrada.** É o que mais irrita, porque a pessoa ainda não viu nada. Deixe para o que é obrigatório, como a confirmação de idade.
- **Por tempo.** Melhor que na entrada, mas tempo de página aberta não é interesse. Se usar, dê pelo menos uns 30 segundos.
- **Por rolagem.** Quem chegou à metade da página está lendo. É o gatilho com que eu começaria na maioria dos sites.
- **Na intenção de saída.** Aparece quando o mouse vai em direção ao topo da janela. Funciona para lembrar um carrinho ou um cupom, mas no celular não existe mouse, então precisa de outro gatilho.

Existe ainda um quinto, pouco lembrado: **o clique**. Um botão "Ver meu cupom" que abre a janela nunca interrompe ninguém, porque foi a pessoa que pediu.

## Onde não mostrar

Tão importante quanto o gatilho é a lista de lugares proibidos:

- **No checkout e em formulários.** A pessoa já está fazendo o que você queria.
- **Para quem já aceitou.** Quem se cadastrou não deve ver o convite de cadastro de novo.
- **Em cima de outro aviso.** Cookies, chat e pop-up ao mesmo tempo viram uma pilha de janelas. Espere o primeiro ser resolvido.

## No celular, o cuidado é dobrado

Uma janela que ocupa um terço do monitor ocupa a tela inteira no celular. Além de incomodar, isso pode atrapalhar no Google: a [documentação da busca](https://developers.google.com/search/docs/appearance/avoid-intrusive-interstitials) recomenda evitar janelas que cobrem a página e preferir banners que usem só uma pequena parte da tela. Avisos obrigatórios por lei, como a verificação de idade, são exceção.

Na prática, no celular eu trocaria a janela central por uma faixa na parte de baixo da tela, com o conteúdo ainda visível atrás e o botão ao alcance do polegar.

## Quantas vezes mostrar

Fechar o pop-up é uma resposta. Mostrar de novo na página seguinte é fingir que não ouviu.

Um ponto de partida razoável, para ajustar com os seus dados:

- **No máximo uma vez por visita.**
- **Fechou?** Pausa de 14 dias.
- **Aceitou?** Não mostra mais essa oferta.

## O que vai dentro

O pop-up tem poucos segundos de atenção, então a hierarquia precisa ser curta:

1. **O benefício, no título.** "10% na primeira compra" diz mais que "Assine nossa newsletter".
2. **Uma linha de apoio**, só se houver uma condição que a pessoa precisa saber, como valor mínimo ou prazo.
3. **Um botão**, com verbo claro: "Quero meu cupom".
4. **O mínimo de campos.** Se o email resolve, não peça nome, telefone e aniversário.

É a mesma lógica que expliquei no post sobre [missões e torneios](/blog/missoes-e-torneios-gamificacao/): prêmio, ação e prazo entendidos em um olhar.

### Fechar tem que ser fácil

Muita gente esconde o X achando que assim converte mais. O que isso produz é clique errado e raiva da marca. O básico:

- X visível, com bom contraste e área de toque de pelo menos 44 × 44 px.
- Tecla Esc fechando a janela.
- Recusa neutra: "Agora não". Nada de "Não, prefiro pagar mais caro", que tenta convencer pela culpa.
- Se houver contagem regressiva, que o prazo seja real. Relógio que reinicia a cada visita é mentira, e as pessoas percebem.

## Um pop-up simples em HTML

Para uma janela única, não é preciso instalar uma ferramenta. O elemento `<dialog>` já fecha com Esc e impede a interação com o resto da página enquanto está aberto. Este exemplo aparece na metade da rolagem e respeita a pausa de 14 dias:

```html
<dialog id="oferta" aria-labelledby="oferta-titulo">
  <button type="button" data-fechar aria-label="Fechar">×</button>
  <h2 id="oferta-titulo">10% na primeira compra</h2>
  <p>Válido para pedidos acima de R$ 100.</p>
  <a href="/cupom/">Quero meu cupom</a>
  <button type="button" data-fechar>Agora não</button>
</dialog>

<script>
  const popup = document.getElementById('oferta');
  const CHAVE = 'oferta-vista-em';
  const PAUSA = 14 * 24 * 60 * 60 * 1000; // 14 dias

  const vistaEm = Number(localStorage.getItem(CHAVE));

  function aoRolar() {
    const lido = (scrollY + innerHeight) / document.documentElement.scrollHeight;
    if (lido < 0.5) return;
    removeEventListener('scroll', aoRolar);
    localStorage.setItem(CHAVE, Date.now());
    popup.showModal();
  }

  if (Date.now() - vistaEm > PAUSA) {
    addEventListener('scroll', aoRolar, { passive: true });
  }

  popup.querySelectorAll('[data-fechar]').forEach((botao) => {
    botao.addEventListener('click', () => popup.close());
  });
</script>
```

A data é gravada no momento em que a janela abre. Assim, a pausa vale mesmo para quem sai da página sem clicar em nada. Para nunca mais mostrar a oferta a quem aceitou, grave também o clique no botão do cupom e confira esse registro antes de abrir.

## Como saber se está funcionando

A taxa de cliques do pop-up, sozinha, engana. Ele pode captar muitos emails e, ao mesmo tempo, fazer mais gente ir embora. Olhe para três números juntos:

- **Conversão do pop-up:** de quem viu, quantos aceitaram.
- **Conversão do site:** vendas ou contatos no total, com e sem o pop-up.
- **Qualidade do que entrou:** quantos desses cupons viraram compra e quantos emails continuam abrindo suas mensagens.

Se o primeiro sobe e o segundo cai, o pop-up está atrapalhando.

## Checklist antes de publicar

- [ ] A mensagem justifica interromper, ou uma barra no topo resolveria?
- [ ] O pop-up só aparece depois que a pessoa viu algum conteúdo?
- [ ] Ele fica fora do checkout e dos formulários?
- [ ] No celular, o conteúdo continua visível?
- [ ] O benefício está no título e há um só botão principal?
- [ ] Dá para fechar pelo X, pelo "Agora não" e pelo Esc?
- [ ] Quem fechou fica pelo menos 14 dias sem ver de novo?
- [ ] O prazo e as condições são verdadeiros?

Se quiser ver um exemplo em movimento, no meu portfólio tem um [pop-up animado em CSS e JavaScript](/projetos/igaming/pop-up-animado/), feito para uma campanha promocional.
