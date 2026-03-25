# Atividades Práticas:
Vocês receberão a estrutura HTML base de um "Card de Produto" e a casca de uma página genérica. Sem alterar o HTML, utilizem os esquemas de posicionamento para atingir os seguintes objetivos no style.css:

1.    A Etiqueta de Promoção (O combo Relative/Absolute): Transforme o container principal do Card em uma âncora (relative). Em seguida, posicione o elemento <span class="badge">Oferta!</span> de forma absoluta no canto superior direito do Card, de modo que ele "vaze" um pouco para fora da borda (efeito de fita promocional).

 2.   O Cabeçalho Imóvel (Fixed): Configure o <header> da página principal para utilizar position: fixed no topo da tela, garantindo que ele ocupe 100% da largura. Adicione um espaçamento no <body> para que o conteúdo não fique escondido debaixo do cabeçalho ao carregar a página.

3.    O Botão Flutuante (Fixed + Z-index): Posicione a <div id="chat-btn"> de forma fixa no canto inferior direito da tela. Certifique-se de aplicar um z-index alto para que o botão sempre sobreponha qualquer outro elemento da página.

4.    Menu Lateral (Sticky): Faça com que a <aside> se torne "pegajosa" (sticky) no topo da tela apenas quando o usuário rolar a página para baixo e ela atingir o limite superior da viewport.

## Exemplo de como deve ficar
![](exemplo.png)