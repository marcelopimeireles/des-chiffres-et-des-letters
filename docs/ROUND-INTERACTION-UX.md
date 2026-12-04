# Diretrizes de interação do tabuleiro

**Estado:** requisitos para a próxima revisão de interface; não descrevem uma entrega já implementada. Aplicam-se ao tabuleiro jogável Rive e ao equivalente clássico, tanto nas rodadas avulsas de Letras e Números quanto nessas mesmas rodadas da partida solo. A montagem por peças também vale para duelos de anagrama e palavras da final.

## Uma única bandeja de peças

Mostre uma única bandeja interativa, **Peças disponíveis**, com somente as peças válidas do sorteio atual. Não mostre o mesmo sorteio como uma segunda fileira de peças no canvas e no HTML. Cada peça tem uma identidade e ocupa um único lugar por vez: na bandeja, na composição ou consumida como parte de um resultado intermediário. Ao mover, a peça sai da posição anterior; ao desfazer, volta à posição disponível sem duplicação.

A unicidade é por peça, não pelo símbolo. Se o sorteio contiver dois E ou dois 9, são duas peças distintas, com um uso por peça. Um único E ou 9 não pode ser reaproveitado como se houvesse dois. Resultados intermediários carregam as placas de origem, que não podem ser usadas de novo por outra operação.

## Letras: montar a palavra com as peças

- Retire o teclado alfabético da tela. O jogador toca ou clica nas letras do sorteio, ou as arrasta, para compor a palavra.
- Mostre **Monte sua palavra** como uma área de destino permanente, inclusive antes da primeira seleção. Diferencie-a da bandeja com título, contorno e posições vazias visíveis, sem depender apenas de cor.
- Permita mover, reordenar e devolver as peças antes de validar. O jogador deve conseguir completar esse fluxo sem arrastar e sem digitar. A navegação por teclado físico continua disponível como alternativa acessível; ela não habilita letras que não estão no sorteio.

## Números: montar o cálculo com placas e quatro operadores

- Não mostre teclado de números ou alfabeto. Os operandos vêm das placas válidas e dos resultados intermediários disponíveis.
- O único teclado na tela é uma barra com **quatro teclas: +, −, × e ÷**. Cada tecla tem nome acessível. Ações como desfazer e validar ficam fora da barra de operadores.
- Mostre **Monte seu cálculo** como uma área de destino distinta, com espaços para o primeiro termo, o operador e o segundo termo. Mostre o cálculo atual e o resultado intermediário nessa mesma área, com opção de mover ou desfazer antes de validar.
- Preserve as regras numéricas e a validação do servidor. Não introduza regras novas sobre sorteio, tempo ou pontuação para cumprir esta revisão visual.

## A tela de jogo ocupa a altura visível do navegador

O menu do tabuleiro, a rodada ativa, a transição e o resultado devem caber na altura visível do navegador, sem rolagem vertical ou horizontal da página. Use altura dinâmica do viewport (por exemplo, `100dvh`), acomodando as barras móveis e as áreas seguras. A altura do canvas e a do painel de composição precisam compartilhar o espaço disponível, não se somar como duas telas.

Ajuste a composição para telas baixas ou estreitas: reorganize as áreas, reduza espaços decorativos ou compacte informações secundárias. Não considere o requisito cumprido apenas ao esconder o excedente: bandeja, área de montagem, cronômetro, placar e ações necessárias devem permanecer legíveis, visíveis e operáveis sem rolar a página.

## Critérios de aceite

- [ ] Em Letras, montar, reordenar, remover uma letra e enviar a palavra sem teclado na tela. A área de montagem é identificável quando vazia.
- [ ] Em Números, os únicos botões do teclado são +, −, × e ÷. É possível formar e desfazer um cálculo e reutilizar um resultado intermediário sem duplicar placas de origem.
- [ ] Com um sorteio contendo valores iguais, cada ocorrência aparece uma vez como peça distinta. Mover ou desfazer não cria uma cópia e não altera o sorteio, o cronômetro nem o placar.
- [ ] Com toque e mouse, o jogador distingue a bandeja da área de destino antes da primeira ação. Com teclado físico, é possível selecionar, mover e validar sem a grade de teclas na tela.
- [ ] No desktop e no celular, em retrato e paisagem, verificar menu, rodada ativa, transição e resultado. Nenhum estado exige rolagem e nenhum controle essencial fica cortado ao mudar a altura visível do navegador.
