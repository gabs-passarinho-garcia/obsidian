---
tags:
- projeto/rpg
- campanha/fabula-ultima
- status/producao
- tema/realismo-poetico
- fabula-ultima/episodio-praia
sistema: Fabula Ultima
tipo: Episodio
relogio_praia: 0
relogio_piratas: 0
relogio_caverna: 0
relogio_leviata: 0
---
---
tags:
- projeto/rpg
- campanha/fabula-ultima
- status/producao
- tema/realismo-poetico
- fabula-ultima/episodio-praia
sistema: Fabula Ultima
tipo: Episodio
relogio_praia: 0
relogio_piratas: 0
relogio_caverna: 0
relogio_leviata: 0
---

# 🏖️ Sol, Sal e Ossos: A Rota para Skye
> "Ainda que eu tome as asas da alvorada, e habite nas extremidades do mar, até ali a tua mão me guiará." — Salmos 139:9-10

![[fey_coastal_beach_town_pixel_art_v1.jpeg]]
![[cursed_sea_cave_kraken_pixel_art_v2.jpeg]]
---

## 📜 Backstory (História de Fundo)
Após a poeira e o sangue da batalha na Pondsmânia assentarem, Thomas Young sabe que cada hora perdida permite que a ambição de Isabela Stuart e as engrenagens profanas de Robert Hooke avancem sobre a Criação. O próximo passo da jornada exige atravessar as águas geladas rumo ao norte, até a **Ilha de Skye**. Ir por terra levaria semanas infestadas de patrulhas; pelo mar, o caminho é direto.

Para poupar o grupo dos bloqueios terrestres, Young abre uma passagem secreta nas raízes úmidas de Pondsmânia — uma trilha feérica que dobra o espaço e desemboca diretamente na costa mais próxima. Contudo, a magia das fadas tem um senso de humor peculiar: em vez de um porto sombrio e melancólico, o grupo emerge sob o sol escaldante de **Costa Dourada**, uma cidade litorânea vibrante onde o verão parece eterno, a maresia lava o cheiro de ozônio e sangue, e até os piratas mais excêntricos tiram folga de sunga e biquíni. Mas nem mesmo o paraíso escapa da sombra: do outro lado da enseada, uma caverna marinha guarda um tesouro amaldiçoado — e o único passaporte do grupo para o norte.

---

## 📍 Como Chegar
- **A Travessia de Pondsmânia:** O grupo caminha por um túnel de raízes bioluminescentes e musgo salgado guiado pelas instruções de Thomas Young. O ar frio da caverna vai ficando gradualmente quente, úmido e carregado com o cheiro de sal, protetor solar e carne na brasa.
- **O Choque Sensorial:** Ao cruzar a cortina de samambaias no fim do túnel, a luz do sol bate como uma martelada nos olhos acostumados à penumbra. A areia branca queima as solas das botas e o som das ondas quebra o silêncio da guerra.

---

## 🎭 A Teia da Conspiração (Grafo de Relações)
```mermaid
graph TD
    TY((Thomas Young))
    POND[Atalho da Pondsmânia]
    PRAIA((Costa Dourada))
    HERO((O Grupo))
    BAR[Barista do Quiosque]
    PCP((Piratas do Chapéu de Palha))
    CAV[Caverna da Maré Negra]
    SKYE((Ilha de Skye))

    TY -- Indica rota segura pelo --> POND
    POND -- Desemboca na --> PRAIA
    HERO -- Descansa e interage na --> PRAIA
    BAR -- Cobra conta de comida dos --> PCP
    PCP -- Único navio rumo à --> SKYE
    PCP -- Exigem favor na --> CAV
    CAV -- Esconde tesouro guardado pelo --> LEV{Leviatã & Esqueletos}
```

---

## 🙎 NPCs & Sobreviventes
- **Capitã Lúcia "Chapéu de Palha" (Pirata Elástica):** Uma jovem de sorriso largo e inconsequente, usando camisa vermelha aberta de praia, bermuda de banho, chinelos e um chapéu de palha surrado preso no pescoço por um barbante. Após comer uma fruta feérica estranha na infância, seu corpo ganhou propriedades de borracha — esticando membros para alcançar o que quer —, mas o mar a rejeita: **ela não sabe nadar e afunda igual a uma pedra** se cair na água. Está empanturrada após devorar 50 espetinhos de carne no quiosque sem ter um zenit para pagar.
- **Tripulação do Chapéu de Palha:** Um bando caótico e leal de marujos em trajes de banho floridos, espalhados pela areia passando óleo bronzeador, jogando baralho e vigiando a capitã para ela não entrar no mar por impulso.
- **Beto, o Barista do Quiosque "Oásis Salgado":** Um sujeito troncudo de avental manchado de limão e gordura de churrasco, com olhar de quem cobra até pelo ar que os turistas respiram. Confiscou o leme do navio dos piratas até pagarem a conta astronômica de comida da Capitã Lúcia.
- **Guto & A Galera do Surfe / Vôlei:** Jovens locais bronzeados, despreocupados com as guerras do continente. Vivem pela onda perfeita e pela partida de vôlei na areia quente, servindo como alívio cômico e termômetro da paz que os heróis lutam para proteger.
- **Banhistas & Tripulações Aleatórias:** Turistas reclamando do preço da cadeira de praia e capitães mercantes covardes que se recusam a navegar perto das águas turbulentas de Skye.

---

## ⚙️ Painel do Mestre (Meta Bind)

### ⏳ Relógios da Sessão

**Espírito de Verão (Descanso & Vínculos):** ( `VIEW[{relogio_praia}]` / 4 )
*Nota: Preencha conforme os jogadores aproveitarem as atividades da praia. Ao completar, todos recuperam todos os PV/PM e ganham 1 Ponto de Fábula.*
```meta-bind
INPUT[slider(minValue(0), maxValue(4)):relogio_praia]
```

**Convencimento dos Chapéus de Palha:** ( `VIEW[{relogio_piratas}]` / 4 )
```meta-bind
INPUT[slider(minValue(0), maxValue(4)):relogio_piratas]
```

**Travessia da Caverna da Maré Negra:** ( `VIEW[{relogio_caverna}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):relogio_caverna]
```

**Fúria das Profundezas (Maré & Tentáculos):** ( `VIEW[{relogio_leviata}]` / 4 )
*Nota: Avance este relógio em falhas na caverna ou a cada 2 rodadas contra o Chefe.*
```meta-bind
INPUT[slider(minValue(0), maxValue(4)):relogio_leviata]
```

---

## 🕐 Detalhamento dos Relógios & Regras

### 1. Espírito de Verão & Atividades de Praia (4 segmentos)
O grupo precisa tirar a armadura pesada (literal e figurativamente) antes de partir. Cada atividade realizada rende **+1 segmento** no relógio e um efeito mecânico temporário até o fim da sessão:
- **Pagar por Cadeira e Mesa Superfaturadas (50 zenit):** O guarda-sol torto oferece sombra e um descanso digno. Recupera **15 PM** e garante **+1 em testes de 【AST】** para observar o movimento do porto.
- **Pegar um Bronze:** Teste de 【VON + POD】 (NA 10) para não dormir e virar um camarão. *Sucesso:* +1 em testes sociais na praia. *Falha:* Estado **Atordoado** ou **Lento** narrativo pela insolação até beber algo gelado.
- **Jogar Vôlei de Praia:** Desafio em dupla/trio usando 【DES + POD】 ou 【DES + AST】 (NA 11). *Sucesso:* Ganha o respeito dos locais e **+2 de bônus** para convencer os piratas (a Capitã Lúcia inclusive tenta entrar na partida esticando o braço para cortar a bola).
- **Andar de Banana Boat:** Teste em grupo de 【DES + VON】 (NA 11) para não cair na curva fechada do barco puxado por um elemental d'água. *Gancho Especial:* A Capitã Lúcia pula escondida na ponta do bote e cai na água na curva, afundando feito uma bigorna! Resgatá-la antes que fique sem ar rende **+2 segmentos automáticos** no relógio dos piratas.
- **Surfar:** Teste individual de 【DES + AST】 (NA 12) para pegar o tubo perfeito. *Sucesso:* Deixa a Capitã Lúcia morrendo de inveja na areia (+1 segmento automático no relógio dos piratas).
- **Beber no Quiosque (Caipirinha, Água de Coco ou Cervejinha):**
  - *Água de Coco:* Cura status negativos e restaura 10 PV.
  - *Cervejinha Gelada:* +1 em testes de 【VON】 contra medo, -1 em 【AST】.
  - *Caipirinha Caprichada do Beto:* +2 em testes sociais, mas exige teste de 【POD + VON】 (NA 10) para não ficar alegre demais.

### 2. Convencimento dos Chapéus de Palha (4 segmentos)
- **Objetivo:** Fazer a Capitã Lúcia aceitar levar o grupo até a Ilha de Skye.
- **Modificadores Sociais:**
  - Resgatar a Capitã Lúcia do mar no Banana Boat: **+2 segmentos**.
  - Pagar uma rodada de espetinhos de carne/drinks no quiosque: **+1 segmento**.
  - Impressionar no vôlei ou no surfe: **+1 segmento**.
  - Agir de forma arrogante, militarista ou tentar dar ordens à capitã: **-1 segmento**.
- **Resolução:** Mesmo convencida, Lúcia aponta para o quiosque de boca cheia: *"A gente não leva passageiros! E mesmo se quisesse, aquele cara pegou nosso leme porque eu comi carne demais. Mas tem um baú brilhante na Caverna do outro lado da praia. Peguem o ouro de lá pra pagar a conta e eu levo vocês até Skye!"*

### 3. Travessia da Caverna da Maré Negra (6 segmentos)
- **Objetivo:** Navegar pelos túneis inundados até a câmara do tesouro sem se perder na escuridão.
- **Testes (Cena de Risco):**
  - 【AST + AST】 para ler as correntes de ar e evitar becos sem saída cheios de gás pantanoso.
  - 【DES + AST】 para desarmar ou saltar armadilhas naturais (gêiseres de vapor fervente e cracas cortantes).
  - 【VON + VON】 para resistir às **Tentações** (miragens de vidas pacíficas e moedas sussurrantes que prometem poder fácil sem precisar enfrentar Isabela).
- **Consequências:** Cada falha avança o relógio *Fúria das Profundezas* ou engatilha emboscadas de **Caranguejos Gigantes** e **Kobolds Saqueadores**.

### 4. Combate Final: Piratas Esqueletos & O Leviatã Cefalópode
- **Economia de Ações:** O **Polvo/Lula Gigante** deve ser balanceado como **Campeão 2** (2 turnos por rodada), acompanhado de **2 a 3 Piratas Esqueletos (Soldados)**.
- **Dinâmica da Arena:** A câmara é parcialmente inundada. Sempre que o relógio *Fúria das Profundezas* encher, uma onda colossal varre o salão (todos fazem teste de 【POD + DES】 NA 11 ou sofrem dano de água e ficam **Caídos/Lentos**).

---

## 🗺️ Fluxo de Cenas (Árvore da Aventura)
```mermaid
graph TD
    C1[Cena 1: O Conselho de Young] --> C2[Cena 2: Sol & Areia em Costa Dourada]
    
    C2 -- "Explorar o Porto" --> C3[Cena 3: Os Piratas do Chapéu de Palha]
    
    C3 -- "Aceitar o Acordo" --> C4[Cena 4: A Caverna da Maré Negra]
    
    C4 -- "Armadilhas, Kobolds e Tentações" --> C5[Cena 5: O Tesouro e o Abismo]

    C5 -- "Vitória & Tesouro Recuperado" --> C6A[Cena 6a: Velas ao Norte]
    C5 -- "Fuga sem o Tesouro" --> C6B[Cena 6b: Dívida de Sangue e Sal]
```

---

## 📄 Roteiro de Cenas

- **Cena 1 (O Conselho de Young):**
  - Ainda na Pondsmânia, Thomas Young traça rotas em um mapa estelar manchado de chá. Ele afirma que a única chance de interceptar os planos de Isabela na **Ilha de Skye** é pelo mar, usando um atalho feérico oculto nas raízes da floresta subterrânea que leva direto à costa.

- **Cena 2 (Sol & Areia em Costa Dourada):**
  - O grupo emerge do túnel feérico direto numa praia lotada. O calor é real, o suor escorre na nuca e o mar azul-turquesa brilha sob o sol.
  - Banhistas espalham toalhas, surfistas cortam as ondas e o quiosque de Beto toca uma música animada enquanto cobra preços absurdos.
  - **Liberdade de Roleplay:** Deixe os jogadores escolherem livremente entre as 6 atividades (cadeira superfaturada, bronze, vôlei, banana boat, surfe, bebidas no quiosque) para preencher o relógio *Espírito de Verão*.

- **Cena 3 (O Porto & Os Chapéus de Palha):**
  - No píer de madeira rangente, outras tripulações recusam imediatamente viajar para o norte (*"As águas de Skye estão amaldiçoadas, maluco!"*).
  - A única embarcação indo nessa direção é o navio dos **Piratas do Chapéu de Palha**, mas a tripulação está toda na areia de sunga e biquíni. A Capitã Lúcia estica o braço lá da toalha para roubar um espetinho do prato do colega enquanto negocia com o grupo.
  - Gerenciar o diálogo/desafios com o relógio *Convencimento dos Chapéus de Palha*. Lúcia propõe o acordo: recuperar o tesouro da caverna do outro lado da praia para quitar a dívida de comida com o Barista Beto.

- **Cena 4 (A Caverna da Maré Negra):**
  - A transição tonal acontece aqui: o sol fica para trás e a boca da caverna engole o grupo em umidade fria, cheiro de algas podres e pedra escorregadia.
  - Usar o relógio *Travessia da Caverna* (6 segmentos). Intercalar becos sem saída com navios naufragados, armadilhas de cracas/vapor, **Tentações** (ouro amaldiçoado que tenta corromper os Ideais dos heróis) e combates rápidos contra **Caranguejos Blindados** e **Kobolds** ladrões de brilho.

- **Cena 5 (O Tesouro e o Abismo):**
  - O salão final guarda um baú cravado de corais sobre um altar de pedra submerso. Ao tocá-lo, ossos estalam na água escura: **Piratas Esqueletos** erguem sabres enferrujados enquanto tentáculos colossais emergem do poço central — um **Polvo/Lula Gigante** despertado pelo barulho.
  - Batalha climática usando a mecânica da maré e dos tentáculos agarrando personagens.

- **Cena 6a (Vitória — Velas ao Norte):**
  - Com o monstro derrotado e o baú em mãos, o grupo retorna ao pôr do sol. Lúcia joga um saco de moedas no balcão de Beto (e ainda estica o braço para pegar mais dois espetinhos de despedida), recupera o leme e coloca o chapéu de palha na cabeça. O grupo embarca rumo à Ilha de Skye enquanto a brisa noturna esfria o rosto.

- **Cena 6b (Derrota / Fuga — Dívida de Sangue e Sal):**
  - Se fugirem sem o ouro, Lúcia dá uma gargalhada, estica os braços até o telhado do quiosque para roubar o próprio leme na calada da noite e zarpa com o grupo — mas agora eles carregam uma dívida de honra com os piratas e têm o Barista Beto furioso no encalço.

---

## 🧌 Adversários & Banco de Dados (Dataview)

```dataview
TABLE nivel, fraqueza, hp_max
FROM #inimigo AND #fabula-ultima/episodio-praia
SORT nivel DESC
```

- **Leviatã Cefalópode — Polvo/Lula Gigante** (Monstro / Chefe - Campeão 2)
- **Piratas Esqueletos** (Morto-vivo / Soldado)
- **Caranguejo de Coral Blindado** (Fera / Soldado)
- **Kobold Saqueador da Maré** (Humanoide / Capanga)