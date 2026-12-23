# Capítulo 1 — Combates e balanceamento vigente

Atualizado em 23/12/2026. Decisões de design de Ricardo. Substitui as propostas de números/mecânicas anteriores do Capítulo 1. Não é implementação nem demonstração de playtest. As habilidades atuais, atributos, equipamento e progressão ficam em [Progressão, equipamentos e desbloqueios](progressao-e-desbloqueios.md).

## Encontros
Todos os combates do capítulo 1 são diurnos. Fases 1 e 2 têm animais normais; a partir da fase 3, criaturas transformadas pelo éter. Tutorial é separado da missão 1.

| Encontro | Nível/gatilho | HP | ATK | VEL | Tenacidade | Mecânica | Desbloqueio/observações |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| Tutorial: 2 cães | Lv1 | 30 | 6 | 80 | 100 | Cada cão ataca normalmente. | H1; após os cães, H2. |
| Tutorial: líder dos cães | Lv1 | 50 | 8 | 80 | 500 | Sem recuperar HP entre cães e líder. Ensina reação defensiva ao aviso de golpe forte. | Tutorial +200 XP; H3 disponível na fase 1. |
| 1 · Dois lobos comuns | Lv2 | 80 | 10 | 80 | 100 | Sem alteração pelo éter. | Cada lobo; cura antes do Bruxo. |
| 1 · Bruxo / curandeiro | Lv2 | 120 | 15 | 80 | 500 | Invoca lobo (80 HP, 10 ATK) a cada 3 turnos, até 3. Drena 15 HP e cura 15 (CD3). Prepara golpe forte: barra vulnerável de 50 QT para ensinar quebra e cancelar o ataque. | H1–H3. Distribuição de pontos livres após vencer. |
| 2 · Urso comum | Lv4 | 120 | 25 | 80 | 300 | A cada 3 turnos: 150% do dano. | Sem alteração pelo éter. |
| 2 · Guardião do Rio | Lv4 | 200 | 30 | 200 | 500 | +1 carga por ataque normal e por ataque recebido. Com 5 cargas, anuncia ataque de 100 de dano, precisão 40%. | H4 liberada após anúncio; aldeões entregam set comum Lv4 após vitória. |
| 3 · 3 lobos etéricos | Lv5 | 80 | 15 | 80 | 100 | Compartilhamento permanente e irremovível de dano, inclusive veneno. | H5; cura antes do Quebra-Portões. |
| 3 · Quebra-Portões (boi) | Lv5 | 600 | 50 | 50 | 500 | Reflete 20% do dano direto recebido; veneno e reflexões não são refletidos. Pode atordoar a cada 5 turnos próprios. Sem redução de dano. | Set comum Lv4. |
| 4 · Javali Alfa | Lv6 | 500 | 50 | 80 | 500 | Compartilha dano; invoca javali menor a cada 4 turnos; golpe de 150% a cada 3 turnos; causa o dobro do dano em escudos. | H6; luta junto dos javalis menores antes de entrar no acampamento. |
| 4 · Javalis menores | Lv6 | 200 | 20 | 80 | 100 | Compartilham dano, inclusive veneno; ataques reduzem cura recebida em 50% por 2 turnos. | Dois menores como premissa da simulação; sem ladrões. |
| 5 · Elfo tanque | Antes de Kaelith | 200 | 10 | 80 | 300 | Provoca rodada sim, rodada não. | H7 no trio élfico. |
| 5 · Elfo DPS | Antes de Kaelith | 100 | 30 | 80 | 300 | Aplica veneno ao atacar. |  |
| 5 · Elfo curandeiro | Antes de Kaelith | A definir | — | 80 | 300 | Cura 15 no aliado com menos HP a cada turno; a cada 3 rodadas cura em área. | HP e demais valores a definir. |
| 5 · Kaelith / Sentinela | Lv7 obrigatório | 1000 | 50 | 120 | 1000 | Ganha 2 cargas por turno normal (máx. 10), anuncia/carrega por mais um turno e desfere 200 de dano, precisão 100%. Ao sofrer ataque, +10% à barra de ação (interpretação usada na simulação). Golpe carregado não permite reação defensiva de 30% de MP; esquiva/penalidade de precisão normais continuam possíveis. | H8 (Suprema) liberada. Set incomum Lv6 obtido pela exploração. |
| Kaelith · postura defensiva | Ao atingir metade do HP | 500 | 50 | 120 | 300 | Continua atacando, sem ganhar cargas; recupera 50 HP por turno da postura. Quebrar a barra de 300 QT encerra a postura e permite voltar a causar dano direto. | Uma postura a 50% HP e imunidade ao dano direto durante ela: regra considerada na simulação aprovada; detalhes de transição a validar no protótipo. |
| Kaelith · fúria | Turnos 10 / 15 / 20 |  |  |  |  | A partir do turno 10: +50% dano (75/300); 15: +100% (100/400); 20: +1000% (550/2200). Estágios substituem o anterior. | Contagem pelos turnos próprios da chefe no modelo. |
| Vitória no capítulo | Derrotar Kaelith |  |  |  |  | Desbloqueia Arena Orc, Druida (média), Feiticeiro (leve), Caçador (pesada) e troca de classe em combate. | Festa orc como apresentação narrativa é proposta. |

## Sequência e explicações
- O tutorial ensina a reação defensiva nos ataques fortes; não há cura entre os cães e o líder. Na fase 1, a luta contra o Bruxo ensina a quebra de Tenacidade e a interrupção do ataque carregado. H3 das classes está disponível.
- Fase 2: H4 somente quando o guardião atingir cinco cargas e anunciar o golpe. Após sua derrota, aldeões presenteiam o jogador com o set comum Lv4. A partir daí, equipamentos podem ser obtidos por exploração e conteúdo.
- Na fase 3, a matilha compartilha o dano, inclusive veneno, sem propagação recursiva. Após a matilha, recuperar HP antes de enfrentar o boi.
- Fase 4: minions e miniboss entram na mesma batalha antes da entrada no acampamento; H6 disponível. Dano dobrado contra escudos não precisa dobrar dano excedente ao HP (interpretação do modelo); redução de cura dos menores dura 2 turnos e é renovável (não cumulativa no modelo).
- Fase 5: entrar no acampamento, encontrar os orcs e testemunha, enfrentar guardas aliados de Kaelith, depois a chefe. H7 no trio, H8 contra Kaelith. Ao vencê-la, liberar Arena Orc, as três novas classes e troca em batalha.

## Resultado matemático aprovado contra Kaelith

Nível 7, dia, set incomum Lv6 (rolagens representativas médias; 1 subatributo por peça: HP, ATK, MP, VEL e QT). Base nivel 1 sem bônus; 18 pontos livres, Paladino em END, Arqueiro em DEX, Sacerdote em INT. Sem crítico ou esquiva natural no teste; custos de habilidades ainda não fechados foram usados como premissas, não como cânone. A reação especial de defesa não pode ser usada contra o carregado de Kaelith. Guardião da Aurora absorve 50% e consome 1 MP por 4 de dano absorvido.

| Classe | HP máx. | ATK | MP máx. | Ações do jogador | HP restante |
|---|---:|---:|---:|---:|---:|
| Paladino (END) | 820 | 50,5 | 167,5 | 18 | 195 (24%) |
| Arqueiro Real (DEX) | 400 | 85 | 167,5 | 6 | 100 (25%) |
| Sacerdote Solar (INT) | 385 | 86,5 | 280 | 11 | 107 (28%) |

Todos passam no modelo com estratégias buscadas. Os resultados de confrontos anteriores com kits antigos precisam de novos testes caso se deseje comparar sobrevivência com as fichas reformuladas. Não são taxas de vitória nem garantia de dificuldade.

## Pendências e hipóteses do modelo
- A postura ocorre uma vez a 50% HP; no modelo, dano direto não reduz HP até romper 300 QT, e o rompimento pula a próxima ação e restaura a barra normal. O limite de HP na transição/cargas, como a QT do golpe desencadeador é tratada e se a cura funciona no limite de HP continuam a validar. 
- Fúria foi modelada por ações próprias da chefe, com bônus substituindo níveis anteriores; os números base e marcos de fúria foram aprovados.
- A barra +10% por ataque recebido foi modelada como barra de ação, não de cargas. Cada projétil de ataque direto contou no modelo; ticks de veneno e reflexão não.
- Danos/avisos fortes de certos minibosses, duração e recargas faltantes das habilidades, custos de MP individuais, HP do curandeiro elfo, interação com desempate e regras finas de controle precisam ser fechados. A categoria de Tenacidade de cada inimigo comum segue a classificação de teste, não aprovação individual.
- A festa orc é proposta de apresentação da arena; o desbloqueio após vencer Kaelith é confirmado.
