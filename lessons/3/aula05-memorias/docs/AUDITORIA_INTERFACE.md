# M1 — Scanner de Barreiras

**Regra:** durante os primeiros 60 segundos, não altere o código. Use o app.

| # | Barreira observada | Evidência concreta | Quem pode ser prejudicado? | Prioridade |
|---|---|---|---|---|
|  1   |Não fica muito claro que os cartões podem ser clicados. |O texto “Toque para conhecer” indica que existe uma ação, mas o cartão não tem uma aparência clara de botão.| Pessoas que têm dificuldade para identificar elementos clicáveis ou que não estão familiarizadas com esse tipo de interface. | media|
| 2 | Os cartões apresentam somente textos, sem imagens para representar as memórias. |Ao observar a tela, percebi que todos os cartões são compostos por textos, o que torna a interface menos visual. | Pessoas que compreendem melhor as informações com apoio visual ou que têm dificuldade para identificar as memórias apenas pela leitura.| media|


## Duas barreiras que vamos corrigir primeiro

1. *Barreira no toque*
Quando olhei a tela, percebi que não fica muito claro que o cartão pode ser clicado. O texto “Toque para conhecer” indica a ação, mas não parece muito com um botão.

2. *falta de imagens*
 Os cartões têm somente textos. Acho que uma imagem poderia ajudar a identificar melhor cada memória e deixar a interface mais fácil de entender visualmente.

## Perguntas de apoio

- O que parece acionável?
Os cartões parecem acionáveis porque têm o texto “Toque para conhecer”

- o  toque dá uma resposta perceptível?
Sim. Quando seleciono, o cartão muda de cor e aparece a informação da memória selecionada.

- Algum estado importante depende só de cor?
Não. A seleção também é indicada pelo texto “Toque para fechar” e pela área de memória selecionada.

- O conteúdo está apertado ou sem hierarquia?
Não está muito apertado. O título, os textos e os cartões estão relativamente organizados e separados.

- A ação teria um nome compreensível para um leitor de tela?
Não dá para saber só pela imagem. Isso precisa ser verificado depois, no código/teste de acessibilidade.
 
- O alvo de toque parece pequeno?
Não. Os cartões parecem ter uma área de toque grande o suficiente visualmente.
