# RPG Crônicas da Arena — conhecimento faltante no repositório

> Levantamento de 2026-12-17 contra `ricsclf/rpg-cronicas-da-arena` no commit
> `16109b3` ("docs: consolida progressão, classes, equipamentos e arena orc").
> Contém **só** o que não está no repo, o delta que falta em temas já
> registrados e inconsistências entre os documentos atuais e a memória
> (`~/MEMORY.md` + `~/memory/topics/rpg-cronicas-da-arena.md`).
> Não duplica o que já existe; não foi escrito nada no GitHub.
>
> Legenda: **[Decisão Ricardo]** · **[Decisão conjunta]** (Ricardo + Paulo) ·
> **[Proposta]** (não aprovada / não cânone) · **[Ideia guardada]** (não
> aplicar) · **[Pendente]** (em aberto ou divergência a resolver).

## 1. Sistemas e balanceamento — deltas

### 1.1 Companheiro adaptativo — ausente por inteiro
- **[Decisão Ricardo]** O companheiro adapta o papel à classe do jogador:
  se o jogador é DPS, o companheiro foca debuff no chefe e buff no jogador;
  se o jogador é tank ou healer, o companheiro foca dano. (Aldric e a irmã
  já constam como não controláveis em `historia.md`; o comportamento
  adaptativo, não.)

### 1.2 Categorias de balanceamento — regra de comparação ausente
- **[Decisão Ricardo]** As classes se dividem em 4 categorias — tank,
  suporte, DPS de alvo único e DPS de área — e só são comparadas **dentro**
  da própria categoria. (Os rótulos por classe já estão em
  `docs/progressao-e-desbloqueios.md`; a regra de comparação, não.)
- **[Decisão Ricardo]** Classes desbloqueáveis são **levemente** mais
  poderosas que as básicas da mesma categoria.

### 1.3 Protocolo de teste de dano (lv40) — ausente
- **[Decisão Ricardo]** Protocolo: boneco que não ataca e sem redução de
  dano; ciclo de **6 turnos** começando às 6h; personagem **lv40** com 50%
  de crítico base + crítico dos atributos base (LUK +0,25 p.p./ponto);
  crítico esperado = dano × (1 + 0,75 × chance de crítico).
- Exemplo registrado: Ladino lv40 com 69,5% de crítico, ciclo
  Hab4/10/6/8/9/12 ≈ 1.860% de ATK no ciclo. (Numeração de habilidades
  anterior ao corte de kits de 2026-12-16 — serve como referência do
  protocolo, não dos kits atuais.)
- Contexto já no repo e não repetido aqui: metas de rodadas de PvP e o
  teto de 45% do HP por ação em PvP.

### 1.4 Padre / Anjo da Guarda — deltas sobre o que já está no repo
Os números centrais já estão em `docs/progressao-e-desbloqueios.md`
(50% do ATK, absorve 50% do dano a 1 MP por 3 de dano, MP como vida do
anjo, invocar consome o turno, dispensar não, recarga 6). Falta:
- **[Decisão Ricardo]** Custo de MP é **valor fixo, nunca % do MP máximo**.
- **[Decisão Ricardo]** O anjo não tem vida própria e dá alvo às curas do
  Padre jogando solo.
- **[Decisão Ricardo]** Padre forte em boss e duelo foi aceito por ora: o
  foco é a história e o PvP terá balanceamento próprio.

### 1.5 Troca de classe em batalha — deltas e divergência
A regra central já está no repo (consome a ação/turno, recarga de 7
turnos, só dentro da família leve Mago/Padre, média Ladino/Sentinela,
pesada Guerreiro/Caçador; HP/MP não enchem, recargas persistem, efeitos
de classe caem, Reserva guarda; kits de 8 habilidades H1–H7 + Suprema,
passiva e troca fora da conta). Falta:
- **[Decisão Ricardo]** Nomes/identidade dos conjuntos: leve = magia,
  médio = agilidade, pesado = "armadura de verdade"; fora de batalha,
  trocar o conjunto é o que muda de família.
- **[Decisão Ricardo]** No corte dos kits para 8 habilidades saíram só
  habilidades repetitivas; os papéis ficaram intactos.
- **[Pendente]** Atributos × classe: a memória registra "atributos sem
  classe fixa — conta dá HP e pontos livres, classe maximizada dá bônus
  permanente pequeno nos atributos dela"; o repo diz que nível de classe
  **não concede atributos** e que a conta dá +2 nos sete atributos + 3
  livres. Confirmar se o bônus de classe maximizada existe ou caiu.

### 1.6 Pontos livres por nível: 3 × 5
- **[Pendente]** O repo registra **3** pontos livres por nível
  (`atributos-e-classes.md` e `docs/progressao-e-desbloqueios.md`) e as
  simulações usam 3; o desenho anterior de Ricardo (2026-12-13) falava
  **5**. Não tratar como fechado sem Ricardo confirmar qual vale.

### 1.7 Progressão de classe e cosméticos — divergência repo × memória
- **[Pendente]** Memória (planilha, 2026-12-15): classe 1–10 desbloqueia
  habilidades até o lv3 e recompensas/cosméticos do lv3 ao lv10 (título
  lv3/lv10, efeito visual lv4, arma temática lv5, emote/pose lv6, aura/
  rastro lv7, mascote lv8, variante de cor lv9, conjunto completo +
  título de maestria + bônus de XP de conta lv10).
- O repo (2026-12-17) registra outro desenho: habilidades nos níveis
  1–5 (H1–H4, H5, H6, H7, Suprema) e cosméticos a partir do nível 6,
  sem bônus de XP de conta no lv10. Confirmar qual desenho substitui
  qual — hoje os dois coexistem sem registro da troca.

### 1.8 Tintas estilo Guild Wars 2 — proposta detalhada não registrada
O repo só registra o genérico (coleção da conta, reaplicação gratuita
fora de combate, por canal da peça, estreia indefinida). Falta:
- **[Proposta]** Proposta detalhada de Muse ainda **não aprovada nem
  aplicada**: 4 canais por peça, raridades de tinta, paleta e tinta
  exclusiva de classe no lv9. Não tratar como decisão.

### 1.9 Pet ao fim do Capítulo 1 — ideia guardada, ausente
- **[Ideia guardada]** Ricardo (2026-12-16): "ainda não, guarda como
  ideia" — além da classe nova, desbloquear um pet que ajuda com
  buff/debuff/cura/dano pequeno, sem o personagem depender dele. Números
  e regras discutidos são proposta de Muse. Não aplicar na planilha nem
  tratar como desenho fechado. (Não confundir com o mascote cosmético de
  nível 8 de classe já registrado no repo.)

### 1.10 Ideias futuras de Ricardo (2026-12-17) — não são decisão
- **[Ideia guardada]** Reputação **negativa** com os povos (o repo só
  registra a trilha positiva 2–10 e reputação 10 liberando Sentinela/
  Caçador).
- **[Ideia guardada]** **Capturar criaturas por bioma** como sistema
  futuro. Sem regras, números ou momento de estreia definidos — registrar
  só como ideia, sem desenhar por cima.

## 2. História — deltas e inconsistências

### 2.1 Morte dos pais / isca da mãe — cena ausente
O repo registra o motivo do ataque (facção religiosa fanática eteriana
contra o festival do deus sol, `historia.md` commit `ca2dcb1`) e que os
pais morrem protegendo os filhos. A cena em si não está registrada:
- **[Proposta]** Aprovada em conversa por Ricardo (gostou da proposta),
  mas **não é cânone** e ele ainda não mandou registrar/aplicar: o pai,
  saudável, manda a mãe fugir com os filhos e segura uma passagem
  estreita; o filho machucado não consegue correr, então a mãe esconde
  as crianças num esconderijo da casa/oficina e sai com a lanterna acesa
  na direção contrária, como isca para os fanáticos que perseguem a luz.
- **[Proposta]** Continuação proposta por Muse, **sem resposta** de
  Ricardo: Aldric de serviço percebe a lanterna sozinha contra a rota de
  fuga, segue o rastro contrário, luta com eterianos na rua, ouve a irmã
  calando o irmão e encontra os dois; cria os dois por dívida e nunca
  conta que a mãe foi a isca.
- Contexto da cena já conhecido e parcialmente no repo/storyboard:
  explosão pequena a ~100 m fora do vilarejo, só abrindo a brecha na
  barreira; festa das lanternas/balões; mulher apontando e gritando que
  a barreira foi destruída; pânico e fuga.

### 2.2 Boss élfica do Capítulo 1 — alternativa de nome ausente
- **[Pendente]** DEC-024 em aberto: a boss é **Kaelith ou Sylvaris**. O
  repo cita Kaelith como provisória no protótipo
  (`docs/capitulo1-rota-da-falha.md`) e "qual heroína" em aberto em
  `historia.md`, mas o nome **Sylvaris** não aparece em nenhum documento.

### 2.3 Capítulo 1 — inconsistência interna sobre a Sentinela
- **[Pendente]** `docs/capitulo1-rota-da-falha.md` fecha o capítulo com
  "desbloqueio da Sentinela como sinal da aliança"; já
  `docs/progressao-e-desbloqueios.md` (2026-12-17) diz que o duelo
  **não** concede a Sentinela e que ela libera com reputação 10 com os
  elfos. Alinhar os dois documentos. (A rota da falha em si — 5
  vilarejos + acampamento élfico, 18–30 missões, 4–7h, mapa de viagem,
  áreas instanciadas, tela de carregamento com dias/noites — já está
  completa no repo e não é repetida aqui.)

### 2.4 Capítulo 3 reescrito — trechos antigos ainda pressupõem a morte da irmã
O Capítulo 3 novo já está em `historia.md` (missão secreta às Terras
Etéreas, Eterogênese gradual por éter de polaridade inversa, reencontro
via comboio de éter, morte dela não define o desfecho; em aberto causa
da descarga, destino do soldado, como Aldric descobre, papel dos
Esquecidos). Inconsistências que restam no próprio documento:
- **[Pendente]** A seção "Os Esquecidos" ainda descreve a versão antiga
  (irmã liberta crianças, funda a rede, abandona a identidade) sem
  reconciliar com o papel em aberto dos Esquecidos no Capítulo 3 novo.
- **[Pendente]** "A queda do protagonista" e "O conflito dos três" ainda
  pressupõem a morte da irmã ("o sistema que tirou a irmã dele"), e a
  lista "Em aberto" pergunta se ela descobre os motivos do reino "antes
  de morrer" — alinhar com o desfecho em aberto da reescrita.
- **[Pendente]** Resumo corrigido dos Capítulos 1–3 existe localmente
  (`workspace/proactivity/resumo-capitulos-1-3-corrigido-2026-12-15.md`);
  ainda não decidido se sobe ao GitHub.

### 2.5 Nomes e documentos desatualizados
- **[Pendente]** `historia.md` usa **Solária** (Capítulo 3, comboio) e o
  storyboard usa Solária/"The Fall of Asterian", mas a lista "Em aberto"
  do mesmo documento ainda diz que nome do reino está em aberto; a
  capital **Velária** (registrada na memória a partir da atualização do
  PV) não aparece no repo do RPG. Confirmar se Solária/Velária e a marca
  valem para o RPG ou só para o jogo de cartas/universo.
- **[Pendente]** `atributos-e-classes.md` (estado 2026-12-13) e a seção
  "Classes básicas" de `historia.md` ainda usam os nomes antigos
  **Guardião/Feiticeiro/Druida** e o ganho automático por atributo
  principal; `docs/progressao-e-desbloqueios.md` já usa
  Guerreiro/Mago/Padre e ganho pela conta. Falta um aviso de
  substituição nos documentos antigos para ninguém balancear pelo
  desenho velho.
- **[Pendente]** Sentinela: a memória guarda o desenho original
  (Reserva acumulada por turno, mais rápido de dia, habilidades gastam
  toda a Reserva em dano em área); o repo registra a passiva nova
  (0–10, +2 de dia/+1 à noite, gastar tudo dobra o dano direto da ação).
  Confirmar que a versão do repo é a vigente e aposentar a antiga.

### 2.6 Universo — referências cruzadas ausentes no repo do RPG
- **[Decisão conjunta]** Barreira de Solária como estabilização
  ambiental contra exposição excessiva ao éter (manutenção exige
  extração) e dependência etérica dos Eterianos (precisam de
  concentrações superiores, podem absorver éter de seres vivos/
  ambientes) — aprovadas Ricardo + Paulo em 2026-12-14, PR #8 do repo do
  universo aberto sem merge. Não constam no repo do RPG.
- **[Proposta]** Lore do universo em PRs provisórios (só aprovação do
  Paulo, cânone depende de aprovação conjunta): PR #11 Eterogênese/Codex
  Vitae e PR #12 Noite Etérica/Anima Nocturna mergeados provisórios;
  PR #9, #10, #13 e #14 (facção eteriana) abertos. Registro DEC-001..027
  separa canônico/proposta/hipótese; só Ricardo + Paulo promovem a
  canônico. (A natureza do mal em aberto e a predisposição ≠ moralidade
  já estão registradas no repo do RPG e não são repetidas aqui.)

## 3. Apresentação, protótipo e storyboard — deltas

### 3.1 Regras de apresentação/protótipo ausentes
- **[Decisão Ricardo]** Direção visual DragonFable: cenas no próprio
  cenário, balões de diálogo sobre os personagens, tela de combate com
  personagem e monstro grandes e a fileira de habilidades embaixo; a
  história não avança rápido demais.
- **[Decisão Ricardo]** Apresentar **uma habilidade por vez** e o jogador
  usar antes de apresentar a próxima.
- **[Decisão Ricardo]** Lyra (irmã ladina, nome não confirmado como
  definitivo) **não é jogável** — age sozinha, como Aldric.
- **[Decisão Ricardo]** Chegada a lugar novo tem viagem/transição e
  diálogo antes do combate (ex.: patrulha élfica); ninguém aparece lá do
  nada. Quantidade de inimigos varia (1–4) para não prejudicar classes
  de alvo único.
- **[Pendente]** Estado do protótipo: só o Capítulo 1 completo por
  enquanto (Capítulos 2 e 3 depois), sem cinemáticas, só gameplay e
  diálogos; correções de Ricardo aplicadas/testadas pelo construtor,
  **teste dele no aparelho ainda pendente**. O repo não registra o
  estado do protótipo (o documento de progressão avisa que não é anúncio
  de implementação).

### 3.2 Storyboard no Google Drive — ausente no repo
O repo tem `docs/storyboard/prologo/` (proposta do PV: 15 cenas, 72
quadros, ~6 min, não cânone) e a revisão de roteiro dos quadros
01.01–02.04 em `docs/progressao-e-desbloqueios.md`. Não consta:
- **[Pendente]** Pasta "RPG" no Google Drive compartilhada pelo Paulo
  (edição liberada, 2026-12-16) com as apresentações **01 - Brincando na
  Praça**, **02 - Lanternas** e **03 - O Ataque**, mais pastas de concept
  art e imagens de takes — é lá que Ricardo monta o storyboard slide a
  slide. Conferência de 2026-12-16: partes 02 e 03 completas com imagem;
  parte 01 com 21 slides e 3 slides só com anotação de direção
  (02 câmera da cidade pra mãe, 06 câmera da mãe pras crianças, 08
  crianças correndo apresentando o vilarejo), imagens de transição
  geradas aguardando aprovação dele para inserir. Slides são
  reorganizados por Ricardo/PV entre inserções — conferir a apresentação
  atual antes de afirmar posição ou sequência.
- **[Proposta]** Motivos recorrentes do storyboard do prólogo:
  passarinho de madeira de asa torta e duas batidas na mesa. A versão
  antiga dos pais mortos sob arco desabado foi substituída pelo motivo
  da facção fanática (já no repo); a cena da morte e a origem dos irmãos
  seguem proposta não aprovada (ver 2.1).
