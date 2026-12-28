# Combate por turnos acelerado

**RPG turnos · 28/12/2026 · Documento de design**

O jogador escolhe a próxima habilidade enquanto o personagem ainda se move. O desafio é aproveitar a postura em que o golpe anterior terminou e, quando o inimigo atacar, ler de onde vem o golpe e reagir no momento certo.

## Como funciona uma troca de golpes

1. **Escolha em câmera lenta.** Na vez do protagonista, a animação continua em câmera lenta por cerca de **5 segundos** para o jogador escolher a habilidade. Esse é o tempo de decisão, não o tempo de defesa.
2. **Execução.** A habilidade escolhida dá continuidade ao movimento ou interrompe a animação anterior. A qualidade do encaixe afeta o resultado da ação, como o dano causado ou a proteção de um escudo.
3. **Resposta do inimigo.** Quando chega a vez do adversário, o jogador observa a trajetória do ataque. Para reduzir o dano, clica ou toca no lado de onde vem o golpe, no momento do impacto.
4. **Continuação.** Resolvido o ataque, a luta segue para a próxima ação. A barra de velocidade (VEL) continua definindo a ordem dos turnos. Um personagem mais rápido pode agir duas vezes seguidas.

## Combos

A relação entre o movimento anterior e a próxima habilidade define a qualidade da sequência. A distribuição de referência é de **4 continuações boas, 2 médias e 2 ruins**. Assim, há várias maneiras de manter o combo.

| Continuação | Quantidade | Efeito no movimento |
| --- | ---: | --- |
| Boa | 4 | Aproveita a postura e mantém o movimento fluido. |
| Média | 2 | Permite seguir com uma transição menos favorável. |
| Ruim | 2 | Interrompe a animação e reduz a eficácia da ação. |

**Exemplo com o Paladino.** Ele já ergueu a arma para atingir a cabeça do inimigo. Se o jogador escolhe **Escudo** nesse instante, o Paladino precisa abandonar o golpe e reposicionar o braço. A proteção pode ser menor. Um custo adicional de mana é outra possibilidade em avaliação. A escolha continua disponível se o jogador precisar se proteger com urgência.

## Defesa direcional

A redução de dano depende de **acertar o lado e o momento**. O Paladino reage com bloqueio, o Arqueiro Real com esquiva e o Sacerdote Solar com intangibilidade. A habilidade **Escudo** do Paladino é uma ação escolhida pelo jogador, distinta da reação durante o ataque inimigo.

Foi retirada a opção de anular automaticamente 100% do dano gastando 30% de MP. A antiga janela fixa de 2 segundos e a exceção de Kaelith pertencem ao modelo anterior.

## Pontos em aberto

- Definir a tabela de continuações de cada habilidade, os multiplicadores de eficácia e a penalidade aplicável ao escudo.
- Definir o que acontece se o tempo de escolha acabar sem comando.
- Ajustar a janela de defesa e a redução de dano conforme direção e tempo de reação. Decidir como a defesa se aplica ao golpe carregado de Kaelith.

As [regras de velocidade, tenacidade e habilidades](progressao-e-desbloqueios.md) complementam este resumo. As [simulações do Capítulo 1](balanceamento-capitulo1.md) foram feitas antes desta mudança e ainda precisam ser revistas para avaliar o novo combate.
