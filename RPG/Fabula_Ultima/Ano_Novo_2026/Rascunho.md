---
tags:
- projeto/rpg
- campanha/fabula-ultima
- status/producao
- tema/especial-ano-novo
- fabula-ultima/ano-novo-2026
sistema: Fabula Ultima
tipo: Episodio
relogio_pavio: 0
relogio_estalo: 0
joias_thanos: 1
---

# 🎆 A Virada Inevitável: Mágica de Artifício
> "São tantas emoções, bicho... mas o equilíbrio do universo é inevitável."

---

## 📜 Backstory (História de Fundo)
Uma vila pacata está se preparando para o maior **Festival de Ano Novo** de sua história. Para impressionar a população, o **Burgomestre** contratou duas grandes atrações para a noite da virada: um grandioso show de fogos — que ele pomposamente chamou de **"mágica de artifício"** — e um show exclusivo do **Roberto Carlos**.

Querendo cortar gastos, o Burgomestre não contratou um técnico de instalação para os fogos mágicos. Durante a montagem no galpão da prefeitura, houve um acidente e **todos os pavios foram acesos de uma vez**. Como a magia impede que os fogos sejam apagados ou movidos, a vila inteira acabou presa lá dentro — e o galpão vai pelos ares exatamente à **meia-noite (atrelado à virada na vida real)**.

O que ninguém sabe é que **Roberto Carlos** é, na verdade, **Thanos, o Titã Louco**, usando a **Joia da Realidade** disfarçada no anel dourado de seu dedo anelar para manter a ilusão. Ele aproveita o desespero da vila para enviar os heróis em busca das outras **cinco joias** — apresentadas sob os nomes simbólicos do Ano Novo — sem jamais revelar suas cores verdadeiras.

---

## 📍 Como Chegar (Gancho da Missão)
- Os aventureiros estão na vila pacata se preparando para o mega show da virada, cada um cuidando dos seus próprios afazeres.
- Algumas horas antes da meia-noite, o silêncio repentino chama a atenção do grupo: a praça está completamente montada (barracas, palco, decoração), mas vazia.
- Seguindo os vestígios, eles encontram toda a população presa dentro do **galpão da prefeitura**, cercada por caixas de fogos com pavios acesos.
- **Roberto Carlos** aparece em seu terno branco impecável e oferece a salvação: um ritual usando as **cinco joias mágicas do Ano Novo** (*Esperança, Transformação, Serenidade, Riqueza e Coragem*), supostamente guardadas em uma caverna próxima.
- **Recompensa Prometida:** Salvar a população da vila e manter todo o show da virada intacto.

---

## 🎭 A Teia do Pandemônio (Grafo de Relações)
```mermaid
graph TD
    BG((Burgomestre))
    G((Grupo de Heróis))
    P[População da Vila]
    F[Fogos Mágicos / Galpão]
    RC((Roberto Carlos / Thanos))
    JR[Joia da Realidade - Vermelha]
    CV[Caverna das Joias]
    S1[Sala 1: Poder & Tempo]
    S2[Sala 2: Espaço & Mente]
    S3[Sala 3: Alma]

    BG -- Economizou Técnico & Acendeu --> F
    F -- Prende & Ameaça --> P
    G -- Tenta Salvar --> P
    RC -- Disfarçado por --> JR
    RC -- Envia em Busca das Joias --> G
    G -- Explora --> CV
    CV --> S1
    CV --> S2
    CV --> S3
    RC -- Quer Reunir Todas para --> EST{O Estalo}
```

---

## 🙎 NPCs & Figuras Importantes
- **Burgomestre:** Bem-intencionado, mas pão-duro. Chamou os fogos de *"mágica de artifício"* e não contratou técnico de instalação para economizar. Já tentou apagar os pavios e sabe que não adianta.
- **Roberto Carlos (Thanos, o Titã Louco):** Um homem de cerca de 70 anos vestindo terno branco impecável, chapéu e um anel dourado com uma pedra vermelha profunda no dedo anelar (**Joia da Realidade**). Demonstra compaixão, conhece o "ritual" que desativa os fogos e só revela os nomes simbólicos das joias (*Esperança, Transformação, Serenidade, Riqueza e Coragem*), nunca suas cores.
- **População da Vila:** Toda reunida no galpão da prefeitura, presa atrás das caixas de fogos.
- **Deive Leonardo (Guardião da Coragem — Sala 3):** Aparece com um holofote dramático e voz serena e emocionante. Fala diretamente no coração dos heróis para explicar que, para obter a **Joia Laranja (Alma)**, cada aventureiro precisa sacrificar aquilo que mais ama.
- **Gatinho Machado:** Mascote frajolinha da vila usando uma gravatinha borboleta dourada. Reaparece na batalha final completamente alheio ao perigo, causando caos aleatório a cada rodada (**Fator Machado — `1d6`**).

---

## ⚙️ Painel do Mestre (Meta Bind)

### ⏳ Relógios da Sessão

**Aceleração do Pavio (Erro/Tentativa):** ( `VIEW[{relogio_pavio}]` / 4 )
```meta-bind
INPUT[slider(minValue(0), maxValue(4)):relogio_pavio]
```

**Relógio do Estalo (Batalha Final):** ( `VIEW[{relogio_estalo}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):relogio_estalo]
```

**Joias em Posse de Thanos:** ( `VIEW[{joias_thanos}]` / 6 )
```meta-bind
INPUT[slider(minValue(0), maxValue(6)):joias_thanos]
```

### ⏱️ Relógio do Mestre *(Horários Reais)*
| Horário Limite | Onde o Grupo Precisa Estar |
| :--- | :--- |
| **22h30** | Saindo da **Sala 1** |
| **23h00** | Saindo da **Sala 3** |
| **23h15** | Entregando *(ou não)* as joias |
| **23h20** | **Porrada (Cena 6)** |

> **Se atrasar:** corte as **Aranhas** e os **Morcegos** da entrada sem dó.

---

## 🕐 Detalhamento dos Relógios, Puzzles & Regras

### 1. Os Fogos Mágicos & O Prazo da Meia-Noite
- **Prazo Real:** A explosão do galpão está **atrelada à meia-noite na vida real**.
- **Mecânica de Interação:** Tentar mover as caixas ou apagar os pavios **falha automaticamente**. Um personagem atento percebe que **os pavios queimam mais rápido** quando são mexidos (pode avançar `relogio_pavio` como alerta visual).
- **Consequência:**
  - Retornar **antes da meia-noite** → População viva (**Cena 4A**).
  - Retornar **após a meia-noite** → Os fogos explodiram e toda a população morreu (**Cena 4B**).

### 2. Sala 1 — O Loop Explosivo (*Transformação* & *Esperança*)
- **Local:** Primeira câmara interna da caverna.
- **Desafio:** Um monstro com ataques explosivos protege as joias **Roxa (Poder)** e **Verde (Tempo)**.
- **Mecânica:** Sempre que o monstro é derrotado, **a sala reseta para o início da batalha** *(dica explícita no 1º reset: as joias voltam intactas e o Guardião repete exatamente a mesma fala/contagem regressiva)*.
- **Solução:** Os heróis devem gastar **1 ação** para contornar o monstro e **1 ação** para pegar as duas joias. Assim que as joias são pegas, o loop é encerrado.

### 3. Sala 2 — As Torres de Hanói (*Serenidade* & *Riqueza*)
- **Local:** Segunda câmara interna da caverna.
- **Desafio:** Não há monstros protegendo as joias **Azul (Espaço)** e **Amarela (Mente)**, mas toda vez que alguém tenta se aproximar, elas ficam mais distantes.
- **Puzzle:** No centro da sala há **três torres** e **três discos** de tamanhos diferentes *(menor em cima, maior embaixo — recomendável manter 3 discos por causa do relógio real; opcional aumentar para elevar a dificuldade)*.
- **Regra:** Mover todos os discos para a última torre sem nunca colocar um disco maior sobre um menor. Se violarem a regra, **as torres resetam para o estado inicial**. Quando concluído, as joias param de fugir.

### 4. Sala 3 — O Preço da Coragem (*Coragem*)
- **Local:** Câmara mais profunda da caverna.
- **Desafio:** **Deive Leonardo** (*"meus lindos e minhas lindas..."*) conduz um momento dramático explicando que, para obter a **Joia Laranja (Alma)**, **cada aventureiro precisa riscar um Vínculo da ficha**.
- **A Graça no Final:** Se o grupo vencer a sessão, **todos os Vínculos sacrificados voltam restaurados** — *o Titã sacrifica os outros, o herói se entrega, e a graça devolve.*

### 5. Orientação das Joias na Mão de Roberto / Thanos
Quando entrega as joias ao Roberto Carlos, ele as engasta em anéis dourados em cada dedo + uma corrente no dorso da mão:
- **Polegar:** Verde (*Esperança* / Tempo)
- **Indicador:** Roxa (*Transformação* / Poder)
- **Médio:** Azul (*Serenidade* / Espaço)
- **Anelar:** Vermelha (Realidade — já estava com ele)
- **Mindinho:** Laranja (*Coragem* / Alma)
- **Dorso da mão (corrente dourada):** Amarela (*Riqueza* / Mente)

### 6. Tabela das 6 Joias (Combate Final)
> **Custo para os Heróis:** ao usar uma joia roubada, o herói **paga 5 PM *e* sofre a consequência** da tabela abaixo.  
> **Limite de Thanos:** máximo de **1 ação de joia + 1 reação de joia por rodada** *(gastar como ação consome 1 turno)*.

| Joia (Ano Novo) | Cor | Verdadeira | Uso de Thanos (1 ação + 1 reação/rodada) | Uso dos Heróis (**5 PM + Consequência**) | Consequência p/ o Herói |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **— (Anel do Roberto)** | Vermelha | **Realidade** | **Reação:** Torna o ataque de um herói inofensivo | **Reação:** Torna o ataque de Thanos inofensivo | Afetado pela ilusão; perde o próximo turno |
| **Transformação** | Roxa | **Poder** | **Ação:** Carrega no início da rodada e dispara depois · `(VIG + VON) + 1` · `RA + 5` em todos os PJs | **Ação:** Ataque devastador (acerto automático) | Perde **15 PV** |
| **Esperança** | Verde | **Tempo** | **Ação/Reação:** Rerrolagem *(sem resetar a rodada)* | **Reação:** Força Thanos a rerrolar um sucesso ou permite rerrolar a falha de um aliado | Sente envelhecer e fica **Fraco** |
| **Serenidade** | Azul | **Espaço** | **Ação:** Ativa voo, tornando-se imune a ataques corpo a corpo | **Ação/Reação:** Liberta aliado de agarrão ou remove aliado alvo de um ataque | Movimentação prejudicada; fica **Lento** |
| **Riqueza** | Amarela | **Mente** | **Reação:** Confunde o atacante (50% de chance de acertar um aliado) | **Ação:** Deixa Thanos confuso (**Atordoado**) | Conhecimento excessivo; herói fica **Atordoado** |
| **Coragem** | Laranja | **Alma** | **Ação:** Lembra os heróis dos sacrifícios, deixando-os **Abalados** | **Ação:** Lembra Thanos de suas escolhas, deixando-o **Abalado** | Lembra do próprio sacrifício; fica **Abalado** |

### 7. Regras da Batalha Final: A Disputa pelas Joias
- **Relógio do Estalo (6 segmentos — Recarga das Joias):**
  - No **4A/4B**, o primeiro estalo de Roberto (apagar os pavios ou ressuscitar a vila) **descarrega temporariamente as joias**; o Relógio do Estalo representa a **recarga** até o verdadeiro estalo.
  - Avança **+1 segmento por rodada** enquanto Thanos estiver com **todas as 6 joias**.
  - **Acerto crítico do Thanos** ou **erro crítico dos heróis:** pode ser usado para avançar **1 segmento** (ou recuperar uma joia perdida).
  - **Acerto crítico dos heróis** ou **erro crítico do Thanos:** pode ser usado para **roubar uma joia** do Thanos.
- **Disputa / Roubo de Joias (Ação de Objetivo):**
  - **Heróis tentando roubar:** Ação de Objetivo em teste resistido de **【VIG + DES】**. Thanos ganha **+1 a cada 2 joias** que segura *(máximo **+3** com as 6 joias)*. Aliados podem ajudar como reação (consumindo o turno).
  - **Thanos tentando roubar (Batalha B ou após perder joia na Batalha A):** Thanos age ativamente para tomar as joias de volta com as mesmas regras. **A primeira joia que ele sempre tenta roubar é a do Poder (Roxa / Transformação)**, pois ela potencializa o ataque e os testes seguintes.
  - **Ordem de Prioridade de Thanos:** 1. Poder (Roxa) → 2. Espaço (Azul) → 3. Mente (Amarela) / Realidade (Vermelha) → 4. Tempo (Verde) e Alma (Laranja).
  - **Passar Joia:** Um herói precisa gastar **1 ação** para passar uma joia a outro aliado.
- **O Estalo do Herói (Sacrifício):**
  - Se um herói cair a **0 PV** *(ou já estiver com as **6 joias** e escolher o sacrifício)* e cumprir as **condições de Sacrifício do livro**, ele **realiza o estalo, sem teste**. As joias vêm até a mão dele, o poder das pedras o leva a **0 PV**, o jogador narra o desejo (apagar Thanos, ressuscitar a vila etc.) e o personagem **morre** *(morte **definitiva** — avise a mesa e deixe a escolha com o jogador, sem pressionar)*.
  - **Nota de Mesa:** Quando alguém escolher o Sacrifício, **pare tudo** — abaixe a música, pause o Machado e deixe o jogador ter o microfone inteiro para sua cena final.
- **Condições de Vitória e Derrota:**
  - **Derrota (Relógio em 6/6):** Thanos faz o estalo; metade dos seres vivos vira pó. Ele usa imediatamente um **Ponto de Ultima** para fugir usando a **Joia do Espaço**, levando todas as joias e dizendo que finalmente verá o sol nascer sobre um universo agradecido.
  - **Vitória por Combate:** Se matarem Thanos, vencem — mas **se a vila tiver morrido**, um sacrifício ainda é necessário para usar as joias e ressuscitar todos. Se a população estiver **apenas presa**, apenas a **Realidade** ou o **Espaço** são usadas (sem sacrifício).
  - **Vitória por Estalo:** Se Thanos for desfeito num estalo, ele desaparece em um **enorme show de fogos de artifício** sobre a vila.

### 8. Fator Machado: Caos Felino da Virada (Batalha Final — `1d6` por Rodada)
No início de cada rodada da **Cena 6**, o **Gatinho Machado** passeia pela praça completamente indiferente ao Titã Louco (role **`1d6`**):
- **1:** Se assusta com o brilho das joias e sobe nos ombros de um herói aleatório, tampando a visão (**-2** no próximo teste desse personagem).
- **2:** Esbarra no cabo da caixa de som do DJ Robson, disparando uma microfonia que deixa um alvo aleatório (herói ou Thanos) **Abalado**.
- **3:** Derruba um pote de salpicão/lentilha da Dona Cida nos pés de um herói aleatório (recupera **15 PV** ou **15 PM**).
- **4:** Tenta dar uma patada no brilho das joias na mão de Thanos, distraindo o vilão (próximo teste para roubar uma joia dele ganha **+2**).
- **5:** Rola de barriguinha pra cima no meio da praça exigindo carinho (o herói mais próximo que ceder 1 segundo recupera **10 PV e 10 PM**).
- **6:** Pula direto no rosto de **Thanos**, bufando e arranhando! O Titã fica **Vulnerável** até o fim da rodada e os heróis ganham **+2** para roubar uma joia dele nesta rodada.

---

## 📄 Roteiro de Cenas

### Cena 1 — Preparações para o Festival *(10 minutos)*
- **Inimigos:** Nenhum (cena introdutória e social para criar vínculo com a vila).
- Os aventureiros curtem os preparativos e interagem rapidamente com **Dona Cida** *(salpicão/lentilha grátis e simpatias)*, **Seu Geraldo & Bia** *(a netinha ansiosa pelos fogos e pelo autógrafo)*, **DJ Robson** *(teste de som e pão de alho)* e **Lili & Gatinho Machado** *(gravatinha dourada e carinho)* — assim, a **Cena 4B** realmente dói se o grupo atrasar.
- Algumas horas antes da virada, percebem um silêncio estranho. Na praça, tudo está montado (barracas, palco, decoração), mas ninguém apareceu.

### Cena 2 — O Galpão da Prefeitura
- **Inimigos:** Nenhum (cena de descoberta e gancho).
- No galpão da prefeitura, encontram toda a população presa entre caixas de fogos de artifício com pavios acesos.
- Tentar mover ou apagar os fogos falha e acelera os pavios (`relogio_pavio`).
- O Burgomestre explica que economizou no técnico e que tudo vai explodir à **meia-noite real**.
- Surge **Roberto Carlos** (terno branco, chapéu e anel dourado com pedra vermelha). Ele afirma conhecer um ritual que exige as cinco joias do Ano Novo (*Esperança, Transformação, Serenidade, Riqueza e Coragem*), encontradas em uma caverna próxima.
- **Pistas Sutis (antes da escolha final):** O **Gatinho Machado** bufa e arrepia o pelo quando Roberto chega perto; o anel vermelho dá uma piscada/"falha" por um segundo; ou Roberto deixa escapar a palavra *"inevitável"* cedo demais.

### Cena 3 — A Caverna das Joias
- **Entrada:**
  - **Inimigos:** Criaturas comuns (ex.: **Aranhas** e **Morcegos**) protegendo a entrada.
- **Sala 1 — Esperança (Tempo / Verde) & Transformação (Poder / Roxa):**
  - Monstro com ataques explosivos + loop que reseta a sala ao ser derrotado.
  - Solução: 1 ação para contornar + 1 ação para pegar as joias.
- **Sala 2 — Riqueza (Mente / Amarela) & Serenidade (Espaço / Azul):**
  - Sem monstros. Joias se afastam ao tentar pegá-las.
  - Puzzle das **Torres de Hanói** (3 torres, 3 discos). Regra violada reseta as torres.
- **Sala 3 — Coragem (Alma / Laranja):**
  - **Deive Leonardo** recebe o grupo chamando todos de *"meus lindos e minhas lindas"* e explica, em tom dramático e emocionante, que cada aventureiro precisa **riscar um Vínculo da ficha** para liberar a joia *(ele volta restaurado se vencerem)*.

### Cena 4A — Retorno à Vila: População Viva *(antes da meia-noite)*
- Roberto espera pelo grupo e pede as joias para realizar o ritual.
- **Se entregarem:** Ele engasta as joias nos anéis e na corrente dourada, dá um estalo que apaga os pavios e remove as caixas. **Esse estalo descarrega temporariamente as joias** *(explicando por que o estalo do universo exige a recarga de 6 segmentos)*. Todas brilham, mas a **vermelha brilha mais intensamente** (teste de **【AST + VON】** para perceber). → **Ir para Cena 5A**.
- **Se não entregarem:** → **Ir para Cena 5B**.

### Cena 4B — Retorno à Vila: População Morta *(após a meia-noite)*
- Os fogos explodiram e toda a população morreu. Roberto está com a roupa suja de fuligem e chorando.
- Ele diz conhecer outro ritual com as joias capaz de trazer todos de volta.
- **Se entregarem:** Engasta as joias na mesma orientação, dá um estalo e todos voltam à vida *(descarregando temporariamente as joias)*. → **Ir para Cena 5A**.
- **Se não entregarem:** As mortes permanecem reais e definitivas. → **Ir para Cena 5B**.

### Cena 5A — Revelação A *(Grupo Entregou as Joias)*
- A população sai para abraçar os amigos.
- **Música:** **"Emoções"** — Roberto Carlos começa a cantar falando sobre viver aquele momento lindo, emoções, amor, equilíbrio e sacrifício — encerrando dizendo que **"é inevitável"**.
- A joia vermelha brilha, a ilusão se desfaz e surge **Thanos, o Titã Louco**.
- Ele agradece aos heróis por ajudá-lo a salvar o universo e inicia o combate **com as 6 joias** para realizar o estalo. → **Ir para Cena 6**.

### Cena 5B — Revelação B *(Grupo Não Entregou as Joias)*
- A população continua presa ou morta.
- **Música:** **"Detalhes"** — em tom irônico e ameaçador, Roberto canta que *"não adianta nem tentar"* resistir ou esquecer, parabeniza a perspicácia do grupo, mas conclui que, ainda assim, **ele é inevitável**.
- A joia vermelha brilha e ele revela ser **Thanos, o Titã Louco**.
- O combate começa com **Thanos portando apenas a Joia da Realidade (vermelha)** e os **heróis com as outras 5** — e seu primeiro alvo é sempre a **Joia do Poder (roxa)**. **Atenção:** se o povo ainda estiver preso, **o galpão explode à meia-noite no meio da luta!** → **Ir para Cena 6**.

### Cena 6 — A Batalha Final
- **Inimigos:** **1 Thanos, o Titã Louco** *(Vilão/Campeão escalado para o grupo)*.
- **Objetivo (Revelação A):** Evitar o estalo (Relógio de 6 segmentos) e roubar/derrotar Thanos.
- **Objetivo (Revelação B):** Impedir que Thanos roube as outras 5 joias (começando pela **Joia do Poder**).
- Aplicam-se todas as regras da tabela das joias, disputas em **【VIG + DES】**, custo **5 PM + consequência**, e opções de sacrifício.
- **Ameaça/Caos Ambiental (*Fator Machado*):** No início de cada rodada, role **`1d6`** na tabela do **Gatinho Machado**.

### Cena 7 — Encerramento
- Resolução conforme o desfecho do combate (show de fogos com a desintegração de Thanos no estalo, destino da vila salva/ressuscitada/perdida, restauração dos Vínculos sacrificados na Sala 3 em caso de vitória, ou fuga de Thanos com Ponto de Ultima ao som de **"Além do Horizonte"** para ver o sol nascer sobre um universo agradecido).

---

## 🧌 Adversários & Banco de Dados (Dataview)

```dataview
TABLE nivel, fraqueza, hp_max
FROM #monstro AND #fabula-ultima/ano-novo-2026
SORT nivel DESC
```

- **Aranhas & Morcegos da Caverna** (Soldados — Cena 3 Entrada)
- **Guardião Explosivo do Loop** (Elite — Cena 3 Sala 1: reseta até pegarem as joias)
- **Thanos, o Titã Louco** (Campeão / Vilão — Cena 6: 1 chefe solo, portando 1 ou 6 joias)

---

## 🖼️ Galeria & Assets da Sessão

### 🗺️ Cenários & Mapa
| Cena / Local | Visualização |
| :--- | :--- |
| **Praça do Festival (Vila Pacata)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/vila.jpeg\|400]] |
| **Mapa da Caverna das Joias** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/cave.jpeg\|400]] |
| **Thanos virando Fogos de Artifício (Encerramento)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/fireworks.jpeg\|400]] |

### 🎆 NPCs Principais
| Personagem | Sprite |
| :--- | :--- |
| **Burgomestre Osvaldo** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/burgomestre.png\|250]] |
| **Roberto Carlos (1 Joia — Realidade)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/Roberto_1_joia.png\|250]] |
| **Roberto Carlos (Todas as Joias)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/Roberto_5_joias.png\|250]] |
| **Deive Leonardo (Sala 3 — Coragem)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/deive.jpeg\|250]] |
| **Dona Cida do Salpicão** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/cida.png\|250]] |
| **Seu Geraldo & Bia** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/geraldo.png\|250]] |
| **Robson (DJ & Churrasqueiro)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/robson.png\|250]] |
| **Lili (Decoradora)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/lilian.jpeg\|250]] |
| **Gatinho Machado** | ![[RPG/Fabula_Ultima/Natal_2026/Assets/Machado.jpeg\|250]] |

### ⚔️ Adversários & Chefes
| Inimigo | Sprite |
| :--- | :--- |
| **Aranha da Caverna** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/spider.jpeg\|250]] |
| **Morcego da Caverna** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/bat.jpeg\|250]] |
| **Guardião Explosivo (Sala 1)** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/guardian.jpeg\|280]] |
| **Thanos, o Titã Louco** | ![[RPG/Fabula_Ultima/Ano_Novo_2026/assets/thanos.png\|280]] |
