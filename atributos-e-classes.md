# RPG — Atributos e Classes

Atualizado em 24/12/2026. Fonte: planilha [RPG turnos](https://docs.google.com/spreadsheets/d/1WQBeVG12QGFV8ZV9ZnqHFl_4qoP-iV6LEbYPTj90F-8/edit), conferida em 24/12. Design, não implementação. O documento [Progressão, equipamentos e desbloqueios](docs/progressao-e-desbloqueios.md) contém as fichas completas das oito habilidades de cada classe e as regras detalhadas. O [balanceamento do Capítulo 1](docs/balanceamento-capitulo1.md) contém os últimos números dos chefes e simulações. A versão de 13/12 segue no histórico Git, não é a regra atual.

## Atributos básicos

| Atributo | Por ponto |
|---|---|
| END | +20 HP |
| STR | +2 ATK físico; +0,1% QT |
| DEX | +2 ATK perfurante; +0,2 VEL |
| INT | +2 ATK etérico; +5 MP |
| WIS | +0,8% de cura sobre a cura original |
| CHA | +0,5% de dano e HP de invocações |
| LUK | +0,25 p.p. crítico; +0,1 p.p. esquiva |

Precisão não vem de STR, DEX ou INT. Aumentos de porcentagens de equipamentos são aditivos em pontos percentuais quando aplicáveis. No Lv1: 100 HP, 10 ATK de cada tipo, 100 MP, 100 VEL, 100% precisão, 5% crítico, crítico 175%, 0% esquiva, bônus de cura/invocação/QT zero.

A partir do Lv2, +2 em **todos** os sete atributos e +3 pontos livres por nível; a maestria não dá atributos. Teto Lv80. Atributos automáticos = 2 × (Lv−1); pontos livres = 3 × (Lv−1). Distribuição livre desbloqueada após o Bruxo. HP = 100+20×END; ATK = 10+2×STR/DEX/INT aplicável+equipamento; MP = 100+5×INT+equipamento; VEL = 100+0,2×DEX+equipamento. Dano arredondado para cima. Sem redução genérica de armadura; escudos absorvem antes do HP.

## Classes vigentes

| Classe | Peso | Identidade | Desbloqueio |
|---|---|---|---|
| Paladino | Pesada | Defensor, escudos/reflexão/controle; build END | Inicial |
| Arqueiro Real | Média | DPS single, veneno, evasão; build DEX | Inicial |
| Sacerdote Solar | Leve | Cura e dano etérico; build INT | Inicial |
| Caçador | Pesada | Controle, provocação, autocura, QT | Fim do Capítulo 1 |
| Druida | Média | Invocações, veneno e cura | Fim do Capítulo 1 |
| Feiticeiro | Leve | DPS em área, elementais e cura secundária | Fim do Capítulo 1 |

A Sentinela fica arquivada, não removida. Cada classe possui sete habilidades normais e uma Suprema; iniciais desbloqueiam conforme a campanha, demais por maestria 1–5; 6–10 são cosméticos. Trocar para outra classe da mesma família não consome ação, CD5; as duas passivas acumulam e invocações permanecem. Pesada absorve/controle em área, média dano alvo único/veneno/evasão, leve cura/dano em área. Todos os pesos devem ter acesso a autocura.

## Regras de combate

- Barra de ação baseada em VEL: personagens mais rápidos podem ganhar ações consecutivas.
- Veneno: 25% ATK da origem por stack/tick; Druida de dia 35%. Veneno compartilha dano na matilha e javalis, não reflete no Quebra-Portões.
- QT: minion fraco 100, forte 300, miniboss 500, boss de capítulo 1000; quebra cancela ataque carregado, perde próxima ação, restaura barra. Básico 20, single 100, área 50 por alvo; exceções pesadas por ficha.
- [Combate por turnos acelerado](docs/combate-por-turnos-acelerado.md) (28/12/2026). O jogador escolhe a habilidade em câmera lenta, encadeia movimentos e reduz o dano ao reagir na direção e no momento certos. A defesa total por 30% de MP foi retirada.
- Custos sobre MP base do nível (não MP total): Emboscada 20%, Suprema 25%; Concentrar recupera 25% MP total e consome a ação. Outros custos de habilidade seguem em definição.
- Cura recebe WIS sobre o valor original; escudos, roubo/transferência não recebem WIS. Na planilha de balanceamento, há teto de cura ativa de 40% HP por alvo/ação e, como regra futura de PvP, dano direto limitado a 45% do HP máximo do alvo por ação; validar em protótipo.

## Equipamentos

Cinco peças (arma, roupa, chapéu, luva, bota). Bônus escalam pelo nível do item / 80. O local do drop determina o nível. Raridade determina o número de subatributos: comum 0, incomum 1, rara 2, épica 3, lendária 4. Cada subatributo tem rolagem independente de 8 a 12 pontos, sem duplicar outro subatributo da peça; pode repetir o fixo. Apenas atributos derivados diretamente, não STR/DEX/INT etc.; ATK corresponde à família.

| Peça Lv80 | Pesada | Média | Leve |
|---|---:|---:|---:|
| Arma principal | 120 ATK | 120 ATK | 120 ATK |
| Arma secundário | 600 HP | 15 p.p. crítico | 300 MP |
| Roupa | 800 HP | 600 HP | 400 HP |
| Chapéu | 4 p.p. precisão | 6 p.p. precisão | 6 p.p. precisão |
| Luva | 80 ATK | 60 ATK | 80 ATK |
| Bota | 16 VEL | 24 VEL | 24 VEL |

Set comum Lv4 após Guardião do Rio; set incomum Lv6 pela exploração pré-Kaelith. Capítulo 1 exige Lv7 para a chefe final. Campanha completa oferece set épico Lv80 para entrar em dungeons Normais; Pesadelo Lv80 é balanceado para set lendário. A [progressão](docs/progressao-e-desbloqueios.md) detalha orçamento dos subatributos, XP e loot.

## Último balanceamento aprovado

A irmã luta automaticamente no Capítulo 1; pets a substituem no Capítulo 2. A HP de todos os minibosses e Kaelith foi elevada em 15% e o dano em 10%, arredondados para cima. Kaelith: 1.150 HP, 55 ATK, 120 VEL, golpe carregado 220, postura defensiva de 300 QT com cura 50 por turno, fúria a partir dos turnos 10/15/20; +50% de dano contra escudos e redução de 20% na cura recebida pelo protagonista. Em simulações com set incomum Lv6 e irmã automática, os três venceram: Paladino END 209/820 HP, Arqueiro DEX 13/400 HP, Sacerdote INT 169/385 HP. Resultados de modelo matemático, não testes reais. Kit da companheira/pets e margens de dificuldade ainda precisam de validação.

Ver [fichas completas e regras](docs/progressao-e-desbloqueios.md) e [encontros e hipóteses do modelo](docs/balanceamento-capitulo1.md).

