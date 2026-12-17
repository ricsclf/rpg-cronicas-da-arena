# Universo — conhecimento faltante no repo (2026-12-17)

Repo inspecionado: `hellopaulovitor-arch/asterion-universe` (ex-`cinco-coroas-universe`), `main` em `a1f96db`.
Este documento lista **só o que falta** registrar/consolidar, comparado com a memória de Ricardo.
Nada aqui foi escrito no GitHub.

Legenda: **[Decisão conjunta Ricardo+Paulo]** = já decidido pelos dois, falta registrar/consolidar ·
**[Proposta]** = registrado como proposta/provisório, sem promoção a cânone ·
**[Pendente]** = em aberto, aguardando decisão/confirmação.

## 1. Consolidação pendente: quase tudo vive só em PR aberto, não na `main`

- [Pendente] A `main` ainda é a fundação antiga: `CANON.md` (governança), `lore/` com
  `civ-casa-vespera-vampiros.md` e `civ-confederacao-das-alcateias.md` ativos, sem registro DEC
  (busca por `DEC-001`/`registro-central` na `main`: 0 resultados).
- [Pendente] O registro `docs/registro-central-de-decisoes.md` (DEC-001 a DEC-027) e a
  `docs/biblia-do-universo-v0.7.md` existem só nas branches dos PRs **#3** e **#7** (este em draft),
  ambos abertos sem merge. Idem `lore/civilizacoes/civ-orcs.md` e `civ-eterianos.md`.
- [Pendente] PRs abertos além dos já conhecidos: **#3** (consolidação v0.7/DEC), **#6**
  (Asterian/Solária/origens) e **#8** (barreira) também seguem sem merge. Sem esses merges, a
  `main` contradiz o desenho atual (vampiros/lobisomens ainda ativos nela).

## 2. Itens do conhecimento que faltam ou estão incompletos

### Predisposições, moralidade e contrapontos dos povos
- [Decisão conjunta Ricardo+Paulo] Falta registrar a formulação completa de 2026-12-14: povos têm
  **predisposições naturais e identidade forte facilmente reconhecível, sem determinar a moralidade
  de todos os indivíduos**; **orcs não são essencialmente maus** (cada um pode ser bom ou mau),
  logo **pode haver escolha de lados no Capítulo 2** do RPG. O que existe nas branches (#6/#7) é só
  "moralidade individual / transformação não implica corrupção moral" — sem predisposições, sem a
  frase sobre os orcs e sem a escolha de lados.
- [Decisão conjunta Ricardo+Paulo] Faltam os **contrapontos em camadas** (arquétipo simples +
  contradições): Elfos harmonia/equilíbrio (sombra: intolerância) × Orcs força/competição
  (crueldade ou coragem); Humanos ordem/preservação (sombra: autoritarismo) × Eterianos
  transformação/transcendência (sombra: destruição). Não constam no registro DEC nem na Bíblia v0.7.
- [Pendente] Capítulo 2 do RPG como **Elfos × Orcs** (decisão de Ricardo, 2026-12-13), com as duas
  visões do conflito e **sem revelar a ligação com a barreira**, não está no DEC: o DEC-017 ainda
  trata "alternativas de adaptação do Capítulo II" pós-DEC-001 como proposta em aberto.

### Origem das transformações
- [Decisão conjunta Ricardo+Paulo] A origem por exposição ao éter desestabilizado na exploração
  imperial existe no PR #6 (`mag-transformacoes-etericas.md`) e nas civilizações do PR #7, mas com
  `status: provisorio`. Falta promover/consolidar e registrar os detalhes aprovados: **exploração
  excessiva do éter desequilibrou matéria e vida; povos periféricos, perto da exploração, sofreram
  as mutações — o que explica o antagonismo contra as herdeiras do Império**. Esse enquadramento
  (periferia × herdeiras) não aparece nos arquivos inspecionados.

### Barreira de Solária e dependência etérica
- [Decisão conjunta Ricardo+Paulo] Barreira como **estabilização ambiental** contra exposição
  excessiva ao éter (manutenção exige extração) e **dependência etérica dos Eterianos** (precisam
  de concentrações superiores; podem absorver éter de seres vivos/ambientes) estão no PR **#8**,
  com `status: canonico` no arquivo e aprovação conjunta de 2026-12-14 no corpo do PR — mas o PR
  segue aberto sem merge e **não há ficha DEC correspondente** no registro do PR #7. Falta merge +
  entrada no registro DEC.

### Facção fanática eteriana e o ataque ao festival do deus sol
- [Proposta] O PR **#14** registra a facção como provisória ("propagar a Calamidade; transformação
  como evolução; líder fanático/seita"), aguardando aprovação conjunta — correto como proposta,
  não é cânone.
- [Pendente] **Falta o motivo definido por Ricardo** e há divergência de enquadramento: para
  Ricardo, a facção religiosa fanática **atacou os humanos por considerar blasfêmia a comemoração
  ao deus sol iluminando a noite com lanternas/balões** (ataque que mata os pais dos irmãos; não é
  a motivação genérica de propagar a Calamidade). O arquivo do PR #14 inverte o eixo ("rito em que
  rezam ao sol e por que isso é blasfêmia para os demais eterianos") e não menciona o festival, as
  lanternas nem o ataque. O PR #10 (Convergência Celeste/Vigília da Aurora, lanternas solares)
  registra a tradição, mas não o ataque nem o motivo.

### Natureza do mal
- [Pendente] Falta registrar a pergunta **em aberto** entre Ricardo e Paulo: o mal no universo tem
  natureza **metafísica objetiva** (tipo Morgoth/Sauron contra a ordem da criação) ou decorre
  principalmente de **escolhas, ações e conflitos entre povos**? Sem negar a existência do mal.
  Atenção: o DEC-009 (branch do PR #7) já afirma como `canonico` a "ausência de bem×mal absoluto",
  o que pode fechar por antecipação uma questão que os dois mantêm aberta — precisa de reconciliação
  explícita no registro.

### Boss élfica do Capítulo 1
- [Pendente] **Kaelith ou Sylvaris** está corretamente em aberto no DEC-024, mas só na branch do
  PR #7 (não na `main`). Falta consolidar; o protótipo usa Kaelith como nome provisório.

### Nomes: Asterian, Solária, Velária e a marca
- [Proposta] **Asterian** (império/mundo), **Solária** (reino humano) e **Velária** (capital)
  constam no PR #6 com `status: provisorio`, embora o corpo do PR fale em "decisão conjunta de
  14/12"; o DEC-025 mantém nomes definitivos em aberto. Falta fechar o estatuto (promover ou
  manter provisório) de forma consistente entre PR, arquivos e registro DEC.
- [Pendente] A marca **"The Fall of Asterian"** **não foi confirmada por Ricardo**, mas já aparece
  aplicada nos assets do PR #7 (`logo-the-fall-of-asterian.png`, template de cartas) e o DEC-022
  (marca definitiva em aberto) só contrapõe *Guerra das Cinco Coroas* × *Crônicas da Arena*, sem
  mencionar "The Fall of Asterian". Falta registrar que a marca aguarda confirmação dele.

### Desatualização do Capítulo 3 na Bíblia v0.7
- [Pendente] A Bíblia v0.7 (PR #7) ainda resume o arco da irmã na versão antiga (morte dela em
  combate). Falta incorporar a reescrita de 2026-12-15: missão secreta às Terras Etéreas,
  Eterogênese gradual por éter de polaridade inversa, reencontro via comboio de éter e morte dela
  não definindo mais o desfecho (em aberto: causa da descarga, destino do soldado, como Aldric
  descobre, papel dos Esquecidos).

### Aprovações só do Paulo aguardando Ricardo
- [Proposta] PR **#9** (Arte Anímica Asteriana), PR **#10** (Convergência Celeste/Vigília da
  Aurora) e PR **#13** (refinamento visual da Anima Nocturna) estão aprovados/registrados por Paulo,
  com confirmação conjunta de Ricardo pendente — não promover a cânone sem ele. Idem, já mergeados
  na `main` com status provisório: PRs #11 (Eterogênese) e #12 (Noite Etérica/Anima Nocturna).

## 3. Acesso de escrita (sem testar escrita)

- [Pendente] Não foi possível confirmar acesso de escrita de `ricsclf` a
  `hellopaulovitor-arch/asterion-universe` só com leituras: o repo é público (leitura liberada) e a
  busca não retorna permissões do usuário. Confirmar exige o Paulo verificar se `ricsclf` é
  colaborador com escrita e se o repo está selecionado na instalação do GitHub App — nenhuma escrita
  foi tentada nesta inspeção.
