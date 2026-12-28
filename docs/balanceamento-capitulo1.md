# Capítulo 1 — Combates e balanceamento vigente

Atualizado em 24/12/2026 (pets). Decisões de design de Ricardo. Substitui as propostas de números/mecânicas anteriores do Capítulo 1. Não é implementação nem demonstração de playtest. As habilidades atuais, atributos, equipamento e progressão ficam em [Progressão, equipamentos e desbloqueios](progressao-e-desbloqueios.md).

**Revisão de 28/12/2026.** O [combate por turnos acelerado](combate-por-turnos-acelerado.md) substitui a reação defensiva anterior. Os números e as simulações abaixo foram preservados como referência e ainda não incorporam os combos e a defesa direcional.

## Companheira
A irmã (ladina) luta automaticamente durante o Capítulo 1, acompanhando o protagonista. **Pets só depois do Capítulo 3** (decisão de Ricardo, 24/12/2026); no Capítulo 2 o protagonista joga solo nas fases iniciais. O modelo de balanceamento usa um ataque de alvo único por ação do protagonista, igual a 30% do ATK ofensivo de referência do nível, sem veneno nem QT; kit definitivo, alvo e HP próprio ainda a definir.

A revisão aprovada aumenta HP dos chefes em 15% e seus danos normal e forte em 10%, com arredondamento para cima. Não altera minions nem o urso comum.

## Encontros
Todos os combates do capítulo 1 são diurnos. Fases 1 e 2 têm animais normais; a partir da fase 3, criaturas transformadas pelo éter. Tutorial é separado da missão 1.

| Encontro | Nível/gatilho | HP | ATK | VEL | Tenacidade | Mecânica | Desbloqueio/observações |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| Tutorial: 2 cães | Lv1 | 30 | 6 | 80 | 100 | Cada cão ataca normalmente. | H1; após os cães, H2. |
| Tutorial: líder dos cães | Lv1 | 58 | 9 | 80 | 500 | Sem recuperar HP entre cães e líder. Ensina reação defensiva ao aviso de golpe forte. | Tutorial +200 XP; H3 disponível na fase 1. |
| 1 · Dois lobos comuns | Lv2 | 80 | 10 | 80 | 100 | Sem alteração pelo éter. | Cada lobo; cura antes do Bruxo. |
| 1 · Bruxo / curandeiro | Lv2 | 138 | 17 | 80 | 500 | Invoca lobo (80 HP, 10 ATK) a cada 3 turnos, até 3. Drena 17 HP e cura 17 (CD3). Prepara golpe forte: barra vulnerável de 50 QT para ensinar quebra e cancelar o ataque. | H1–H3. Distribuição de pontos livres após vencer. |
| 2 · Urso comum | Lv4 | 120 | 25 | 80 | 300 | A cada 3 turnos: 150% do dano. | Sem alteração pelo éter. |
| 2 · Guardião do Rio | Lv4 | 230 | 33 | 200 | 500 | +1 carga por ataque normal e por ataque recebido. Com 5 cargas, anuncia ataque de 110 de dano, precisão 40%. | H4 liberada após anúncio; aldeões entregam set comum Lv4 após vitória. |
| 3 · 3 lobos etéricos | Lv5 | 80 | 15 | 80 | 100 | Compartilhamento permanente e irremovível de dano, inclusive veneno. | H5; cura antes do Quebra-Portões. |
| 3 · Quebra-Portões (boi) | Lv5 | 690 | 55 | 50 | 500 | Reflete 20% do dano direto recebido; veneno e reflexões não são refletidos. Pode atordoar a cada 5 turnos próprios. Sem redução de dano. | Set comum Lv4. |
| 4 · Javali Alfa | Lv6 | 575 | 55 | 80 | 500 | Compartilha dano; invoca javali menor a cada 4 turnos; golpe de 150% (83 de dano) a cada 3 turnos; causa o dobro do dano em escudos. | H6; luta junto dos javalis menores antes de entrar no acampamento. |
| 4 · Javalis menores | Lv6 | 200 | 20 | 80 | 100 | Compartilham dano, inclusive veneno; ataques reduzem cura recebida em 50% por 2 turnos. | Dois menores como premissa da simulação; sem ladrões. |
| 5 · Elfo tanque | Antes de Kaelith | 200 | 10 | 80 | 300 | Provoca rodada sim, rodada não. | H7 no trio élfico. |
| 5 · Elfo DPS | Antes de Kaelith | 100 | 30 | 80 | 300 | Aplica veneno ao atacar. |  |
| 5 · Elfo curandeiro | Antes de Kaelith | A definir | — | 80 | 300 | Cura 15 no aliado com menos HP a cada turno; a cada 3 rodadas cura em área. | HP e demais valores a definir. |
| 5 · Kaelith / Sentinela | Lv7 obrigatório | 1150 | 55 | 120 | 1000 | Ganha 2 cargas por turno normal (máx. 10), anuncia/carrega por mais um turno e desfere 220 de dano, precisão 100%. Ao sofrer ataque, +10% à barra de ação (interpretação usada na simulação). A defesa direcional contra o golpe carregado ainda está em aberto. A simulação anterior excluía a reação especial e mantinha a esquiva e as penalidades de precisão normais. Causa +50% de dano contra escudos, sem amplificar dano excedente ao HP, e reduz em 20% a cura recebida pelo jogador durante a batalha. | H8 (Suprema) liberada. Set incomum Lv6 obtido pela exploração. |
| Kaelith · postura defensiva | Ao atingir metade do HP | 575 | 55 | 120 | 300 | Continua atacando, sem ganhar cargas; recupera 50 HP por turno da postura. Quebrar a barra de 300 QT encerra a postura e permite voltar a causar dano direto. | Uma postura a 50% HP e imunidade ao dano direto durante ela: regra considerada na simulação aprovada; detalhes de transição a validar no protótipo. |
| Kaelith · fúria | Turnos 10 / 15 / 20 |  |  |  |  | A partir do turno 10: +50% dano (83/330); 15: +100% (110/440); 20: +1000% (605/2420). Estágios substituem o anterior. | Contagem pelos turnos próprios da chefe no modelo. |
| Vitória no capítulo | Derrotar Kaelith |  |  |  |  | Desbloqueia Arena Orc, Druida (média), Feiticeiro (leve), Caçador (pesada) e troca de classe em combate. | Festa orc como apresentação narrativa é proposta. |

## Sequência e explicações
- O tutorial ensina a identificar o lado do ataque e o momento de reagir. Não há cura entre os cães e o líder. Na fase 1, a luta contra o Bruxo ensina a quebra de Tenacidade e a interrupção do ataque carregado. H3 das classes está disponível.
- Fase 2: H4 somente quando o guardião atingir cinco cargas e anunciar o golpe. Após sua derrota, aldeões presenteiam o jogador com o set comum Lv4. A partir daí, equipamentos podem ser obtidos por exploração e conteúdo.
- Na fase 3, a matilha compartilha o dano, inclusive veneno, sem propagação recursiva. Após a matilha, recuperar HP antes de enfrentar o boi.
- Fase 4: minions e miniboss entram na mesma batalha antes da entrada no acampamento; H6 disponível. Dano dobrado contra escudos não precisa dobrar dano excedente ao HP (interpretação do modelo); redução de cura dos menores dura 2 turnos e é renovável (não cumulativa no modelo).
- Fase 5: entrar no acampamento, encontrar os orcs e testemunha, enfrentar guardas aliados de Kaelith, depois a chefe. H7 no trio, H8 contra Kaelith. Ao vencê-la, liberar Arena Orc, as três novas classes e troca em batalha.

## Resultados matemáticos aprovados com a irmã

Simulação diurna, Paladino END, Arqueiro DEX, Sacerdote INT. Estratégias favoráveis, sem crítico natural nem esquiva natural; redução de precisão tratada como dano médio. Custos de mana ainda provisórios, exceto os já aprovados. A irmã ataca após a ação do jogador; dano de referência por encontro listado abaixo. Valores são HP restante/máximo, não taxas de vitória.

| Miniboss | Paladino | Arqueiro | Sacerdote | Dano da irmã |
|---|---:|---:|---:|---:|
| Líder dos cães | 76/100 | 46/100 | 58/100 | 3 |
| Bruxo | 118/140 | 130/140 | 120/140 | 5 |
| Guardião do Rio | 361/400 | 120/220 | 82/220 | 12 |
| Quebra-Portões | 516/570 | 144/290 | 215/280 | 18 |
| Javali Alfa | 495/670 | 160/330 | 288/320 | 21 |

### Kaelith

Lv7, set incomum Lv6, rolagens médias de HP, ATK, MP, VEL, QT; irmã causa 26 de dano por ação. Reação especial de defesa indisponível no golpe carregado. A postura, fúria e passivas antiescudo/anticura estão ativas. Guardião da Aurora absorve 50% do dano e consome 1 MP a cada 4 de dano absorvido.

| Classe | HP máx. | ATK | MP máx. | Ações | HP restante | MP restante |
|---|---:|---:|---:|---:|---:|---:|
| Paladino (END) | 820 | 50,5 | 167,5 | 15 | 209 (25,5%) | 1,5 |
| Arqueiro Real (DEX) | 400 | 85 | 167,5 | 8 | 13 (3,25%) | 23,5 |
| Sacerdote Solar (INT) | 385 | 86,5 | 280 | 11 | 169 (44%) | 18 |

As três classes venceram no modelo. O Arqueiro tem margem pequena; não há garantia de vitória em cada tentativa. H4 do Sacerdote cura 88 em vez de 110 sob a penalidade de Kaelith. Não são partidas reais.

## Pendências e hipóteses do modelo
- A postura ocorre uma vez a 50% HP; no modelo, dano direto não reduz HP até romper 300 QT, e o rompimento pula a próxima ação e restaura a barra normal. O limite de HP na transição/cargas, como a QT do golpe desencadeador é tratada e se a cura funciona no limite de HP continuam a validar. 
- Fúria foi modelada por ações próprias da chefe, com bônus substituindo níveis anteriores; os números base e marcos de fúria foram aprovados.
- A barra +10% por ataque recebido foi modelada como barra de ação, não de cargas. Cada projétil de ataque direto e ataque da irmã/Guardião contou no modelo; ticks de veneno e reflexão não.
- Danos/avisos fortes de certos minibosses, duração e recargas faltantes das habilidades, custos de MP individuais, HP do curandeiro elfo, interação com desempate e regras finas de controle precisam ser fechados. A categoria de Tenacidade de cada inimigo comum segue a classificação de teste, não aprovação individual.
- A festa orc é proposta de apresentação da arena; o desbloqueio após vencer Kaelith é confirmado.
