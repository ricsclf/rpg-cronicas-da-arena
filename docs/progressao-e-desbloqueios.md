# RPG — Progressão, equipamentos e desbloqueios

Atualizado em 24/12/2026 (pets). Documento de design do RPG, não do jogo de cartas; não comprova implementação. Para os encontros, veja [Balanceamento do capítulo 1](balanceamento-capitulo1.md). Esta revisão substitui as regras mecânicas antigas de 17/12; os registros anteriores continuam no histórico Git.

## Progressão e desbloqueios

- Classes iniciais: Paladino (pesada), Arqueiro Real (média), Sacerdote Solar (leve). Cada classe tem 7 habilidades normais e 1 Suprema. As iniciais desbloqueiam habilidades pela história: H1 no início, H2 após os cães, H3 na missão 1, H4 no Guardião do Rio quando anuncia golpe forte, H5 na matilha etérica, H6 nos javalis, H7 no trio élfico, H8 em Kaelith.
- Ao derrotar Kaelith, no fim do capítulo 1: Arena Orc (bots antes do PvP), Druida (média), Feiticeiro (leve), Caçador (pesada) e troca de classe em combate. A Sentinela fica arquivada, não removida.
- Classe desbloqueável: maestria 1 a 5 só libera habilidades (1: H1–H4; 2: H5; 3: H6; 4: H7; 5: H8). Maestria não dá atributos. Cosméticos 6 pose, 7 arma visual, 8 mascote, 9 cor rara, 10 conjunto e título. Reputação por povo é separada: 2–9 bônus/cosméticos; 10 pode liberar tradição específica, em aberto para povos cujas classes já são prêmios da campanha.
- XP de personagem: tutorial e cada missão = 200 XP; exploração de cada mapa = 100 XP por baús. Do nível 1 ao 2: 100 XP; cresce 50 por nível (150, 200, 250, 300, 350...). Acumulado para Lv4 = 450, Lv7 = 1350, Lv8 = 1750. Excedente carrega. Capítulo 1 exige Lv4 no Rio e Lv7 em Kaelith; antes do Rio, tutorial+missão 1 dão 400, portanto é preciso ao menos 50 de exploração. A distribuição dos pontos livres é ensinada após vencer o Bruxo.
- Companheira: a irmã (ladina) luta automaticamente no Capítulo 1. **Pets só depois do Capítulo 3** (decisão de Ricardo, 24/12/2026) — não substituem a irmã no Capítulo 2, onde o protagonista joga solo nas fases iniciais; a irmã voltar como companheira automática após o reencontro é desenho em discussão. Kit e progressão dos pets a definir; parâmetros de simulação em [Balanceamento do capítulo 1](balanceamento-capitulo1.md).
- Vilarejos: exploração segura, baús e NPCs. Estradas entre vilarejos: exploração e monstros. Mapas pequenos e separados, não mundo aberto.
- Maestria: trilha independente do nível de personagem; valores históricos por atividade (1 comum, 5 chefe, 50 missão, 100 diária; 1000 para nível 10), multiplicadores e relação com XP bruto ainda precisam de alinhamento.

### Troca de classe
Em batalha não consome ação; CD de 5 turnos; mesma família de armadura. Passivas de ambas as classes equipadas ficam ativas e acumulam, respeitando dia/noite; invocações acompanham a troca. Invocar gasta turno. HP, MP e recargas permanecem; outros efeitos seguem a regra de cair ao trocar. Fora de combate, pode trocar conjunto e família.

## Atributos e combate

No Lv1, todas as classes têm 100 HP, 10 ATK de cada tipo, 100 MP, 100 VEL, 100% precisão, 5% crítico, 175% dano crítico, 0% esquiva e zero bônus de cura, invocação e QT. Primeiro ganho no Lv2; +2 em todos os sete atributos e +3 pontos livres por nível. Atributos automáticos = 2 × (Lv−1); pontos livres = 3 × (Lv−1). O teto atual é Lv80.

| Atributo | Por ponto |
|---|---|
| END | +20 HP |
| STR | +2 ATK físico; +0,1% QT |
| DEX | +2 ATK perfurante; +0,2 VEL |
| INT | +2 ATK etérico; +5 MP |
| WIS | +0,8% cura sobre valor original |
| CHA | +0,5% dano e HP de invocação (aplicação e tetos a validar) |
| LUK | +0,25 ponto percentual de crítico; +0,1 p.p. de esquiva |

Precisão não é concedida por STR, INT ou DEX. HP = 100 + 20×END; ATK = 10 + 2×atributo ofensivo + equipamento direto; MP = 100 + 5×INT + bônus diretos; VEL = 100 + 0,2×DEX + equipamentos. Dano arredondado para cima. Não há redução genérica de armadura; escudo absorve antes do HP. Curas proporcionais ao ATK usam ataque da classe e multiplicador WIS; escudos e transferência/roubo de vida não recebem WIS. Veneno universal: 25% do ATK de quem aplicou por acúmulo por tick; Druida de dia soma 10 pontos percentuais (35%). Dano periódico e reflexões não criticam. Lentidão reduz 15% da VEL por 3 turnos do afetado.

### Barra de ação, tenacidade e defesa
- Barras enchem na proporção da VEL; reinicia apenas a barra de quem age. Velocidade maior pode gerar turnos consecutivos. Desempates e contagem exata de duração ainda a validar.
- Tenacidade: minion fraco 100; forte 300; miniboss 500; chefe de capítulo 1000. Ao zerar a barra, cancela eventual ataque carregado, perde próxima ação e restaura a barra máxima. QT padrão: básico 20, single 100, área 50 por inimigo. Exceções de classes pesadas conforme o kit; QT uma vez por ação por inimigo, não por projétil. Curas, buffs exclusivamente aliados, ataques de invocações, veneno e reflexões: 0 QT. Bônus STR, equipe e passiva do Caçador são aditivos.
- [Combate por turnos acelerado](combate-por-turnos-acelerado.md) (28/12/2026). A escolha de habilidade dura cerca de 5 segundos em câmera lenta. Os combos têm 4 continuações boas, 2 médias e 2 ruins. A defesa depende da direção e do momento da reação. Foi retirada a defesa total por 30% do MP base. A janela de defesa e o tratamento do golpe carregado de Kaelith ainda serão definidos.
- Custos de habilidade usam MP base por nível, excluindo pontos livres e equipamento. Emboscada 20%; Suprema 25%; demais custos por habilidade a fechar. Concentrar universal recupera 25% do MP máximo total, ao custo do turno. Não excede MP máximo.

## Equipamentos
Nível do item = nível do conteúdo onde obtido, não do personagem no momento do drop. Fator = Lv do item / 80. O fator escala os bônus fixos e os valores sorteados dos subatributos. Raridade determina somente quantidade de subatributos: comum (branco) 0, incomum (verde) 1, raro (azul) 2, épico (roxo) 3, lendário (amarelo) 4.

Referências fixas de nível 80, em atributos diretos:

| Peça | Pesada | Média | Leve |
|---|---:|---:|---:|
| Arma principal (ATK da família) | 120 | 120 | 120 |
| Arma secundário | 600 HP | 15 p.p. crítico | 300 MP |
| Roupa | 800 HP | 600 HP | 400 HP |
| Chapéu | 4 p.p. precisão | 6 p.p. precisão | 6 p.p. precisão |
| Luva | 80 ATK | 60 ATK | 80 ATK |
| Bota | 16 VEL | 24 VEL | 24 VEL |

Subatributos diretos: sorteia 8–12 pontos por atributo, média 10, sem repetir o mesmo subatributo na peça. Pode repetir o atributo fixo da peça. ATK deve corresponder à família; não sorteia STR, DEX, INT etc. Proporções de referência de orçamento por ponto (no Lv80): 20 HP; 2 ATK; 0,8 VEL; 10 MP; 0,8% cura; 0,5 p.p. crítico; 0,2 p.p. esquiva; 0,2 p.p. precisão; 1% dano/HP de invocação; 0,4% QT. Escalar pelo nível. Lv4/80=5%; Lv6/80=7,5%. Bônus aditivos em porcentagens: 120% precisão +20% = 140%, não 144%.
Após o Guardião do Rio, aldeões entregam set comum Lv4; exploração antes de Kaelith dá set incomum Lv6. Armadura pesada sustenta/controle; média single, veneno e evasão; leve cura e área. Todos os pesos devem ter algum nível de autocura.

## Dungeons (design)
- Primeira abre no capítulo 3 (~Lv20), loot Lv20; nova dificuldade a cada 10 níveis até 80, nível do loot segue o da dungeon.
- Quatro jogadores, idealmente DPS single, DPS área, tank e healer. Três fases contínuas sem recuperação de HP: 4 minions médios, miniboss forte, boss final com invocações de minions. Mecânicas cíclicas favorecem troca. Fúria inicia na rodada 15 (primeiro bônus exato a definir), 20 +50%, 25 +150%, 30 +1000%.
- Loot individual, independente: 3 equipamentos 80%, 4 equipamentos 20%; moedas e outros itens a definir. No Lv80 raro 20%, épico 60%, lendário 20%. Final da campanha dá set épico completo Lv80; normal balanceado para ele. Pesadelo só no Lv80 e para full lendário: primeiro item aleatório é garantidamente lendário; 2º, 3º e possível 4º usam as mesmas probabilidades do normal.
- Monetização confirmada: cosméticos; sem venda de energia extra. Propostas de gacha de classes, evolução moderada de classes e passivas de 4 peças lendárias aguardam confirmação de PV; não são regras finais.

## Classes e habilidades vigentes
A seguir, transcrição da ficha atual da planilha em 23/12. Prioridade da classe não altera os ganhos de atributos por nível. Parâmetros ausentes não foram preenchidos por suposição.

### Paladino — Defensor

Defesa de linha de frente: escudo, reflexão e provocação.

**Passiva:** Ao receber dano direto, reflete dano igual a 5% do próprio HP máximo, mesmo se o escudo absorver o golpe. Limite de 50% do ATK e uma reflexão por ação inimiga. Não reflete reflexões.

- **H1:** Golpe Básico · Causa 100% do ATK físico a um inimigo. · QT: 20.
- **H2:** Escudo · Cria um escudo de 25% do próprio HP máximo. · Recarga: 4 turnos. · QT: 0.
- **H3:** Golpe Pesado · Causa 150% do ATK físico a um inimigo e aplica Lentidão por 3 turnos do alvo. · Recarga: 5 turnos. · QT: 50.
- **H4:** Golpe Sísmico · Causa 60% do ATK físico a todos os inimigos e reduz a Precisão deles em 40 pontos percentuais por 2 turnos. · Recarga: 4 turnos. · QT: 50 por inimigo afetado.
- **H5:** Espinhos de Aço · Por 3 turnos, a reflexão sobe para 10% do próprio HP máximo, limitada a 160% do ATK por reflexão. · Recarga: 6 turnos. · QT: 0.
- **H6:** Provocação · Provoca todos os inimigos. se houver apenas o paladino em campo, também reduz o dano causado em 20% · QT: 100 por inimigo afetado.
- **H7:** Ira do Colosso · Causa a um inimigo dano igual a 20% do HP máximo do Paladino, até 250% do ATK físico. · Recarga: 8 turnos. · QT: 100.
- **H8 (Suprema):** consome 25% do HP maximo pra provocar todos os inimigos por 1 turno e reduzir o dano tomado em 50% por 2 turnos. · QT: 100 por inimigo afetado.

### Arqueiro Real — Ofensivo (alvo único)

Dano concentrado em inimigos envenenados.

**Passiva:** Causa 10% a mais de dano ao inimigo por acúmulo de veneno que ele tiver, até +40%.

- **H1:** Disparo Básico · Causa 100% do ATK perfurante a um inimigo. · QT: 20.
- **H2:** Disparo Duplo · Dispara duas flechas no mesmo inimigo. Cada uma causa 60% do ATK perfurante e aplica 1 acúmulo de veneno. · Recarga: 2 turnos. · QT: 100.
- **H3:** Flecha Envenenada · Causa 100% do ATK perfurante e aplica 1 acúmulo de veneno por 3 turnos. · Recarga: 4 turnos. · QT: 100.
- **H4:** Cortina de Fumaça · Reduz a Precisão de todos os inimigos em 50 pontos percentuais por 3 turnos. · Recarga: 5 turnos. · QT: 50 por inimigo afetado.
- **H5:** Emboscada · Causa 240% do ATK perfurante a um inimigo, mesmo sem veneno. Se o alvo estiver envenenado, consome todas as pilhas e aplica de uma vez o dano dos ticks restantes. · Custo: 20% do MP base do nível, arredondado para cima. · Recarga: 4 turnos. · QT: 100.
- **H6:** Instinto Assassino · Aumenta a própria chance de crítico em 50 pontos percentuais por 4 turnos. · Recarga: 5 turnos. · QT: 0.
- **H7:** Chuva de Flechas · Causa 100% do ATK perfurante a todos os inimigos e aplica 1 acúmulo de veneno em cada um. · Recarga: 4 turnos. · QT: 50 por inimigo afetado.
- **H8 (Suprema):** ★ Sentença das Sombras · Causa 250% do ATK perfurante a um inimigo. Se ele estiver envenenado, o multiplicador passa para 350%. · Recarga: 8 turnos. · QT: 100.

### Sacerdote Solar — Suporte

Cura e técnicas etéricas intensificadas pelo sol

**Passiva:** Bênção Solar · De dia, aumenta em 30% a potência das técnicas etéricas e curas do Sacerdote Solar.

- **H1:** Luz Básica · Causa 100% do ATK etérico a um inimigo. · QT: 20.
- **H2:** Raio de Luz · Causa 120% do ATK etérico a um inimigo. · QT: 100.
- **H3:** Julgamento Solar · Causa 80% do ATK etérico a todos os inimigos. · Recarga: 3 turnos. · QT: 50 por inimigo afetado.
- **H4:** Graça Compartilhada · Cura o Sacerdote e um aliado em 20% do HP máximo de cada um. · Recarga: 5 turnos. · QT: 0.
- **H5:** Correntes de Luz · Causa 70% do ATK etérico a todos os inimigos e reduz em 20% o dano que causam por 2 turnos. · Recarga: 4 turnos. · QT: 50 por inimigo afetado.
- **H6:** Barreira da Fé · Protege todos os aliados com um escudo de 8% do HP máximo de cada alvo. Quando o escudo quebra, causa 50% do ATK etérico ao atacante. · Recarga: 6 turnos. · QT: 0.
- **H7:** Luz Punitiva · Dispara uma luz que ricocheteia 8 vezes entre os alvos, causando 20% do ATK etérico por acerto. · Recarga: 2 turnos. · QT: 50 por inimigo afetado.
- **H8 (Suprema):** ★ Guardião da Aurora · Invoca um Guardião que ataca a cada turno com 50% do ATK do Sacerdote. Desvia 50% do dano que o Sacerdote receberia e gasta 1 MP a cada 4 de dano absorvido. Curas no Sacerdote também restauram o Guardião na mesma proporção; cura em área pode curar ambos. O Guardião desaparece quando o MP acaba. Invocar gasta o turno; dispensar não. · Recarga: 6 turnos. · QT: 0.

### Feiticeiro — Ofensivo em área

Armadura leve · dano etérico explosivo em área, elementais e cura secundária.

**Passiva:** Afinidade Elemental · De dia, os elementais duram 1 rodada a mais. À noite, a duração é normal.

- **H1:** Descarga Etérica · Causa 100% do ATK etérico a um inimigo. · Sem recarga. · QT: 20.
- **H2:** Explosão Etérica · Causa 100% do ATK etérico a todos os inimigos. · Recarga: 3 turnos. · QT: 50 por inimigo afetado.
- **H3:** Elemental de Fogo · Invoca por 3 turnos um elemental que causa 30% do ATK etérico a todos os inimigos a cada ataque. · Recarga: 5 turnos. · QT: 0.
- **H4:** Elemental de Água · Invoca por 3 turnos um elemental que cura o aliado com menos HP em 40% do ATK etérico a cada ação. · Recarga: 5 turnos. · QT: 0.
- **H5:** Elemental de Vento · Invoca por 3 turnos um elemental que dispara 5 projéteis de 10% do ATK etérico a cada ataque, distribuídos entre os inimigos, podendo repetir alvos. · Recarga: 5 turnos. · QT: 0.
- **H6:** Chuva de Éter · Causa 70% do ATK etérico a todos os inimigos e cura todos os aliados em 30% do ATK etérico. · Recarga: 5 turnos. · QT: 50 por inimigo afetado.
- **H7:** Convergência Elemental · Causa 140% do ATK etérico a todos os inimigos. · Recarga: 5 turnos. · QT: 50 por inimigo afetado.
- **H8 (Suprema):** ★ Cataclismo · Causa 200% do ATK etérico a todos os inimigos. Não recebe bônus contra alvo único. · Recarga: 8 turnos. · QT: 50 por inimigo afetado.

### Druida — Suporte híbrido

Armadura média · suporte por invocações, veneno e cura.

**Passiva:** Veneno Potente · Somente de dia, o veneno recebe +10 pontos percentuais de dano por acúmulo: de 25% para 35% do ATK de quem aplicou. À noite, fica em 25%.

- **H1:** Espinho · Ataque básico contra um inimigo. · QT: 20.
- **H2:** Espírito da Mata · Invoca um espírito por 3 rodadas. A cada ataque, causa 20% do ATK em um inimigo e aplica 1 acúmulo de veneno. · QT: 0.
- **H3:** Seiva Vital · Cura um aliado imediatamente e volta a curá-lo nas próximas 2 ações dele. · QT: 0.
- **H4:** Presa Venenosa · Aplica 3 acúmulos de veneno a um inimigo. · QT: 100.
- **H5:** Casca Protetora · Invoca um protetor com 35% do HP máximo do Druida por 3 turnos. O protetor só provoca, não ataca e pode receber cura. · QT: 0.
- **H6:** Espírito Permanente · Invoca um espírito que dura até o fim da batalha, não pode ser removido e causa 20% do ATK por ataque, mas enquanto esse espirito estiver em campo, nenhum outro espirito pode ser jogado. · QT: 0.
- **H7:** Raízes Restauradoras · Cura e purifica o alvo. Também pode ser usada para curar um espírito. · QT: 0.
- **H8 (Suprema):** ★ Raízes Venenosas · Impede que todos os inimigos ataquem, mas eles ainda podem usar buffs, debuffs e invocações. Aplica 2 acúmulos de veneno em cada inimigo, ou 5 se houver apenas um. · QT: 50 por inimigo afetado.

### Caçador — Defensor (controle e autocura)

Armadura pesada · controle de área, provocação, redução de dano e autocura.

**Passiva:** Instinto de Caça · De dia, aumenta em 50% a QT do personagem; à noite, sem bônus. A passiva também funciona com a outra classe equipada ativa.

- **H1:** Golpe de Caça · Causa 100% do ATK físico a um inimigo. · Sem recarga. · QT: 20.
- **H2:** Armadilha de Espinhos · Causa 40% do ATK físico a todos os inimigos e aplica Lentidão por 3 turnos. · Recarga: 4 turnos. · QT: 50 por inimigo afetado.
- **H3:** Marcar Presa · Reduz em 20% o dano causado pelo alvo durante 3 turnos. · Recarga: 4 turnos. · QT: 50.
- **H4:** Rede de Caça · Impede que todos os inimigos ataquem por 1 turno. Ainda podem usar buffs, debuffs e invocações. · Recarga: 6 turnos. · QT: 50 por inimigo afetado.
- **H5:** Instinto de Sobrevivência · Recupera 7% do próprio HP máximo por turno durante 3 turnos. · Recarga: 5 turnos. · QT: 0.
- **H6:** Rugido Intimidador · Provoca todos os inimigos por 2 turnos. Se o Caçador for o único aliado vivo em campo, também reduz em 20% o dano causado pelos inimigos provocados durante esse período · Recarga: 5 turnos. · QT: 100 por inimigo afetado.
- **H7:** Bomba de Fumaça · Reduz a Precisão de todos os inimigos em 40 pontos percentuais durante 2 turnos. · Recarga: 5 turnos. · QT: 50 por inimigo afetado.
- **H8 (Suprema):** ★ Domínio do Predador · Atordoa todos os inimigos por 1 turno e recupera 25% do próprio HP máximo. · Recarga: 8 turnos. · QT: 100 por inimigo afetado.

### Sentinela — arquivo histórico (não jogável)

**Passiva:** Começa com 0. No início do turno recebe 2 de dia ou 1 à noite, até 10. Com 10, pode gastar tudo ao atacar para dobrar o dano direto dessa ação, inclusive em área.

- **H1:** 100% do ATK perfurante (DEX)
- **H2:** 80% perfurante em área. · Recarga de 2 turnos
- **H3:** Gera 1 carga adicional de Reserva no início dos próximos 3 turnos. · Recarga de 5 turnos
- **H4:** Flecha Encantada · 120% perfurante em um alvo. · Recarga de 2 turnos
- **H5:** Marca · Marca um alvo por 2 turnos. Cada outro inimigo recebe 20% do dano direto efetivo sofrido pelo alvo. O dano copiado não se propaga nem gera cura. · Recarga de 5 turnos
- **H6:** Véu Solar · Consome 3 cargas de Reserva para criar um escudo de 12% do HP máximo por 2 turnos. Não acumula consigo mesmo. · Recarga de 5 turnos
- **H7:** Veneno em Área · Aplica uma dose de veneno em todos os inimigos por 3 rodadas. Cada dose causa 25% do ATK perfurante por rodada. · Recarga de 4 turnos
- **Suprema:** Flecha do Zênite · 250% perfurante no alvo e 125% nos demais. Reserva dobra cada parcela uma vez. · Recarga de 8 turnos



## Prólogo ilustrado — revisão de roteiro (quadros 01.01–02.04)

A versão ilustrada anterior é preservada. Esta revisão é texto de produção; não substitui os arquivos de imagem.

- **01.01:** manter o quadro atual.
- **01.02–01.05:** a mãe faz a feira e paga. A câmera encontra as duas crianças correndo. Ela grita: “Cuidado! Não vão se machucar!” A câmera acompanha os irmãos e abre para as estruturas e as pessoas do vilarejo.
- **01.06–01.08:** o menino tropeça e se machuca. A irmã o ajuda e o leva para casa. A mãe cuida do ferimento e dá uma bronca na filha, mas ele a defende: “Ela ficou. Eu que corri demais. Foi ela que me trouxe pra casa.”
- **02.01–02.03:** no fim da tarde, o pai chega e pergunta sobre o ferimento. O menino diz que nem dói e que vai aguentar coisa pior quando lutar pelo reino. O pai percebe que ele está apertando sua mão. O menino afrouxa os dedos; o pai aperta de volta: “Pode apertar. Não precisa provar nada pra mim.”
- **02.04:** pai e filho trocam duas batidas à mesa, sem música por cima. Depois do ataque, o gesto do menino volta sem resposta.

