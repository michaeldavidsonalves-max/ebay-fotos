# Arquivo de segurança — anúncios eBay

Cópia de backup de toda planilha de bulk-listing já finalizada (com preço preenchido), guardada aqui
pra caso a conta do eBay seja perdida/banida um dia — as fotos e descrições já ficam hospedadas
neste mesmo repositório (pastas `*-gallery/` e `descriptions/`), então cada arquivo aqui + o resto
do repo = tudo que precisa pra recriar os anúncios do zero em outra conta.

## 📋 Lista master

**[`MASTER-anuncios-ebay.xlsx`](MASTER-anuncios-ebay.xlsx)** (também em [`.csv`](MASTER-anuncios-ebay.csv)): **1 linha por PRODUTO, sem repetidos** (436 produtos únicos, regenerado em 2026-12-09). Traz título, preço, condição, UPC, status no eBay, ItemID, lote de origem, capa, descrição e observações. Para reanunciar, filtre o que quer subir e use a linha pronta na planilha do lote (coluna I). A aba **Excluídos** guarda as cópias repetidas (mesmo produto já ao vivo com outro SKU) e os itens removidos do Star Wars v2. Para regenerar: `gerar_master_dados.py` e depois `gerar_master_planilha.py`.
Situação em 25/11/2026: 267 ao vivo e 141 não confirmados (conferir no Seller Hub). ⚠ Peni Parker aparece 2x ao vivo com o mesmo UPC; conferir e encerrar um.

## Lotes arquivados

| Arquivo | Lote | Linhas | Data |
|---|---|---|---|
| [`turma-do-chaves-2026-09-27.xlsx`](turma-do-chaves-2026-09-27.xlsx) | Turma do Chaves / Chespirito (El Chavo del Ocho + El Chapulín Colorado) | 14 produtos (linhas 5-18) | 2026-09-27 |
| [`mortal-kombat-2026-09-27.xlsx`](mortal-kombat-2026-09-27.xlsx) | Mortal Kombat (Iron Studios Art Scale 1/10) | 7 produtos (linhas 19-25) | 2026-09-27 |
| [`thundercats-2026-09-27.xlsx`](thundercats-2026-09-27.xlsx) | ThunderCats Classic (Iron Studios BDS Art Scale 1/10) | 7 linhas (linhas 5-11) | 2026-09-27 |
| [`x-men-2026-09-27.xlsx`](x-men-2026-09-27.xlsx) | X-Men (Iron Studios BDS Art Scale 1/10, versão 1/original de cada personagem) | 28 linhas (linhas 5-32) | 2026-09-27 (revisão) |
| [`x-men-age-of-apocalypse-2026-09-27.xlsx`](x-men-age-of-apocalypse-2026-09-27.xlsx) | X-Men: Age of Apocalypse (Iron Studios BDS Art Scale 1/10, linha dedicada exclusivamente à saga alternativa) | 7 linhas (linhas 5-11) | 2026-09-27 |
| [`avengers-2026-09-27.xlsx`](avengers-2026-09-27.xlsx) | Avengers (Iron Studios BDS Art Scale 1/10, span múltiplas sub-linhas de filme — Endgame, Infinity War, Thor: Ragnarok, Ant-Man and the Wasp) — v5: gap-fill de personagens do catálogo oficial ainda não cobertos, menos 4 removidos por falta de estoque (Hulk Endgame, Hulk Deluxe Endgame, Falcon Endgame, Winter Soldier Endgame — linhas 36-39 zeradas, não renumeradas, pra não repetir o bug de renumeração manual) | 38 linhas (30 originais + 8 do gap-fill; linhas 36-39 vazias de propósito) | 2026-09-30 (revisão v5 — remoção de 4 itens sem estoque) |
| [`batman-arkham-knight-2026-09-28.xlsx`](batman-arkham-knight-2026-09-28.xlsx) | Batman: Arkham Knight (Iron Studios Art Scale 1/10, linha licenciada do jogo Batman: Arkham Knight — separada da linha de quadrinhos/filmes) | 15 linhas (linhas 5-19) | 2026-09-28 (revisão — +2 produtos) |
| [`captain-america-civil-war-winter-soldier-2026-09-28.xlsx`](captain-america-civil-war-winter-soldier-2026-09-28.xlsx) | Captain America: Civil War (Iron Studios Art Scale 1/10, 8 produtos) + Captain America: The Winter Soldier 2014 solo-film (3 produtos, SKU/dimensões não confirmadas — ver nota) | 11 linhas (linhas 5-15) | 2026-09-28 |
| [`mcu-solo-films-2026-09-28.xlsx`](mcu-solo-films-2026-09-28.xlsx) | Filmes solo/dupla do MCU (Iron Studios Art Scale 1/10): trilogia Spider-Man (No Way Home, Far From Home, Into the Spider-Verse), Black Panther 2018, Doctor Strange (Multiverse of Madness), Ant-Man (2018), Captain Marvel solo, Thor: Love and Thunder, Venom: Let There Be Carnage, Black Widow (2021) — v2: removidos 14 itens sem estoque (King Namor, Shuri, Ant-Man Quantumania, Ant-Man and Wasp Deluxe Quantumania, Deadpool, Wolverine, Deadpool&Wolverine Deluxe, Carnage, Shang-Chi and Morris, Wenwu, Ajak, Red Hulk, Human Torch, Iron Man Classic — linhas zeradas, não renumeradas) | 27 linhas restantes de 41 (linhas 5-45, 14 vazias de propósito) | 2026-10-02 (revisão v2 — remoção de 14 itens sem estoque) |
| [`marvel-comics-diorama-2026-09-28.xlsx`](marvel-comics-diorama-2026-09-28.xlsx) | Marvel Comics line (12 produtos: Hulk, Odin Deluxe, Spider-Man Special Edition, Spider-Man 10th Anniversary, Iron Man Red & Chrome, Iron Man Stealth, Iron Man Unleashed Deluxe, Kingpin, Daredevil Unleashed, Thor Unleashed Deluxe, Daredevil Born Again — 11 itens, ver nota) + Infinity Gauntlet Diorama (14 produtos: Captain America/Deluxe, Dr. Strange/Deluxe, Doctor Doom/Deluxe, Hulk/Deluxe, Adam Warlock, Namor, Nova/Deluxe, Thanos, Thor) + Spider-Man vs Villains Diorama (12 produtos: Kraven, Spider-Man/Deluxe, Ghost-Spider, Miles Morales, Venom/Deluxe, Doctor Octopus, Electro, Lizard, Rhino, Green Goblin) — todos comics-continuity, não-filme. Loki Laufeyson, Spider-Man Black, Blade, Sandman, Scorpion e Vulture pedidos originalmente mas confirmados "Em Breve"/`coming_soon`/`waiting-list` no catálogo oficial (ainda não lançados) — excluídos, ver nota no relatório. **v2 (02/10/2026): dono cortou a lista pra 7 itens só** — Odin Deluxe, Hulk (Marvel Comics), Thor Unleashed Deluxe, Captain America (Infinity Gauntlet Diorama), Spider-Man vs Villains Diorama, Lizard, Green Goblin — os outros 30 zerados, linhas não renumeradas | 7 linhas restantes de 37 (linhas 5-41, 30 vazias de propósito) | 2026-10-02 (revisão v2) |
| [`disneyplus-ccxp-2026-09-29.xlsx`](disneyplus-ccxp-2026-09-29.xlsx) | Disney+ Marvel series (Loki: Alligator Loki, Classic Loki Deluxe, Classic Loki Variant, Loki President Variant, Sylvie Loki Variant — 5 itens, "Loki Event Exclusive" pesquisado e não confirmado como SKU real distinto na continuidade Disney+, excluído; WandaVision: Vision, Scarlet Witch Deluxe, Wanda Halloween — 3 itens; The Falcon and the Winter Soldier: Captain America Sam Wilson Deluxe, John Walker/US Agent, Bucky Barnes — 3 itens; What If...?: Captain America Zombie, Doctor Strange Supreme, Infinity Ultron, The Watcher — 4 itens) + CCXP exclusives Marvel-only (Iron Man CCXP 2025, Iron Man Mark 42 CCXP 2023, Spider-Man Iron Armor Comics Deluxe CCXP 2024, Tony Stark and Mark I CCXP 2018 — 4 itens; Yondu confirmado como o mesmo SKU "Yondu and Groot Deluxe CCXP 22" já incluído pelo lote paralelo de Guardians Vol.2, não duplicado aqui; gap 2019-2021 pesquisado a fundo — Ghost Rider CCXP2019 achado mas ambíguo entre SDCC/CCXP, Cable CCXP2019 é X-Men (já excluído por regra do projeto), Thor Deluxe MCU First 10 Years CCXP2020 é um achado sólido e genuinamente Marvel-only mas não incluído por falta de fotos oficiais suficientes no tempo disponível, CCXP2021 só retornou Sauron/Professor X/Magneto que são não-Marvel ou já excluídos — nenhum novo item de 2019-2021 adicionado à planilha, tudo documentado no relatório). **v2 (02/10/2026): dono cortou a lista pra 5 itens só** — Tony Stark and Mark I CCXP 2018, Spider-Man Iron Armor CCXP 2024, Iron Man Mark 42 CCXP 2023, Captain America Sam Wilson Deluxe, Scarlet Witch Deluxe — os outros 14 zerados, linhas não renumeradas | 5 linhas restantes de 19 (linhas 5-23, 14 vazias de propósito) | 2026-10-02 (revisão v2) |
| [`avengers-ultron-ragnarok-infinitysaga-2026-09-28.xlsx`](avengers-ultron-ragnarok-infinitysaga-2026-09-28.xlsx) | Avengers: Age of Ultron (Hulk, Hulkbuster, Vision, Thor, Hawkeye, Captain America, Black Widow — 7 itens; Black Widow confirmada via página dedicada em figureland.co.uk, SKU ISBWIDOW10 — item que o pedido original marcava como ambíguo, agora incluído com confirmação positiva; Quicksilver e Scarlet Witch permanecem NÃO incluídos — pesquisa extensa não achou nenhum SKU Art Scale 1/10 específico de Age of Ultron pra nenhum dos dois, só versões X-Men/WandaVision/Endgame) + Thor: Ragnarok (Thor, Hulk Gladiator, Hela, Loki — 4 itens; Hulk Gladiator com escala 1/10 confirmada via Sideshow SKU 903401, 37cm/14.76in — não confundir com a estátua Legacy Replica 1/4 scale de US$1.199,99/31.9in, que é um produto totalmente diferente e não foi usada aqui) + The Infinity Saga (Black Panther Deluxe, Black Widow/Captain America/Hawkeye/Hulk/Thor "Battle of New York", Captain America/Iron Man/Thor "Ultimate", Winter Soldier — 10 itens; **Iron Man (Battle of New York) removido após detectar duplicata real** — mesma foto/estátua já listada como `IS-AVG-IRONMANMARK2012BATTLEOFNEWYORK` no lote `avengers-2026-09-27.xlsx`, confirmado por comparação visual direta das fotos oficiais; os outros 10 itens comparados visualmente contra as versões Endgame/2012 já arquivadas em lotes anteriores — sem duplicatas) + Guardians of the Galaxy Vol. 2 (Star-Lord, Gamora, Drax, Groot & Rocket Raccoon, Yondu & Groot Deluxe — 5 itens; Groot não existe como estátua solo nesta linha "vs. Abilisk" — Iron Studios só lançou Groot combinado com Rocket num único produto, confirmado em múltiplas fontes — por isso Groot e Rocket Raccoon entram como UMA linha só em vez de duas). **v2 (02/10/2026): dono removeu a Hela** (Thor Ragnarok) — linha zerada, não renumerada | 25 linhas restantes de 26 (linhas 5-30, 1 vazia de propósito) | 2026-10-02 (revisão v2) |
| [`ja-ao-vivo-consolidado-com-precos-2026-10-02.xlsx`](ja-ao-vivo-consolidado-com-precos-2026-10-02.xlsx) | **Consolidado dos 106 anúncios já ativos no eBay** (Chaves 14 + Mortal Kombat 7 + ThunderCats 7 + X-Men 28 + X-Men AoA 5 + Avengers original 30 + Batman Arkham Knight 15), reconstruído a partir dos 7 lotes arquivados com os preços reais que o dono já pratica (extraídos de 18 capturas de tela do Seller Hub) + caixa original (itens usados) + responsabilidade do comprador por taxas alfandegárias + PID da UE (`C:MPN`=SKU, `P:UPC`=UPC/EAN/GTIN real pesquisado item a item — 101 de 106 com código confirmado, 5 legitimamente "Does not apply": Quico, Chapolin Colorado padrão e Sr. Barriga sem código documentado em nenhuma versão; Conjunto Completo ThunderCats e Captain America vs Captain America são pacotes de produtos sem UPC próprio do fabricante). Riddler e Robin (Batman Arkham Knight) sinalizados como esgotados no Seller Hub — preço preenchido mas estoque não alterado. **v3 (02/10/2026): corrigida linha 52 (Phoenix Green Variant)** — aspas retas em texto narrativo trocadas por `&ldquo;`/`&rdquo;` (ver bug documentado em SKILL.md) | 106 linhas (linhas 5-110) | 2026-10-02 |
| [`novos-revisados-consolidado-pid-2026-10-02.xlsx`](novos-revisados-consolidado-pid-2026-10-02.xlsx) | **Consolidado dos 83 itens revisados/cortados pelo dono em 02/10/2026** dos 6 lotes Marvel do dia anterior (Avengers gap-fill 8 + Capitão América 11 + MCU solo 27 + Marvel Comics/Diorama 7 + Disney+/CCXP 5 + Ultron/Ragnarok/Saga Infinita/Guardiões 25), já com caixa original + alfândega (herdados) + PID da UE (80 de 83 com UPC real confirmado; 3 "Does not apply" = os itens do filme Soldado Invernal 2014 cuja autenticidade como produto Iron Studios genuíno ainda não foi confirmada — recomendado o dono checar a caixa física antes de aplicar qualquer código). Preço (`K`) deixado em branco em todas as linhas, ainda não precificado pelo dono (nota: dono preencheu os preços na própria cópia antes de subir, por fora dessa planilha). **v2 (02-03/10/2026): upload real travou na linha 76** (Captain America Ultimate, Infinity Saga) — aspas retas em texto narrativo (`"Avengers, assemble."`) quebraram o parser interno do eBay, gerando cascata de erros falsos e **perdendo as 11 linhas seguintes do arquivo sem reportar erro nelas** (77-87, Saga Infinita restante + Guardiões Vol. 2 inteiro). Corrigido: linha 76 com `&ldquo;`/`&rdquo;` — ver [`novos-revisados-reenvio-12itens-2026-10-03.xlsx`](novos-revisados-reenvio-12itens-2026-10-03.xlsx) pra esses 12 itens isolados (prontos pra reenvio, sem risco de duplicar os 71 que já subiram com sucesso). **✅ CONFIRMADO 03/10/2026: os 12 subiram certo no reenvio — os 83 itens deste lote estão 100% ao vivo no eBay.** Esta planilha é o backup mestre completo (preços reais + todas as regras) pra reconstrução futura se precisar | 83 linhas (linhas 5-87) | 2026-10-02 (confirmado completo 03/10/2026) |
| [`novos-revisados-reenvio-12itens-2026-10-03.xlsx`](novos-revisados-reenvio-12itens-2026-10-03.xlsx) | **Reenvio isolado dos 12 itens perdidos** no upload real do lote acima (linha 76 corrigida + as 11 vítimas da cascata de erro, renumeradas 5-16) — mesmos preços/UPC/regras do lote original, só a descrição da linha 76 corrigida. **✅ Confirmado: subiu com sucesso 03/10/2026** | 12 linhas (linhas 5-16) | 2026-10-03 |
| [`caverna-do-dragao-caca-fantasmas-2026-10-03.xlsx`](caverna-do-dragao-caca-fantasmas-2026-10-03.xlsx) | **Novo lote: Caverna do Dragão / Dungeons & Dragons** (Iron Studios, linha baseada na série animada de 1983 — 8 produtos: Diana the Acrobat, Bobby the Barbarian and Uni (vendidos juntos numa base só, não são SKUs separados), Venger with Nightmare & Shadow Demon Deluxe, Sheila the Thief, Presto the Magician, Hank the Ranger, Eric the Cavalier, Dungeon Master — roster completo confirmado via `ironstudios.com/products.json`, nenhum personagem adicional tipo Uni solo existe como produto à parte) + **Caça-Fantasmas / Ghostbusters** (Iron Studios Art Scale 1/10, linha 2016-2018 hoje delistada do site oficial exceto Egon Spengler e Winston Zeddemore — 9 produtos: Peter Venkman, Ray Stantz, Egon Spengler, Winston Zeddemore, Gozer the Gozerian, Slimer, Zuul the Gatekeeper/Terror Dog, Vinz Clortho the Keymaster/Terror Dog, Louis Tully — roster completo de 9, confirmado via Sideshow blog oficial "Who You Gonna Call?" com SKUs sequenciais 904064-904072; **Stay Puft Marshmallow Man NÃO existe nesta linha Iron Studios** — pesquisado e confirmado que só Star Ace Toys/PCS fazem Stay Puft, não incluído por não ser um produto real). Todos Usado (Condition ID 3000, "Excellent condition, original box opened only for inspection"), Best Offer ativado, Duration GTC, preço (`K`) em branco, PID da UE completo (`C:MPN`=SKU interno, `P:UPC`=UPC/EAN real pesquisado item a item via Sideshow/BigBadToyStore/EntertainmentEarth/figureland.co.uk — **17 de 17 com código real confirmado, nenhum "Does not apply"**). Fotos: galerias de 4-7 imagens oficiais por produto (ironstudios.com CDN para D&D e Egon/Winston; figureland.co.uk e Sideshow storage CDN para os demais 7 Ghostbusters). Validado: `unzip -tq` limpo, diff byte-a-byte confirma só `sheet2.xml` mudou, column-set diff contra linha de referência Batman (row 17) confirma nenhuma coluna faltante, checagem de aspas retas em todas as 17 descrições = limpo. **v2 (03/10/2026): dono removeu o Venger** (sem estoque) — lote renumerado pra 16 itens (linhas 5-20, não é lote já subido, renumeração é segura aqui); **e corrigiu 10 fotos de capa** que estavam em close-up "cinematic" em vez de corpo inteiro (Diana, Bobby&Uni, Hank, Eric, Dungeon Master, Venkman, Stantz, Winston, Zuul, Vinz Clortho, Louis Tully) — capa + hero da descrição trocados pra foto de corpo inteiro/fundo branco de cada item, mesma galeria de fotos já existente, só reordenada. **v3 (03/10/2026): 2 correções pontuais do dono** — (1) capa do Dungeon Master, Zuul e Vinz Clortho ainda estavam de costas/perfil ruim: trocadas de novo (Zuul/Vinz Clortho agora de frente, corpo inteiro, fundo preto; Dungeon Master usa a melhor opção disponível — perfil com rosto visível, já que **nenhuma das 6 fotos oficiais mostra ele de corpo inteiro de frente**, só close de frente ou corpo inteiro de lado/costas — sinalizado ao dono); (2) Diana marcada como produto **NOVO** (Condition ID 1000, texto "New", linha "Original Box" removida da descrição — essa linha só vale pra usado). **v4 (03/10/2026): dono apontou que Dungeon Master/Eric/Venkman/Stantz/Winston ainda estavam de lado, não de frente — regra definitiva do dono: capa sempre de FRENTE, corpo inteiro é só preferência secundária.** Corrigido: Hank, Venkman, Stantz, Winston agora têm foto confirmada de frente E corpo inteiro (posição `_1` de cada galeria). Eric e Dungeon Master **não têm nenhuma foto oficial que seja de frente E corpo inteiro ao mesmo tempo** — nesses 2 casos específicos, priorizada a foto de frente mesmo sendo mais fechada (busto), por ser a regra explícita do dono | 16 linhas (linhas 5-20) | 2026-10-03 (revisão v4) |
| [`caverna-do-dragao-caca-fantasmas-COM-PRECOS-2026-10-03.xlsx`](caverna-do-dragao-caca-fantasmas-COM-PRECOS-2026-10-03.xlsx) | **Mesmo lote acima, com os preços reais que o dono preencheu e salvou** (Diana US$150 novo; resto usado: Bobby&Uni US$250, Sheila US$250, Presto US$250, Hank US$280, Eric US$250, Dungeon Master US$350, Venkman US$220, Stantz US$220, Egon US$220, Winston US$220, Gozer US$220, Slimer US$350, Zuul US$450, Vinz Clortho US$450, Louis Tully US$300 — soma US$4.430) — cópia final pronta pra upload/reconstrução futura | 16 linhas (linhas 5-20) | 2026-10-03 |
| [`batman-justice-league-2026-10-09.xlsx`](batman-justice-league-2026-10-09.xlsx) | **Novo lote: Batman &amp; Liga da Justiça** (Iron Studios, escala 1/10 Art Scale/BDS Art Scale — 49 produtos cobrindo TODAS as sub-linhas 1/10 do catálogo oficial que têm Batman ou um membro/vilão da Liga da Justiça como personagem: Batman 1989, Batman Returns, Batman 66, Batman Animated Series, The Dark Knight, The Batman 2022, The Flash Movie, DC Comics "Unleashed"/"Absolute"/Detective/Grampá/Eddy Barrows, Batman &amp; Robin [Frank Miller / Ivan Reis], Zack Snyder's Justice League [Aquaman, Mera, Steppenwolf, Darkseid, Wonder Woman, Superman Black Suit], Wonder Woman 1984, Wonder Woman TV [Lynda Carter], Superman solo [1978, Legacy, Absolute, Unleashed], Aquaman solo, Batman Beyond, Flash DC Comics Series #9 — **Batman: Arkham Knight (jogo) propositalmente excluído, já coberto no lote `batman-arkham-knight-2026-09-28.xlsx`**; Legacy Replica 1/4, Diorama 1/6, Minico e Demi Scale 1/20 também excluídos por não serem 1/10. Roster completo via `ironstudios.com/products.json` (1096 produtos paginados) + `search/suggest.json`, não por busca manual item a item. **UPC/EAN real direto do campo `barcode` do Shopify do site oficial da Iron Studios (fonte primária, mais confiável que revenda) — 47 de 49 confirmados**; 2 "Does not apply" genuínos (Batman Absolute — pré-venda sem SKU/barcode ainda atribuído pelo fabricante, não falta de pesquisa). Capa de cada produto escolhida visualmente via contact sheets (todas as ~370 fotos candidatas revisadas em grade antes de decidir), priorizando sempre de frente + corpo inteiro quando disponível. **Todos marcados como NOVO (Condition ID 1000)** — fotos vêm do catálogo oficial do fabricante, não são fotos de peça física do dono; favor confirmar a condição real de cada item antes de subir caso algum seja na verdade usado. Preço (`K`) em branco | 49 linhas (linhas 5-53) | 2026-10-09 |
| [`jurassic-park-2026-10-09.xlsx`](jurassic-park-2026-10-09.xlsx) | **Novo lote: Jurassic Park / Jurassic World** (Iron Studios, escala 1/10 Art Scale/BDS Art Scale — 27 produtos: dinossauros [T-Rex solo + T-Rex Attack Set A / Set B / combo Set A+B, Velociraptor solo + Velociraptor Attack + Crouching Velociraptor + Clever Girl diorama + Just The Two Raptors + Raptors at the Kitchen's Door, Dilophosaurus (esculturas diferentes pra Jurassic Park e Jurassic World), Blue solo/Deluxe (Fallen Kingdom e Dominion), Blue and Beta Deluxe, Pyroraptor, Dimetrodon, Dino Hatching diorama] + personagens humanos [Alan Grant, Ian Malcolm, John Hammond, Dennis Nedry Deluxe diorama] + veículos [Jungle Explorer 04 e 05]. Roster completo via `ironstudios.com/products.json`, filtrado por "1/10"/"Art Scale"/"BDS Art Scale" excluindo as linhas Icons, Demi Scale 1/20 e Minico que também existem pra Jurassic Park mas em outra escala. **UPC/EAN real direto do campo `barcode` do Shopify oficial — 26 de 27 confirmados**; 1 "Does not apply" genuíno (Raptors at the Kitchen's Door — pré-venda sem SKU/barcode emitido ainda pelo fabricante). T-Rex Attack Set A, Set B e o combo A+B mantidos como 3 linhas separadas de propósito — são 3 SKUs reais distintos e vendáveis isoladamente no catálogo da Iron Studios, não duplicata. Capas escolhidas visualmente via contact sheets, mesma regra de frente + corpo inteiro. **Todos marcados como NOVO (Condition ID 1000)** — mesma ressalva do lote Batman/Liga da Justiça acima, fotos de catálogo oficial, favor confirmar condição real. Preço (`K`) em branco | 27 linhas (linhas 5-31) | 2026-10-09 |
| [`star-wars-cyclops-2026-10-09-v2.xlsx`](star-wars-cyclops-2026-10-09-v2.xlsx) (v2, substitui o v1 acima) | **[CORRIGIDO 2026-10-09/10, v2 — retrabalhado] 8 itens removidos a pedido do dono (fora de estoque): Boba Fett and Fennec Shand on Throne, Bo-Katan Kryze, Cad Bane, Ahsoka Tano, IG-11 and The Child, C-3PO and R2-D2, Jabba the Hutt, Darth Vader (versão plain/2019). Lote final: 18 itens (linhas 5-22). Condition confirmado item a item com o dono: Cyclops Unleashed, Boba Fett & Han Solo in Carbonite e Luke Skywalker (Event Exclusive) = Usado (3000, texto 'Excellent condition...' + linha Original Box); os outros 15 = Novo (1000, Condition='New', sem linha Original Box). **Nota de qualidade**: a primeira tentativa de remoção/renumeração (splice cirúrgico de XML) teve um bug real — o template limpo já vem com placeholders vazios pré-declarados pra toda linha até 100000, e o script só removeu os placeholders das linhas 5/6 antes de inserir as linhas novas, deixando duplicatas invisíveis pro Excel/python_calamine (que só lê um dos dois) mas que corrompiam o arquivo de verdade. Corrigido removendo o placeholder de TODA linha 5-22 antes de inserir; revalidado explicitamente contando linhas duplicadas na raiz do XML (não só diff/calamine) — 0 duplicatas confirmado. Esse arquivo (`-v2.xlsx`) já é a versão corrigida final; o commit anterior com o bug foi sobrescrito por este. ~/Downloads/eBay-listing-StarWars-Cyclops-bulk-v1.xlsx substituído pela versão corrigida; galeria de fotos (Artifact) atualizada no mesmo link com só os 18 itens restantes.** **Novo lote: Cyclops Unleashed (X-Men) + Star Wars (Iron Studios BDS/Art Scale 1/10, lançados até o final de 2024)** — Cyclops Unleashed Deluxe (1 item) + 25 estátuas Star Wars 1/10: Boba Fett & Han Solo in Carbonite, Boba Fett and Fennec Shand on Throne, Boba Fett on Throne, Bo-Katan Kryze, General Grievous, Cad Bane, Obi-Wan and Young Leia, Luke Skywalker and Grogu Training Version, Dark Trooper, Moff Gideon, Darth Maul, Ahsoka Tano, Obi-Wan Kenobi (x1, BDS original), Darth Vader (3 versões: Obi-Wan Kenobi Series, "deluxe" original 2019, Event-Exclusive via Luke; ver nota), IG-11 and The Child, The Mandalorian on Speederbike, R2-D2, Luke Skywalker Combat Version, C-3PO and R2-D2, Jabba the Hutt, The Mandalorian (solo), The Mandalorian and Grogu, Luke Skywalker and Grogu, Luke Skywalker (Event Exclusive). **Catálogo completo confirmado via `ironstudios.com/collections/star-wars/products.json`** (80 produtos Star Wars no total no site, filtrados pra 1/10 Art Scale/BDS Art Scale excluindo Legacy Replica 1/4, Demi Art Scale 1/20 e MiniCo); **data de lançamento de cada item pesquisada individualmente** (Sideshow, BigBadToyStore, Jedi News, Bleeding Cool, Toyark etc.) pra confirmar `<= 2024` — SKU interno da Iron Studios (`LUCSWR...-NN`, onde `NN` é o ano de catálogo) usado como checagem cruzada. **Excluídos por terem lançado em 2025/2026** (pesquisados e descartados, não esquecidos): Leia and Wicket, Luke and Leia (Movie Poster Deluxe), Darth Vader on Throne (Obi-Wan Kenobi Series), Ahsoka (Child Version), Mace Windu, Ahsoka Tano (Clone Wars, versão nova), Night Trooper, Anakin Skywalker (Ahsoka Series), Obi-Wan (Signatures), Darth Vader (Rogue One BDS), Anakin vs Obi-Wan (RotS 20th Anniversary), Darth Vader (Samurai Concept), Han Solo (Episode VI), Jango Fett, Queen Padmé Amidala — todos ainda em pré-venda ou com release date 2025+ confirmado. **Grand Admiral Thrawn (Ahsoka Series) ficou de fora por decisão conservadora**: fontes divergem entre Q4/2024 e Q1-Q2/2025 pro envio real, sem confirmação segura de que chegou às mãos de comprador ainda em 2024 — não incluído pra não arriscar violar o corte pedido. **UPC/EAN real de TODOS os 26 itens** vem direto do campo `barcode` da variante no Shopify do site oficial (não precisou de busca em Sideshow/BBTS/barcodeindex pra nenhum item desta vez — a franquia Star Wars + X-Men do site oficial expõe o código de barras real diretamente no JSON do produto). SKU (`C:MPN`/coluna B) = SKU real do fabricante (`LUCSWR...`, ou os códigos antigos `155006`/`157031`/`MARCAS83023-10` nos itens mais antigos da linha). Fotos: 180 fotos oficiais (6-12 por produto) direto do CDN Shopify da Iron Studios, hospedadas em `<slug>-gallery/`. Capa de cada produto escolhida de frente sempre (regra obrigatória); corpo inteiro quando disponível — 4 produtos (Boba Fett and Fennec Shand on Throne, Cad Bane, IG-11 and The Child, Moff Gideon) não tinham ângulo de frente na foto-índice 0 do CDN, corrigido manualmente pra uma foto de frente real do próprio conjunto (`_1` na galeria, posição reordenada pra `_0`); 2 produtos-diorama de veículo (IG-11 and The Child em speederbike, The Mandalorian on Speederbike) não têm nenhuma foto realmente "de frente" no catálogo oficial — só ângulos 3/4 do veículo em movimento, que é o padrão da própria Iron Studios pra esse tipo de peça; usada a melhor foto disponível, documentado aqui como limitação real. Todos os 26 itens: Condition ID `3000` (Usado, "Excellent condition, original box opened only for inspection" — **assumido por seguir o padrão de todos os lotes anteriores da loja**, não confirmado com o dono pra este lote específico; ver relatório de entrega), Duration `GTC`, Best Offer `T="true"` (`U`/`V` em branco), preço (`K`) em branco, Category ID (`C`) com fórmula `=FORMULA:...|261068` e cache correto em toda linha 6+, `A`/`D`/`Q`/`AO` explícitos em toda linha (incluindo a 5), `BC="No"`, `BD="Licensed Reproduction"`, Material (`AW`) = `Polystone` em todas, PID da UE completo (`C:MPN`=SKU real, `P:UPC`=barcode real) em 100% dos itens. Validado: `unzip -tq` limpo, `diff -rq` mostrando só `sheet2.xml` diferente do template original, todas as 26 linhas com `A`/`D`/`Q`/`AO` conferidos, nenhuma Description vazia (11.7-12.2KB cada), nenhuma aspas reta em texto narrativo (só aspas em atributos HTML). | 26 linhas (linhas 5-30) | 2026-10-09 |
| [`comics-dc-1-10-2026-10-23.xlsx`](comics-dc-1-10-2026-10-23.xlsx) | **Novo lote: DC Comics 1/10 (linha baseada em arte de quadrinhos, não a linha de filme)** — pedido original era Superman, Lobo, Harley Quinn, Joker, mas **Superman Unleashed já estava arquivado no lote `batman-justice-league-2026-10-09.xlsx`** (mesmo SKU real `DCCDCG57821-10`, mesma galeria `superman-unleashed-gallery/` já existente no repo) — excluído deste lote pra não duplicar o mesmo anúncio duas vezes; lote final ficou com **3 produtos**: Lobo Unleashed, Harley Quinn Unleashed, Joker Deluxe (todos linha "Unleashed"/"Deluxe" genérica `DC Comics`, Art Scale 1/10, não licenciados de filme específico). **Pesquisa "Ivan Reis" (pedido explícito do dono)**: a Iron Studios **tem sim** uma sub-linha "by Ivan Reis" dentro do catálogo DC Comics (Black Adam, Power Girl e Green Lantern em Art/BDS Scale 1/10; Hawkman e Superman Black Suit em Prime Scale 1/3; Batman vs Joker e Wonder Woman vs Darkseid em Diorama 1/6; Joker solo em Prime Scale 1/3) — **mas nenhuma dessas é 1/10 E um dos 4 personagens pedidos ao mesmo tempo**, então nada de Ivan Reis entrou nesta planilha; documentado aqui pra registro. UPC/EAN/MPN real direto do campo `barcode`/`sku` do Shopify oficial (`ironstudios.com/collections/dc-comics/products.json`, 97 produtos) — **3 de 3 confirmados**, nenhum "Does not apply". Capas: Lobo e Harley Quinn usam a foto oficial de dimensões/régua (preferência máxima da regra de capa) — **a foto de régua da Harley Quinn traz marca d'água "Pending Approval"** (produto ainda não lançado oficialmente), é a única fonte disponível, dono avisado; Joker usa a foto de régua também (sem marca d'água). Todos marcados como NOVO (Condition ID 1000) — fotos de catálogo oficial do fabricante, favor confirmar condição real antes de subir. Preço (`K`) em branco. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, `A`/`D`/`Q`/`AO` explícitos nas 3 linhas, nenhuma aspas reta em texto narrativo | 3 linhas (linhas 5-7) | 2026-10-23 |
| [`harry-potter-1-10-2026-10-23.xlsx`](harry-potter-1-10-2026-10-23.xlsx) | **Novo lote: Harry Potter 1/10 (Iron Studios) — só as 5 estátuas dos 2 sets pedidos pelo dono, não a linha toda.** Set 1 "trio" (Harry Potter + Hermione Granger + Ron Weasley) + Set 2 "duelo" (Harry Potter + Voldemort). **Confirmado: existem DUAS estátuas "Harry Potter" 1/10 diferentes, SKUs/barcodes/poses distintas, não é duplicata** — (1) `WBHPM40721-10` / barcode `602883135017`, Art Scale 1/10 "regular", pose parada com túnica de Hogwarts e varinha acesa, **aparece numa foto promocional oficial do fabricante ao lado de Ron Weasley e Hermione Granger** (confirmação visual direta do trio); (2) SKU `090029` / barcode `736532715623`, **BDS** Art Scale 1/10, pose de ação lançando feitiço (feixe vermelho), roupas "trouxa" de rua (não a túnica escolar) — barcode sequencial ao do Voldemort BDS (`736532715630`, SKU `WBHPM27620-10`, feitiço verde) e pose claramente de duelo direto, cena do duelo do cemitério em "Harry Potter and the Goblet of Fire". As 2 Harry Potter + Hermione Granger Polyjuice (única versão 1/10 dela — a versão "comum" só existe em escala MiniCo, menor) + Ron Weasley "regular" Art Scale 1/10 (não a versão Deluxe "Wizard Chess", mais cara/diferente) = **5 produtos únicos, 5 linhas**. UPC/EAN/MPN real direto do campo `barcode`/`sku` do Shopify oficial (`ironstudios.com/collections/harry-potter/products.json`, 22 produtos) — **5 de 5 confirmados**, nenhum "Does not apply". Capas: todas de frente (Hermione é pose sentada preparando a Poção Polissuco, não há versão em pé 1/10 dela). Todos marcados como NOVO (Condition ID 1000) — fotos de catálogo oficial, favor confirmar condição real antes de subir. Preço (`K`) em branco. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, `A`/`D`/`Q`/`AO` explícitos nas 5 linhas, nenhuma aspas reta em texto narrativo | 5 linhas (linhas 5-9) | 2026-10-23 |
| [`power-rangers-2026-10-23.xlsx`](power-rangers-2026-10-23.xlsx) | **Novo lote: Power Rangers 1/10 (Iron Studios, Mighty Morphin Power Rangers, BDS Art Scale/Art Scale).** `ironstudios.com` search/suggest não indexa mais esta linha (busca por "power rangers"/"ranger" só retorna produtos irrelevantes) — roster real confirmado via `sitemap_products_1.xml` do site oficial (grep por "ranger"/"morphin"), depois cada produto lido direto em `/products/<handle>.json`. **Catálogo completo: 10 produtos** — Red, Blue, Black, Yellow, Pink, Green e White Ranger (todos BDS Art Scale 1/10, US$149,99), Zordon (BDS Art Scale 1/10, US$149,99, base com LED), Alpha 5 e Alpha 5 Deluxe (Art Scale 1/10, US$99,99/US$129,99). **Confirmado que NÃO existe nenhum SKU "set completo"/"Deluxe Set" da Iron Studios para Power Rangers** — pesquisa no próprio site oficial e em texto da Sideshow ("each of the statues will be available for purchase individually") não encontrou nenhum box set; o único "5-Ranger Set" encontrado em revenda é da **Prime 1 Studio**, fabricante diferente, não faz parte desta linha. UPC/EAN real direto do campo `barcode` do Shopify oficial — **10 de 10 confirmados**, nenhum "Does not apply". SKU real do fabricante (`POWRAN4612110`-style) também direto do Shopify. **Limitação de fotos documentada**: Black Ranger, Yellow Ranger, Pink Ranger, Blue Ranger e Green Ranger não têm NENHUMA foto oficial reto-de-frente — a própria escultura é uma pose de ação em perfil/3-quartos (confirmado abrindo e comparando todas as fotos candidatas de cada um); usada a foto mais frontal disponível, nunca uma foto de costas. Zordon é só a cabeça flutuando no tubo (não tem "corpo inteiro" — faz parte do design do personagem). Todos marcados como NOVO (Condition ID 1000) — fotos de catálogo oficial do fabricante, favor confirmar condição real antes de subir. Preço (`K`) em branco. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, `A`/`D`/`Q`/`AO` explícitos nas 10 linhas, ordem ascendente de linha confirmada, nenhuma aspas reta em texto narrativo | 10 linhas (linhas 5-14) | 2026-10-23 |
| [`tmnt-2026-10-23.xlsx`](tmnt-2026-10-23.xlsx) | **Novo lote: TMNT / Tartarugas Ninja 1/10 (Iron Studios, Art Scale/BDS Art Scale).** Roster completo confirmado via `sitemap_products_1.xml` do site oficial (grep "tmnt"/"turtle"/"ninja") — **22 produtos ativos**: as 4 Tartarugas clássicas BDS (Leonardo, Raphael, Donatello, Michelangelo), as mesmas 4 em versão "Comics Version" preto-e-branco (tributo aos quadrinhos Mirage de 1984), as mesmas 4 na versão "TMNT Movie" (filme live-action de 1990), elenco de apoio (Master Splinter, Shredder, April O'Neil, Casey Jones), vilões (Krang, Bebop, Rocksteady), The Last Ronin (continuidade alternativa IDW), e o **TMNT 1st Cover Set** (diorama com as 4 Tartarugas juntas recriando a capa do TMNT #1 de 1984) em versão regular e versão assinada (Signed Edition) — **2 linhas separadas por serem SKUs/barcodes reais distintos**, mesma lógica já usada pro T-Rex Attack Set A/B/combo. **4 produtos excluídos por estarem genuinamente "Em Breve"/Pre-Order** (ainda não lançados, preço-placeholder absurdo tipo R$10.000.000 no catálogo BR, tag "Pre-Order"/"Em Breve" no site, confirmado também no site US): Leonardo "regular" (não-B&W, não-Movie), Michelangelo "regular", Donatello Unleashed, Raphael Unleashed — essas 4 variantes ainda não têm lançamento oficial, diferente das 4 clássicas BDS que JÁ estão no lote (SKUs/fotos diferentes, não confundir). UPC/EAN real direto do campo `barcode` do Shopify oficial (site US, `ironstudios.com`) — **22 de 22 confirmados**, nenhum "Does not apply". SKU real do fabricante (prefixo `NICKEL...`, licença Nickelodeon) também direto do Shopify. **Limitação de fotos documentada**: Michelangelo clássico (BDS "regular", não-B&W não-Movie) tem **apenas 1 foto oficial** publicada (busto, sem corpo inteiro) — não existe alternativa no catálogo atual. Algumas fotos da sub-linha "TMNT Movie" trazem marca d'água "PENDING APPROVAL" nos ângulos secundários; a capa escolhida para cada um é sempre a foto limpa sem marca d'água. Todos marcados como NOVO (Condition ID 1000) — fotos de catálogo oficial do fabricante, favor confirmar condição real antes de subir. Preço (`K`) em branco. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, `A`/`D`/`Q`/`AO` explícitos nas 22 linhas, ordem ascendente de linha confirmada, nenhuma aspas reta em texto narrativo | 22 linhas (linhas 5-26) | 2026-10-23 |
| [`comics-marvel-2026-10-23.xlsx`](comics-marvel-2026-10-23.xlsx) | **Novo lote: Comics Marvel 1/10 (Iron Studios) — linha baseada em arte de quadrinhos, não BDS/filme** — 16 personagens pedidos, **14 entraram**. Punisher e Daredevil: pedido explícito do dono pra pegar só a versão mais antiga/original de cada — confirmado via Sideshow/figureland/bleedingcool que ambos foram relançados recentemente (Daredevil: Born Again, 2026) e Daredevil também teve uma versão intermediária ("Daredevil Unleashed", anunciada set/2024, lançada Q2/2025) — **usada a Marvel Comics Series #3 original (2017/2018) pros dois**, SKUs `ISPUN110`/`ISDD110`, excluindo as versões Unleashed e Born Again. **2 personagens NÃO encontrados na linha Comics 1/10** (nenhuma estátua "Marvel Comics"-branded existe pra eles, só versões de filme) — Black Panther (só 2018/Infinity Saga/Endgame/Wakanda Forever, todas BDS de filme) e Red Skull (só Avengers: Endgame BDS + exclusivo CCXP 2017 do Capitão América: O Primeiro Vingador, ambas de filme) — excluídos em vez de forçar uma versão de filme como substituta. UPC/EAN real **direto do Shopify oficial** pra 8 itens correntes no catálogo (Spider-Man Special Edition, Venom, Deadpool, Wolverine, Juggernaut Unleashed, Hulk — via `products/<handle>.json`); os outros 6 (Punisher, Daredevil, Black Cat, Captain Marvel, Thor originais da wave "Marvel Comics Series #2/#3" 2017-2019, hoje delistados do site oficial, e Rhino/Doctor Octopus/Captain America da linha "vs Villains"/"Infinity Gauntlet Diorama") vieram de Sideshow Collectibles e figureland.co.uk (revendedor UK) — pesquisa confirmou cruzando nome completo + dimensões + "Marvel Serie #2/#3" visível na própria foto do produto. **UPC do Punisher e do Daredevil (`0742832353786`) é o MESMO valor nos dois** segundo o figureland — Black Cat e Thor (mesma wave/revendedor) têm códigos claramente distintos, então isso tem cara de erro de cadastro do revendedor, não duplicata real; marcado como baixa confiança no relatório de entrega, sinalizado pro dono decidir. Rhino/Doctor Octopus/Captain America usam o SKU da Sideshow como MPN (fabricante não publica um código próprio pra esses). Capas: todas de frente (Punisher, Thor, Deadpool, Juggernaut de frente E corpo inteiro; Daredevil, Black Cat, Captain Marvel trocadas da foto principal pra uma foto secundária mais de frente da mesma galeria) — **Wolverine não tem nenhuma foto realmente de frente no catálogo oficial** (só ângulos 3/4 dinâmicos de um golpe), usada a melhor disponível, documentado como limitação real. Todos marcados como NOVO (Condition ID 1000) — fotos de catálogo oficial/revendedor, não fotos do dono; favor confirmar condição real antes de subir. Preço (`K`) em branco. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, linhas 5-18 estritamente ascendentes sem duplicata no XML cru, `A`/`D`/`Q`/`AO` explícitos nas 14 linhas, nenhuma aspas reta em texto narrativo | 14 linhas (linhas 5-18) | 2026-10-23 |
| [`penny-parker-wolverine-unleashed-2026-11-11.xlsx`](penny-parker-wolverine-unleashed-2026-11-11.xlsx) | **Novo lote: Peni Parker &amp; SP//dr Deluxe (Spider&#8209;Man: Into the Spider&#8209;Verse, BDS Art Scale 1/10) + Wolverine Unleashed Deluxe (X&#8209;Men, Art Scale 1/10)** — pedido pelo dono como "Penny Parker" e "Wolverine Unleashed" 1/10; grafia oficial do personagem é **Peni Parker** (corrigido no título/specs). UPC/MPN reais confirmados via Sideshow Collectibles (não achada página própria em ironstudios.com para nenhum dos dois): Peni Parker SKU `906723` / UPC `602883134089`; Wolverine Unleashed SKU `912718` / UPC `618231953745` — ambos direto da ficha do produto, sem ressalva. **Wolverine Unleashed ainda não foi lançado oficialmente** — todas as fotos de ângulo "normal" da galeria da Sideshow trazem marca d'água "PENDING APPROVAL" (prototype shown); a única imagem limpa é a foto oficial de dimensões (com maçã para escala), usada como capa por já ser a preferida pela regra de capa. Peni Parker é produto já lançado, galeria limpa, sem marca d'água, mas **não existe foto de dimensões/escala para ela** — capa usa a melhor foto de frente/corpo inteiro disponível. Ambos marcados como NOVO (Condition ID 1000), Best Offer ativado, Duration GTC, preço (`K`) em branco (dono preenche depois). Galerias de 12 fotos cada, hospedadas em `penny-parker-spdr-gallery/` e `wolverine-unleashed-gallery/`. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, 100000 linhas estritamente ascendentes sem duplicata no XML cru, `A`/`C`(fórmula+cache)/`D`/`Q`/`AO` explícitos na linha 6 (linha 5 herdou os defaults do próprio template), nenhuma aspas reta em texto narrativo | 2 linhas (linhas 5-6) | 2026-11-11 |
| [`man-at-arms-mer-man-constantine-2026-11-11.xlsx`](man-at-arms-mer-man-constantine-2026-11-11.xlsx) | **Novo lote: Man&#8209;At&#8209;Arms + Mer&#8209;Man (Masters of the Universe, BDS Art Scale 1/10) + Constantine (DC Comics Series #7, Art Scale 1/10)** — pedido original incluía "Aquático" (nome do Mer&#8209;Man na dublagem BR clássica de He&#8209;Man, inicialmente mal-entendido como "Aquaman" da DC; dono corrigiu antes de eu montar a linha errada). UPC/MPN reais confirmados direto do campo `barcode`/`sku` do Shopify oficial (`ironstudios.com`) pros dois MOTU: Man&#8209;At&#8209;Arms SKU `HEMAN74122-10` / UPC `618231951925`; Mer&#8209;Man SKU `HEMAN79222-10` / UPC `618231952717` — sem ressalva. **Constantine com ressalva de confiança**: não achei página própria ativa em ironstudios.com (parece descontinuado desde o lançamento Q4/2022, fan-voted "DC Comics Series #7"); o único código encontrado (`609963129317`) aparece como SKU E barcode ao mesmo tempo na ficha de um revendedor autorizado (thecardvault.co.uk) — mesmo padrão suspeito já visto antes (Punisher/Daredevil no lote `comics-marvel-2026-10-23`), mas sem alternativa melhor disponível; usado mesmo assim, sinalizado aqui. Capas: Man&#8209;At&#8209;Arms e Mer&#8209;Man não têm foto de dimensões/régua disponível (mesma limitação documentada em outros produtos desta linha MOTU) — usada a melhor foto de frente/corpo inteiro em fundo branco; Constantine tem foto oficial de dimensões (segurada nas mãos, com medidas em polegadas/cm) — usada como capa por regra de prioridade. Todos marcados como **USADO** (Condition ID 3000, "Excellent condition, original box opened only for inspection" + linha "Original Box" nas Specifications) — único lote desde a volta a usar essa condição, confirmado explicitamente com o dono antes de montar. Preço (`K`) em branco. Fotos hospedadas em `man-at-arms-gallery/` (6), `mer-man-gallery/` (7) e `constantine-gallery/` (8, inclui a foto de dimensões). Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, 100000 linhas estritamente ascendentes sem duplicata no XML cru, `A`/`C`(fórmula+cache)/`D`/`Q`/`AO` explícitos nas linhas 6-7, nenhuma aspas reta em texto narrativo | 3 linhas (linhas 5-7) | 2026-11-11 |
| [`consolidado-5itens-2026-11-11.xlsx`](consolidado-5itens-2026-11-11.xlsx) | **Consolidado a pedido do dono**: junta os 2 lotes separados do mesmo dia num arquivo só — Peni Parker &amp; SP//dr (linha 5, NOVO) + Wolverine Unleashed Deluxe (linha 6, NOVO) + Man&#8209;At&#8209;Arms (linha 7, USADO) + Mer&#8209;Man (linha 8, USADO) + Constantine (linha 9, USADO) — mesmos dados/fotos/descrições dos 2 lotes `penny-parker-wolverine-unleashed-2026-11-11.xlsx` e `man-at-arms-mer-man-constantine-2026-11-11.xlsx`, só reunidos em sequência num template limpo. Preço (`K`) em branco nos 5. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, 100000 linhas estritamente ascendentes sem duplicata no XML cru, `A`/`C`(fórmula+cache)/`D`/`Q`/`AO` explícitos nas linhas 6-9 (linha 5 herdou os defaults do template) | 5 linhas (linhas 5-9) | 2026-11-11 |

## Produtos no lote "Turma do Chaves"

Chiquinha/La Chilindrina, El Chavo (Chaves) Deluxe, Nhonho, Don Ramón (versão churros), Doña
Florinda, Doña Clotilde, Professor Girafales, Quico, Don Ramón (versão regular), Chaves (Piripaque),
Super Sam, Chapolín Colorado, Alma Negra, Sr. Barriga.

## Produtos no lote "Captain America: Civil War + The Winter Soldier"

**Grupo B — Captain America: Civil War (2016), 8 produtos confirmados via figureland.co.uk**
(revendedor UK, SKUs `ISCW*110`, todos Iron Studios Art Scale 1/10, polystone, produto genuíno da
linha "Captain America: Civil War" lançada em 2016-2017, hoje delistada dos sites oficiais):
Captain America (SKU `ISCWCAP10`, 25cm/9.84in, pose de escudo erguido em salto), Iron Man Mark XLVI
(`ISCW46110`, 23cm/9in), War Machine (`ISCWWM10`, 20cm/7.8in, 0.9kg), Winter Soldier (`ISCWWS110`,
18cm/7.1in, pose de luta/corrida — **sem rifle**, punhos fechados), Ant-Man (`ISCWANT110`,
17cm/6.7in), Falcon (`ISCWFAL110`, 33cm/13in com asas abertas, pose de voo), Black Panther
(`ISCWBP110`, 19cm/7.48in, 0.9kg), Vision (`ISCWVIS110`, 20cm/7.8in). 5 fotos reais por produto
(exceto Vision, que só tinha 3 fotos únicas no site — as outras 2 vieram duplicadas do CDN e foram
descartadas). Franchise/Movie = "Captain America" / "Captain America: Civil War", Theme =
"Superheroes", Vintage = "No", Licensed = "Licensed Reproduction".

**Grupo A — Captain America: The Winter Soldier (2014), 3 produtos — SKU/dimensões NÃO
confirmados, ver aviso abaixo.** O dono mandou uma foto de referência própria
(`~/Downloads/images (6).jpeg`, colagem promocional "ESTÁTUAS CAPTAIN AMERICA THE WINTER SOLDIER")
mostrando 3 estátuas 1/10: Capitão América (traje stealth azul-marinho, escudo na mão, pose em pé),
Winter Soldier (parado, **rifle erguido com as duas mãos**, braço metálico à mostra) e Falcão (asas
totalmente abertas, pose de voo). Pesquisa exaustiva (site oficial Iron Studios EUA/BR, Sideshow,
BigBadToyStore, figureland.co.uk, Kotobukiya, eBay, Mercado Livre/Toyshow.com.br) confirmou que
**este NÃO é o mesmo produto do Grupo B** — baixei e comparei visualmente as fotos reais do Winter
Soldier e do Captain America da linha Civil War: o Winter Soldier da Civil War está numa pose de
luta/corrida sem arma nenhuma (punhos fechados), e o Captain America da Civil War está num salto
dinâmico com o escudo erguido acima da cabeça — nenhum dos dois bate com a pose parada/rifle da foto
do dono. Também não encontrei essa pose em nenhuma outra linha conhecida da Iron Studios (BDS Art
Scale Infinity War/Endgame/Infinity Saga — todas têm pose ou traje diferentes). **Conclusão: pode
ser uma linha regional rara não indexada pelos grandes varejistas, ou uma reprodução não-licenciada
(KO) — um anúncio do eBay pra um "Iron Studios 1/10 Revolution Winter Soldier Statue" por US$98
despachado da China apareceu numa busca, o que é consistente com KO.** Como não achei fonte
confiável pra fotos adicionais desse produto específico, usei **apenas a foto de referência do
próprio dono**, recortada em 3 (uma por personagem) + a colagem completa como segunda foto de
contexto — só 2 fotos por produto (`_0` = recorte individual, `_1` = colagem completa), bem abaixo
do padrão de 4-12 fotos dos outros lotes. As dimensões na planilha/descrição estão marcadas como
"estimado, não confirmado pelo fabricante" (~20cm/7.9in, típico da linha, não um valor publicado).
Cada descrição HTML desses 3 produtos tem uma linha extra "Sourcing Note" na tabela de
Specifications explicando isso pro comprador. **Recomendação pro dono: conferir a caixa física
desses 3 itens antes de publicar de verdade — se achar uma marca/SKU impresso na caixa, isso resolve
a identificação de vez.**

Ambos os grupos: Usado (Condition ID `3000`, "Excellent condition, original box opened only for
inspection"), preço (`K`) em branco, Best Offer ativado (`T`="true"), Duration = "GTC".

## Produtos no lote "Mortal Kombat"

Goro, Sub-Zero, Scorpion, Raiden, Shao Kahn (versão sentado no trono, Deluxe — não a versão
"Emperor of Outworld" em pé, ainda pré-venda), Baraka, Liu Kang (linha "Klassic", peça nova).
Todos Usado (Condition ID 3000, "Excellent condition, original box opened only for inspection")
exceto Liu Kang, que é Novo (Condition ID 1000).

## Atualização 27/09/2026 — preços e Best Offer

Dono preencheu os preços reais de ambos os lotes (Turma do Chaves e Mortal Kombat) e pediu pra
ativar "Aceitar oferta" (Best Offer) em todo anúncio — os dois arquivos arquivados acima já
refletem essa versão final, pronta pra subir no eBay de verdade.

## Produtos no lote "ThunderCats Classic"

Linha Iron Studios BDS Art Scale 1/10, linha "Classic" (onda 2020, poses/base da diorama em comum
com a foto oficial de grupo do dono). 5 estatuas individuais que formam a diorama compartilhada —
Lion-O & Snarf (090002, Snarf vem esculpido junto na base, não é vendido separado), WilyKit &
WilyKat (090003, os dois gêmeos vêm numa peça só, base com LED, não dá pra vender separado) — mais
Tygra (090004), Cheetara (090005) e Panthro (090006) — cada um com base própria que encaixa nas
outras quando exibidas juntas. Mais um 8º item **avulso**, adicionado depois de já ter iniciado o
lote: Lion-O Battle Version (090720), estátua solo em base de pedra partida independente (não
encaixa no diorama do time) — produto genuinamente diferente do Lion-O & Snarf, não duplicata.
Por fim, uma 7ª linha de "Conjunto Completo" (bundle montado pelo dono, não é um SKU oficial único
da Iron Studios — 5 estátuas individualmente embaladas vendidas juntas como 1 lote). Preço em
branco (padrão, dono preenche depois) e Best Offer ativado (`T`="true") em todas as 7 linhas.
Todos Usado (Condition ID 3000, "Excellent condition, original box opened only for inspection").

## Produtos no lote "X-Men"

Linha Iron Studios BDS Art Scale 1/10, todos "versão 1"/lançamento original de cada personagem
(evitando explicitamente variantes "Age of Apocalypse", "Deluxe", "Unleashed", "X-Men '97" e
"Avengers: Doomsday" onde essas variantes existiam) — pedido explícito e repetido do dono nesta
sessão, com atenção redobrada pra Colossus, Mystique e Gambit (citados por ele) e também Magneto e
Wolverine/Logan (ambiguidade descoberta durante a pesquisa). 31 personagens/produtos: Albert and
Elsie-Dee (090329), Apocalypse (090343, não a Deluxe 090344), Archangel (090039), Beast (090021),
Bishop (090068, não a versão Age of Apocalypse 090463), Blob (090090), Colossus (090062, não a
Age of Apocalypse 090462), Cyclops (090018), Deadpool (090097), Domino (090413), Emma Frost
(090069), Gambit (090012), Jean Grey (090070), Lady Deathstrike (090412), Magik (090273), Magneto
(090013 — nome "Deluxe" no catálogo mas é a peça original/de lançamento, com os 3 Sentinels na
base; não confundir com a "Age of Apocalypse" 090466), Mojo (090281 — só existe essa versão),
Mr. Sinister (090717), Mystique (160005 — a versão BDS "Series 5" com base diorama, não
a "Statue Mystique - X-Men - Art Scale 1/10" 91146, que é uma linha menor sem diorama), Nightcrawler
(090161), Omega Red (090067), Phoenix (090420, não a Deluxe 090421), Psylocke (090038), Pyro
(090064), Quicksilver (090190), Rogue (090019, não a Age of Apocalypse 090465), Sabretooth (090065),
Sentinel #1 (090015, estátua avulsa do robô — não o set "X-Men vs Sentinel #1 Deluxe" 090016, que é
um bundle gigante com Beast/Cyclops/Jubilee/Rogue/Wolverine), Sentinel #3 (090040, mesma lógica —
não o bundle 090041), Silver Samurai (090091), Wolverine (090020 — traje clássico amarelo/azul; não
confundir com "Logan" 090311, que é um produto diferente, jaqueta de couro/traje civil, mesma pose
"X-Men vs Sentinels" mas SEM o traje clássico que aparece na foto de referência do dono).
Professor X, Feiticeira Escarlate (Scarlet Witch) e Homem de Gelo (Iceman) foram explicitamente
excluídos a pedido do dono — não estão em nenhuma linha deste lote.
Preço em branco (padrão) e Best Offer ativado (`T`="true") em todas as 31 linhas.
Todos Usado (Condition ID 3000, "Excellent condition, original box opened only for inspection").

## Revisão 27/09/2026 — v2, ajustes pós-review do dono (31 → 28 personagens)

Dono revisou o lote original (galeria de validação de fotos) e pediu 3 ajustes, todos aplicados no
arquivo `x-men-2026-09-27.xlsx` (sobrescrito, agora reflete a v2 — a v1 de 31 linhas não fica mais
arquivada separadamente, ver histórico do git se precisar recuperar).

**Removidos (peça não está mais em estoque do dono) — 6 personagens:** Domino (090413), Lady
Deathstrike (090412), Magik (090273), Mr. Sinister (090717), Sentinel #1 (090015), Sentinel #3
(090040). Fotos/descrições desses 6 continuam hospedadas no repo (`domino-gallery/`,
`lady-deathstrike-gallery/`, `magik-gallery/`, `mr-sinister-gallery/`, `sentinel-1-gallery/`,
`sentinel-3-gallery/`, `descriptions/iron-studios-domino.html` etc.) — não foram apagadas, só saíram
da planilha atual.

**Adicionados — 3 produtos novos:**
- **Forge** (090191) — pesquisado e confirmado direto no ironstudios.com (`ironstudios.com/products/
  statue-forge-x-men-bds-art-scale-1-10-iron-studios`). Dimensões confirmadas na própria página
  (seção "Additional Details"): 8.6in (H) x 6.6in (W) x 7.8in (D) = 21.8 x 16.8 x 19.8cm. Galeria
  completa (11 fotos, índices 0-10) baixada do CDN oficial e hospedada em `forge-gallery/`. Sem foto
  de dimensões/mãos disponível — capa é o melhor shot de estúdio (`090191_0.jpg`).
- **Storm** (090037, SKU interno Iron Studios "MARCAS28320-10" / GTIN 736532715708) — versão
  original/clássica (traje branco-e-dourado, base de tornado/entulho), **não** a variante "X-Men:
  Age of Apocalypse" (SKU 090461, traje preto-e-branco bicolor, base mecânica) nem a "X-Men '97".
  Encontrada em `ironstudios.com/products/status-storm-x-men-marvel-comics-bds-art-scale-1-10-iron-
  studios` — página existe mas vem com specs incompletas (bug/placeholder no site deles, sem
  dimensões publicadas ali). Dimensões e peso confirmados cruzando 3 fontes independentes que batem
  entre si (busca por UPC 736532715708, Sideshow item #906195, e a própria descrição batendo com
  "flutuando sobre um pequeno tornado, destroços da Mansão X"): 10.2in (26cm) H x 5.5in (14cm) W x
  7in (18cm) D, peso 1.3lbs/0.6kg. Galeria (6 fotos, índices 0-5) baixada do CDN oficial Iron
  Studios, hospedada em `storm-gallery/`. Sem foto de dimensões disponível.
- **Phoenix Green Variant** (912988) — **não é** um personagem "Dark Phoenix" separado como
  originalmente cogitado nesta sessão; é a mesma escultura/pose/base de chamas da Phoenix já no
  lote (090420), só que numa colorway alternativa (traje verde/dourado/preto em vez de
  vermelho/dourado, visual clássico da "Dark Phoenix Saga" dos quadrinhos) — **exclusiva da
  Sideshow**, não vendida direto no ironstudios.com (por isso não aparecia nas buscas no site deles).
  O próprio dono achou o link e mandou: `sideshow.com/collectibles/marvel-phoenix-green-variant-iron-
  studios-912988`. Dimensões/peso confirmados na página: 8in (20cm) H x 6.7in (17cm) W x 7.4in (19cm)
  D, peso 1.8lbs/0.8kg, polystone hand-painted. Galeria (7 fotos) baixada do storage da Sideshow
  (não do CDN ironstudios.com, já que esse produto não existe lá) e hospedada em
  `phoenix-green-variant-gallery/`. **Tem foto de dimensões/escala** (marca "8"" ao lado da estátua)
  — usada como capa (`912988_0.jpg`), única entre os 3 produtos novos que tinha essa foto disponível.

Todos os 3 novos: Condition ID 3000 ("Excellent condition, original box opened only for inspection"),
Franchise X-Men, Manufacturer Iron Studios — BDS Art Scale 1/10, Theme Comics, Scale 1:10, Best
Offer ativado, preço em branco — mesmo padrão do resto do lote.

**Roster final (28 personagens, linhas 5-32, ordem alfabética):** Albert and Elsie-Dee, Apocalypse,
Archangel, Beast, Bishop, Blob, Colossus, Cyclops, Deadpool, Emma Frost, **Forge**, Gambit, Jean
Grey, Magneto, Mojo, Mystique, Nightcrawler, Omega Red, Phoenix, **Phoenix Green Variant**, Psylocke,
Pyro, Quicksilver, Rogue, Sabretooth, Silver Samurai, **Storm**, Wolverine.

## Produtos no lote "X-Men: Age of Apocalypse"

Lote **separado** do lote "X-Men" acima, pedido explicitamente pelo dono pra cobrir só a linha
dedicada "X-Men: Age of Apocalypse" da Iron Studios (BDS Art Scale 1/10) — a saga alternativa dos
anos 90 onde Legion mata Xavier sem querer e Apocalypse domina a Terra. Dessa vez a regra de seleção
foi a OPOSTA do lote "X-Men": escolher deliberadamente as versões "Age of Apocalypse", não as
originais/planas (que já estão no outro lote e não foram duplicadas aqui).

**Pesquisa de roster**: catálogo completo do ironstudios.com percorrido via `products.json`
(paginado, ~1087 produtos no total) filtrando por "Age of Apocalypse" no título — confirmado que
existem **exatamente 7 produtos** nessa linha, nem mais nem menos que isso, formando um diorama
conectável (Apocalypse como peça central maior + 6 heróis menores que encaixam nas bases uns dos
outros): Apocalypse (090464), Bishop (090463), Colossus (090462), Magneto (090466), Rogue (090465),
Storm (090461) e Weapon X (090460, a versão feral/vilanizada do Wolverine nessa timeline). A lista
inicial de 4 nomes que o dono tinha (Bishop/Colossus/Magneto/Rogue) ficou **incompleta** — Storm,
Weapon X e o próprio Apocalypse também existem na linha e entraram no lote.

**Fotos de dimensões (regra da capa)**: só 3 dos 7 produtos têm a foto oficial "mãos segurando a
estátua com medidas sobrepostas" na galeria do fabricante — Apocalypse, Rogue e Storm — usadas como
capa (posição 1 da galeria + hero da descrição) nesses 3. Os outros 4 (Bishop, Colossus, Magneto,
Weapon X) não têm essa foto disponível no CDN oficial; a capa desses é o melhor shot de estúdio
disponível. Dimensões/peso desses 4 vieram de revendedores autorizados que reproduzem a ficha
técnica oficial da Iron Studios (Amazon, EntertainmentEarth, Sideshow) — confiança média, não
confirmadas por uma foto com a marca d'água oficial.

**Nota de correção**: a foto de dimensões do Apocalypse traz "361 lbs / 16,4 kg" impresso — erro de
digitação óbvio da própria Iron Studios (23"/58cm de altura não pesa 163kg; 16,4kg convertido dá
36,1 lbs). Peso gravado na planilha/descrição como 16.4kg / 36.1lbs, corrigindo o typo.

**Condição — diferente de todos os outros lotes X-Men/Iron Studios já arquivados**: confirmado
explicitamente pelo dono que essas 7 peças são **Novas** (Condition ID `1000`, não `3000`) — todas
as outras linhas de action figures/estátuas arquivadas até agora eram Usado. Preço (`K`) em branco
como padrão, e Best Offer ativado (`T`="true") em todas as 7 linhas.

Franchise (item specific `AP`) gravado como `X-Men` (valor mais próximo do enum real do eBay — a
aba Aspects do template só lista um exemplo por campo, não uma lista fechada, então não dá pra
confirmar "X-Men: Age of Apocalypse" como valor aceito; "X-Men" é a aposta mais segura). Já na tabela
de Specifications da própria descrição HTML (texto livre, sem validação de enum), o campo Franchise
aparece como "X-Men: Age of Apocalypse / Marvel Comics" pra deixar a diferença clara pro comprador.
Manufacturer = Iron Studios — BDS Art Scale 1/10, Theme = Comics, Scale = 1:10, Material = Polystone
em todos os 7 (confirmado no site oficial: "may contain parts in resin, PVC, metal and fabric").

Galerias hospedadas com sufixo `-aoa-` pra não colidir com as galerias planas já existentes no repo
(`apocalypse-gallery/`, `bishop-gallery/`, `colossus-gallery/`, `magneto-gallery/`, `rogue-gallery/`,
`storm-gallery/`, `wolverine-gallery/` continuam intactas, sem nenhum arquivo sobrescrito): novo
`apocalypse-aoa-gallery/`, `bishop-aoa-gallery/`, `colossus-aoa-gallery/`, `magneto-aoa-gallery/`,
`rogue-aoa-gallery/`, `storm-aoa-gallery/`, `weaponx-aoa-gallery/`. Descrições em
`descriptions/iron-studios-<slug>-aoa-x-men-bds-art-scale-1-10.html`.

## Produtos no lote "Avengers" (2026-09-27) — lote parcial/best-effort

Dono mandou foto de uma colagem própria (feita por ele no Pinterest/Google, não um print oficial de
um catálogo único) com ~5 linhas x 9 colunas de estatuetas Iron Studios que ele possui (marcadores
verdes = peça que ele NÃO tem, excluída). A leitura visual da colagem (feita pelo Claude orquestrador,
sem acesso direto às fotos aqui na sessão de pesquisa) veio com MUITA incerteza, principalmente nos
vários Homem de Ferro, Capitão América e Thanos que se repetem na grade. Catálogo completo do
ironstudios.com percorrido via `products.json` (~1087 produtos, 5 páginas) filtrando por "Avengers" e
por nome de personagem — identificados 22 personagens com confiança HIGH/MEDIUM-HIGH/MEDIUM,
confirmados visualmente comparando a foto oficial de cada estátua candidata com a descrição posicional
da grade (não apenas pelo nome do produto).

**Roster final (22 personagens, linhas 5-26):** Black Widow (Avengers: Endgame), Drax (Avengers:
Infinity War), Scarlet Witch (Avengers: Endgame), Groot (Avengers: Endgame), War Machine (Avengers:
Infinity War), Doctor Strange (Avengers: Infinity War), Winter Soldier (Avengers: Infinity War), Cull
Obsidian/Black Order (Avengers: Endgame), Thor (Avengers: Endgame), Falcon (Avengers: Infinity War),
Wasp (Ant-Man and the Wasp), Captain Marvel (Avengers: Endgame), Valkyrie (Thor: Ragnarok), Black
Panther (Avengers: Endgame), Hawkeye (Avengers: Endgame), I Am Iron Man/Tony Stark (Avengers:
Endgame), Corvus Glaive/Black Order (Avengers: Endgame), Ebony Maw/Black Order (Avengers: Endgame),
Thanos Black Order Deluxe — pose parado com manopla (Avengers: Endgame), Thanos Deluxe — pose saltando
com espada dupla (Avengers: Endgame), Captain America Deluxe — pose de aterrissagem com Mjolnir+escudo
(Avengers: Endgame), Captain America 2023 — pose de choque de escudos (Avengers: Endgame).

**Correções feitas em cima do palpite inicial da leitura da colagem** (confirmadas por foto oficial,
não só pelo nome do produto):
- Posição lida como "Hawkeye/possível Ronin" tinha o detalhe "com um arco" — a estátua Ronin de verdade
  empunha uma katana, não arco. Trocado pela estátua "Hawkeye - Avengers: Endgame - BDS Art Scale 1/10"
  (157033), que mostra o arco retesado e bate com a descrição.
- Posição lida como "Captain Marvel" (figura azul/roxa **com capa**) não bate com nenhuma das duas
  estátuas de Captain Marvel da Iron Studios (nenhuma tem capa) — reatribuída para Valkyrie (Thor:
  Ragnarok BDS 1/10), que tem capa de tecido real azul e bate muito melhor visualmente.
- Posição lida como "Black Widow/Maria Hill genérica, mirando arma" foi reatribuída para Winter Soldier
  (Avengers: Infinity War BDS), cuja foto oficial mostra exatamente essa pose de mirar o rifle — Black
  Widow (Endgame) já cobria a outra posição da grade (correndo, base de entulho).

**Possível contagem duplicada flagada para o dono confirmar**: a posição lida como "Scarlet Witch" nas
linhas 1 e 3 da grade provavelmente é a MESMA estátua (só existe uma Scarlet Witch BDS Art Scale 1/10
na linha Avengers — "Avengers: Endgame", 169003) — construída só UMA linha na planilha (linha 7).

**Itens que NÃO entraram no lote por baixa confiança / múltiplos candidatos possíveis** (grade tinha
mais posições do que as 22 confirmadas acima — ver relatório completo da sessão pra lista detalhada
posição-por-posição): vários Homem de Ferro Mark diferentes (linha 1, posições 4/6/7/8; linha 3 posição
9 já resolvida como "I Am Iron Man"), Thor Ragnarok/Falcon vs Vision (linha 3 posição 3, ficou como
Falcon Infinity War mas com confiança média), General Outrider/criaturas do Black Order (linha 4,
posições 5/6), Corvus Glaive "montado" (linha 4 posição 6, só achada a versão solo em pé).

**Dimensões**: várias estátuas mais recentes (2019-2020, era Endgame/Infinity War) têm a ficha técnica
"Product Dimensions" em branco no site oficial atual (bug/placeholder já visto em lotes anteriores) —
dimensões preenchidas cruzando WebSearch com revendedores autorizados (Amazon, Zavvi, HobbyDigi,
ToyOrigin, EntertainmentEarth) quando disponível; onde não achado, campo da descrição HTML diz
explicitamente "Not published" em vez de inventar um número.

Franchise (`AP`) = `Avengers` em todas as 22 linhas (valor mais seguro pro item specific do eBay); o
filme/linha específico de cada peça (Avengers: Endgame / Avengers: Infinity War / Thor: Ragnarok /
Ant-Man and the Wasp) vai em `AS` (C:Movie) e também na tabela de Specifications da própria descrição
HTML. Manufacturer = Iron Studios — BDS Art Scale 1/10 (ou "Art Scale 1/10 Deluxe" pros 2 Thanos e 2
Captain America), Theme (`AX`) = `Movies` (pedido explícito do dono pra esse lote, diferente do
`Comics` usado no lote X-Men), Scale = 1:10, Material = Polystone em todas. Preço (`K`) em branco e
Best Offer ativado (`T`="true") em todas as 22 linhas. Todos Usado (Condition ID `3000`, "Excellent
condition, original box opened only for inspection").

Nenhuma das 22 estátuas tinha foto oficial de "dimensões/mãos segurando a peça" disponível na galeria
do fabricante neste lote — capa de todas é o melhor shot de estúdio disponível (posição 0 da galeria).

## Revisão 27/09/2026 — v3, ajustes pós-review do dono (22 → 30 linhas, com Black Panther removido)

Dono revisou o lote v2 (galeria de fotos) e pediu 3 coisas: (1) resolver a confusão do "Capitão
América vs Capitão América", (2) reinvestigar "Ebony Maw" (achava que era Red Skull), (3) tentar
resolver com mais esforço as posições da grade ainda em aberto. Black Panther (linha 18 da v2)
**não entrou na v3** — já tinha sido desativado in-place pelo dono antes desta revisão ("Black
Panther não deve ser anunciado") e foi removido de vez, não só desativado.

**1) Captain America / "Cap vs Cap"** — pesquisa direta no ironstudios.com confirmou que a cena
"os dois Capitão América brigando" (luta na escada durante o Time Heist de Vingadores: Ultimato,
Capitão América 2023 vs. ele mesmo de 2012) **não é um produto único de uma caixa só com dois
bonecos** — são **duas estátuas oficiais separadas**, vendidas cada uma em sua própria caixa, com
bases de diorama que se conectam quando exibidas juntas: "Captain America 2012" (180000, traje
clássico azul/vermelho/branco, $119.99) e "Captain America 2023" (182000, já existia no lote v2,
traje idêntico mas pose de choque de escudos — a metade "peça avulsa" que o dono pediu). As duas
linhas que já estavam no arquivo (`Captain America Deluxe` 168000 e `Captain America 2023` 182000)
são confirmadas como produtos genuinamente distintos e independentes (páginas oficiais próprias) —
`Captain America Deluxe` retrata a cena FINAL do filme (Cap empunhando Mjolnir + escudo contra
Thanos, nada a ver com a luta contra si mesmo) e foi mantida sem alteração. Resultado: **4 linhas
Captain America na v3** — Deluxe (mantida), 2023 (mantida, é o "anúncio separado" que o dono pediu),
Captain America 2012 (nova, a metade que faltava) e uma linha nova de **combo/conjunto** "Captain
America vs Captain America" (linhas 27-28... ver tabela) que representa as DUAS estátuas (2012 +
2023) vendidas juntas como o par de diorama — é o "anúncio dos dois juntos" que o dono pediu, no
mesmo padrão já usado no lote ThunderCats pro "Conjunto Completo" (bundle montado pelo dono, não um
SKU oficial único da Iron Studios).

**2) Ebony Maw → Red Skull** — comparação direta das fotos oficiais confirmou a suspeita do dono.
"Ebony Maw" real (Iron Studios 090180) é um alienígena pálido/calvo com casaco estruturado,
flutuando — **sem capuz, sem manto**, visual bem diferente de "figura escura de capuz/manto".
"Red Skull", batizado pela Iron Studios como **"Stonekeeper"** (182002, Avengers: Endgame), é
exatamente isso: capuz e manto esfarrapado preto/azul-marinho, só o rosto vermelho-caveira visível
por baixo do capuz, de pé sobre uma base rochosa em Vormir. A linha antiga "ebony-maw" (linha 22 da
v2) foi **substituída inteiramente** pelos dados corretos do Red Skull/Stonekeeper (nova
galeria `red-skull-gallery/`, nova descrição). Como Ebony Maw também é um produto real e
independente (e o dono já tem outras peças do Black Order no lote — Corvus Glaive, Cull Obsidian),
foi **readicionado como linha própria** em vez de simplesmente descartado — reaproveitando a
galeria `ebony-maw-gallery/` já hospedada no repo (fotos batem 1:1 com o produto oficial).

**3) Posições da grade re-pesquisadas com mais esforço** — catálogo completo do ironstudios.com
(`products.json`, todas as páginas) filtrado de novo por "Iron Man" e por membros do Black Order:
- **4 variantes de Homem de Ferro vermelho/dourado confirmadas e adicionadas** (linha 1, posições
  4/6/7/8 da grade original): Iron Man Mark 50 (156006, Vingadores: Guerra Infinita, nanotecnologia
  vermelho-escuro/ciano), Iron Man Mark 85 regular (090046, Ultimato, vermelho/dourado clássico),
  Iron Man Mark 85 Deluxe (090045, Ultimato, com o leque de "asas" de nanotecnologia aberto atrás
  dos ombros + rosto sem capacete) e Iron Man (Battle of New York) (090417, linha "Infinity Saga",
  armadura Mark VII clássica de 2012). São os únicos 4 outros produtos "Homem de Ferro BDS Art
  Scale 1/10 vermelho/dourado voando" que existem no catálogo além do "I Am Iron Man" já presente —
  encaixe forte com a descrição da grade, mas a posição exata de cada um dentro da grade não pôde
  ser confirmada sem acesso à foto/colagem original (não disponível nesta sessão de revisão).
- **Row 1 posição 9 (War Machine)**: foto/produto já usado bate com o War Machine real (cinza-chumbo
  escuro com detalhes vermelhos) — não achada nenhuma variante "prata/azul/branco" que faça mais
  sentido; mantido sem alteração.
- **Row 3 posição 3 (Falcon vs Vision)**: Vision só existe na linha WandaVision da Iron Studios
  (androide vermelho/verde, sem asas) — visual incompatível com a peça já usada (Falcon, traje
  alado prata/branco/vermelho). Falcon confirmado, mantido sem alteração.
- **Row 4 posição 5 (criatura escura) resolvida — General Outrider adicionado**: estátua oficial
  165001 bate exatamente com "criatura escura e corpulenta" — seis braços, pele negra/oliva, boca
  aberta rugindo, base de destroços com o logo dos Vingadores partido.
- **Row 4 posição 6 (figura com lança) resolvida — Proxima Midnight adicionada**: membro do Black
  Order (090179) com lança de energia característica — junto com Corvus Glaive e Cull Obsidian já
  no lote, completa o "quarteto" clássico do Black Order (falta só o Ebony Maw, que também foi
  readicionado nesta revisão).
- **Row 4 posição 7 (figura de lança em pé)**: já resolvida na v2 como Corvus Glaive — mantida.
- **Row 4 posição 4 (busto pequeno/escala diferente)**: **continua sem resolver**. Não foi
  encontrado no catálogo nenhum busto ou peça fora da escala 1/10 que se encaixe claramente nessa
  descrição sem acesso à foto original — precisa de uma foto/crop mais de perto pra identificar.

Todas as 8 peças novas confirmadas (Red Skull, Ebony Maw readicionado, Captain America 2012,
combo Cap vs Cap, General Outrider, Proxima Midnight, Iron Man Mark 50/85/85-Deluxe/Battle-of-NY)
seguem o mesmo padrão do resto do lote: Condition ID `3000` ("Excellent condition, original box
opened only for inspection"), Franchise `Avengers`, Theme `Movies`, Scale `1:10`, Material
`Polystone`, Best Offer ativado, preço em branco.

**Roster final v3 (30 linhas, linhas 5-34):** Black Widow, Drax, Scarlet Witch, Groot, War Machine,
Doctor Strange, Winter Soldier, Cull Obsidian, Thor, Falcon, Wasp, Captain Marvel, Valkyrie,
Hawkeye, I Am Iron Man, Corvus Glaive, Thanos (Black Order Deluxe), Thanos Deluxe, Captain America
Deluxe, Captain America 2023, **Red Skull (Stonekeeper)**, **Ebony Maw**, **Captain America 2012**,
**Captain America vs Captain America (combo)**, **General Outrider**, **Proxima Midnight**,
**Iron Man Mark 50**, **Iron Man Mark 85**, **Iron Man Mark 85 Deluxe**, **Iron Man (Battle of New
York)**. Black Panther permanentemente removido (não fica mais em nenhuma linha da planilha).

## Revisão 2026-09-28 — v4, gap-fill de 12 personagens Avengers (30 &rarr; 42 linhas)

Varredura do catálogo completo do ironstudios.com (`products.json`, todas as páginas, filtrado por
"Avengers"/"Endgame"/"Infinity War") pra achar personagens da linha Avengers que são produtos reais
e oficiais mas ainda não tinham linha na planilha v3. **12 personagens confirmados e adicionados**
(linhas 35-46, sem tocar nas linhas 5-34 — confirmado byte-a-byte idêntico via diff do XML bruto da
aba Listings antes/depois da edição):

- **Hulk (Avengers: Infinity War)** — Art Scale 1/10, pose parado com planta/destroços na base.
- **Hulk (Avengers: Endgame)** — BDS Art Scale 1/10, "Professor Hulk" traje cinza/roxo, pose de soco.
- **Hulk Deluxe (Avengers: Endgame)** — BDS Art Scale 1/10 Deluxe, mesma pose com base de destroços
  ampliada.
- **Falcon (Avengers: Endgame)** — BDS Art Scale 1/10, voando com asas abertas sobre base com o logo
  partido dos Vingadores (distinto do Falcon já existente na v3, que é de Infinity War).
- **Winter Soldier (Avengers: Endgame)** — Art Scale 1/10, pose de mira com rifle (distinto do Winter
  Soldier já existente na v3, que é de Infinity War).
- **Thanos (Avengers: Endgame)** — BDS Art Scale 1/10, pose regular saltando com espada dupla erguida
  (produto próprio, diferente das duas variantes Deluxe já na v3 — "Black Order Deluxe" parado com
  manopla e "Deluxe" saltando com a mesma espada dupla mas base/escultura distintas).
- **Nebula (Avengers: Endgame)** — Art Scale 1/10, pose saltando com blaster.
- **Ronin (Avengers: Endgame)** — BDS Art Scale 1/10, Clint Barton no traje preto/dourado de Ronin
  (Hawkeye pós-Snap), katana em riste (produto e traje distintos do Hawkeye padrão já existente na
  v3, que usa o traje azul/roxo com arco).
- **Iron Patriot & Rocket (Avengers: Endgame)** — Art Scale 1/10, conjunto de duas figuras (War
  Machine em armadura Iron Patriot + Rocket Raccoon montado nos ombros).
- **Pepper Potts em armadura Rescue (Avengers: Endgame)** — BDS Art Scale 1/10, voando em armadura
  azul/dourada.
- **Star-Lord (Avengers: Endgame)** — BDS Art Scale 1/10, decolando com jato nos pés. Única peça do
  lote com foto oficial de dimensões/escala publicada pelo fabricante (pessoa segurando a peça,
  31cm/12,2in de altura, 860g/1,8lb) — usada como capa da galeria e do hero da descrição, conforme
  regra padrão da skill.
- **Star-Lord (Avengers: Infinity War)** — BDS Art Scale 1/10, pose de pé atirando sobre base de
  discos de energia translúcidos (produto distinto do Star-Lord de Endgame acima).

**Black Panther propositalmente EXCLUÍDO deste gap-fill.** A galeria de fotos (`black-panther-gallery/`)
e a descrição HTML dele já existiam no repo desde o lote v2 original, mas a revisão v3 (ver seção
acima, "27/09/2026") registra que o dono pediu a remoção permanente desse produto ("Black Panther não
deve ser anunciado") — não é um personagem que ficou de fora por esquecimento. Os arquivos antigos
(`black-panther-gallery/`, `descriptions/iron-studios-black-panther-avengers-bds-art-scale-1-10.html`)
foram deixados no repo como estão (não referenciados por nenhuma linha da planilha), sem reintroduzir
o produto na v4.

**Dimensões**: exceto Star-Lord (Endgame), que tem foto oficial de dimensões medidas publicada pelo
fabricante (usada como valor real), as demais 11 peças usam dimensões **estimadas** por comparação
com estátuas Iron Studios BDS/Art Scale 1/10 de pose semelhante já catalogadas no lote (o site oficial
não publica ficha técnica em texto pra nenhum desses 12 produtos — só a imagem de dimensões quando
existe, e só existe pro Star-Lord Endgame neste grupo). Sinalizado aqui como estimativa, não medição
real.

Todas as 12 linhas seguem o mesmo padrão do resto do lote Avengers: Condition ID `3000` ("Excellent
condition, original box opened only for inspection"), Franchise `Avengers`, Theme `Movies`, Scale
`1:10`, Material `Polystone`, Best Offer ativado (`T`="true"), Duration `GTC`, preço (`K`) em branco.
Fotos: 5-12 fotos oficiais por produto (galeria completa do ironstudios.com, coluna `M`), todas já
verificadas como carregando (HTTP 200) via `raw.githubusercontent.com`. Descrições HTML seguem o
padrão ONTHEFIGURE já estabelecido (banner com logo, key features, barra de confiança, especificações,
shipping/handling, returns, aviso regulatório de colecionável adulto).

Validado: `python_calamine` confirma as 12 linhas com todos os campos esperados, `unzip -tq` sem
erro, `diff -rq` contra o arquivo original confirma que só `xl/worksheets/sheet2.xml` mudou, e
comparação linha-a-linha do XML bruto confirma que as linhas 1-34 (cabeçalho + os 30 produtos da v3)
permaneceram byte-a-byte idênticas.

**Roster final v4 (42 linhas, linhas 5-46):** os 30 produtos da v3 (ver seção acima) + Hulk (Infinity
War), Hulk (Endgame), Hulk Deluxe (Endgame), Falcon (Endgame), Winter Soldier (Endgame), Thanos
(Endgame regular), Nebula, Ronin, Iron Patriot & Rocket, Pepper Potts (Rescue), Star-Lord (Endgame),
Star-Lord (Infinity War).

## Produtos no lote "Batman: Arkham Knight" (2026-09-28)

Dono pediu "os produtos de arkham knight 1/10 do Batman da Iron Studios" sem foto de referência e
sem exclusões — pedido explícito pra achar o lineup OFICIAL COMPLETO que a Iron Studios já lançou
sob a linha licenciada do jogo **Batman: Arkham Knight** (Rocksteady, 2015), linha essa
**separada** da linha de quadrinhos/filmes "Batman" mais comum da Iron Studios (que já aparece em
outros lotes arquivados aqui, ex. Batman '89, Batman Returns, Batman: The Dark Knight, etc. — não
confundir).

**Pesquisa de roster**: `ironstudios.com/products.json` (paginado, 1087 produtos) filtrado por
"arkham" no título/corpo/tags retornou só **1 resultado ativo** (Two-Face, 126022) — o resto da
linha (lançada majoritariamente 2016-2018) já saiu do catálogo vivo do site oficial. Reconstruído o
lineup completo cruzando Sideshow Collectibles (revendedor autorizado oficial, item numbers
903995-904003 sequenciais), BigBadToyStore, Amazon, figureland.co.uk, woozymoo.com e
manofactionfigures.com — todos revendedores autorizados, cada produto com a descrição oficial da
Iron Studios confirmando "based on original 3D references from the game Batman: Arkham Knight" (ou
equivalente) antes de entrar no lote. `ironstudios.com.br` também verificado (catálogo genérico
gigante de multi-marcas, não achou nada de Iron Studios na linha Arkham Knight além do que já
tinha sido achado no site .com).

**13 produtos confirmados (linhas 5-17)**: Arkham Knight (o vilão original do jogo, 903995),
Batman &mdash; The Dark Knight DLC (skin alternativa inspirada em "O Cavaleiro das Trevas" de Frank
Miller, 903996), Batman &mdash; 89 DLC (skin alternativa inspirada no traje do filme de Tim Burton
1989, IS30018/INS00188), Two-Face (126022), Scarecrow (INS00201), Nightwing (IS35373), Penguin
(IS30012), Riddler (ISAS30045), Deathstroke (IS30064), Harley Quinn (903998), Joker (903999), Robin
&mdash; Tim Drake (904000), Batgirl (904003).

**Armadilha evitada — linhas "Arkham Knight" falsas encontradas na pesquisa**: Sideshow também
vende um "Riddler Deluxe &mdash; DC Comics Series #7" (909937) e um "Nightwing" mais recente
(914827, SKU vendor `DCCDCG128525-10`, ano 2025) que **parecem** parte da mesma linha pelo nome do
personagem, mas a descrição oficial de ambos confirma que são baseados nos **quadrinhos**, não no
jogo (sem menção a "3D reference from the game") &mdash; são relançamentos mais novos da linha de
quadrinhos comum. Ambos **excluídos** do lote. Da mesma forma, "Killer Croc Deluxe" (CCXP 2020
exclusive, `DCCDCG27920-10`) apareceu em buscas por "Arkham" mas é rotulado como "DC Comics" na
própria Iron Studios, sem confirmação de licenciamento do jogo &mdash; **excluído** por falta de
confirmação.

**Nenhum produto tinha a foto oficial de "dimensões/mãos segurando a peça"** (regra da capa) — essa
linha é anterior (2016-2018) ao início desse padrão de marketing da Iron Studios. Capa de todos os
13 é o melhor shot de estúdio disponível na galeria de cada revendedor. Galerias: 12-13 fotos para
os 6 personagens vendidos pela Sideshow (Arkham Knight, Batman DLC, Harley Quinn, Joker, Robin,
Batgirl), 4-6 fotos para os demais (Two-Face via CDN oficial ironstudios.com, os outros via
figureland.co.uk/woozymoo.com).

**Todos confirmados 1/10 Art Scale** &mdash; nenhum produto dessa linha encontrado em escala
diferente (1/6, Minico) nesta pesquisa.

**Personagens do elenco do jogo pesquisados e NÃO encontrados como estátua Iron Studios**: Oracle,
Azrael, Man-Bat, Firefly. Não confirmados como tendo recebido estátua Iron Studios nessa linha.

Franchise (`AP`, item specific) = `Batman` (valor confirmado na aba Aspects do template — "Batman:
Arkham Knight" não é um valor de enum válido ali). Na tabela de Specifications da própria descrição
HTML (texto livre), Franchise aparece como "Batman: Arkham Knight / DC Comics" pra deixar a
diferença clara pro comprador. Manufacturer = Iron Studios &mdash; Art Scale 1/10 (títulos oficiais
da linha usam só "Art Scale 1/10", sem prefixo "BDS"). Theme (`AX`) = `Video Games` (confirmado
valor válido na aba Aspects, condizente com o pedido do dono já que é uma linha licenciada de jogo,
não quadrinho/filme). Scale = 1:10, Material = Polystone em todas as 13. Preço (`K`) em branco
(padrão) e Best Offer ativado (`T`="true") em todas as 13 linhas. Todos Usado (Condition ID `3000`,
"Excellent condition, original box opened only for inspection") &mdash; confirmado explicitamente
pelo dono nesta sessão.

Dimensões: só altura confirmada com segurança pra maioria (largura/profundidade não publicadas
pelo fabricante pra essa linha mais antiga em nenhuma fonte consultada) &mdash; campo da descrição
HTML diz explicitamente que largura/profundidade não foram publicadas, em vez de inventar um
número. Peso do Riddler também não foi encontrado em nenhuma fonte consultada &mdash; campo diz
"Not published" na descrição.

Galerias: `arkham-knight-ak-gallery/`, `batman-dlc-arkham-knight-gallery/`,
`batman-89-arkham-knight-gallery/`, `two-face-arkham-knight-gallery/`,
`scarecrow-arkham-knight-gallery/`, `nightwing-arkham-knight-gallery/`,
`penguin-arkham-knight-gallery/`, `riddler-arkham-knight-gallery/`,
`deathstroke-arkham-knight-gallery/`, `harley-quinn-arkham-knight-gallery/`,
`joker-arkham-knight-gallery/`, `robin-arkham-knight-gallery/`, `batgirl-arkham-knight-gallery/`.
Descrições em `descriptions/iron-studios-<slug>-batman-arkham-knight-art-scale-1-10.html`.

## Revisão 2026-09-28 — +2 produtos (13 &rarr; 15 linhas): Batman (padrão) e Batman Deluxe

Dono baixou/achou 2 fotos de referência próprias de produtos que **não** estavam no lote original
de 13 (`images (4).jpeg` e `images (5).jpeg`, confirmadas visualmente pela sessão orquestradora
antes de pedir a pesquisa): a estátua **Batman padrão** dessa mesma linha Arkham Knight (pose de
planeio com a capa bem aberta, 26,2cm x 32cm impresso na própria foto) e a **Batman Deluxe** (pose
em pé sobre um pedestal, badge "IRON STUDIOS ART SCALE 1/10 DELUXE" visível na foto). Adicionados
como linhas 18-19, sem tocar nas linhas 5-17 (confirmado byte-a-byte idêntico via diff do XML bruto
da aba Listings antes/depois da edição).

**Batman (padrão, linha 18, SKU `IS-ARKHAM-BATMAN-STD`)**: não achado em nenhum revendedor com
item number próprio pesquisável diretamente (buscas por `903993`/`903994` no range sequencial da
Sideshow, ao lado de Arkham Knight 903995 e Batman DLC 903996, retornaram 404 — provavelmente o
item real usa um slug diferente do padrão numérico simples). Identificado e confirmado por
correspondência visual exata com a foto do dono via **GeekAlerts** (cobertura do lançamento oficial
Iron Studios, "Batman: Arkham Knight Batman 1:10 Scale Statue") e cruzado com **BigBadToyStore**
(a variante "Bronze Ver." SDCC 2017 exclusive do mesmo sculpt, mesmas dimensões 32cm x 26,2cm —
página do BBTS bloqueada pra scraping/WebFetch, 403, mas a dimensão apareceu em resultado de busca
indexado). Dimensões: **12.6in/32cm (H) x 10.3in/26.2cm (W)**, profundidade e peso não publicados
em nenhuma fonte consultada &mdash; campo da descrição diz isso explicitamente em vez de inventar.
Galeria com 9 fotos (`batman-arkham-knight-gallery/`): capa (`_0`) é a própria foto de dimensões
que o dono mandou (`images (4).jpeg`, salva localmente na sessão orquestradora, sem SKU/URL de
revendedor associado); as outras 8 vieram do GeekAlerts (ângulos frontais, perfil e closes de
busto), todas re-salvas como JPEG válido (o fetch original trazia como binário indistinguível, sem
alteração visual).

**Batman Deluxe (linha 19, SKU `IS-ARKHAM-BATMAN-DLX`)**: confirmado como produto genuinamente
diferente da estátua padrão (base maior, capa de tecido real, pose em pé em vez de planeio) via
múltiplas fontes independentes que batem entre si &mdash; Amazon ASIN `B07322NNH4` ("Iron Studios
Batman Arkham Knight Batman (Deluxe) 1/10 Art Scale Statue"), GeekAlerts, otakumode.com ("Painted,
non-articulated, 1/10 scale Polystone figure with real fabric cape and display stand") e
**figureland.co.uk** (revendedor UK, listagem própria com 5 fotos oficiais aprovadas com marca
d'água "BATMAN ARKHAM KNIGHT ... DELUXE ... IRON STUDIOS ART SCALE 1/10", confirmando **30cm/11.8in
de altura e 1kg de peso**). Base é um **cabeça de gárgula/águia gótica em bronze** &mdash; não um
"símbolo do morcego" como a hipótese inicial do dono sugeria (a foto batia com a descrição de outros
sites como "gothic eagle gargoyle" e "roof decoration"); corrigido na descrição HTML e aqui pra não
propagar a leitura errada. **Não foi encontrada foto de dimensões/mãos segurando a peça pra essa
variante em nenhuma fonte pesquisada** (BigBadToyStore 403 bloqueado, Amazon/EntertainmentEarth
bloquearam o fetch de conteúdo, Sideshow não tem página própria pra esse SKU específico) &mdash;
capa (`_0`) é a própria foto de referência que o dono mandou (`images (5).jpeg`), que já é um shot
de estúdio limpo e oficial, seguindo a regra de fallback da skill. Galeria com 8 fotos
(`batman-deluxe-arkham-knight-gallery/`): a foto de referência do dono, 2 do GeekAlerts e 5 do
figureland.co.uk (frente, costas, rosto, torso/cinto, base) &mdash; as 5 do figureland vieram como
PNG e foram convertidas pra JPEG real antes do commit (extensão `.jpg` já estava certa na URL, mas o
conteúdo binário original não era JPEG de fato; corrigido pra evitar problema de validação no eBay).

Ambos: Franchise (`AP`) = `Batman`, Theme (`AX`) = `Video Games`, Scale = `1:10`, Material =
`Polystone`, Manufacturer = `Iron Studios — Art Scale 1/10` (Deluxe leva "Art Scale 1/10 Deluxe" só
na tabela de Specifications da própria descrição, não no item specific). Preço (`K`) em branco e
Best Offer ativado (`T`="true") nas duas linhas, mesmo padrão do resto do lote. Ambos Usado
(Condition ID `3000`, "Excellent condition, original box opened only for inspection") — confirmado
que segue a mesma condição dos outros 13 itens do lote, sem pedir confirmação nova ao dono.

Arquivo ativo agora é `eBay-listing-BatmanArkhamKnight-bulk-v2.xlsx` em `~/Downloads/` (15 linhas,
5-19) — o `v1.xlsx` original de 13 linhas continua em `~/Downloads/` intocado, não foi sobrescrito.

## Marvel Comics line + Infinity Gauntlet Diorama + Spider-Man vs Villains Diorama (2026-09-28)

Lote de 37 produtos em `eBay-listing-MarvelComicsDiorama-bulk-v1.xlsx` (`~/Downloads/`), todos
comics-continuity (não-filme), fonte primária: crawl do `products.json` dos catálogos Shopify oficiais
`ironstudios.com` (US) e `ironstudios.com.br` (BR) — cada item confirmado por handle real antes de
entrar na planilha.

**Itens pedidos e excluídos por estarem confirmadamente não lançados ainda** (tag `coming_soon` /
`waiting-list` / `Em Breve` / `pre-order` no próprio catálogo oficial, ou preço-placeholder absurdo
tipo R$19.289.318,92 usado pelo site pra itens sem preço real definido):
- **Loki Laufeyson** (Marvel Comics) — BR: variantes "Oficial"/"PréVenda", preços-placeholder
  R$20.000/R$10.000, tag `Em Breve`.
- **Spider-Man Black** (Marvel Comics) — BR: mesma assinatura de placeholder (R$19.289.318,92),
  tag `Em Breve`.
- **Blade** (Marvel Comics) — US e BR: tag `coming_soon`+`waiting-list` (US) / `Em Breve` com
  variantes de preço-placeholder (BR).
- **Sandman** (Spider-Man vs Villains) — tag `coming_soon` explícita em ambos os mercados.
- **Scorpion** (Spider-Man vs Villains) — tag `coming_soon`+`waiting-list`, SKU vazio.
- **Vulture** (Spider-Man vs Villains) — handle prefixado `pre-order-`, ainda em pré-venda.

**Substituições dentro do próprio pedido** (mesmo personagem, fonte alternativa já lançada):
- **Kingpin**: a versão "Marvel Comics" pedida está em `Em Breve` (BR) / preço-placeholder R$100.000
  — usada em seu lugar a versão **"Kingpin — Daredevil: Born Again"** (BR, `estatua-kingpin-daredevil-born-again...`),
  já em estoque real (variante `available:true`, preço R$999,99), e que já fazia parte do próprio
  pedido como item separado.
- **Miles Morales** (Spider-Man vs Villains): a listagem US tinha tag `coming_soon` — usada a
  equivalente BR (`estatua-miles-morales-spider-man-vs-villains...`), sem essa tag, tags normais de
  catálogo ativo.

**Nota de verificação — Spider-Man (10th Anniversary)**: carrega uma tag legada `EM BREVE` no
catálogo BR, mas a variante está `available:true`, preço real (R$1.699,99) e tem tag adicional
`Reposição` (restock) — tratado como produto já lançado e temporariamente em reposição de estoque
no fabricante (não "ainda não lançado"), não como os itens excluídos acima. Mantido no lote com essa
ressalva registrada.

**Fotos de baixa quantidade (fonte oficial genuinamente pobre em imagens)**: `Dr. Strange —
Infinity Gauntlet Diorama` tem apenas 1 foto oficial publicada pelo fabricante (handle US
`statue-dr-strange-infinity-gauntlet-diorama-marvel-bds-art-scale-1-10-iron-studios`); `Dr. Strange
Deluxe` da mesma sub-linha tem apenas 2. Não há equivalente BR nem página alternativa com mais
fotos — abaixo do padrão de 4-12 fotos do resto do lote, mas são as únicas fotos reais existentes no
catálogo oficial no momento. Restante do lote variou de 6 a 10 fotos por produto (321 fotos reais no
total, todas hospedadas em `<slug>-gallery/`).

Todas as 37 linhas: Condition ID `3000` (Usado, "Excellent condition, original box opened only for
inspection"), Duration `GTC`, Best Offer `T="true"` (`U`/`V` em branco), preço (`K`) em branco,
Category ID (`C`) com fórmula `=FORMULA:...|261068` e cache correto em toda linha 6+, `A`/`D`/`Q`/`AO`
explícitos em toda linha (incluindo a 5), `BC="No"`, `BD="Licensed Reproduction"`, Material
(`AW`) = `Polystone` em todas. Validado: `unzip -tq` limpo, `diff -rq` mostrando só `sheet2.xml`
diferente do template original, diff de coluna-a-coluna de uma linha nova contra a linha de
referência Batman (row 17) com conjunto de colunas idêntico.

Galeria de validação (fotos base64-embutidas, sem link externo, nome de cada produto = Title exato
da planilha) salva em `/tmp/marvel-comics-diorama-gallery.html` (fora do repo — arquivo local
temporário pro dono conferir antes de preencher preço).

## Revisão 2026-10-23, v2 — ajustes pós-review do dono (5 lotes)

**Itens removidos a pedido do dono (sem estoque / fora do escopo pedido):**
- **TMNT**: tirado Leonardo/Donatello/Michelangelo/Raphael (versão "TMNT Movie"), Krang, e o "TMNT 1st Cover Set" regular (mantida a versão Signed Edition). 22 → 16 itens.
- **Harry Potter**: tirado Hermione Granger (Polyjuice). 5 → 4 itens.
- **Comics DC**: mantido só o Joker Deluxe, tirado Lobo e Harley Quinn. 3 → 1 item.
- **Comics Marvel**: mantido só Thor, Black Cat, Hulk, Captain Marvel, Punisher e Daredevil — tirado Spider-Man, Venom, Deadpool, Wolverine, Rhino, Juggernaut, Captain America e Doctor Octopus. 14 → 6 itens.
- **Power Rangers**: tirado Alpha 5 (mantido Alpha 5 Deluxe). 10 → 9 itens.

Todos os 5 arquivos reconstruídos com o processo cirúrgico validado (sem duplicata de linha no XML, ordem ascendente confirmada, só `sheet2.xml` diferente do template, Description/UPC/fotos preservados byte-a-byte nas linhas mantidas). Arquivos em `~/Downloads` e galerias de fotos (mesmos links de Artifact de antes) atualizados junto.

## Revisão 2026-10-23, v3 — TMNT: removida a última peça "Complete Set"

Dono pediu pra tirar também o "TMNT 1st Cover Set (Signed Edition)" — a única versão do Cover Set que tinha sobrado da v2. Lote TMNT final: 15 itens, todos avulsos (nenhum "Complete Set" restante). 16 → 15 itens.

## Revisão 2026-10-23, v4 — Harry Potter: Hermione Granger certa adicionada

O dono esclareceu: a Hermione que tínhamos tirado antes (Polyjuice) era a errada mesmo — mas isso deixou o trio incompleto (só Harry e Ron). A versão certa que completa o set é a **Hermione Granger "escola" (sem Polyjuice)**, SKU Sideshow 907850, UPC 602883135024 — não está mais no site oficial da Iron Studios (produto de 2021/2022, 20º aniversário de "Harry Potter and the Philosopher's Stone"), achada via Sideshow. UPC sequencial com Harry (602883135017) e Ron (602883135031) confirma que é a companheira certa do trio.

Adicionada como linha 9 na planilha (`C:MPN`/SKU usa o código da Sideshow, já que a Iron Studios não lista mais um código próprio pra esse item). Fotos (10) hospedadas em `hermione-granger-gallery/`. Nenhuma foto do catálogo é 100% de frente (a peça é esculpida em pose 3/4) — usada a mais frontal disponível com corpo inteiro, mesma lógica já documentada pra outros itens sem foto de frente verdadeira. Lote final: 5 itens (trio completo + a dupla do duelo).

## Revisão 2026-10-23, v5 — TMNT: 2 sets completos novos (Classic e Comics)

Dono pediu dois anúncios de "set completo" das 8 Tartarugas Ninjas já cadastradas (4 clássicas + 4 versão Comics), um pra cada estilo. **Importante: não existe SKU/barcode oficial da Iron Studios pra esses sets** — ao contrário do "T-Rex Attack Set" ou do "TMNT 1st Cover Set" (que são produtos reais do fabricante com código de barras próprio), aqui são 4 estátuas individuais vendidas separadamente pelo fabricante, empacotadas como kit pelo próprio vendedor. Por isso:
- `P:UPC` = "Does not apply" (honesto — não existe código real pra um bundle criado pelo vendedor)
- `C:MPN`/SKU = código interno criado (`SET-TMNT-CLASSIC4` e `SET-TMNT-COMICS4`)
- Fotos: reaproveitadas as 4 fotos de capa já hospedadas das estátuas individuais (uma de cada Tartaruga), sem precisar hospedar nada novo
- Descrição deixa claro que são 4 peças individualmente embaladas vendidas juntas como conjunto

Linha Comics Version: achado durante a pesquisa que é edição limitada de 100 conjuntos no mundo todo, exclusiva da loja da própria Iron Studios — incluído na descrição.

Lote TMNT final: 17 itens (15 avulsos + 2 sets).

## Correção 2026-10-23 — Power Rangers: Alpha 5 Deluxe removido (ficou faltando antes)

Na revisão anterior só tinha sido tirado o "Alpha 5" simples; o "Alpha 5 Deluxe" ficou passado por engano (atualizei o Excel mas esqueci de atualizar a galeria/GitHub). Corrigido agora: lote final sem nenhum Alpha, só os 8 Rangers. 9 → 8 itens.

## Novo lote 2026-10-26 — Professor X (Marvel Comics) + Hawkman 10th Anniversary (DC Comics)

Dois itens novos pedidos pelo dono a partir de links de pré-lançamento recebidos por e-mail da própria Iron Studios (campanha "CHEGOU!"). Ambos escala 1/10, linha "Comics"/Art Scale.

**Iron Studios Professor X Marvel Comics 1/10 Scale Statue Collectible** — inclui cabeça extra intercambiável com capacete de interface do Cérebro. **UPC com ressalva**: o código de barras no site BR da Iron Studios é claramente um placeholder de teste (`012345678910`, sequência 0-1-2-3...), já que o produto está em pré-lançamento (anunciado originalmente em 2019, chegando ao Brasil só agora). Pesquisado e usado o UPC real de uma versão equivalente já catalogada há anos pela Sideshow (SKU 912032, UPC 618231950713, mesma franquia "Marvel Comics - X-Men", mesmo tamanho ~18cm) — a ficha da Sideshow não lista o acessório do capacete do Cérebro explicitamente, mas as fotos oficiais do site brasileiro confirmam que o acessório existe de verdade nesta versão. SKU/MPN usa o mesmo código (912032) pela mesma razão (código do site BR também não parece real).

**Iron Studios Hawkman 10th Anniversary DC Comics 1/10 Scale Statue** — SKU e UPC reais confirmados direto no campo `barcode` do Shopify oficial (`091069` / `618231956753`), sem ressalva. Base diorama comemorativa de 10 anos da Iron Studios, inspirada em ruínas egípcias, com selo exclusivo. Foto de capa (escala/dimensão) tem marca d'água "Pending Approval" — única fonte disponível pra esse ângulo, mesma regra já aplicada a outros itens sem alternativa.

Ambos: Condição = Novo (pré-lançamento, sem possibilidade de ser usado), preço em branco. Fotos hospedadas em `professor-x-gallery/` (3 fotos) e `hawkman-gallery/` (9 fotos).

Galeria de validação: Artifact separado (fora do repo) — link enviado ao dono.

## Novo lote 2026-11-19 — Kit Mortal Kombat (4 estátuas em 1 anúncio, comprador específico)

| [`mortal-kombat-lote4-goro-raiden-subzero-scorpion-2026-11-19.xlsx`](mortal-kombat-lote4-goro-raiden-subzero-scorpion-2026-11-19.xlsx) | Kit Goro + Raiden + Sub-Zero + Scorpion (Iron Studios Art Scale 1/10, usados) num anúncio só | 1 linha (linha 5) | 2026-11-19 |

Preço US$ 1.354,50 = (500 + 330 + 320 + 300) − 13% de desconto prometido (US$ 1.261,50) + US$ 93 de frete extra (frete combinado: US$ 62 a 1ª figura + 50% = US$ 31 por figura adicional; o perfil de frete do anúncio já cobra os US$ 62). Handling time 10 dias úteis (coluna Max dispatch time + descrição), combinado com o comprador. UPC emprestado do Goro (602883134133) — o kit não tem código próprio. 4 fotos (uma capa de cada personagem). Os 4 anúncios individuais continuam ativos — encerrar quando o kit vender.

## Novo lote 2026-11-20 — ONTHEFIGURE mega-lote Iron Studios (35 anúncios, já subidos no eBay)

| [`onthefigure-mega-lote-iron-studios-2026-11-20.xlsx`](onthefigure-mega-lote-iron-studios-2026-11-20.xlsx) | Mega-lote Iron Studios (Geralt, BTTF2, LOTR, Marvel/DC Comics, Batman etc.) — 35 anúncios, todos usados, com preços já definidos pelo dono | 35 linhas (linhas 5–39) | 2026-11-20 |

Validado via galeria de fotos em Artifact antes de montar a planilha (link enviado ao dono, não arquivado aqui). Dois bundles (1 anúncio = várias estátuas): Set de 3 Orcs do Senhor dos Anéis, e Set Spider-Man/Venom/Spider-Gwen/Carnage (Raphael Albuquerque Art Scale 1:10). Subido no eBay pelo dono — 1 erro de validação (UPC inválido, faltando um dígito, no item Batman: The Dark Knight Returns 1/6 Diorama) corrigido depois do envio (UPC certo: 602883134805). [`onthefigure-mega-lote-RETRY-dark-knight-returns-2026-11-20.xlsx`](onthefigure-mega-lote-RETRY-dark-knight-returns-2026-11-20.xlsx) é o arquivo de reenvio só com essa linha ativa (as outras 34 ficam com Action em branco pra não duplicar o que já subiu com sucesso).

Itens ainda pendentes (não entraram neste lote, resolver depois): Jaspion, Robin '66, Shazam, Batman Black Version Deluxe, Batman Unleashed, Batman Esquadrão Suicida, Batman vs Superman (padrão e blindado), Spider-Man 1/10 genérico, Harley Quinn/Lobo/Dr. Octopus/Poison Ivy/Juggernaut solo/Homem Elástico/Psylocke/Pantera Negra (versões antigas não localizadas).

## Novo lote 2026-11-20 — Harley Quinn / Coringa / Batman (Esquadrão Suicida + Comics) + Lobo

| [`onthefigure_harley_batman_addendum_2026-11-20.xlsx`](onthefigure_harley_batman_addendum_2026-11-20.xlsx) | Harley Quinn DC Comics Série 1 (Ivan Reis), Harley & Coringa "Tango with Evil" (dupla), Coringa solo, Harley solo e Batman solo (os 3 últimos do Esquadrão Suicida 2016) | 5 linhas (linhas 5–9) | 2026-11-20 |
| [`onthefigure_harley_tango_RETRY.xlsx`](onthefigure_harley_tango_RETRY.xlsx) | Reenvio só da linha Harley & Coringa "Tango with Evil" — erro 248 (Database Server exception, genérico/temporário do eBay) no envio original | 1 linha | 2026-11-20 |
| [`onthefigure_lobo_ivan_reis_2026-11-20.xlsx`](onthefigure_lobo_ivan_reis_2026-11-20.xlsx) | Lobo — Ivan Reis — DC Comics — Art Scale 1/10 (sem UPC encontrado, só 1 foto disponível, peça do dono tem caixa completa) | 1 linha | 2026-11-20 |
| [`onthefigure-batch2-dc-marvel-plus-doctordoom-2026-11-25.xlsx`](onthefigure-batch2-dc-marvel-plus-doctordoom-2026-11-25.xlsx) | Batch 2 (DC/Marvel, 34 estátuas) + 2 Doctor Doom (Infinity Gauntlet e on Throne). Corrigido erro 21915469 (sem opção de frete): perfis de Shipping/Return/Payment estavam vazios. Fotos (104, nas pastas `*-gallery/`) e descrições (`descriptions/is-*.html`, uma por SKU) salvas neste repo. **✅ CONFIRMADO 25/11/2026: os 36 itens subiram com sucesso, estão ao vivo no eBay.** | 36 linhas (linhas 5–40) | 2026-11-25 (publicado) |

Esses 3 resolvem itens que estavam na lista de pendências do mega-lote principal: Harley Quinn (comics antiga), Lobo (comics antiga), e Batman Esquadrão Suicida (sem foto antes). Batman Suicida/Esquadrão Suicida já subiu com sucesso no eBay junto com os outros 3 da leva de Harley/Coringa/Batman — só a dupla Tango precisou de reenvio.

## Novo lote 2026-11-29 — Batman/Flash/DC Comics (Ivan Reis)/Jurassic World (28 itens)

| [`ironstudios-batman-flash-dc-jurassicworld-batch-2026-11-29.xlsx`](ironstudios-batman-flash-dc-jurassicworld-batch-2026-11-29.xlsx) | 28 estátuas Iron Studios pedidas pelo dono ao longo da sessão: 2x Batman Deluxe (Justice League 2017 Concept Store + CCXP Exclusive Bat-Signal com LED — confirmado serem 2 peças físicas distintas), Penguin (Batman Returns), 3x Flash (Movie, Alternate Ver., Ivan Reis), Black Adam (Ivan Reis), 2x Hawkman (Battle Diorama + DC Comics menor) + Hawkgirl Deluxe, Superman (Justice League), 2x Joker (Dark Knight Deluxe + Ivan Reis Série 1), 3x Wonder Woman (Justice League, Ivan Reis Série 3, Movie Deluxe a cavalo), 2x Blue (Dominion + Fallen Kingdom) + Blue and Beta Deluxe, T-Rex Attack (MiniCo Icons), Velociraptor (Lost World), Lobo, Deathstroke, Lex Luthor Deluxe (Ivan Reis), Green Lantern (Ivan Reis Série 4), Kilowog (Ivan Reis CCXP 2017), Wolverine (Marvel Comics Série 1, traje clássico), Captain America (Marvel Comics Série 4). Todos Usado (Condition ID 3000, "Excellent condition, original box opened only for inspection", caixa original confirmada em todas as peças). Preço em branco, Best Offer ativado. Fotos (28, uma por item) em [`ironstudios-batch-nov2026/`](../ironstudios-batch-nov2026/) — várias precisaram de correção no meio da sessão porque o link/fonte inicial estava errado (o dono corrigiu com fotos reais ou link certo caso a caso); ver galeria de validação usada durante a sessão para o histórico completo de correções. **⚠️ RISCO DE DUPLICATA — checar antes de subir**: (1) Lobo (Ivan Reis, DC Comics, Art Scale 1/10, sem UPC, caixa completa) tem especificação quase idêntica ao já arquivado em `onthefigure_lobo_ivan_reis_2026-11-20.xlsx` (linha acima, 2026-11-20) — pode ser a mesma peça física já anunciada; (2) Wolverine (traje clássico amarelo/azul) bate com o código 090020 já documentado no lote "X-Men" (`x-men-2026-09-27.xlsx`) como "versão 1/lançamento original" — também risco de duplicata. UPC confirmado em ~14 dos 28 itens (vários de fonte única, baixa confiança); o restante usa `P:UPC`="Does not apply" só depois de pesquisa real não encontrar nada. Validado: `unzip -tq` limpo, `diff -rq` só `sheet2.xml` diferente, Category ID (fórmula+cache 261068), `A`/`D`/`Q`/`AO` explícitos nas 28 linhas, linha-fantasma 5 limpa (`Action` em branco). | 28 linhas (linhas 6–33) | 2026-11-29 |
| [`miles-morales-vs-villains-2026-12-09.xlsx`](miles-morales-vs-villains-2026-12-09.xlsx) | Iron Studios Miles Morales — Spider-Man vs Villains Diorama — BDS Art Scale 1/10 (peça física do dono, identificada por foto). Reaproveita descrição/galeria (10 fotos oficiais) já preparadas num lote anterior (`marvel-comics-diorama-2026-09-28.xlsx`) quando o item ainda estava "coming_soon" nos EUA e acabou cortado do lote final — sem UPC/MPN confirmado (nunca foi encontrado, mesma lacuna de antes). Usado (Condition ID 3000), preço US$320 já preenchido pelo dono (pedido rápido, comprador já definido). | 1 linha (linha 5) | 2026-12-09 |
