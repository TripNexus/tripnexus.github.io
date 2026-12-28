# Tarifas de transportes: histórico de correcções

Registo, ronda a ronda, do que mudou na tabela `TRANSPORTES_DESTINO`
(`assets/js/transportes.js`) e porquê. A metodologia e o estado actual ficam em
[`TRANSPORTES.md`](TRANSPORTES.md); este ficheiro só cresce, para trás.

### Correcções em cidades que já cá estavam

Todas lidas na página do operador.

| Cidade | Estava | É | Nota |
|---|---|---|---|
| Lisboa | simples 1,85 € | **1,90 €** | |
| Lisboa | 24 h 6,90 € | **7,25 €** | |
| Lisboa | 24 h + CP 10,90 € | **11,40 €** | acrescentados o zapping, o cartão bancário e o diário com a Transtejo |
| Barcelona | simples 2,65 € | **2,90 €** | |
| Barcelona | T-casual 12,55 € | **13,00 €** | |
| Barcelona | Hola Barcelona 48 h e 72 h | **retirados** | a página anuncia «a partir de 12,50 €» e não os separa por duração |
| Budapeste | simples 450 Ft | **500 Ft** | |
| Budapeste | 24 h 2 500 Ft | **2 750 Ft** | |
| Budapeste | 72 h 5 500 Ft | **5 750 Ft** | |
| Viena | simples 2,60 € | **3,20 €** | nova estrutura tarifária a 1 de Janeiro de 2026 |
| Viena | 24 h 8,00 € | **10,20 €** | |
| Viena | 72 h 17,10 € | **extinto** | os passes de 48 h e 72 h deixaram de existir |
| Amesterdão | 24 h 9,00 € | **10,00 €** | |
| Amesterdão | 72 h 21,00 € | **21,50 €** | acrescentados os de 48 h e 7 dias |
| Amesterdão | Schiphol 5,90 € | **retirado** | é da NS, não do GVB |
| Porto | Andante 24 Z2 4,80 € | **5,35 €** | endereço trocado: o antigo era a página do capital social, não o tarifário |
| Porto | Z4 aeroporto 2,25 € | **2,30 €** | acrescentados o Andante 24 Z4 e os Andante Tour de 1 e 3 dias |
| Berlim | simples AB 3,80 € | **4,00 €** | |
| Berlim | diário AB 10,60 € | **11,20 €** | passe de 7 dias e tarifa do aeroporto retirados: não vêm nesta página |
| Praga | 30 min 30 CZK | **39 CZK** | |
| Praga | 90 min 40 CZK | **50 CZK** | |
| Praga | 24 h 120 CZK | **150 CZK** | |
| Praga | 72 h 330 CZK | **350 CZK** | |

### Correcções da ronda em navegador, a 30 de Agosto

Doze cidades que já tinham valores foram lidas pela primeira vez na página
do operador. Nenhuma delas tinha data de conferência: todas diziam
`2026-01-01`, que era o ano da tarifa e não o dia em que alguém foi ver.
Exactamente o hábito que este documento existe para acabar.

| Cidade | Estava | É | Nota |
|---|---|---|---|
| Paris | Ticket t+ 2,50 € | **2,55 €** | e passou a haver um segundo preço: 2,05 € no autocarro e eléctrico |
| Paris | Navigo Jour 12,00 € | **12,30 €** | |
| Paris | Navigo Semaine 31,60 € | **32,40 €** | |
| Paris | CDG 2,50 € | **14,00 €** | a nota dizia «tarifa única, incluindo de e para os aeroportos»; era o erro mais caro da tabela |
| Roma | Roma 24H 7,00 € | **8,50 €** | |
| Roma | Roma 72H 18,00 € | **22,00 €** | acrescentados o de 48 h (15,00 €) e o semanal CIS (29,00 €) |
| Roma | Leonardo Express 14,00 € | **retirado** | é da Trenitalia, não da ATAC |
| Nova Iorque | metro 2,90 USD | **3,00 USD** | |
| Nova Iorque | tecto semanal 34,80 USD | **35,00 USD** | acrescentado o do autocarro expresso (7,25 e tecto de 67) |
| Nova Iorque | «OMNY ou MetroCard» | **só OMNY** | o MetroCard deixou de se vender a 1 de Janeiro de 2026 |
| Nova Iorque | AirTrain JFK 11,15 USD | **retirado** | é da Port Authority, não da MTA |
| Londres | tecto diário zonas 1–2 8,90 £ | **8,90 £** | não mexeu; acrescentados o tecto semanal (44,70) e o Day Travelcard (16,60) |
| Londres | metro zona 1 2,90 £ | **retirado** | o «single fare finder» da TfL não chega a mostrar valores |
| Londres | Elizabeth line Heathrow 12,80 £ | **retirado** | pela mesma razão |
| Tóquio | passe 24 h 600 ¥ | **700 ¥** | |
| Tóquio | Narita Express 3 070 ¥ | **retirado** | é da JR East; o operador passa a dizer só Tokyo Metro, que é o que se conferiu |
| Istambul | viagem 27 ₺ | **46,20 ₺** | quase o dobro; lido no Metro İstanbul, que é quem os publica em HTML |
| Istambul | cartão 130 ₺ e M11 54 ₺ | **retirados** | não vinham em nenhuma página do operador; ficam ditos sem número |

E sete cidades que estavam em «só operador» passaram a ter preços, mais seis
que nem sequer estavam na tabela:

| Cidade | Estava | Agora |
|---|---|---|
| Valência | só operador | sencillo 1,50 € (zona A) e os passes SUMA T de 24, 48 e 72 h |
| Palma de Maiorca | só operador | 2,00 € urbano, 5,00 € o aeroporto |
| Estocolmo | só operador | simples 43 SEK, fecha a dúvida dos guias entre 42 e 43 |
| Manchester | só operador | 2,00 £ o autocarro, tectos de 9,50 e 41,00 £ |
| Hong Kong | só operador | Tourist Day Pass 75 HKD e a Airport Express a 120 |
| Kuala Lumpur | só operador | Rapid Kembara 25 e 55 MYR (o Kota, mais barato, é só para malaios) |
| Deli | só operador | tabela por distância e os cartões turísticos de 200 e 500 ₹ |
| Málaga | **sem operador** | EMT Málaga: 1,40 €, e 4,00 € o aeroporto |
| Lyon | **sem operador** | TCL: 2,10 € e os passes de 24, 48 e 72 h |
| Helsínquia | **sem operador** | HSL: 3,30 € na aplicação, 10,60 € o dia |
| Dubai | **sem operador** | RTA: nol Silver por zonas, 3,00 a 7,50 AED |
| Melbourne | **sem operador** | PTV: 2,85 AUD as 2 h, e o eléctrico grátis no centro |
| Frankfurt | **sem operador** | RMV: operador e ligação, ainda sem valores |

Duas coisas dignas de nota, porque não são «o preço subiu»:

**Lyon vem com data.** O guia tarifário que a TCL publica diz, na capa, «à
partir du 1er septembre 2026», dois dias depois desta ronda. São as tarifas
que vão entrar em vigor, e a nota da cidade di-lo por palavras, para que
ninguém as leia como as de hoje.

**Kuala Lumpur tem um passe que não serve.** O Rapid Kota custa 10 MYR ao
dia contra os 25 do Kembara, e era o que se poria aqui se não se lesse a
página até ao fim: diz «exclusively for Malaysians only». Um passe mais
barato que o utilizador não pode comprar é pior do que passe nenhum. A nota
visível ao utilizador, e não só um comentário no código, passou a dizê-lo.

### Correcções de Milão e Singapura, a 30 de Agosto

Estas duas tinham ficado de fora do âmbito da ronda em navegador, por já
terem valores na tabela; foram reconferidas a seguir, na própria página do
operador.

| Cidade | Estava | É | Nota |
|---|---|---|---|
| Milão | `url` truncado, `HowtogetaroundMilan.aspx` (404) | `HowtogetaroundMilanbypublictransport.aspx` | o endereço certo estava na própria raiz do sítio da ATM; só faltava o fim |
| Milão | passe de 3 dias 13,00 € | **15,50 €** | |
| Milão | nenhum | **carnet de 10 viagens, 19,50 €** | não vinha na tabela |
| Singapura | «viagem típica de metro» 1,50 SGD | **retirado** | era uma média inventada; a SBS Transit cobra por distância, como Hong Kong e Deli |
| Singapura | nenhum | **3 escalões por distância, de 1,28 a 1,90 SGD** | lidos na tabela oficial da SBS Transit, em vigor desde 27 de Dezembro de 2025 |
| Singapura | Singapore Tourist Pass 22,00 SGD | **retirado** | só encontrado em sítios de afiliados, nunca numa fonte oficial: fica sem número, por a regra «fontes secundárias não chegam» |

### Endereços partidos, que o utilizador via

Sete ligações «Ver tarifário oficial» davam **404**. Um tarifário certo atrás
de uma ligação morta não serve de nada, e nenhuma destas se via sem ir lá.

| Cidade | Dava 404 | Agora |
|---|---|---|
| Porto | `metrodoporto.pt/pages/389` | `metrodoporto.pt/pages/357` |
| Barcelona | `tmb.cat/pt/tarifas-metro-bus-barcelona` | `tmb.cat/en/barcelona-fares-metro-bus` |
| Milão | `atm.it/…/SceltaBiglietto.aspx` | `atm.it/en/Pages/default.aspx` |
| Berlim | `bvg.de/en/tickets-and-fares` | `bvg.de/en` |
| Singapura | `lta.gov.sg/content/…` | `lta.gov.sg/` |
| Munique | `mvv-muenchen.de/en/tickets-and-fares/` | `mvg.de` (é o MVG que opera a rede da cidade) |
| Bogotá e Auckland | caminhos apanhados na sondagem | raízes confirmadas |
| Porto | `metrodoporto.pt/pages/357` | `metrodoporto.pt/pages/287` (o antigo respondia 200 mas era a página do capital social, não o tarifário; ver a regra «200 não quer dizer página certa») |
| Milão | `atm.it/en/Pages/default.aspx` (200, não é o tarifário) | `HowtogetaroundMilanbypublictransport.aspx` (também descoberto na raiz; ver a correcção de 30 de Agosto acima) |

### Ronda por `curl`, a 31 de Agosto: 15 cidades confirmadas, 2 operadores novos

Sem navegador, só com `curl`, `achar.py` e pesquisa para achar operadores.
Todas as datas de confirmação ficaram em 2026-08-31.

| Cidade | Estava | Ficou |
|---|---|---|
| Funchal | operador, sem valores (`horariosdofunchal.pt`) | bilhete de bordo 2,05 €; Regional Turístico 13,75 a 36,00 € (24 h a 7 dias), na TIIM, o tarifário comum a toda a Madeira |
| Tenerife | operador, sem valores | Day Travelcard 10 €, 7 Days Travelcard 50 € (TITSA, Ten+); o avulso continua sem preço fixo, por depender de uma calculadora |
| Marselha | operador, sem valores | Carte 1 voyage 1,70 €, Carte 10 voyages (carnet) 15,00 € (RTM); o CityPass turístico ficou de fora, por só ter aparecido o preço de criança |
| Frankfurt | «só dá o preço no planeador» | Kurzstrecke 2,35 €, Einzelfahrt 3,80 €, Tageskarte 7,75 €, FrankfurtCard 1 dia 13,00 € (RMV, tarifa própria da cidade, zona 5000) |
| Munique | operador, sem valores | Einzelfahrkarte Kurzstrecke 2,10 €, Einzelfahrkarte «a partir de» 2,70 €, Tageskarte «a partir de» 7,00 € (MVG/MVV) |
| Cracóvia | operador, sem valores | bilhete de 30 min ou viagem única 6 PLN, diário zona I 20 PLN, 72 h zonas I+II+III 55 PLN (MPK Kraków) |
| Zagreb | operador, sem valores | 90 min 1,33 €, diário 3,98 €, 3 dias 9,29 € (ZET, pré-compra; ao condutor custa mais) |
| Dubrovnik | operador, sem valores | 1 hora pré-comprado 1,73 €, comprado no autocarro 2,50 €, diário 5,31 €, 3 dias 11,95 € (Libertas Dubrovnik) |
| Casablanca | operador, sem valores | Ticket Unitaire 8 dh (1 viagem) / 14 dh (2 viagens) (Casa Tramway) |
| Recife | operador, sem valores | Bilhete único (autocarro) 4,50 BRL, tarifa do metro 4,25 BRL (Grande Recife) |
| Bogotá | operador, sem valores | tarifa única, todo o dia, 3.550 COP (TransMilenio); o `url` também mudou, para a página certa do sistema de tarifas |
| Buenos Aires | operador, sem valores (`url` a redireccionar para o arquivo histórico da Cidade) | Subte, SUBE sem registar, 2.526 ARS (fonte trocada para a Secretaria de Transporte, `argentina.gob.ar`) |
| Santiago | operador, sem valores | autocarro 795 CLP, metro em horário valle 815 CLP (Red Movilidad); o metro muda de preço consoante a hora, dito na nota |
| Osaka | operador, sem valores | tarifa por distância, 190 a 390 ienes em 5 escalões, como Hong Kong e Deli (Osaka Metro) |
| Cidade do Cabo | operador, sem valores | tarifa por distância, tarifa Mover fora de hora de ponta, 15 a 46 ZAR consoante o escalão (MyCiTi) |
| Fortaleza | não estava na tabela | entrou como «só operador»: ETUFOR, achado por pesquisa. O valor (R$ 5,40 desde Janeiro de 2026) só apareceu em notícias e no anúncio da Prefeitura, nunca numa página oficial legível ao `curl`; sem fonte primária em texto, fica sem preço |
| Ponta Delgada | não estava na tabela | entrou como «só operador»: AzoresBus (Vale do Ave Açores), que tomou conta da rede de São Miguel a 1 de Setembro de 2025. A página de tarifários monta os preços em JavaScript |

Ficaram por resolver, ainda «só operador» ou pior: Sevilha (Cloudflare),
Nápoles (o `url` antigo dá 404; o novo, num portal Salesforce, monta tudo
em JavaScript), Oslo, Reiquiavique, Nice, Banguecoque e Hanói (todas
páginas em JavaScript, sem PDF alternativo achado) e Auckland (a tabela
por zona está numa imagem, só o tecto de gasto diário, 20 NZD, veio em
texto).

### Continuação da ronda por `curl`, ainda a 31 de Agosto: mais 4 cidades

Depois de fechar as 24 «só operador», a ronda foi a algumas das «sem
operador», atrás de operadores que ainda não tinham sido achados.

| Cidade | Estava | Ficou |
|---|---|---|
| Ibiza | não estava na tabela | entrou confirmada: ALSA, tarifa por escalão de distância, 1,70 a 2,60 € por cartão ou QR (2,40 a 3,60 € em dinheiro a bordo) |
| Santorini | não estava na tabela | entrou confirmada: KTEL Santorini, a maioria das linhas a partir de Fira a 2,20 €, incluindo a do aeroporto; ao porto de Athinios, 2,70 € |
| Marraquexe | não estava na tabela | entrou como «só operador»: ALSA (a mesma companhia de Ibiza e Casablanca), mas a página de tarifários para Marraquexe está partida no próprio sítio (`alsa.ma/en/marrakech/prices` dá «not-found»); o valor mais citado (4 DH) só veio de guias, nunca do operador |
| Doha | não estava na tabela | entrou como «só operador»: Qatar Rail / Doha Metro. O Visit Qatar (autoridade oficial de turismo) confirma um tecto de 6 QAR por dia; o preço da viagem avulsa (2 QAR, citado em vários guias) não veio confirmado numa página do operador, que recusou o `curl` |

Tentadas e sem resultado: Lima, Xangai e Pequim (sítios oficiais
inalcançáveis ou bloqueados ao `curl`, sem alternativa achada), Mumbai
(o operador BEST tem sítio, mas a página de tarifas de autocarro não se
achou nele) e Cidade do México e Cancún, ambas em domínios `.gob.mx`
bloqueados pela política de rede deste ambiente, não pelos próprios
sítios.

### Ronda das cidades sem aeroporto, a 31 de Agosto: 11 cidades confirmadas, 2 só operador

As viagens nacionais para cidades portuguesas sem aeroporto comercial
(`semAeroporto:true`, ver `data.js`) tornaram Coimbra, Aveiro, Guarda e
Covilhã pesquisáveis como destino, e a mesma ronda foi atrás de mais oito
cidades no mesmo caso: os distritos-capital do continente sem aeroporto
(Braga, Castelo Branco, Évora, Leiria, Portalegre, Santarém, Setúbal, Viana
do Castelo) e Beja, que tem aeródromo mas sem voos comerciais regulares.
Todas as datas de confirmação ficaram em 2026-08-31.

| Cidade | Estava | Ficou |
|---|---|---|
| Coimbra | não estava na tabela | entrou confirmada: bilhete de motorista 2,00 €; passe intermodal (SMTUC + Metro Mondego) de 1, 3 e 7 dias, 5,00 a 15,00 €, tarifário em vigor desde 30/04/2026 (SMTUC) |
| Aveiro | não estava na tabela | entrou confirmada: tarifa de motorista 2,00 €, ida e volta zona 1 2,05 €, bilhete turístico 1 e 2 dias 10,00 e 18,00 € (Aveiro Bus); preços de 2024, mantidos sem aumento em 2026 |
| Guarda | não estava na tabela | entrou confirmada: bilhete simples 1,30 €, pré-comprados (10 bilhetes) 10,00 € (ETUG); tarifário aprovado em 23/12/2025 |
| Covilhã | não estava na tabela | entrou confirmada: bilhete de bordo urbano 1,85 €, bilhete diário pré-comprado 4,35 € (Covilhã Mobilidade); a página oficial monta a tabela em JavaScript, os valores vieram do cartaz tarifário 2026 em PDF, da mesma empresa (Transdev) |
| Braga | não estava na tabela | entrou confirmada: bilhete de bordo (1 coroa) 1,55 €, pré-comprado digital 0,75 €, bilhete turístico 1 e 3 dias 3,35 e 8,05 € (TUB); tarifário em vigor desde 21/02/2026 |
| Viana do Castelo | não estava na tabela | entrou confirmada: bilhete a bordo 1,50 €, pré-comprado 1,00 €, bilhete de 1 e 3 dias 5,00 e 12,00 € (TUViana); serviço muito recente, cobrança física só arrancou a 13/04/2026, sem página de tarifário dedicada ainda achada, só o comunicado oficial da câmara |
| Leiria | não estava na tabela | entrou confirmada: tarifa de motorista 1,60 €, bilhete diário 3,65 €, pré-comprados (10 viagens) 9,50 € (Mobilis/Rodoviária do Lis); preços em vigor desde 1/01/2026 |
| Santarém | não estava na tabela | entrou confirmada: tarifa de motorista 1,70 €, pré-comprado 1,20 €, passe urbano mensal 10,25 € (Scalabus/RodoLeziria); preços em vigor desde 1/01/2026 |
| Setúbal | não estava na tabela | entrou confirmada: tarifa de bordo, Linha Próxima, 1,30 €, pré-pago 0,85 €, passe Navegante Municipal 30,00 € (Carris Metropolitana); a página oficial de tarifários ainda mostra os valores de 2025, o aumento de 2026 confirmado numa notícia da Lisboa Para Pessoas, com fonte na AMT |
| Castelo Branco | não estava na tabela | entrou confirmada: bilhete simples 1,10 €, bilhete diário 3,85 €, pré-comprado (10 viagens) 9,70 € (Mobicab) |
| Évora | não estava na tabela | entrou confirmada: bilhete de motorista 1,55 €, tarifa diária LinhAzul 1,20 €, pré-comprado (10 viagens) 6,10 €, passe urbano mensal 9,90 € (Trevo/E-BUS); valores da deliberação camarária de 17/12/2025, em vigor desde 1/01/2026 |
| Portalegre | não estava na tabela | entrou como «só operador»: SMAT. A página de tarifários diz «Atualizado em 19/01/2023»; sem confirmação de que os valores ainda são os actuais, fica sem preço |
| Beja | não estava na tabela | entrou como «só operador»: Rodoviária do Alentejo. O único tarifário urbano achado está datado de julho de 2025, um ano antes do aumento nacional de 2026 (2,28 %, AMT) que todos os outros operadores portugueses já reflectiam; sem versão 2026 confirmada, fica sem preço |

Bragança, Vila Real e Viseu, que passaram a cidades normais (com aeroporto
e código IATA real: BGC, VRL, VSE) nesta mesma ronda por terem serviço
aéreo comercial PSO da Sevenair, ficaram **sem operador**: ainda não se foi
à procura de quem opera os transportes públicos locais nestas três.

### Madrid reconferida, a 01 de Setembro: primeira cidade a sair do «por rever» desde sempre

Madrid tinha o `actualizado` posto a `2026-01-01`, o dia em que a tarifa
entrara em vigor, não o dia em que alguém a fora ver: o hábito exacto que
este sistema existe para acabar, por isso estava sempre marcada como «por
rever» desde o primeiro dia. A página institucional (`crtm.es/billetes-y-
tarifas`) só resume os preços como «Desde X €», sem discriminar por zona
ou duração; a fonte usada foi o Boletín Oficial da Comunidad de Madrid de
31/12/2025 (BOCM), com a tabela tarifária completa aprovada a 29/12/2025,
em vigor desde 1/01/2026.

| Cidade | Estava | É |
|---|---|---|
| Madrid | Bilhete simples (zona A) 1,50 € | **sem alteração** |
| Madrid | Bilhete de 10 viagens 12,20 € | **12,50 €** |
| Madrid | Abono turístico 1 dia (zona A) 8,40 € | **10,30 €** |
| Madrid | Abono turístico 5 dias (zona A) 26,80 € | **33,40 €** |
| Madrid | Suplemento de aeroporto (metro) 3,00 € | **sem alteração** |
| Madrid | Preço do cartão Tarjeta Multi 2,50 € | **sem alteração**, confirmado nas FAQ da mesma página |

Com isto, `node ferramentas/transportes.js` passa a mostrar «POR REVER:
nenhuma» pela primeira vez desde que este sistema existe.

### Bragança, Vila Real e Viseu, a 01 de Setembro: a última lacuna das cidades sem entrada

Estas três ficaram sem entrada em `TRANSPORTES_DESTINO` desde 31 de
Agosto, quando passaram de `semAeroporto:true` a cidades normais (por
terem voo comercial PSO real, da Sevenair). Eram as últimas três cidades
do site ainda por pesquisar.

| Cidade | Estava | Ficou |
|---|---|---|
| Viseu | não estava na tabela | entrou confirmada: bilhete de motorista (1 zona) 0,75 €, pré-comprado 10 viagens 6,65 €, bilhete turístico 1 e 3 dias 3,10 e 6,15 € (MUV); tarifário 2026 em vigor desde 1/01/2026 |
| Bragança | não estava na tabela | entrou como «só operador»: STUB. Página de tarifários em JavaScript, sem PDF alternativo achado |
| Vila Real | não estava na tabela | entrou como «só operador»: Urbanos de Vila Real (TUVR). Página de tarifários em JavaScript, sem PDF alternativo achado |

Viseu por pouco não ficou com um valor errado: o primeiro PDF achado
(`tarifas_muv.pdf`, ligado a partir da própria página da Câmara) dizia
«TARIFÁRIOS PARA 2021» no rodapé, cinco anos desactualizado; o segundo
(`web_tarifas_muv_2025.pdf`) dizia «TARIFÁRIOS 2025», já melhor mas ainda
não o corrente, sobretudo depois de o operador ter mudado em junho de
2025. Só o terceiro (`web_tarifario_muv_2026.pdf`, achado a listar os
ficheiros da página de tarifários e horários da Câmara, não por pesquisa)
tinha a data certa: «Em vigor a partir de 1 de janeiro de 2026». A lição:
um PDF ligado a partir de uma página institucional pode não ser o mais
recente que essa mesma instituição já publicou; vale a pena listar todos
os ficheiros da página, não só seguir a primeira ligação óbvia.

### Etapa 2, a 01 de Setembro: tarifário real da CP a partir do Porto

O `TARIFAS_CP` só tinha rotas com origem em Lisboa; Braga, Viana do
Castelo, Aveiro e Coimbra têm o Porto como aeroporto mais próximo
(`gatewayMaisProximo`), não Lisboa, por isso o troço terrestre da Fase 2
caía sempre na estimativa do autocarro em vez do preço real do comboio.
Faltava ler as tarifas com origem no Porto do mesmo PDF já usado
(`precos-intercidades-lisboa-porto-braga-guimaraes-valenca`), tentativa
que tinha ficado por fazer numa ronda anterior por o PDF listar todas as
estações da linha numa única tabela em cascata, sem repetir o nome da
origem em texto simples por cada bloco.

A tabela acabou por ceder a uma leitura por posição (pymupdf,
`get_text("dict")`, coordenadas x/y de cada palavra): o nome de cada
estação-destino e o preço da mesma linha alinham sempre à mesma coordenada
x, o que dá uma lista de linhas em ordem; e como esta é a matriz
triangular clássica de tarifário ferroviário (a origem N lista sempre as
estações a jusante da origem N-1, uma a menos de cada vez: 31, 30, 29...),
bastou partir essa lista em blocos de tamanho decrescente para saber a que
origem cada bloco pertence, sem precisar de ler as etiquetas verticais
(rodadas 90°) que o PDF usa para o nome da origem, que o extractor de
texto simples não conseguia posicionar com fiabilidade.

| Rota | Preço (2ª classe, bilhete simples ida) |
|---|---|
| Porto → Braga | 13,55 € |
| Porto → Viana do Castelo | 13,55 € |
| Porto → Aveiro | 13,55 € |
| Porto → Coimbra | 15,25 € |

O hash do PDF (`HASHES_CP`) não mudou desde a última leitura, por isso
manteve-se o mesmo.

### Lisboa → Porto, a 01 de Setembro: a rota que faltava no tarifário

Ao ler a tabela em cascata para as tarifas do Porto (secção anterior),
reparou-se que o mesmo PDF já continha a tarifa Lisboa-Porto, dentro do
bloco de origem Lisboa, e que nunca tinha sido levada para `TARIFAS_CP`.
É a rota doméstica mais pesquisada do país e ambas as cidades têm
aeroporto, por isso não passa pela Fase 2, mas o bloco «Ir por terra»
mostra-a sempre que o utilizador marcar comboio, aeroporto ou não.

| Rota | Preço (2ª classe, bilhete simples ida) |
|---|---|
| Lisboa → Porto | 28,05 € |

### Ronda das «só operador», a 01 de Setembro: 17 para 10

Sete cidades saíram de «só operador» para confirmadas, cada uma com uma
fonte diferente do problema original:

| Cidade | Estava | Ficou |
|---|---|---|
| Ponta Delgada | Página da AzoresBus em JavaScript, sem preços | Confirmada por outra rede: a Mini BUS da Câmara Municipal (só a cidade, linhas C e D), com página estática e datada; bilhete de bordo 0,50 €, pré-comprado 10 viagens 4,00 €. A AzoresBus (rede de toda a ilha de São Miguel) continua sem tarifário confirmado |
| Reiquiavique | Página inicial sem preços | Achada a página real de preços (`/en/store/pricing`, não ligada da página inicial); bilhete simples 690 ISK, passe de 30 dias 12.000 ISK |
| Fortaleza | Página institucional da ETUFOR sem tarifa nenhuma | Confirmada por cobertura jornalística especializada em transportes (sete órgãos noticiaram o mesmo reajuste): passagem inteira 5,40 R$ desde 1/01/2026 |
| Nice | Página inicial sem preços | Achado o Guide des tarifs em PDF, edição de Agosto de 2026, ligado a partir de «Titres et tarifs»; Solo 1 voyage 1,70 €, Pass 1 jour 7 € |
| Sevilha | Site da TUSSAM atrás de verificação anti-bot (continua bloqueado) | Confirmada por duas fontes jornalísticas independentes: uma subida de tarifário de Julho de 2025 que excluiu explicitamente o Billete Univiaje (ficou nos 1,40 €), e uma proposta de nova subida (1,50 €) que em Janeiro de 2026 ainda não estava aprovada |
| Oslo | Página da Ruter em JavaScript, sem preços | Só se confirmou parcialmente: o passe de 30 dias (805 kr, zona 1), pelo comunicado oficial da subida anual de preços. O bilhete avulso não se achou em nenhuma fonte estática |
| Bragança | Sem entrada (achada na ronda anterior, ainda sem valores) | O STUB é gratuito para toda a população desde a pandemia; confirmado indirectamente (não há declaração directa de 2026, mas uma reportagem de Junho de 2026 sobre o plano de mobilidade do concelho, já sob o executivo actual, descreve o serviço em detalhe sem mencionar tarifa nenhuma) |

Duas cidades ficaram bloqueadas pela política de rede deste ambiente, não
pelos dados: `rodalentejo.pt` (Beja) e `vamus.pt` (Faro) devolvem 403 do
proxy por não estarem na lista de hosts permitidos, não do site em si.
Vila Real e Portalegre continuam com tarifário só em JavaScript, sem PDF
alternativo achado, tal como já se tinha confirmado numa ronda anterior.

### Ronda das «só operador», a 04 de Setembro: 39 para 33

`vamus.pt` (Faro) já não está bloqueado pelo proxy desta sessão: o
403 anterior era mesmo da política de rede, não do site. Seis cidades
ficaram confirmadas nesta ronda, cada uma verificada de forma
independente antes de entrar (imagem lida a olho, texto da página
oficial conferido a `grep`, nunca só o relatório da pesquisa):

| Cidade | Estava | Ficou |
|---|---|---|
| Vila Real | Tarifário «só em JavaScript» (ronda anterior) | Afinal não é JavaScript: as tabelas estão embutidas na página como imagens PNG em base64, descodificadas e lidas a olho. Confirma «ajustamento tarifário com efeitos a 1/01/2026»: bordo 1,25 €, ida e volta 2,30 €, mensal 29 € |
| Faro | Bloqueado pelo proxy (403) | `vamus.pt` já acessível. O PDF de tarifas (`Tarifas_VAMUS_01-01-2023_v3.pdf`) tem uma tabela de zonas quilométricas para toda a rede do Algarve, mas nenhuma linha corresponde claramente a «até 2 km»: a tabela começa em «3 e 4 km», e uma primeira leitura do texto extraído embaralhou as colunas e atribuiu mal os números a essa zona. Corrigido a tempo: fica só o «Passe Algarve» (40 €/mês, toda a rede excepto AeroBus), citação directa de um comunicado oficial da AMAL de 21/08/2025 |
| Nápoles | Site novo (Salesforce) sem preços estáticos | Achado o domínio legado `www2.anm.it`, ainda oficial, com a tabela tarifária como imagem (`tabella_tariffe_05_24.jpg`); lida a olho em duas metades ampliadas para confirmar cada linha: corsa singola A 1,30 €, B integrado 1,80 €, giornaliero integrado 5,40 €, mensile integrado 42 € |
| Bucareste | Fontes jornalísticas contraditórias (7 a 18 lei) | `stbsa.ro` redirecciona para o domínio actual `stb.ro`; a página oficial de tarifário («Tarife») resolve a contradição, confirmada por `grep` directo ao HTML: 3 lei (só superfície, 90 min), 7 lei (com metro, 120 min), «Card călătorie turist» 20 lei (24h) / 40 lei (72h, integrado com o comboio do aeroporto) |
| Hanói | Página em JavaScript, sem preços estáticos | A página embute dois avisos oficiais em imagem, um por linha (2A e 3.1), decisão do Comité Popular de Hanói de Agosto de 2025: bilhete avulso 9.000-19.000 VND consoante a distância, diário 40.000 VND, mensal (preço geral, não o reduzido de estudante) 280.000 VND. As duas linhas partilham a mesma tabela de diário/semanal/mensal |
| Auckland | Tabela por zona só numa imagem/widget (ronda anterior) | Afinal está em texto simples, só que dentro de um atributo `table-data` (JSON) de um componente da página, que um `curl` normal não lê como tabela visível; achada com uma pesquisa de texto à volta do valor já confirmado do tecto («$0.95»). Confirmados os preços com AT HOP e a dinheiro, para 1 zona e para 4+ zonas |

Ficaram sem preço, com a razão registada no comentário de cada entrada:
**Portalegre** (a página da SMAT continua com o mesmo carimbo
«Atualizado em 19/01/2023», confirmado de novo por `grep` ao HTML: um
preço com quase quatro anos não passa no crivo deste site) e **Beja**
(os únicos PDFs achados continuam datados de Julho de 2025, antes do
ajuste nacional de Janeiro de 2026; um terceiro ficheiro sugerido pela
página, «urbanas 2025.pdf», está morto, redirecciona para a página
inicial). **Telavive**, **Doha**, **Banguecoque** e **Malé** continuam
sem página oficial acessível ou sem tabela estática nesta ronda.

### Ronda das «só operador», segunda do dia, ainda a 04 de Setembro: 33 para 27

A pesquisa inicial desta ronda (duas buscas paralelas) correu num
ambiente com o acesso à rede mais limitado do que esta sessão: várias
páginas oficiais deram `EGRESS_BLOCKED` à ferramenta de pesquisa, que
teve de se apoiar em notícias que citam a fonte primária, em vez da
própria página. Isso tornou a reconferência ainda mais necessária do
que o costume, e apanhou dois problemas antes de chegarem ao site:

- Os números reportados para **San José** (tarifas específicas
  San José-Alajuela 735 ₡, -Cartago 670 ₡, -Heredia 520 ₡) não estavam
  no artigo citado como fonte: lendo o artigo directamente, ele fala
  de milhares de tarifas arredondadas ao múltiplo de 10 colones mais
  próximo, sem as listar rota a rota. Não se confirmou o número por
  nenhuma outra via, e a ARESEP regula milhares de tarifas por rota
  numa tabela montada em JavaScript (widget Kendo, sem endpoint de
  dados visível), por isso continua sem preço.
- Para **Tegucigalpa**, a única notícia com um número claro (13
  lempiras) tem data de 13/08/2025: é sobre uma extensão orçamental do
  subsídio de transporte só até finais de 2025, mais de um ano antes de
  hoje, sem confirmação de que o valor continua em vigor. `transporte.
  gob.hn` continua sem responder (esgota sempre o tempo limite).

Em contrapartida, ler as páginas oficiais directamente (em vez de
confiar no relatório da pesquisa) recuperou duas cidades que a
pesquisa tinha dado como sem solução:

| Cidade | Estava | Ficou |
|---|---|---|
| Abuja (AUMTCO) | A pesquisa desta ronda não achou nenhum número | A própria página `aumtco.abujainvestments.com` tinha, afinal, uma tabela de «Bus Routes and Fares», 32 rotas, preço com e sem cartão. Usa-se o mais baixo, comum a 12 das 32 rotas: 75 NGN (cartão) / 100 NGN (dinheiro) |
| Islamabad | A pesquisa achou Rs 30 para o Metrobus, mas com confiança moderada (o site oficial recusou o `curl` da pesquisa) | Lida directamente a página inicial da PMA: a política de tarifas separa claramente o Metrobus (BRT Rawalpindi-Islamabad, Rs 30 por viagem, tarifa única) da Orange Line de Lahore (essa sim por distância, Rs 25-45), o que resolve a confusão de rondas anteriores entre vários valores |

As restantes três cidades confirmadas nesta ronda vieram já bem
sourced da pesquisa inicial, e a reconferência directa bateu certo
palavra por palavra com o que foi reportado:

| Cidade | Estava | Ficou |
|---|---|---|
| San Salvador | Tarifa por rota, sem valor único | Achada a folha Excel oficial com as 1430 tarifas por rota, ligada da ferramenta de consulta do VMT (`tarifariociudadano.vmt.gob.sv`). O valor mais comum de cada tipo: autocarro 0,20 USD (157 das 1095 rotas, de longe o mais frequente), microbus 0,25 USD (195 das 335, mais de metade); este último corrige o 0,31 USD que a pesquisa tinha reportado, que não era o valor dominante |
| Marraquexe | Operador ALSA, página de tarifário morta | Confirmado por que estava morta: a ALSA deixou de operar a rede a 14/12/2025, ao fim de 26 anos, substituída pela Supratours (ONCF). Sem página de tarifário do novo operador, mas a imprensa económica marroquina (LesEco.ma, 27/08/2026) cita, com aspas directas, o bilhete: 5 dirhams, só dinheiro a bordo |
| Windhoek | Fontes contraditórias sobre se o pagamento em dinheiro tinha sido descontinuado | A página oficial de perguntas frequentes está viva, com a mesma frase de sempre: os dois métodos continuam activos, smartcard 8,50 NAD, dinheiro 9,50 NAD. A notícia que alegava a descontinuação já dá 404 |
| Victoria (Seicheles) | Página antiga (`sptc.sc/faq/`) morta | O site foi redesenhado; achada a página actual (`sptc.sc/cards/`) com um «Visitor Travel Card» pensado mesmo para turistas: viagens ilimitadas por 1, 4 ou 8 dias (100/198/363 SCR, com o equivalente em euros já convertido na própria página). A tarifa normal por viagem, para quem mora lá, continua sem confirmação clara numa página viva |

Ficaram sem preço, com a razão registada no comentário de cada
entrada: **San José** e **Tegucigalpa** (ver acima), **Nairóbi** (os
matatus não têm tecto oficial actual e claro publicado pela NAMATA) e
**Vienciana** (`vientianebus.org.la` continua sem resolver DNS de
qualquer computador; a única fonte com número era uma tarifa
promocional de crise de combustível, válida só de 23/03 a 30/05/2026 e
já expirada há mais de três meses).

### Ronda das «só operador», terceira do dia, ainda a 04 de Setembro: 27 para 23

Terceira ronda no mesmo dia, a pedido do utilizador ("vai tentando aos
poucos"), desta vez restrita de propósito às 9 cidades ainda por
tentar com regulador formal plausível (Cancún, Acra, Asgabate, Ulã
Bator, Rangum, Nadi, Koror, Port Moresby, Apia): as restantes 18
«só operador» já tinham sido tentadas sem sucesso nas duas rondas
anteriores, ou são redes informais tipo matatu sem tarifário oficial,
como Nairóbi já demonstrara. Rendimento mais baixo do que nas rondas
anteriores (4 de 9), como se previa.

A primeira pesquisa desta ronda (Cancún/Acra/Asgabate/Ulã Bator/
Rangum) correu com o WebFetch bloqueado para todos os domínios
testados; os números vieram só de sínteses da pesquisa web, sem
leitura directa da página. A reconferência foi por isso ainda mais
decisiva do que nas rondas anteriores:

| Cidade | Reconferência |
|---|---|
| Nadi, Fiji | Confirmado directamente: baixado o PDF oficial da FCCC (`Final-Authorisation-of-Fares-and-Charges-for-Omnibus-Services.pdf`, emitido 31/08/2026) e lido o texto extraído. Tabela «SCHEDULE 1: OMNIBUS FARES FOR ALL ROUTES IN VITI LEVU», Stage 1 = 1,02 FJD, bate certo palavra por palavra |
| Port Moresby, PNG | Confirmado directamente: baixado o PDF da Gazeta Nacional G21 (60 páginas, digitalizado sem camada de texto) e renderizada a página 4 como imagem para ler a olho. «SCHEDULE A: MAXIMUM PMV FARES - URBAN ROUTES», National Capital District: 1,60 PGK máximo, 0,80/1,20 concessões, bate certo |
| Apia, Samoa | Confirmado directamente: baixado o PDF de 17 páginas da LTA (texto simples) e lida a página 7. «BUS FARES – UPOLU», zona Apia: 1,30 WST, bate certo |
| Rangum (Yangon) | Os sites `.gov.mm` recusaram o `curl` (403) outra vez, mas confirmado por duas fontes de imprensa independentes entre si (`myanmarnews.net` e `news.myantrade.com`, esta em coreano), ambas citando o YRTC pelo nome pela mesma conferência de imprensa: 200→300 kyat (centro), 400→600 kyat (periferia), em vigor desde 1/09/2026 |
| Koror, Palau | A fonte mais recente (Island Times, Julho/2025) confirma 1 USD/viagem, mas fica a mais de um ano da data desta verificação sem reconfirmação; um artigo de Abril/2026 sobre uma «Fase 2» do serviço não repete o valor. Fica sem preço por essa razão, não porque o valor pareça errado |
| Ulã Bator, Mongólia | A fonte inicial (dois artigos da MONTSAME, agência estatal, ambos de Janeiro/2025) confirma uma reforma para 1000 MNT/4 viagens diárias, achada e lida directamente (`ayauk.gov.tm`... não, `transport.ub.gov.mn`, cujo certificado TLS afinal não corresponde ao domínio, impossível de ler directamente). Mas uma pesquisa adicional devolveu um indício contraditório («47,4% dos passageiros pagam 500 MNT»), sem forma de saber qual descreve o sistema hoje. Fica sem preço |
| Cancún, México | O IMOVEQROO negou publicamente (24/11/2025) qualquer aumento na rede tradicional, mas o novo sistema MOBI (em implementação rota a rota) já tem tarifa oficial anunciada (15 MXN geral, 10 MXN social). Sem saber que rotas já mudaram para o MOBI, não há forma de dizer qual tarifa se aplica hoje a uma rota qualquer. Fica sem preço |
| Acra, Gana | Nem a MMTL (`mmt.gov.gh`, `mmtgh.com`) nem a GPRTU publicam tarifário consolidado online; o GPRTU fixa só percentagens de ajuste, os valores ficam afixados fisicamente nas estações. Uma nova subida de 30% foi pedida ao Ministério dos Transportes a 3/09/2026, ainda por decidir |
| Asgabate, Turquemenistão | A secção de tarifário do site oficial (`ayauk.gov.tm`) continua inacessível nesta sessão; o valor mais citado (0,50 manat) só aparece em sites de turismo, nunca numa fonte oficial |

### Primeira ronda de reconfirmação por prazo, a 29 de Setembro de 2026

Não é uma ronda «só operador»: são 30 cidades que já tinham tarifas
confirmadas (lote de 19 e 24 de Agosto), agora fora do prazo de 30 dias
de `TRANSPORTES_REVISAO_DIAS`. Três pesquisas em paralelo, uma por lote
de 10 cidades, cada uma com instrução de citar o texto exacto da fonte,
nunca confiar em memória; as quatro mudanças relatadas foram depois
reconfirmadas eu próprio, directamente na fonte, antes de entrarem no
ficheiro.

| Cidade | Estava | É | Nota |
|---|---|---|---|
| Edimburgo | autocarro 2,00 £ | **2,40 £** | subida de 22/02/2026, confirmada em `lothianbuses.com/tickets/` |
| Florença | 90 min antes 1,70 € / a bordo 2,50 € | **2,00 € / 3,00 €** | tarifário «Nuove tariffe AT 2026», em vigor desde 1/08/2026, confirmado no site e no PDF oficial |
| Bruxelas | avulsa 2,60 € / dia 8,00 € | **2,70 € / 9,50 €** | reestruturação para «Brupass»; tarifa por aproximação (2,40 €) sem alteração |
| Copenhaga | simples 30 DKK | **24 DKK** | preço mais baixo confirmado em `publictransport.dk/tickets/single-tickets` |

Três correcções de proveniência, sem alteração de preço:

| Cidade | Problema | Correcção |
|---|---|---|
| Veneza | `url` guardado (`integrated-fares-0`) nunca teve os preços destes bilhetes, só tarifários combinados com outros operadores | Trocado para `avm.avmspa.it/en/content/venice-urban-services-0`, a página certa do mesmo operador, com os 5 preços confirmados |
| Varsóvia | Os dois bilhetes guardados como «zona 1» são afinal «zona 1+2»; existe uma versão de 24 h só da zona 1, mais barata (15 zł), que não estava representada | Preço confirmado, etiqueta corrigida para «zona 1+2» |
| Salvador | O domínio antigo `ccrmetrobahia.com.br` passou a redireccionar (301) para `trilhos.motiva.com.br`, rebranding do operador de «CCR» para «Motiva» | `url` e `fonte` actualizados para o domínio novo; tarifa (R$ 4,10) sem alteração |

25 cidades ficaram sem alteração nenhuma, só com a data de `actualizado`
posta em 29/09/2026: Ponta Delgada, Lisboa, Porto, Barcelona, Dublin,
Berlim, Hamburgo, Amesterdão, Zurique, Genebra, Budapeste, Atenas,
Miami, Los Angeles, São Francisco, Orlando, Boston, Toronto, Montreal,
São Paulo, Rio de Janeiro, Sydney, e as três acima (Veneza, Varsóvia,
Salvador).

**Viena ficou por rever.** A página antiga (`news/new-fare-structure-
from-1-january-2026`) dá erro 404. As páginas de bilhetes que restam
(`tickets/single-journey`, `tickets/24-hours-vienna`,
`tickets/7-days-vienna`) mostram preços «from X» sem indicar se é
tarifa normal ou reduzida; a tabela completa está atrás de um login na
loja da WienMobil (`shop.wienmobil.at`), que não foi possível passar
mesmo com um browser real. Três jornais austríacos (meinbezirk.at,
heute.at, exxpress.at) confirmam os valores já guardados (3,20 € /
10,20 € / 28,90 €) como a tarifa normal de 2026, mas por não serem
fonte primária directa, `actualizado` não foi tocado: fica «por rever»
para a próxima ronda tentar de novo. `url` foi trocado para a página
que ainda está viva (`tickets/single-journey`), em vez da que dá 404.

A partir desta ronda, esta reconfirmação passa a ser semanal e
automática (Rotina agendada às segundas-feiras, 07:47 hora de Lisboa;
ver a secção «A ronda semanal» em [`TRANSPORTES.md`](TRANSPORTES.md)).

### Segunda ronda semanal, a 05 de Outubro de 2026: a dimensão real do problema

Primeira vez que a Rotina correu sozinha. A lista «por rever» não tinha
30 cidades como na semana anterior: tinha **cerca de 200**, quase toda
a tabela de tarifas confirmadas (o lote de 19-24 de Agosto e, sobretudo,
o grande lote das capitais do mundo de 3-4 de Setembro foram todos
confirmados dentro de poucos dias um do outro, por isso envelhecem
também quase todos juntos). Não é possível reconfirmar 200 cidades por
semana com o rigor que este projecto exige (ler a fonte primária, nunca
confiar de cabeça); por isso esta ronda tratou só o lote mais antigo,
as 21 cidades a 36 dias, e deixou o resto para as próximas semanas,
como o próprio texto da Rotina já previa («trata um lote razoável...
deixa o resto para a próxima semana, sem problema»).

**18 de 21 reconfirmadas, sem alteração de preço**, só a data mudou:
Paris, Lyon, Londres, Manchester, Roma, Milão, Praga, Estocolmo,
Helsínquia, Istambul, Dubai, Nova Iorque, Tóquio, Hong Kong, Singapura,
Kuala Lumpur, Deli, Melbourne. Duas pesquisas em paralelo (10 e 11
cidades), com instrução de citar o texto exacto da fonte; em metade
destes casos os sítios oficiais (`hsl.fi`, `tokyometro.jp`,
`transport.vic.gov.au`, `myrapid.com.my`, `delhimetrorail.com`)
bloquearam todos os pedidos automáticos (desafio Cloudflare/Akamai/
Incapsula), e os valores foram confirmados por fontes jornalísticas
independentes e consistentes entre si (incluindo, para Melbourne, um
comunicado oficial do governo de Victoria sobre a promoção de metade
do preço em vigor até 1 de Janeiro de 2027). Tentei eu próprio voltar
a aceder a dois destes sítios (HSL e Tokyo Metro): continuam
bloqueados, confirmando que não é uma falha de rede do lado da
pesquisa.

**3 cidades ficaram por rever, por bloqueio técnico**: Málaga, Valência
e Palma de Maiorca. Os três sítios espanhóis (`emtmalaga.es`,
`metrovalencia.es`, `emtpalma.cat`) recusaram todos os pedidos, de
vários tipos (WebFetch directo, curl com vários user-agents, Wayback
Machine); tentei eu próprio outra vez, sem sucesso. Para Palma há um
indício real de subida (câmara aprovou subir o bilhete urbano/porto de
2 € para 3 €, mas sem confirmação se já está em vigor); por isso
`actualizado` não foi tocado em nenhuma das três, para o site continuar
a avisar o utilizador até se conseguir ler a fonte.

Duas correcções de proveniência, sem alteração de preço: Hong Kong
(o `fonte` antigo já não tem o Tourist Day Pass, que passou para
`day_pass_tourist.html`, confirmado directamente) e um aviso novo em
Londres (a GLA já aprovou, pela decisão MD3517, subir o autocarro para
1,85 £/5,55 £/26,10 £ a partir de 1 de Novembro de 2026; os valores
actuais ainda estão correctos, mas a próxima ronda de Novembro já vai
precisar de os mudar).

**Cerca de 180 cidades ficam por rever para as próximas semanas**, a
maior parte ainda na mesma faixa de 31 a 35 dias (confirmadas quase
todas entre 3 e 4 de Setembro). Ao ritmo de ~20 cidades por semana, a
fila deve demorar uns meses a esvaziar; depois disso, como os lotes
originais deixam de estar concentrados em datas tão próximas, as
rondas seguintes devem voltar a ser pequenas, parecidas com a primeira
semana (30 cidades).

### Terceira ronda semanal, a 12 de Outubro de 2026: 18 cidades, e uma correcção antiga encontrada

Tratado o lote dos 42 dias (cidades portuguesas pequenas e algumas
europeias), mais nova tentativa nas quatro que ficaram por rever nas
duas semanas anteriores.

**17 cidades reconfirmadas sem alteração de preço**, só a data mudou:
Funchal, Aveiro, Guarda, Braga, Viana do Castelo, Leiria, Santarém,
Castelo Branco, Évora, Ibiza, Tenerife, Marselha, Munique, Frankfurt,
Cracóvia, e duas com um pormenor à parte: Coimbra (preço confirmado,
mas o `fonte` apontava para o PDF de Abril; trocado para a versão de
1 de Outubro, mais recente, encontrada na mesma página) e **Viena**,
que finalmente saiu de «por rever» ao fim de 3 semanas bloqueada: a
página oficial continua atrás de um desafio Radware, mas o factsheet
oficial da Wiener Linien («Tarifanpassung/09.2025», publicado pela
própria empresa) confirma os três valores já guardados (3,2 € / 10,2 € /
28,9 €) directamente, sem intermediários jornalísticos desta vez.

**1 correcção de dados antiga, não uma subida de preço**: Covilhã. O
valor guardado para o «Bilhete diário urbano pré-comprado» (4,35 €)
estava trocado com o de um produto diferente, o bilhete combinado
urbano+suburbano. Visto directamente na imagem do PDF oficial (a
extracção de texto embaralhava a tabela, por isso renderizou-se a
página e leu-se a olho): o bilhete urbano sozinho custa 3,70 €, o
combinado é que custa 4,35 €. Corrigido para 3,70 €; o erro já vinha
de quando esta cidade foi adicionada, não é uma mudança recente.

**4 cidades ficam por rever**, cada uma com motivo diferente e
documentado directamente no ficheiro:
- **Málaga**: terceira semana seguida sem conseguir ligar ao sítio
  (reset de TLS do próprio servidor). Pesquisa adicional encontrou dois
  motivos reais de dúvida, não só o bloqueio: o bilhete ordinário pode
  estar prestes a subir para 1,50 € (ordenança camarária em aprovação
  inicial), e a «Recarga de 10 viagens» guardada a 5,00 € pode ser um
  desconto temporário de 2025 já caducado (a ordenança fiscal municipal
  lista 8,30 € como tarifa de base). Nenhum dos dois foi confirmado o
  suficiente para mudar o número.
- **Valência**: terceira semana seguida bloqueada; fontes secundárias
  coincidem com o valor guardado, mas não chegam para confirmar.
- **Palma de Maiorca**: lida directamente a ordenança do Ayuntamiento
  de Palma (BOIB Núm. 99, 8/08/2026): aprova uma subida de 2 € para
  3 € (zona urbana) e a substituição de todo o sistema de bilhetes por
  zonas e saltos. Mas é só a aprovação INICIAL; falta achar a
  publicação definitiva no BOIB que a própria ordenança diz ser
  necessária para entrar em vigor. Sem essa segunda publicação, não se
  sabe ao certo se já está em vigor hoje.
- **Setúbal**: o sítio da Carris Metropolitana devolveu erro 523 em
  4 tentativas separadas, parecendo uma falha real do serviço, não um
  bloqueio. Só o Passe Navegante Municipal (30 €) se confirmou por uma
  fonte secundária; os outros dois bilhetes ficam por confirmar.

**Cerca de 147 cidades ficam por rever** para as próximas semanas.

### Quarta ronda semanal, a 19 de Outubro de 2026: 17 cidades, duas mudanças reais

Tratadas as 4 cidades que já vinham por rever (Málaga, Valência, Setúbal,
Palma de Maiorca) mais o lote dos 49 e 48 dias.

**14 cidades reconfirmadas sem alteração de preço**, só a data mudou:
Santorini, Zagreb, Dubrovnik, Casablanca, Recife, Bogotá, Buenos Aires,
Santiago, Osaka, Cidade do Cabo, Viseu, Madrid, Sevilha, Fortaleza.

**Nice**: preço confirmado sem alteração, mas o `fonte` apontava para um
PDF de Setembro que já não existe (redirecciona para uma edição de
Outubro); trocado por uma página estável que resolve sempre para o guia
mais recente, em vez de um nome de ficheiro versionado.

**2 mudanças reais, ambas confirmadas directamente na fonte oficial:**

| Cidade | Estava | Ficou | Razão |
|---|---|---|---|
| Oslo | Passe de 30 dias 805 NOK; bilhete simples por confirmar | 655 NOK; bilhete simples 46 NOK (achado) | Subsídio estatal temporário (3/05/2026 a 3/05/2027) baixou o passe; o bilhete simples, que faltava desde a primeira vez que esta cidade entrou na tabela, foi achado na calculadora oficial |
| Reiquiavique | Passe de 24h (2750 ISK) e de 72h (6000 ISK) na tabela | Retirados | Já não são vendidos: a página oficial actual só lista bilhete simples, passe de 30 dias e cartão de 1 ano; um aviso da Strætó de Janeiro de 2025 confirma a descontinuação, substituídos por um tecto de gastos diário/semanal |

**5 cidades ficam por rever**, todas com o motivo actualizado no
ficheiro:
- **Málaga e Valência**: quarta semana seguida com o sítio a recusar
  ligação por TLS. Para Málaga, resolvida a dúvida da semana passada
  sobre a «Recarga de 10 viagens»: o desconto municipal de 40-50% (em
  vigor até final de 2026) é o que explica o preço guardado, a tarifa
  base é 8,40 €, não 8,30 € como se pensava.
- **Setúbal**: site continua com erro 523/503, e o arquivo da Wayback
  Machine deste endereço está bloqueado pela política de rede desta
  sessão.
- **Palma de Maiorca**: o prazo de informação pública da ordenança já
  fechou há mais de um mês, mas continua sem se achar a publicação
  definitiva que a traz à vigor; uma fonte turística verificada hoje
  ainda descreve o bilhete como 2 €, reforçando que a subida para 3 €
  provavelmente ainda não está activa.
- **Bragança**: tentativa directa falhou (site municipal com erro 503,
  o site do STUB só tem planeador de viagens); continua sem contradição
  em lado nenhum de que é gratuito, mas também sem confirmação directa.

**Cerca de 130 cidades ficam por rever** para as próximas semanas.

### Quinta ronda semanal, a 26 de Outubro de 2026: 14 cidades, duas mudanças reais

Tratadas as 5 cidades que já vinham por rever (Málaga, Valência, Setúbal,
Palma de Maiorca, Bragança) mais o lote dos 53 dias (cidades europeias e
Minsk).

**10 cidades reconfirmadas sem alteração de preço**, só a data mudou:
Santiago de Compostela, Luxemburgo, Tirana, Sarajevo, Nicósia, Liubliana,
Tbilisi, Vilnius (confirmado via judu.lt, a verdadeira autoridade
tarifária, já que o `url` guardado só reencaminhava para lá), Escópia,
Valeta (a pergunta sazonal da ronda anterior ficou resolvida: hoje está
dentro da época de Inverno, por isso o preço guardado, 2 €, é o
correcto).

**2 correcções de proveniência**, sem alteração de preço: Bolonha (o
`url` antigo dava 404, trocado para `tper.it/tariffe`) e Sófia (o `url`
guardado, metrosofia.com, diz no próprio rodapé que não é afiliado ao
operador; trocado para o sítio oficial, metropolitan.bg, que confirma
os mesmos preços).

**2 mudanças reais, ambas confirmadas directamente na fonte oficial:**

| Cidade | Estava | Ficou | Razão |
|---|---|---|---|
| Bilbau | Avulso 1,60 €; Barik 0,95 € | 1,60→2,00 €; 0,95→1,02 € | Subida directa, confirmada na página oficial da CTB. O «Bilhete diário» (4,90 €) não se encontrou em nenhuma sub-página; fica o valor antigo, marcado como por confirmar |
| Bratislava | 1,20 €/1,80 €/5,40 € | 0,60 €/0,90 €/2,70 € | Tarifário temporário a metade do preço, em vigor de 12/10 a 10/11/2026 (confirmado no PDF oficial da DPB); volta ao normal depois dessa data |

**6 cidades ficam por rever**, cada uma com o motivo actualizado no
ficheiro:
- **Málaga e Valência**: quinta semana seguida bloqueadas por TLS.
- **Setúbal**: site continua com erro 523/503; a app nova carrega mas
  não tem dados de tarifário nenhuns.
- **Bragança**: o site do STUB já carrega (já não dá 503), mas não tem
  uma única menção a tarifário ou preço; continua sem contradição, mas
  a confirmação directa mais recente já tem 3 anos.
- **Palma de Maiorca**: imprensa balear (23/10/2026) traz a notícia mais
  precisa até agora: a subida só passou pela comissão da câmara, falta
  o voto do pleno completo (~29/10) e depois mais 30 dias de informação
  pública; a nova tarifa só deve entrar em vigor em 2027. O bilhete
  continua a 2 €, agora com bastante mais confiança.
- **Minsk**: site completamente inacessível; imprensa independente
  (Nasha Niva) confirma os valores guardados, mas por ser só imprensa,
  não chega para confirmar.

**2 cidades novas ficam por rever**, bloqueadas pela primeira vez: Taline
(desafio Cloudflare em todas as tentativas) e Riga (bloqueio da Azure
Application Gateway, mais a página alternativa riga.lv com erro 503).

**Cerca de 116 cidades ficam por rever** para as próximas semanas.

### Sexta ronda semanal, a 02 de Novembro de 2026: 10 cidades, e um erro antigo em Guatemala

Tratadas as 8 cidades já por rever, mais o início do lote dos 60 dias
(cidades do Leste Europeu, Caraíbas e América Central).

**7 cidades reconfirmadas sem alteração de preço**, só a data mudou:
Chisinau, Podgorica, Belgrado (confirmado directamente na página oficial
do regulador: decisão municipal nº 38-4442/24-Г, gratuito desde
1/01/2025), Kiev, Bridgetown, Havana, Santo Domingo. Bragança também
ficou confirmada desta vez: continua sem uma única fonte, oficial ou de
imprensa, a contradizer que o serviço é gratuito.

**1 correcção de URL**, sem alteração de preço: Mónaco (o `url` antigo
dava 404, trocado para `cam.mc/trajets-ponctuels`).

**1 correcção de dados antiga, não uma subida de preço**: Cidade da
Guatemala. O Transmetro estava guardado a 1,50 Q, mas não se encontrou
nenhuma fonte a confirmar esse valor; em vez disso, o autarca da capital
confirmou por mais de uma vez, directamente ("Sigue costando un quetzal
y va a seguir costando un quetzal", Junho de 2022), que o preço é 1 Q,
sem alteração desde então nem no reajuste de combustíveis de Julho de
2026. Corrigido para 1 Q. O TuBus (5 Q) confirma-se sem alteração.

**11 cidades ficam por rever**, cada uma com o motivo actualizado no
ficheiro:
- **Málaga e Valência**: sexta semana seguida bloqueadas.
- **Setúbal**: erro 523 persistente em todas as páginas tentadas.
- **Palma de Maiorca**: ainda sem notícia do resultado do voto do Pleno
  de 29/10/2026.
- **Minsk**: um sinal novo e preocupante: fontes de imprensa citam um
  passe mensal mais barato (51,05 BYN) do que o guardado (65,84 BYN),
  sem forma de confirmar qual data está certa.
- **Taline e Riga**: bloqueios anti-bot persistentes.
- **Moscovo**: entra pela primeira vez por rever; falha de certificado
  TLS do próprio servidor impede o acesso directo, mas a imprensa russa
  é consistente com os valores guardados.
- **Nassau**: o Ministério dos Transportes das Bahamas já tinha dito em
  2023 que a subida proposta nunca foi publicada em diário oficial.
- **Roseau**: achado e lido o regulamento oficial de 2023, mas falta o
  anexo com a tabela de preços em si.
- **Kingston**: o `url` guardado dá 404; a página actual não tem
  tarifário, e há tarifas diferentes por tipo de rota sem se saber qual
  corresponde ao valor guardado.
- **Manágua**: nenhuma fonte, oficial ou de imprensa, encontrada para o
  período 2020-2026.

**Cerca de 135 cidades ficam por rever** para as próximas semanas.

### Sétima ronda semanal, a 09 de Novembro de 2026: Minsk resolvido, três casos de contradição deixados por rever de propósito

Tratadas as 12 cidades já por rever, mais um lote de 10 capitais
sul-americanas e do México/Peru ao fim de 67 dias.

**13 cidades reconfirmadas sem alteração de preço**, só a data mudou:
Minsk, Riga, Moscovo, Nassau, Roseau, Kingston, Quito, Montevideu,
Brasília, Belo Horizonte, Cidade do México, Lima, e Palma de Maiorca.

Dois casos merecem destaque dentro deste grupo:
- **Minsk**: resolvida a contradição deixada em aberto há duas semanas
  entre o passe mensal guardado (65,84 BYN) e um valor mais barato
  citado pela imprensa (51,05 BYN). Reconstruído o histórico completo
  de tarifas bielorrusso: 51,05 BYN era apenas o preço antigo, de
  Agosto de 2023, já superado; 65,84 BYN confirma-se como o valor
  correcto em vigor, decidido pelo Mingorispolkom (decisão nº 1016) a
  27/03/2026.
- **Palma de Maiorca**: a Inselradio (rádio alemã focada em Maiorca,
  5/11/2026) confirma que a câmara já aprovou definitivamente a nova
  tarifa no Pleno de 29/10, mas a entrada em vigor é só "a partir de
  2027", sem dia exacto. O bilhete mantém-se a 2 € por agora; a próxima
  ronda de perto do final do ano deve verificar se a subida para 3 €
  (urbano, por zonas) já arrancou.

**9 cidades ficam por rever**, cada uma com o motivo actualizado no
ficheiro. Três são os casos mais interessantes desta ronda, por terem
pistas concretas que, ainda assim, não chegaram para confirmar nada:
- **Cidade do Panamá**: o Metro (Linhas 1 e 2) e o MiBus troncal
  reconfirmam-se sem problema, mas o MiBus corredor tem uma fonte a
  citar 1,25 US$ contra os 0,75 guardados, possivelmente confundida com
  o custo real não-subsidiado (1,74 US$) citado noutro lado. Decidido
  não tocar na cidade toda, para não validar por engano o valor em
  disputa.
- **Assunção**: achada uma contradição séria: a própria fonte guardada
  mostra Gs 2.800 (Março de 2022), não os Gs 3.400 guardados, e a
  imprensa paraguaia recente mostra uma disputa volátil com vários
  valores a circular (2.300, 2.800, 3.300, 3.400 proposto). Não se
  corrigiu para nenhum deles sem confirmação mais sólida.
- **Caracas**: achada uma notícia (Finanzas Digital, 9/10/2026) sobre
  uma nova subida para 160/80 Bs, mas a própria notícia admite não ter
  confirmação oficial, só um aviso em circulação nas redes sociais.
  Dada a dimensão da subida alegada, ficou por rever em vez de arriscar
  um valor não confirmado.

As restantes seis: **Málaga e Valência** (oitava semana seguida
bloqueadas por TLS), **Setúbal** (erro 523 persistente), **Taline**
(a ERR estónia noticia uma proposta de subida com os valores já
guardados, mas sem confirmar se já está em vigor), **La Paz** (site
oficial é uma SPA sem conteúdo acessível, sem fonte secundária fiável
encontrada) e **Manágua** (continua sem nenhuma fonte fiável para o
período).

**Cerca de 137 cidades ficam por rever** para as próximas semanas.

### Oitava ronda semanal, a 16 de Novembro de 2026: Setúbal corrigida, primeiro lote de capitais a 73 dias

Tratadas as 9 cidades já por rever, mais um primeiro lote de 10 cidades
do enorme bloco que chegou aos 73 dias de desactualização (268 cidades
no site, 155 por rever no início desta ronda).

**1 correcção de preço**, não só uma reconfirmação: **Setúbal**. O site
oficial da Carris Metropolitana (backoffice.carrismetropolitana.pt)
finalmente voltou a carregar depois de várias semanas com erro 523/503,
e mostra a tarifa de bordo da Linha Próxima em 1,25 €, não 1,30 € como
estava guardado desde Agosto (baseado numa subida de 2,28 % citada por
um artigo, nunca confirmada directamente). Corrigido para 1,25 €; o
pré-pago (0,85 €) e o Passe Municipal (30 €) confirmam-se sem
alteração.

**7 cidades reconfirmadas sem alteração de preço**: Vila Real, Washington
D.C., Chicago, Wellington, Auckland, Ancara, Abu Dhabi. Chicago merece
nota: a própria página da CTA parece desactualizada (mostra "effective
February 20, 2023"), mas múltiplas notícias independentes confirmam que
o aumento de Fevereiro de 2026 está mesmo em vigor, com os valores aqui
guardados. Em Auckland, corrigido um erro à parte do preço: o bilhete a
dinheiro só se paga no comboio, nunca a bordo do autocarro.

**11 cidades ficam por rever**, cada uma com o motivo actualizado no
ficheiro:
- **Málaga e Valência**: nona semana seguida bloqueadas por TLS.
- **Taline**: continua bloqueada por desafio Cloudflare.
- **Manágua**: mudou de comportamento, já não carrega em branco, agora
  devolve o mesmo desafio Cloudflare que Taline e Riga.
- **Ottawa e Camberra**: entram pela primeira vez por rever, ambas
  bloqueadas com 403 Forbidden (sites que nunca tinham bloqueado antes).
- **Cidade do Panamá**: continua o impasse do MiBus corredor (0,75 contra
  1,25 US$); notícias de 2026 sugerem que não houve subida, mas sem
  confirmação directa do valor exacto.
- **Assunção**: percebe-se agora melhor a estrutura: um decreto
  presidencial distingue autocarros convencionais (G. 2.300) dos
  climatizados/diferenciais (G. 3.400, possivelmente o valor aqui
  guardado), e há ainda uma disputa à parte sobre os autocarros internos
  geridos pela Câmara. Sem certeza de qual sistema corresponde à entrada
  guardada, fica por rever.
- **Caracas**: o transporte urbano geral já está indexado ao dólar (230
  Bs desde 1/11), mas não se confirma se o Metro segue o mesmo esquema;
  o último valor confirmado do Metro continua a ser de Maio de 2026.
- **La Paz**: site oficial continua a devolver 503.
- **Faro**: achada uma complicação nova. Um regulamento da AMAL de
  Dezembro de 2025 prevê o descongelamento das tarifas dos passes
  mensais a partir de 1/01/2026, e uma alteração anterior já previa que
  o Passe Algarve (40 €, fixado só "no ano de 2025") passasse a ter
  tarifários por zona depois disso. Não está claro se o valor de 40 €
  continua em vigor; fica por rever em vez de arriscar um valor que
  pode já estar desactualizado desde Janeiro.

**Cerca de 147 cidades ficam por rever** para as próximas semanas.

### Nona ronda semanal, a 23 de Novembro de 2026: semana difícil de acessos, só Riade confirmada

Tratadas as 11 cidades já por rever, mais um segundo lote de 12 cidades
do bloco a 80 dias (268 cidades no site, 164 por rever no início desta
ronda). Semana marcada por muitas falhas de ligação (própria desta
sessão ou dos sítios visados, sem forma de distinguir sempre qual).

**1 cidade reconfirmada sem alteração de preço:** Riade (4/10 SAR). Nota
à parte: o `riyadhmetro.org`, usado como fonte, diz de si próprio não
ser o sítio oficial da RCRC; os valores continuam a bater certo com a
tripla confirmação original, mas uma ronda futura devia achar uma fonte
verdadeiramente oficial.

**21 cidades ficam por rever.** As 11 já conhecidas de rondas anteriores
continuam com os mesmos bloqueios (Málaga, Valência: TLS; Taline,
Manágua: Cloudflare; Ottawa, Camberra: 403; Cidade do Panamá, Assunção,
Caracas, Faro: disputas/dúvidas já documentadas, sem novidade relevante
esta semana) excepto **La Paz**, onde o site oficial já não dá 503 mas
continua a ser uma SPA vazia ("Loading...") mesmo com navegador
renderizado.

As 10 cidades novas desta ronda ficam todas por rever, a maioria por
falha de acesso: **Baku** (404), **Mascate**, **Teerão**, **Pequim**,
**Xangai** (ligação falhada), **Seul** (ciclo de redireccionamento
http/https), **San Salvador** (403), **Abidjan** (404), **Cairo**
(tabela só em imagem). A excepção é **Bucareste**: os dois bilhetes
avulsos (3 e 7 lei) confirmam-se, mas o «Card călătorie turist» de
24h/72h já não existe com esse nome no site oficial, que agora lista
produtos diferentes (Abonamentos de 24h/72h só-superfície a 8/20 lei, e
integrados a 18/49 lei), nenhum a bater certo com os 20/40 lei
guardados; a cidade toda fica por rever até se esclarecer a que título
corresponde a entrada antiga. Também novo: **Nápoles**, cuja tabela em
imagem não se voltou a conseguir ler, com um indício de uma contradição
nova (120 minutos de validade, não 90, para os títulos integrados).

**Cerca de 163 cidades ficam por rever** para as próximas semanas.

### Décima ronda semanal, a 30 de Novembro de 2026: semana de recuperações, Valência finalmente confirmada

Tratadas as 22 cidades já por rever (268 cidades no site, 177 por rever
no início desta ronda). Ao contrário da semana anterior, vários sites
bloqueados há meses voltaram a responder.

**5 cidades reconfirmadas, duas com correcções genuínas:**
- **Valência**: depois de mais de dois meses bloqueada por TLS,
  metrovalencia.es respondeu. Confirma os cinco valores guardados
  (Sencillo 1,50 €/2,80 € e SUMA T1/T2/T3 4,50 €/7,50 €/11,00 €) sem
  nenhuma alteração.
- **Seul**: o ciclo de redireccionamento http/https desapareceu; a
  tarifa do metro (1.550 KRW até 10 km) confirma-se directamente.
- **Cairo**: achada a página certa (bookings/4, não bookings/3), em
  texto simples desta vez. Os quatro escalões por distância (10/12/15/
  20 EGP) confirmam-se exactamente; `url` corrigido.
- **Nápoles**: a página carregou em texto desta vez. Resolve-se a dúvida
  da semana passada: o título chama-se "Orario", não "Corsa singola B",
  mas o preço (1,80 €/90 min) já estava certo; só o nome foi corrigido.
  Os outros três valores confirmam-se sem alteração.
- **Bucareste**: confirma-se que o "Card călătorie turist" de facto não
  existe no tarifário actual. Substituído pelos dois "Abonament
  metropolitan și metrou" de 24h/72h (18/49 lei), o produto integrado
  real mais parecido ao que um visitante compraria. Os dois bilhetes
  avulsos confirmam-se sem alteração.

**17 cidades ficam por rever.** Destaque para duas descobertas que não
são bloqueios de bot:
- **Faro**: o domínio vamus.pt inteiro está suspenso (página
  "suspendedpage.cgi" típica de conta de alojamento suspensa), não é um
  bloqueio automático, é o site a sério estar em baixo.
- **Mascate**: o `url` guardado já não falha a ligação, dá 404 a sério;
  a página mudou de sítio dentro do site oficial.

As restantes continuam com os mesmos bloqueios documentados em rondas
anteriores: Málaga, Taline, Manágua (TLS/Cloudflare), Ottawa, Camberra,
San Salvador (403), Baku (404), Pequim, Xangai, Teerão (falha de
ligação), Abidjan (503, antes 404), La Paz (SPA vazia), Cidade do
Panamá, Assunção e Caracas (sem novidades esta semana face às dúvidas
já documentadas).

**Cerca de 172 cidades ficam por rever** para as próximas semanas.

### Décima primeira ronda semanal, a 07 de Dezembro de 2026: Caracas reconfirmada por observação directa, grande lote de capitais europeias e americanas

Tratadas as 17 cidades já por rever, mais um lote de 12 cidades do
grande bloco a 69 dias (268 cidades no site, 182 por rever no início
desta ronda).

**14 cidades reconfirmadas, uma com achado importante:**
- Lisboa, Porto, Barcelona, Berlim, Budapeste, Copenhaga, Boston,
  Toronto, São Paulo, Rio de Janeiro e Sydney: todos os valores
  guardados confirmam-se exactamente, sem alteração nenhuma, lidos
  directamente nos sites oficiais.
- **Ottawa**: a página octranspo.com voltou a responder depois de
  semanas de 403; confirma os 4,10/4,15 CAD guardados.
- **Baku**: achada fonte oficial alternativa (Ministério do
  Desenvolvimento Digital e dos Transportes do Azerbaijão), já que o
  `url` antigo continua morto; confirma os 0,60 AZN guardados.
- **Caracas**: achado um artigo do El Diario (9/10/2026) com observação
  directa da equipa jornalística nas próprias estações do Metro,
  separado do transporte urbano geral desta vez. Confirma a subida já
  suspeitada em rondas anteriores (90→160 Bs geral, 45→80 Bs estudante),
  persistente em duas fontes jornalísticas independentes ao longo de
  dois meses. Sem Gazeta Oficial, mas já não é um boato de redes
  sociais: actualizado com a devida ressalva na nota.

**18 cidades ficam por rever.** Destaque para **Faro**, cujo domínio
voltou a responder (já não dá "suspendedpage.cgi"), mas a dúvida sobre
o Passe Algarve continua sem resolução. **Amesterdão** entra pela
primeira vez por rever: gvb.nl bloqueia com um desafio anti-bot
explícito, confirmado mesmo com browser completo. As restantes
continuam com os mesmos bloqueios já documentados: Málaga, Taline,
Manágua, Camberra, Mascate, San Salvador, Pequim, Xangai, Abidjan,
Teerão, La Paz, Cidade do Panamá e Assunção.

**Cerca de 168 cidades ficam por rever** para as próximas semanas.

### Décima segunda ronda semanal, a 14 de Dezembro de 2026: correcção em Zurique, grande lote de capitais europeias e cidades norte-americanas

Tratadas as 15 cidades já por rever, mais um lote de 12 cidades do
bloco a 76 dias (268 cidades no site, 181 por rever no início desta
ronda).

**12 cidades reconfirmadas, uma com correcção genuína:**
- Ponta Delgada, Dublin, Veneza, Hamburgo, Los Angeles, São Francisco,
  Orlando, Montreal e Salvador: todos os valores guardados confirmam-se
  exactamente, sem alteração.
- **Edimburgo**: os dois valores de autocarro confirmam-se na Lothian
  Buses; os dois valores do eléctrico (2,40 £ e 7,90 £ ao aeroporto),
  que a Lothian Buses não lista, confirmam-se directamente na página
  oficial da Edinburgh Trams.
- **Bruxelas**: o Brupass confirma-se directamente; o pagamento por
  aproximação com cartão bancário (EMV) confirma-se como opção oficial
  válida num PDF da STIB-MIVB, com o valor (2,40 €) confirmado por
  imprensa local (subida de 2,30 para 2,40 € desde 1/02/2026).
- **Zurique**: achada uma subida real. Três dos cinco valores guardados
  estavam desactualizados: 1 a 2 zonas de 4,70 para 4,80 CHF; passe 24h
  1 a 2 zonas de 9,40 para 9,60 CHF; passe 24h todas as zonas de 36,00
  para 36,80 CHF. Os outros dois (rede local) mantêm-se.

**17 cidades ficam por rever.** Cinco são novas esta semana, todas por
falha de acesso: **Florença** e **Genebra** (403), **Varsóvia** (202
com corpo vazio), **Atenas** (interstício anti-bot) e **Miami** (403).
As restantes continuam com os mesmos bloqueios já documentados: Málaga,
Taline, Manágua, Camberra, Faro, Mascate, San Salvador, Pequim, Xangai,
Abidjan, Teerão, La Paz, Cidade do Panamá e Assunção.

**Cerca de 169 cidades ficam por rever** para as próximas semanas.

### Décima terceira ronda semanal, a 21 de Dezembro de 2026: Londres sobe, Atenas finalmente resolvida, seis cidades novas bloqueadas

Tratadas as 17 cidades já por rever, mais um lote de 18 cidades do bloco
a 77 dias (268 cidades no site, 177 por rever no início desta ronda).

**Atenas resolvida:** o interstício anti-bot da semana passada
desapareceu; a página carregou por inteiro e os quatro valores
guardados (90 min 1,20 €, 24h 4,10 €, aeroporto via metro 9,00 €,
turístico 3 dias 20,00 €) confirmam-se exactamente. Sai da lista de por
rever.

**11 cidades do novo lote confirmadas sem alteração:** Paris, Roma,
Milão, Praga, Nova Iorque, Singapura e Dubai, lidas directamente na
página do operador; Estocolmo, Tóquio e Kuala Lumpur, cujas páginas
oficiais bloquearam o pedido directo mas cujos valores se confirmaram
em fontes alternativas de confiança (comunicados oficiais da SL e do
governo metropolitano de Tóquio, página irmã do operador da Rapid KL em
mrt.com.my). **Hong Kong** confirma-se e ganha um título em falta: o
Airport Express também se pode pagar por código QR, a 130 HKD, mais
caro do que por Octopus ou cartão bancário.

**Uma correcção genuína: Londres.** A subida da decisão MD3517 da
GLA, anunciada em Julho e avisada na ronda anterior para entrar em
vigor a 1 de Novembro, já estava em vigor: o autocarro/eléctrico sobe
de 1,75 para 1,85 £ a viagem, o tecto diário de 5,25 para 5,55 £ e o
tecto semanal de 24,70 para 26,10 £. Os tectos e o Travelcard da zona
1–2 ficam congelados até Março de 2027 e não mudam.

**Seis cidades novas ficam por rever**, todas por falha de acesso ao
tentar confirmá-las pela primeira vez nesta ronda: **Istambul** (503),
**Helsínquia** e **Melbourne** (403), **Lyon** (403, incluindo um guia
tarifário com nome diferente ligado a uma reestruturação da rede, que
também bloqueou), **Manchester** (403) e **Deli** (aplicação só em
JavaScript, sem tabela servida a pedidos directos).

As 17 cidades já por rever continuam com os mesmos bloqueios: Málaga,
Taline, Manágua, Cidade do Panamá, La Paz, Assunção, Faro, Mascate,
San Salvador, Pequim, Xangai, Abidjan, Teerão, Florença, Genebra,
Varsóvia e Miami, todas reconfirmadas sem novidade nesta ronda.

**Cerca de 164 cidades ficam por rever** para as próximas semanas.

### Décima quarta ronda semanal, a 28 de Dezembro de 2026: Guarda e Marselha sobem, três cidades portuguesas/espanholas novas bloqueadas

Tratadas as 25 cidades já por rever, mais um lote de 18 cidades do
bloco a 77 dias (268 cidades no site, 165 por rever no início desta
ronda).

**10 cidades confirmadas sem alteração**: Funchal (tiim.pt falhou;
confirmado em alternativa pelo portal SIGA da Madeira e por portaria
no Jornal Oficial), Coimbra, Aveiro, Braga, Viana do Castelo, Castelo
Branco, Évora, Tenerife, Munique e Cracóvia, todas lidas directamente
na página ou PDF oficial.

**Duas correcções genuínas:**
- **Guarda**: o pré-comprado de 10 bilhetes subiu de 10,00 para
  10,30 €; o bilhete simples mantém-se.
- **Marselha**: em vigor desde 1/11/2026, a Carte 1 voyage desceu de
  1,70 para 1,60 € e a Carte 10 voyages subiu de 15,00 para 16,00 €.

**Duas cidades confirmadas para hoje, com subida já conhecida e
datada para breve** (os valores novos não foram aplicados por ainda
não estarem em vigor):
- **Santarém**: a página oficial já publica a tabela de 2027, em
  vigor a partir de 1 de Janeiro (daqui a 4 dias): tarifa de motorista
  1,70→1,75 €, pré-comprado 1,20→1,25 € por viagem; o passe mensal
  mantém-se em 10,25 €.
- **Viena**: o site oficial (já acessível, ao contrário de rondas
  anteriores) avisa de um ajuste tarifário a partir de 1/01/2027, mas
  ainda sem os novos valores publicados; os três valores guardados,
  válidos até ao fim de 2026, confirmam-se sem alteração.

**Frankfurt** confirmada parcialmente: rmv.de devolveu 503/falha de
TLS, mas a hessenschau.de (rádio pública de Hessen, noticiando o
anúncio oficial da RMV) confirma dois dos quatro valores guardados
(Einzelfahrt e Tageskarte); os outros dois não vieram reconfirmados
nesta ronda, sem indício de alteração.

**Três cidades novas ficam por rever**, todas por falha de acesso:
**Covilhã** (a página oficial continua só em JavaScript, e o PDF que
servia de fonte alternativa passou a dar 404), **Leiria** (página
oficial só mostra o aviso de cookies; a nova marca Mobilis tem o
tarifário só numa imagem, bloqueada a 401) e **Ibiza** (desafio
anti-bot Incapsula).

As 25 cidades já por rever continuam com os mesmos bloqueios,
reconfirmados sem novidade nesta ronda: Málaga, Taline, Manágua,
Cidade do Panamá, La Paz, Assunção, Faro, Mascate, San Salvador,
Pequim, Xangai, Abidjan, Teerão, Camberra, Florença, Amesterdão,
Genebra, Varsóvia, Miami, Istambul, Helsínquia, Melbourne, Lyon,
Manchester e Deli (com uma excepção: a página inicial da TfGM, para
Manchester, já responde 200, mas as subpáginas reais de tarifário
continuam bloqueadas por CloudFront, confirmado também em navegador
completo).

**Cerca de 150 cidades ficam por rever** para as próximas semanas.
