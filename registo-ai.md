# Registo de uso de IA
 
**Projeto:** Loja online (Gipeuca) — index, página de produto e carrinho
**Autor:** Rui Oliveira
**Ferramenta:** Claude (claude.ai)
**Período:** novembro e dezembro de 2026
 
## Como usei a IA
 
Usei o Claude como **orientador de design e explicador**, não como gerador do projeto. Os wireframes em papel, a estrutura HTML das três páginas e a escolha do tema da loja foram feitos por mim antes de usar a IA para o CSS.
 
Na maior parte do tempo, a IA:
 
- analisava o meu último commit e apontava o que estava mal, com o ficheiro e o número da linha;
- dava pistas (propriedades com letras em falta, perguntas) para eu escrever o código;
- fazia pré-visualizações de alternativas numa cópia do projeto, sem alterar o meu repositório, para eu escolher.
 
Já conhecia a convenção BEM (bloco `cartao`, elementos como `cartao__titulo` e `cartao__preco`, modificador `cartao--compacto`). Como aplicá-la aos 6 cartões e aos relacionados era só trocar nomes, pedi à IA o código pronto (HTML e CSS) para poupar tempo.
 
## Para que usei
 
- **Design:** paleta de cores (escolhi a versão "ferrugem" entre várias propostas), tipografia (Lato), hierarquia do hero, footer branco, cartões sobre fundo bege.
- **Encontrar erros:** seletores errados, `;` em falta que estragava variáveis, `float` do `legend` que empurrava as opções de pagamento, caminhos de fontes que não batiam certo.
- **Explicar conceitos** que não dominava.
- **Verificar o enunciado:** comparar o projeto com os requisitos do exercício e listar o que faltava.
 
## Exemplos do que aprendi
 
1. **`margin` vs `padding`** — o `padding` é o espaço por dentro do elemento (entre a borda e o conteúdo) e a `margin` é o espaço por fora (entre elementos). No total do resumo usei os dois: `padding-top` para afastar o texto da linha e `margin-top` para afastar a linha do IVA.
2. **`sticky` vs `fixed`** — o `fixed` prende o elemento ao ecrã e passava por cima do footer; o `sticky` só fica colado enquanto o elemento pai está visível.
3. **`float` e `clear`** — o `legend` com `float: left` fazia com que a primeira opção de pagamento ficasse espremida ao lado dele. Resolvi com `clear: both`.
4. **Grid com `auto-fit` e `minmax()`** — a grelha de produtos adapta o número de colunas sozinha. Com `max-width: 1100px` no `main` e `minmax(300px, 1fr)`, nunca passa de 3 colunas, mesmo num ecrã ultrawide.
5. **`grid-template-areas`** — no carrinho em desktop, "desenhei" a grelha com nomes (`form`, `artigos`, `resumo`) e coloquei cada bloco na sua zona.
6. **BEM** — bloco `cartao`, elementos `cartao__titulo`, `cartao__preco` e o modificador `cartao--compacto` para os produtos relacionados usarem o mesmo componente com um aspeto mais leve.
 
## Decisões que foram minhas
 
**Conceito e estrutura**
- Tema e conteúdo da loja (dobermans), imagens, wireframes em papel e estrutura HTML das três páginas.
 
**Design**
- Escolha entre as alternativas propostas: paleta "ferrugem", footer branco, carrinho em duas colunas no desktop.
- Fonte Lato para os títulos (em vez da sugerida).
- Produtos relacionados com a foto como "cartão" e o nome e preço diretamente sobre o fundo.
- Cantos arredondados nas imagens e na página de produto.
- Título da tabela do carrinho alinhado à esquerda, como os outros cartões.
- Caixa dos termos antes do texto.
- Imagem do hero mais alta no desktop, para o cão aparecer inteiro.
 
**Funcionalidade e conteúdo**
- Card de resumo com subtotal, envio, IVA e total.
- Métodos de pagamento trocados para Apple Pay, MB Way e Visa, só com os logótipos.
- Campo de quantidade com o número centrado.
 
**Layout**
- Seta de voltar ao topo no fim da página, depois de testar a versão flutuante e não gostar.
- Recusar encurtar o botão "Adicionar ao carrinho" para dar lugar à seta.
- Máximo de 3 colunas de produtos, mesmo em ecrãs muito largos.
- Footer sempre no fundo do ecrã, mesmo em páginas curtas.
 
## Reflexão
 
Esta foi a primeira página que fiz "a sério", e não podia estar mais satisfeito com o resultado.
 
A maior dificuldade foi o início: uma página em branco assusta-me. O planeamento, com a ajuda de amigos designers e da IA, ajudou-me a criar na cabeça uma imagem do que queria fazer. A partir daí, foi escrever.
 
Perdi bastante tempo na parte estética, mesmo sabendo que não contava para a avaliação. Mas deu-me um gosto especial: sendo a minha primeira página, queria olhar para ela e não achar que estava simples demais. Não é a última bolacha do pacote, mas é a minha primeira página.
 
A IA tirou-me do sítio sempre que fiquei encalhado, o que me permitiu manter o ritmo. Ver o resultado a melhorar dava-me vontade de acrescentar sempre "mais uma coisa". 
 
Em suma, foi uma boa experiência e um bom exercício prático. Para mim, não há melhor forma de aprender do que pôr em prática o que se aprendeu.