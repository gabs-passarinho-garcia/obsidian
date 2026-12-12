---
tags:
- projeto/rpg
- campanha/fabula-ultima
- status/producao
- tema/especial-natal
- fabula-ultima/operacao-caipirinha-polar
sistema: Fabula Ultima
tipo: Episodio
relogio_diplomacia: 0
relogio_falha_sindicato: 0
relogio_correntes: 0
relogio_coracao_grinch: 0
---

# 🎅 Operação Caipirinha Polar: O Sequestro do Natal
> "Na dúvida entre o carvão e o espetinho, que a graça do Natal — e um bom sachê — prevaleçam sobre o caos."

---

## 📜 Backstory (História de Fundo)
A 48 horas do Natal, a Mamãe Noel está gerenciando sua filial tropical no **Acre** — um resort completo com restaurante, parque aquático, bosque e equipe de duendes. Preocupada com a maratona de trabalho do marido no Polo Norte, ela decide enviar um kit de sobrevivência brasileiro: espetinhos no ponto e caipirinha trincando.

O que ninguém no Acre sabe é que, horas antes, o gatinho frajolinha **Machado** resolveu tirar uma soneca em cima do teclado do computador central do Papai Noel. O peso das patinhas digitou o comando que rompeu o **Selo Proibido Natalino**, libertando o **Grinch** — o espírito maligno do Natal — de sua prisão na **Dimensão das Crianças Travessas**.

O Grinch capturou o Papai Noel, acorrentou-o na dimensão sombria sob vigia de um Golem de Carvão, trancou o escritório com um feitiço ligado às três relíquias natalinas e mergulhou a fábrica no pandemônio: monstros à solta, armadilhas, abismos e uma greve geral do sindicato dos duendes.

---

## 📍 Como Chegar (Gancho da Missão)
- Os personagens estão hospedados ou de passagem pelo **Hotel da Mamãe Noel no Acre**.
- Na recepção, após fazerem carinho na barriguinha do gatinho **Machado**, a Mamãe Noel pede um favor urgente e revela um portal mágico escondido atrás de uma cortina que leva direto aos portões da Fábrica no Polo Norte.
- **Recompensa Prometida:** 1 presente especial para cada herói e **2 anos de imunidade garantida** na Lista das Crianças Travessas.

---

## 🎭 A Teia do Pandemônio (Grafo de Relações)
```mermaid
graph TD
    MN((Mamãe Noel))
    G((Grupo de Heróis))
    C[Coolers: Caipirinha & Espetinhos]
    GM((Gato Machado))
    PC[Computador Central / Selo]
    GR{O Grinch}
    PN((Papai Noel))
    DCT[Dimensão das Crianças Travessas]
    R1[Nariz de Rudolph]
    R2[Gorro do Noel]
    R3[Cenoura do Snowman]

    MN -- Entrega & Abre Portal --> C
    MN -- Envia em Missão --> G
    G -- Precisa Proteger --> C
    G -- Gentileza de Menina Jovem --> GR
    GM -- Dormiu no Teclado --> PC
    PC -- Rompeu Selo & Libertou --> GR
    GR -- Sequestrou & Acorrentou --> PN
    PN -- Preso na --> DCT
    GR -- Selou Escritório com --> R1
    GR -- Selou Escritório com --> R2
    GR -- Selou Escritório com --> R3
```

---

## 🙎 NPCs & Figuras Importantes
- **Mamãe Noel:** Anfitriã simpática do hotel no Acre. Entrega os dois coolers (um térmico quente para os espetinhos, outro gelado para a caipirinha) e abre o portal.
- **Gatinho Machado:** Frajolinha extremamente fofo. Aparece de barriguinha pra cima no Acre, mas acaba atravessando o portal atrás do grupo e reaparece no escritório na batalha final causando caos aleatório a cada rodada.
- **Sindicato dos Duendes:** Reunidos em greve geral no refeitório. Guardam o **Gorro do Papai Noel** e se recusam a trabalhar sem direitos básicos.
- **Papai Noel:** Acorrentado na Dimensão das Crianças Travessas. Se receber os espetinhos e a caipirinha intactos e na temperatura certa, recupera suas forças imediatamente e concede **+2 em todos os testes dos heróis** contra o Grinch.
- **O Grinch:** Espírito maligno do Natal. Quer sabotar a produção a 48h da entrega dos presentes e instaurar **100 anos sem Natal**. **Fraqueza Secreta:** Se houver uma menina jovem (perto da infância) no grupo e ela o tratar com gentileza, seu coração cresce e ele desiste de destruir o Natal.

---

## ⚙️ Painel do Mestre (Meta Bind)

### ⏳ Relógios da Sessão

**Diplomacia com o Sindicato (Sucesso):** ( `VIEW[{relogio_diplomacia}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):relogio_diplomacia]
```

**Impaciência do Sindicato (Falha):** ( `VIEW[{relogio_falha_sindicato}]` / 4 )
```meta-bind
INPUT[slider(minValue(0), maxValue(4)):relogio_falha_sindicato]
```

**Quebrar Correntes do Noel:** ( `VIEW[{relogio_correntes}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):relogio_correntes]
```

**Coração do Grinch (Gentileza):** ( `VIEW[{relogio_coracao_grinch}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):relogio_coracao_grinch]
```

---

## 🕐 Detalhamento dos Relógios, Puzzles & Regras

### 1. Greve Geral dos Duendes (6 Sucessos vs. 4 Falhas)
- **Local:** Refeitório da Fábrica (onde está o **Gorro do Papai Noel**).
- **Pauta de Reivindicações:**
  1. Almoço grátis na fábrica
  2. Fim da escala 7x0 sem redução salarial
  3. Férias remuneradas
  4. Plano de saúde
  5. Colônia de férias
- **Mecânica de Disputa:**
  - **Sucesso em teste social:** Avança **1 segmento** no relógio de *Diplomacia*.
  - **Falha:** Avança **1 segmento** no relógio de *Impaciência*.
  - **Falha Crítica:** Avança **2 segmentos** no relógio de *Impaciência*.
- **Desfechos:**
  - **Vitória Diplomática (6 Sucessos):** Os duendes entregam o gorro, encerram a greve satisfeitos e voltam ao trabalho, **não interferindo** na batalha final.
  - **Fracasso Diplomático (4 Falhas):** Os duendes entregam o gorro de má vontade, mas vão **atrapalhar ativamente** o grupo na batalha final (*Sabotagem Sindical*).
  - **Tomar à Força:** O grupo enfrenta **Enxames de Duendes Sindicalistas** (1 enxame a menos que o número de heróis). Se vencerem, pegam o gorro, mas os duendes sobreviventes também ativam a *Sabotagem Sindical* na batalha final.

### 2. O Abismo dos Estábulos (Puzzle de Fibonacci)
- **Local:** Entre o salão principal e os estábulos (onde está o **Nariz de Rudolph**).
- **Desafio:** Um abismo profundo atravessado por fileiras de plataformas de gelo flutuantes.
- **Solução:** A cada fileira, a plataforma segura é a que ocupa a posição do próximo número da **Sequência de Fibonacci** (`1, 1, 2, 3, 5, 8, 13...`).
- **Consequência de Erro:** Ao pisar na plataforma errada, o gelo desaparece instantaneamente; o personagem despenca, é teleportado de volta à borda inicial do abismo e perde **10 PV**. Basta que **um único personagem** chegue ao outro lado para recuperar o nariz.

### 3. Os Coolers (Caipirinha & Espetinhos)
- O grupo carrega **2 coolers** desde o Acre.
- **Condição de Bônus:** Se nenhum jogador consumir os itens e ambos chegarem à Dimensão das Crianças Travessas em suas temperaturas ideais (sem sofrerem danos elementais extremos ou serem abandonados), o Noel recupera as forças na hora e garante **+2 em todos os testes dos heróis** na batalha final.

### 4. Libertar o Papai Noel (6 Segmentos)
- Na Dimensão das Crianças Travessas, enquanto lidam com o **Golem de Carvão**, os heróis precisam preencher um relógio de **6 segmentos** (ação **Objetivo**, ND 10 — runas com 【AST + VON】 ou força bruta com 【VIG + DES】) para estilhaçar as correntes mágicas que prendem o Noel.

### 5. Fraqueza do Grinch: O Crescimento do Coração (6 Segmentos)
- **Requisito:** Deve haver uma **menina jovem (perto da infância)** na party, e ela precisa agir com gentileza, empatia ou compaixão genuína em relação ao Grinch durante o confronto final.
- **Mecânica:** Ações de gentileza e testes sociais/empáticos (como 【VON + VON】 ou 【AST + VON】) realizados por ela avançam o relógio de **Coração do Grinch** (6 segmentos).
- **Desfecho (6 Segmentos):** O coração do Grinch cresce subitamente; emocionado e incapaz de manter o ódio, ele **desiste de acabar com o Natal**, encerrando o confronto pacificamente.

### 6. Caos Felino do Machado (Batalha Final — 1d6 por Rodada)
Toda rodada no escritório, o gatinho Machado faz algo imprevisível no meio do combate (role **1d6** no início da rodada):
- **1:** Derruba uma pilha de presentes pesados em cima de um herói aleatório (sofre **Abalado** ou dano leve).
- **2:** Pula na cara de um herói tentando pedir carinho, atrapalhando a visão (**-2** no próximo teste desse personagem).
- **3:** Caminha novamente sobre o teclado do Noel, disparando faíscas aleatórias que atingem todos na sala.
- **4:** Mia fofo e distrai o Grinch por um instante, fazendo-o perder uma ação menor ou o foco.
- **5:** Derruba uma caneca de chocolate quente mágico nos pés de um herói (recupera **15 PV** ou **15 PM**).
- **6:** Pula direto no rosto do Grinch arranhando e bufando, deixando o vilão **Vulnerável** até o fim da rodada!

---

## 📄 Roteiro de Cenas

### Cena 1 — Hotel da Mamãe Noel (Acre)
- **Inimigos:** Nenhum (cena social e introdutória).
- O grupo chega ao hotel temático da Mamãe Noel no Acre (com restaurante, parque aquático, bosque e duendes trabalhando na hospitalidade).
- Na recepção, conhecem a Mamãe Noel e encontram o gatinho **Machado** esparramado de barriguinha pra cima.
- Faltando 48h para o Natal, Mamãe Noel pede ajuda para entregar um agrado ao marido: entrega **dois coolers** (um de caipirinha, outro de espetinhos) e puxa uma cortina revelando um portal direto para o Polo Norte.
- Promete um presente especial para cada um e **2 anos de imunidade** na lista das crianças travessas.

### Cena 2 — Chegada à Fábrica (Salão de Entrada)
- Ao atravessar o portal, o silêncio do lado de fora é absoluto: nenhuma rena, nenhum duende, nenhum som de oficina.
- O portão principal está destrancado. Por dentro, o cenário é de pandemônio: maquinário parado, decoração revirada e brinquedos enlouquecidos vagando.
- **Combate — Inimigos na Cena:**
  - **Batalha Fácil (recomendado):** **1 Soldadinho de Chumbo Bugado a menos que o número de heróis** *(ex.: 4 heróis = **3 Soldadinhos**; 3 heróis = **2 Soldadinhos**)*.
  - **Batalha Normal:** **1 Soldadinho de Chumbo Bugado por herói** *(ex.: 4 heróis = **4 Soldadinhos**)*.
  - *Gatilho:* Na rodada 1, faça um soldadinho usar o *Esbarrão Bugado* em quem carrega um cooler para alertar o grupo sobre proteger os lanches.
- Com o salão limpo, o grupo vê que o caminho até o escritório está devastado e a porta está selada por magia natalina, exigindo **3 artefatos místicos** para abrir.

### Cena 3 — A Busca pelos Três Artefatos
- **1. O Nariz de Rudolph (Estábulos):**
  - **Inimigos:** Nenhum (desafio de travessia).
  - Protegido pelo abismo das plataformas de gelo flutuantes (Puzzle da Sequência de Fibonacci; erro = plataforma some, cai de volta ao início e perde **10 PV**).
- **2. O Gorro do Papai Noel (Refeitório):**
  - **Inimigos:** **0** se resolverem na conversa (**6 Sucessos vs. 4 Falhas**). Se decidirem **"tomar à força"**, enfrentam **1 Enxame de Duendes Sindicalistas a menos que o número de heróis** *(ex.: 4 heróis = **3 Enxames**; 3 heróis = **2 Enxames**; 5 heróis = **4 Enxames**)*.
- **3. A Cenoura do Snowman (Frigorífico Leste):**
  - **Inimigos (Batalha Normal — total igual ao número de heróis):**
    - **4 heróis:** **2 Bonecos de Neve Zangados + 2 Flocos-Cortantes**.
    - **3 heróis:** **2 Bonecos de Neve Zangados + 1 Floco-Cortante**.
    - **5 heróis:** **3 Bonecos de Neve Zangados + 2 Flocos-Cortantes**.
  - *Elemento de Cenário:* Relógio **"Ligar a Caldeira" (4 seções)** — ao completar, os Bonecos perdem a *Absorção de Gelo*.

### Cena 4 — O Escritório & A Verdade
- **Inimigos:** Nenhum (cena de investigação e revelação).
- Com as 3 relíquias reunidas, a tranca mágica se desfaz e a porta do escritório se abre.
- No computador central, as câmeras de segurança mostram a verdade: o gatinho **Machado** deitou em cima do teclado do Noel, ativando o comando que rompeu o selo proibido.
- Uma entidade maligna emergiu do portal, capturou o Papai Noel e o arrastou para dentro da fenda antes de sair pelo escritório.
- Os registros do sistema confirmam que o invasor é o **Espírito Maligno do Natal (O Grinch)** e que o Noel foi aprisionado na **Dimensão das Crianças Travessas**.

### Cena 5 — A Dimensão das Crianças Travessas
- O grupo atravessa o portal para um abismo infinito repleto de ilhas flutuantes, com cheiro forte de carvão e eco constante de choro e resmungos.
- O Papai Noel está acorrentado em uma das ilhas.
- **Combate — Inimigos na Cena:**
  - **1 Golem de Carvão** *(Elite Nvl. 10 — equivale a 2 soldados, age 2 vezes por rodada)* + o **Relógio "Quebrar Correntes" (6 seções, ND 10)**.
- Ao ser libertado, se os coolers de caipirinha e espetinhos estiverem intactos e na temperatura certa, o Noel recupera suas forças na hora.

### Cena 6 — A Batalha Final (Escritório)
- Ao retornarem pelo portal para o escritório, uma figura está sentada de costas na cadeira do Papai Noel. Ela gira a cadeira: é **o Grinch**.
- Ele revela seu plano de sabotar a fábrica a dois dias do Natal para acabar com a data de vez e avança para prender o Noel novamente.
- **Combate — Inimigos na Cena:**
  - **1 Grinch, Espírito Maligno do Natal** *(Campeão Nvl. 10 — escalado para o grupo: **Campeão 4** [240 PV, 4 turnos] para 4 heróis; **Campeão 3** [180 PV, 3 turnos] para 3 heróis; **Campeão 5** [300 PV, 5 turnos] para 5 heróis)*.
  - **Ameaças Ambientais (não contam como criaturas):**
    - *Fator Machado:* O gato está no escritório e causa um efeito aleatório (**1d6**) no início de cada rodada.
    - *Sabotagem Sindical:* Se não convenceram os duendes na Cena 3, um herói aleatório sofre **10 de dano físico** no início de cada rodada (encerrável via relógio *"Dispersar a Greve"*, 4 seções, ND 10).
- **Modificadores & Mecânicas do Confronto:**
  - *Bônus do Churrasco:* **+2 nos testes dos heróis** se entregaram a caipirinha e os espetinhos a tempo.
  - *Fraqueza da Gentileza:* Uma menina jovem (perto da infância) no grupo pode preencher o relógio **Coração do Grinch (6 seções)** sendo gentil com ele.
- **Desfechos:**
  - **Vitória (Combate ou Redenção):** Se derrotarem o Grinch ou completarem os 6 segmentos de gentileza (fazendo seu coração crescer e ele desistir), o Natal está salvo! O Noel entrega os presentes prometidos ao grupo e dá um **sachê especial** para o gatinho Machado.
  - **Derrota:** O Grinch sela o Noel novamente na Dimensão das Crianças Travessas e o mundo mergulha em **100 anos sem Natal**.

---

## 🧌 Adversários & Banco de Dados (Dataview)

```dataview
TABLE nivel, fraqueza, hp_max
FROM #monstro AND #fabula-ultima/operacao-caipirinha-polar
SORT nivel DESC
```

- **Soldadinho de Chumbo Bugado** (Soldado — Cena 2: 3 a 4 unidades)
- **Enxame de Duendes Sindicalistas** (Soldado / Enxame — Cena 3 Refeitório: 3 enxames se tomarem à força)
- **Boneco de Neve Zangado** (Soldado — Cena 3 Frigorífico: 2 unidades)
- **Floco-Cortante** (Soldado — Cena 3 Frigorífico: 2 unidades)
- **Golem de Carvão** (Elite — Cena 5 Dimensão: 1 unidade)
- **O Grinch, Espírito Maligno do Natal** (Campeão — Cena 6 Escritório: 1 chefe solo)

---

## 🖼️ Galeria & Assets da Sessão

### 🗺️ Cenários & Mapa
| Cena / Local | Visualização |
| :--- | :--- |
| **Hotel da Mamãe Noel (Acre)** | ![[Hotel.jpeg\|400]] |
| **Fábrica do Papai Noel** | ![[Factory.jpeg\|400]] |
| **Mapa da Fábrica (Sem Spoilers)** | ![[Map.jpeg\|400]] |
| **Escritório do Papai Noel** | ![[Office.jpeg\|400]] |
| **Dimensão das Crianças Travessas** | ![[mean_child_dimension.jpeg\|400]] |

### 🎅 NPCs Principais
| Personagem | Sprite |
| :--- | :--- |
| **Papai Noel** | ![[Claus.jpeg\|250]] |
| **Mamãe Noel** | ![[tropical_mrs_claus_sprite.png\|250]] |
| **Gatinho Machado** | ![[Machado.jpeg\|250]] |

### ⚔️ Adversários & Chefes
| Inimigo | Sprite |
| :--- | :--- |
| **Soldadinho de Chumbo Bugado** | ![[clockwork_toy_soldier_sprite.png\|250]] |
| **Enxame de Duendes Sindicalistas** | ![[strike.jpeg\|300]] |
| **Boneco de Neve Zangado** | ![[snowman.jpeg\|250]] |
| **Floco-Cortante** | ![[snowflake.jpeg\|250]] |
| **Golem de Carvão** | ![[coal_golem_boss_sprite.png\|280]] |
| **O Grinch, Espírito Maligno do Natal** | ![[Grinch.jpeg\|280]] |