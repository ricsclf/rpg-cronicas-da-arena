# RPG — Progressão, equipamentos e desbloqueios

Atualizado em 17/12/2026. Este documento consolida as decisões atuais sobre sistemas do **RPG**, não do jogo de cartas. Em caso de divergência de mecânicas com documentos anteriores, prevalece esta versão. Não é um anúncio de implementação.

## Ordem de apresentação

| Momento | O que acontece |
| --- | --- |
| Criação | Personalização de aparência. Escolha inicial entre Guerreiro, Ladino, Arcanista e Sacerdote Solar. |
| Prólogo / primeiro combate | Depois da abertura de infância, a primeira parte jogável é um combate tutorial com Aldric. A abertura do roteiro apresenta ataque básico na fase 1, H2 e H3 na fase 2 e H4 na fase 3. A antiga fase 4 **não é condição para H5**: vale o nível 2 de classe. |
| Primeira volta ao vilarejo (Cap. 1) | Depois da fase 2, primeiro contato com NPCs, loja, ferreiro, equipamento e distribuição de atributos. |
| Rota da Falha (Cap. 1) | Mapa de viagem para seguir a investigação. Cada destino carrega separadamente; viajar faz o tempo passar. Missões principais levam às pistas necessárias; secundárias dão histórias locais e recompensas sem travar a investigação. O capítulo fecha com uma heroína elfa que luta como Sentinela, adaptada para chefe. O duelo não concede automaticamente a classe. |
| Capítulo 2 | O conflito entre elfos e orcs introduz a reputação racial. |
| Meio do Capítulo 2 | Ao encontrar os orcs, abre a **Arena de Combate** deles. Duelo é esporte e motivo de orgulho entre os orcs. Os primeiros confrontos são contra bots; depois, a arena libera duelos contra outros jogadores. É o primeiro PvP do RPG. Quantidade de duelos introdutórios e regras de pareamento ainda abertas. |
| Capítulo 3 | A irmã parte numa missão especial. Jogador e protagonista só descobrem o que houve no fim, pelo ponto de vista do protagonista. Nenhuma mecânica nova foi confirmada como prêmio do capítulo. |

Referências narrativas: [História](../historia.md), [Rota da Falha](capitulo1-rota-da-falha.md). O Capítulo 4 continua em aberto; não é desenvolvido aqui.

## Três progressões independentes

- **Nível de conta:** a cada subida, +2 em cada um dos sete atributos (END, STR, INT, DEX, WIS, CHA e LUK), mais 3 pontos que o jogador distribui. Os atributos de referência de cada classe orientam a construção, não alteram esse ganho. Sem requisitos numéricos de nível de conta fechados por capítulo.
- **Nível de classe:** cada classe avança separadamente; não concede atributos. Nível 1: H1–H4; nível 2: H5; nível 3: H6; nível 4: H7; nível 5: Suprema. Os cinco primeiros níveis desbloqueiam **somente habilidades**. Passiva e troca de classe não contam entre as oito habilidades.
- **Reputação racial:** uma trilha por povo. Níveis 2–9 dão benefícios como bônus de XP, bônus temporário de ATK e cosméticos raciais. A tabela por nível, valores, durações, ganhos de reputação e consequências de apoiar um lado ainda não estão fechados. **Reputação 10 com elfos libera Sentinela; reputação 10 com orcs libera Caçador.** Elevar a reputação não eleva o nível de classe.

### XP, troca de classe e cosméticos

XP de conta e XP de classe são trilhas separadas; usar uma classe não divide o XP com outra. A tabela de maestria usa 1 ponto por batalha comum, 5 por chefe, 50 por missão e 100 por missão diária de classe (1.000 para o nível 10 de classe). Básicas avançam com multiplicador 2×; desbloqueáveis têm 2× em missões temáticas do povo e diárias. O painel de diárias abre após liberar a primeira classe racial.

A troca fora de combate é livre entre classes obtidas. Em batalha, custa uma ação, tem recarga de sete turnos e fica dentro da mesma família (leve: Mago/Padre; média: Ladino/Sentinela; pesada: Guerreiro/Caçador). HP e MP não enchem na troca, recargas persistem, efeitos ativos de classe caem e a Reserva é guardada. O momento de ensinar a troca em combate ainda está em aberto.

Cosméticos começam no nível 6 de classe: pose/emote no 6; arma temática prevista no 7; mascote no 8; cor rara no 9; conjunto de classe e título de maestria no 10. Título inicial, efeito visual e aura continuam sem nível exato, sempre a partir do 6. Tintas ficam numa coleção da conta e podem ser reaplicadas gratuitamente fora de combate, por canal da peça; a estreia desse sistema na campanha não foi definida.

## Equipamentos

O **nível do item** define o valor dos atributos fixos. A **raridade** define apenas quantos subatributos a peça sorteia: comum (branca) 0, incomum (verde) 1, rara (azul) 2, épica (roxa) 3, lendária (amarela) 4. Dois itens equivalentes do mesmo nível têm valores fixos iguais em raridades diferentes.

| Peça | Pesada | Média | Leve |
| --- | --- | --- | --- |
| Arma (principal / secundário) | END / STR | DEX / LUK | INT / WIS |
| Chapéu (cabeça) | Precisão direta | Precisão direta | Precisão direta |
| Roupa | HP direto | HP direto | HP direto |
| Luvas | ATK direto da família pesada | ATK direto da família média | ATK direto da família leve |
| Botas | VEL direta | VEL direta | VEL direta |

Cada peça de armadura tem um único bônus fixo. A arma mantém ATK próprio e dois atributos fixos. O ATK direto da luva é somado ao ataque, não convertido em STR, DEX ou INT. Os subatributos sorteados também dão bônus diretos (por exemplo HP, ATK, Precisão, Crítico, Esquiva, MP e VEL), sem acrescentar atributos primários. Os valores definitivos por nível, a faixa de VEL sorteada e o valor das botas não estão fechados. **+100 VEL nas botas** foi premissa de teste, não valor confirmado.

Na apresentação do item, um bônus aditivo aparece como **Precisão +20%**. Quem tem 120% e equipa esse item passa a 140%, não 144%. Comparar classes com o mesmo nível de chapéu e os mesmos sorteios iguala a Precisão bruta; os sets de exemplo podem divergir porque o sorteio de cada um é diferente.

## Referência de combate e atributos

| Atributo | Efeito por ponto |
| --- | --- |
| END | +20 HP |
| STR | +2 ATK físico |
| INT | +2 ATK etérico |
| DEX | +1,5 ATK perfurante e +0,2 VEL (5 DEX = 1 VEL) |
| WIS | +5 MP (Reserva de Éter) e +0,4% de cura |
| CHA | +0,5% de dano e HP de invocações (legado/futuro) |
| LUK | +0,25 ponto percentual de crítico e +0,1 de esquiva |

**STR, INT e DEX não dão Precisão.** Todas as classes começam com 100% de Precisão; bônus fixos e sorteados dos equipamentos somam à base. Precisão bruta pode passar de 100%; a chance de acerto é limitada depois de esquiva e penalidades. DEX, botas e subatributos são as fontes de VEL. LUK não dá VEL.

ATK = ATK próprio da arma + ATK direto do equipamento + bônus do atributo usado pela habilidade. Dano crítico é 175%; não há redução genérica por armadura. Escudo absorve dano antes do HP.

### Barra de turnos por Velocidade

Cada combatente começa com a barra vazia. As barras enchem na proporção da VEL. Ao completar a barra, o combatente executa uma ação e reinicia só a própria barra. Os demais mantêm o progresso. Com **100 contra 60 VEL**, a ordem inicial é **mais rápido → mais lento → mais rápido → mais rápido → mais lento**. Ações consecutivas não apagam o progresso do inimigo. O desempate para barras que completam juntas e a contagem da duração de efeitos continuam em aberto.

### Balanceamento: resultados de teste, não regras

Metas iniciais entre sets comparáveis: **4–5 rodadas** para DPS de alvo único, **cerca de 7** para DPS em área e **cerca de 12** para defensor × suporte. Com ordem dinâmica, é útil medir também o tempo da barra e o número de ações de cada lado. Teto de teste no PvP: dano direto limitado a 45% do HP máximo do alvo por ação, sem aplicar esse teto ao PvE.

A bancada usou nível 100, sets lendários com subatributos de exemplo por classe, dia/noite fixos, rotações predefinidas, acertos/críticos sorteados e 2.000 simulações por confronto em cada período. Não usou bônus sorteado de VEL nem custos de habilidades ainda indefinidos. Os resultados abaixo pertencem à hipótese **+100 VEL nas botas e 1 VEL por DEX**, não à regra vigente de 0,2. Nesse cenário, Ladino teve 595 VEL, Sentinela 465 e as outras classes 298. O modelo não equivale a partidas reais nem mede a taxa de vitória do jogo.

| Duelo | Maior taxa de vitória de dia | Maior taxa de vitória à noite |
| --- | --- | --- |
| Guerreiro × Ladino | Ladino ≈100% | Ladino ≈100% |
| Guerreiro × Arcanista | Arcanista 79% (6% empates) | Arcanista 80% (5% empates) |
| Guerreiro × Sacerdote Solar | Sacerdote Solar ≈100% | Sacerdote Solar ≈100% |
| Guerreiro × Sentinela | Sentinela ≈100% | Sentinela ≈100% |
| Guerreiro × Caçador | Caçador 56% (7% empates) | Caçador 98% |
| Ladino × Arcanista | Ladino ≈100% | Ladino ≈100% |
| Ladino × Sacerdote Solar | Ladino ≈100% | Ladino ≈100% |
| Ladino × Sentinela | Ladino ≈100% | Ladino ≈100% |
| Ladino × Caçador | Ladino ≈100% | Ladino ≈100% |
| Arcanista × Sacerdote Solar | Sacerdote Solar ≈100% | Sacerdote Solar ≈100% |
| Arcanista × Sentinela | Arcanista 75% | Arcanista 99% |
| Arcanista × Caçador | Arcanista 70% | Caçador 67% |
| Sacerdote Solar × Sentinela | Sacerdote Solar ≈100% | Sacerdote Solar ≈100% |
| Sacerdote Solar × Caçador | Sacerdote Solar ≈100% | Sacerdote Solar 99% |
| Sentinela × Caçador | Caçador 53% | Caçador 84% |

Com VEL igualada, Sacerdote Solar e Arcanista voltaram a levar vantagem contra o Ladino. Na análise de sensibilidade com 0,25 VEL por DEX, o Sacerdote voltou a ter vantagem de dia, mas o Ladino ainda dominou os outros quatro confrontos. A conversão confirmada de 0,2 ainda precisa de nova rodada de testes. Não usar os prazos e resultados antigos da planilha como resultados da regra atual.

## Classes e habilidades vigentes

### Guerreiro — Tank

**Passiva:** Reflete 2% do HPmáximo ao sofrer dano direto(máx de 50% ATK) , inclusive no escudo. Uma vez por ação inimiga. Não reflete reflexões.

- **H1:** 100% do ATK físico (STR)
- **H2:** Escudo de 10% do HP máximo. · Recarga de 4 turnos
- **H3:** 50% físico e atordoa o alvo por 1 turno. · Recarga de 5 turnos
- **H4:** Golpe Sísmico · Causa 60% do ATK em dano a todos os inimigos e reduz a precisão deles em 20 p.p. por 2 turnos. · Recarga de 4 turnos
- **H5:** Espinhos de Aço · A reflexão passa de 2% para 5% do HP máximo por 3 turnos (máximo 100% do ATK). · Recarga de 6 turnos
- **H6:** Ruptura · Remove o escudo do alvo e depois causa 160% de dano. · Recarga de 5 turnos
- **H7:** Ira do Colosso · Causa a um alvo dano igual a 10% do HP máximo do Guerreiro, até 150% do ATK. · Recarga de 8 turnos
- **Suprema:** Sacrifício · Paga 25% do HP máximo para causar esse valor em cada inimigo, até 250% do ATK por inimigo. Se houver apenas 1 inimigo, esse dano será aumentado em 100% (indo até 350% do ATK). Requer mais de 25% de HP. · Recarga de 5 turnos

### Ladino — DPS alvo único

**Passiva:** Cada ataque consecutivo ao mesmo alvo aumenta o próximo dano contra ele em 5%, até 20%. Um acúmulo por ação. Suporte preserva a sequência. Trocar o alvo principal reinicia.

- **H1:** 100% do ATK perfurante (DEX)
- **H2:** Duas flechas de 60% perfurante no mesmo alvo. · Recarga de 2 turnos
- **H3:** Flecha Envenenada · Causa 80% de dano e aplica veneno de 35% do ATK por turno durante 3 turnos. · Recarga de 4 turnos
- **H4:** Cortina de Fumaça · Reduz a precisão de todos os inimigos em 40 p.p. por 2 turnos. · Recarga de 5 turnos
- **H5:** Emboscada · Causa 180% de dano a um alvo ou 240% se estiver envenenado. · Recarga de 4 turnos
- **H6:** Instinto Assassino · Aumenta a chance de crítico em 50 p.p. por 2 turnos. · Recarga de 5 turnos
- **H7:** Chuva de Flechas · Causa 100% de dano a todos os inimigos. · Recarga de 4 turnos
- **Suprema:** Sentença das Sombras · Causa 300% de dano a um alvo. Com a passiva no máximo, ganha 50 p.p. de chance de crítico nesta ação. · Recarga de 8 turnos

### Mago — DPS em área

**Passiva:** Converte 5% do dano direto efetivo em escudo. Acumula até 25% do HP máximo.

- **H1:** 100% do ATK mágico (INT)
- **H2:** 150% mágico em um alvo. · Recarga de 2 turnos
- **H3:** 70% mágico em área. · Recarga de 2 turnos
- **H4:** 40% mágico em área e queimadura de 20% do ATK mágico por turno durante 2 turnos. · Recarga de 3 turnos
- **H5:** Prisão Glacial · Causa 100% de dano a um alvo e o congela por 1 turno. · Recarga de 5 turnos
- **H6:** Escudo de Pedra · Reduz o dano que o Mago recebe em 25% por 3 turnos. · Recarga de 6 turnos
- **H7:** Lâminas de Vento · Causa 110% de dano mágico em todos os inimigos e prolonga queimaduras existentes em 2 turnos. · Recarga de 5 turnos
- **Suprema:** Cataclismo · Causa 175% de dano a todos os inimigos (250% se houver um único inimigo) e aplica queimadura de 25% por 2 turnos. · Recarga de 8 turnos

### Padre — Suporte

**Passiva:** durante o dia suas magias e curas são 30% mais poderosas

- **H1:** 100% do ATK mágico (INT)
- **H2:** Restaura 20% do HP máximo de um aliado, até 30% após WIS. · Recarga de 4 turnos
- **H3:** Julgamento Solar · 80% de dano mágico (INT) em área. · Recarga de 3 turnos
- **H4:** Graça Compartilhada · Cura a si mesmo e um aliado em 20% da vida máxima de cada um. · Recarga de 5 turnos
- **H5:** Correntes de Luz · Causa 70% de dano mágico a todos os inimigos e reduz o dano causado por eles em 20% por 2 turnos. · Recarga de 4 turnos
- **H6:** Barreira da Fé · Barreira de 8% da vida máxima em todos os aliados. Ao quebrar, causa 50% de dano mágico (INT) ao atacante. · Recarga de 6 turnos
- **H7:** Luz Punitiva · 120% de dano mágico (INT) em um alvo. · Recarga de 2 turnos
- **Suprema:** Anjo da Guarda · Invoca um anjo da guarda que ataca todo turno com 50% do ATK do Padre e absorve 50% do dano que o Padre sofreria: cada 1 de MP drenado absorve 3 de dano, e o Padre recebe os outros 50% normalmente. O MP do Padre é a vida do anjo: curas no Padre também restauram o anjo pelo valor total da cura (convertido na mesma proporção), então cura em área cura os dois. Sem MP, o anjo desaparece e o Padre volta a receber todo o dano. Invocar consome o turno; dispensar o anjo não consome. · Recarga de 6 turnos

### Sentinela — DPS em área

**Passiva:** Começa com 0. No início do turno recebe 2 de dia ou 1 à noite, até 10. Com 10, pode gastar tudo ao atacar para dobrar o dano direto dessa ação, inclusive em área.

- **H1:** 100% do ATK perfurante (DEX)
- **H2:** 80% perfurante em área. · Recarga de 2 turnos
- **H3:** Gera 1 carga adicional de Reserva no início dos próximos 3 turnos. · Recarga de 5 turnos
- **H4:** Flecha Encantada · 120% perfurante em um alvo. · Recarga de 2 turnos
- **H5:** Marca · Marca um alvo por 2 turnos. Cada outro inimigo recebe 20% do dano direto efetivo sofrido pelo alvo. O dano copiado não se propaga nem gera cura. · Recarga de 5 turnos
- **H6:** Véu Solar · Consome 3 cargas de Reserva para criar um escudo de 12% do HP máximo por 2 turnos. Não acumula consigo mesmo. · Recarga de 5 turnos
- **H7:** Veneno em Área · Aplica uma dose de veneno em todos os inimigos por 3 rodadas. Cada dose causa 25% do ATK perfurante por rodada. · Recarga de 4 turnos
- **Suprema:** Flecha do Zênite · 250% perfurante no alvo e 125% nos demais. Reserva dobra cada parcela uma vez. · Recarga de 8 turnos

### Caçador — DPS alvo único

**Passiva:** Instinto Noturno De dia, dano normal. À noite, +20% de dano físico direto e cura de 10% do HP retirado por esse dano, até 4% do HP máximo por ação.

- **H1:** Golpe de Caça · 100% do ATK físico (STR). Sem recarga.
- **H2:** Bote · 120% físico em um alvo. · Recarga de 2 turnos
- **H3:** Marcar Presa · 100% físico em um alvo. Se acertar, marca-o pelos próximos 3 turnos do Caçador. Até uma presa por Caçador. · Recarga de 4 turnos
- **H4:** Ferida Aberta · 90% físico e sangramento de 25% do ATK físico base por turno durante 3 turnos. · Recarga de 4 turnos
- **H5:** Rasgar · 135% físico. Consome o sangramento de Ferida Aberta para causar 190% em vez de 135%. · Recarga de 4 turnos
- **H6:** Perseguição · 150% físico em um alvo ou 185% contra a presa marcada. Preserva a marca. · Recarga de 5 turnos
- **H7:** Varredura · 95% físico em todos os inimigos. A presa marcada recebe 130% no total. · Recarga de 4 turnos
- **Suprema:** Fim da Caçada · 210% físico em um alvo. Ao acertar a presa marcada, consome a marca e causa 240% no total, antes do bônus noturno. · Recarga de 8 turnos

## Prólogo ilustrado — revisão de roteiro (quadros 01.01–02.04)

A versão ilustrada anterior é preservada. Esta revisão é texto de produção; não substitui os arquivos de imagem.

- **01.01:** manter o quadro atual.
- **01.02–01.05:** a mãe faz a feira e paga. A câmera encontra as duas crianças correndo. Ela grita: “Cuidado! Não vão se machucar!” A câmera acompanha os irmãos e abre para as estruturas e as pessoas do vilarejo.
- **01.06–01.08:** o menino tropeça e se machuca. A irmã o ajuda e o leva para casa. A mãe cuida do ferimento e dá uma bronca na filha, mas ele a defende: “Ela ficou. Eu que corri demais. Foi ela que me trouxe pra casa.”
- **02.01–02.03:** no fim da tarde, o pai chega e pergunta sobre o ferimento. O menino diz que nem dói e que vai aguentar coisa pior quando lutar pelo reino. O pai percebe que ele está apertando sua mão. O menino afrouxa os dedos; o pai aperta de volta: “Pode apertar. Não precisa provar nada pra mim.”
- **02.04:** pai e filho trocam duas batidas à mesa, sem música por cima. Depois do ataque, o gesto do menino volta sem resposta.
