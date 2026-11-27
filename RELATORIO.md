# Relatório — SimES: simulador de E/S e de sistema de arquivos

**Integrantes:** Lucas Gaelzer Machado, Stefan Augusto Reiznautt Chagas

**Repositório:** https://github.com/LucasMachadoG/sisop-simes

## 0. Resumo

O grupo (2 integrantes) implementou o núcleo completo do SimES: escalonadores SSTF e SCAN e o custo de CPU por polling e por interrupção (N2), o sistema de arquivos com resolução de caminhos, tabelas de arquivos abertos e as operações `mkdir`, `create`, `open`, `read`, `write`, `seek`, `close` e `unlink` (N3). Também fez o módulo M1, a cache de blocos LRU e FIFO com escrita write-through e write-back. Todos os testes do núcleo e do M1 passam, e os experimentos X1 a X6 foram executados. Os três resultados mais importantes:

1. **Escalonamento (X1):** o SSTF teve o menor tempo de resposta médio nas quatro cargas. Na carga sequencial, o FCFS saturou o disco (10,2 s de resposta média, contra 17 ms do SSTF). Na carga concentrada, o SCAN ficou pior que o FCFS, porque vai até a borda do disco mesmo com a região quente no início.
2. **Polling × interrupção (X2):** no disco rígido, o polling consome de 86% a 100% da CPU, contra cerca de 1% com interrupção. No dispositivo rápido a relação se inverte: o polling gasta cerca de metade da CPU da interrupção.
3. **Cache (X6):** a LRU acerta mais que a FIFO até 512 blocos (64,2% × 60,1%), e as duas empatam em 67,0% quando a cache comporta todos os 992 blocos distintos da carga. O write-back corta 48% das escritas físicas, mas perde até 55 blocos numa queda de energia e, com cache grande, piora o tempo de resposta por causa das rajadas de sincronização.

## 1. Escopo realizado

| Parte | Situação | Observação |
|---|---|---|
| N1 · Dispositivo (fornecido) | usado | — |
| N2 · Subsistema de E/S (SSTF, SCAN, polling, interrupção) | completo | `simes/es/escalonadores.py` e `simes/es/cpu.py`; testes do núcleo passam |
| N3 · Sistema de arquivos | completo | `simes/arquivos/sistema.py`; segue as regras de custo do arquivo |
| N4 · Experimentos X1–X5 e relatório | completo | resultados em `resultados/` e gráficos em `graficos/` |
| M1 · Cache de blocos | completo | `simes/es/cache.py`: LRU e FIFO, write-through e write-back; experimento X6 |
| Integração (grupos de 4) | não se aplica | grupo de 2 integrantes |
| Bônus flash | não feito | — |

Resultado dos testes automáticos (`python3 executar.py testes`): `Ran 26 tests in 0.004s` / `OK (skipped=8)`. Os 8 testes pulados são os dos módulos M2 a M6 e da integração, que o grupo não escolheu.

## 2. Implementação

### N2 — Subsistema de E/S

**Onde:** `simes/es/escalonadores.py` (classes `SSTF` e `SCAN`, método `escolher`) e `simes/es/cpu.py` (função `custo_cpu`, modos `polling` e `interrupcao`).

**Decisões:** o **SSTF** percorre a fila e guarda a requisição de menor distância até a cabeça. A comparação é estrita (`<`), então, em caso de empate, vence a que chegou antes, como pedem as regras comuns. A direção devolvida é a do movimento feito: +1 se o alvo está acima, −1 se está abaixo, e a atual se o alvo está no mesmo cilindro. O **SCAN** procura a requisição mais próxima *à frente* na direção atual. A condição `(cilindro − cabeça) × direção ≥ 0` faz uma requisição no mesmo cilindro contar como "à frente" em qualquer direção. Se não há nenhuma à frente, o braço vai até a borda (cilindro 0 ou `max_cilindro`), que entra em `passar_por` (só se a cabeça ainda não estiver lá). Depois a direção inverte e o SCAN escolhe a requisição mais próxima da borda, que é a primeira na nova direção. No **polling**, o custo de CPU é a duração inteira do atendimento (espera ocupada). Na **interrupção**, é `n_blocos × (CUSTO_INTERRUPCAO_MS + CUSTO_COPIA_MS_POR_BLOCO)`, uma interrupção e uma cópia por bloco, exatamente como nas fórmulas do arquivo.

**Dificuldades:** o caso do SCAN sem nenhuma requisição à frente. Primeiro foi preciso decidir quando a ida à borda entra em `passar_por` (não entra se a cabeça já está na borda, para não somar um deslocamento nulo). Depois, a escolha da requisição após a inversão. Os testes `test_scan_subindo` e `test_scan_descendo_livro`, com o exemplo do livro (fila 98, 183, 37, 122, 14, 124, 65, 67 e cabeça em 53), confirmaram a ordem de atendimento nas duas direções.

### N3 — Sistema de arquivos

**Onde:** `simes/arquivos/sistema.py`: `resolver`, o auxiliar `_resolver_pai` e as operações `mkdir`, `create`, `open`, `read`, `write`, `seek`, `close` e `unlink`.

**Decisões:**
- **Resolução de caminhos:** `resolver` parte da raiz e, para cada componente, confere se o atual é diretório (senão, `ENOTDIR`), lê o bloco desse diretório (1 leitura) e procura a entrada (senão, `ENOENT`). Assim `/a/b/c` custa 3 leituras, e `/` não custa nenhuma. O auxiliar `_resolver_pai` resolve o caminho do pai e lê o próprio pai. As operações que criam ou removem entradas usam esse auxiliar, e com isso leem os diretórios até o pai inclusive, como manda a regra de custo.
- **Tabelas de arquivos abertos:** a `tabela_global` tem uma `EntradaGlobal` por arquivo, com um contador que soma as aberturas de todos os processos. A tabela de cada processo tem uma `EntradaProcesso` por handle, com a posição e o modo. O `open` chama `_verificar_permissao` (gancho do M5) e rejeita diretórios com `EISDIR`.
- **Leitura e escrita:** `read` limita o intervalo `[posição, posição + n)` ao tamanho do arquivo, lê só os blocos que contêm esses bytes e avança a posição. `write` estende o arquivo pelo alocador quando faltam blocos, grava os blocos do intervalo, atualiza o tamanho e marca o FCB como sujo. No modo `a`, a posição vai para o fim antes de escrever. Os modos são validados (`EBADF` se o handle não permite a operação), e `_verificar_trava` é chamada no `read` e no `write`.
- **`close` e `unlink` com arquivo aberto:** o `close` grava o diretório pai só se o FCB está sujo e decrementa o contador global. Quando o contador zera, a entrada global sai e, se o arquivo já não tem links, os blocos são liberados. O `unlink` remove a entrada do pai, decrementa os links e grava o pai, mas só libera os blocos se ninguém estiver com o arquivo aberto. Isso reproduz a semântica do UNIX, em que o arquivo continua acessível pelos descritores já abertos até o último `close`.

**Dificuldades:** acertar as contagens exatas de acessos de cada operação (por exemplo, o `mkdir` grava o bloco do novo diretório *e* o do pai, enquanto o `create` grava só o do pai). Também foi trabalhoso garantir que o `unlink` de um arquivo aberto não liberasse os blocos cedo demais. Os testes `test_custos_de_criacao`, `test_unlink_com_arquivo_aberto` e `test_tabelas_compartilhadas` foram usados para conferir esses pontos.

### M1 — Cache de blocos

**Onde:** `simes/es/cache.py`: classes `CacheLRU` e `CacheFIFO`.

**Decisões:** as duas caches guardam os blocos numa lista ordenada (o primeiro é a próxima vítima) e os blocos sujos num conjunto. Na **LRU**, todo acerto de leitura e toda escrita movem o bloco para o fim da lista, que é a posição de mais recente. Na **FIFO**, a ordem é só a de entrada, e acertos e reescritas não mudam nada. Quando a cache está cheia, a vítima é a primeira da lista. Se ela estiver suja, volta para o simulador gravar no disco. Em **write-through**, `escrever` devolve o próprio bloco para gravação imediata e nada fica sujo. Em **write-back**, o bloco fica marcado como sujo e só vai ao disco quando é expulso ou no `sincronizar` periódico, que devolve todos os sujos e os marca como limpos.

**Dificuldades:** separar o que conta como "acesso" em cada política (na LRU a escrita atualiza a recência; na FIFO, não) e devolver no `escrever` só os blocos que precisam ir ao disco *agora*. A lista tem custo O(n) por operação. Para as capacidades do X6 (até 2.048 blocos), o X6 inteiro roda em menos de meio segundo. Numa cache real, um `collections.OrderedDict` (dicionário + lista duplamente encadeada) daria O(1).

## 3. Experimentos

### X1 — Escalonadores sob quatro padrões de carga

**Hipótese:** o SSTF e o SCAN vão reduzir o deslocamento do braço e o tempo de resposta médio em relação ao FCFS nas quatro cargas. O SSTF terá o menor tempo de resposta médio, mas a maior espera máxima (inanição de requisições distantes). O SCAN terá espera máxima menor que a do SSTF.

**Fundamentação:** Silberschatz, seção 10.4. O FCFS é justo, mas não aproveita a posição do braço (10.4.1). O SSTF minimiza a busca a cada passo, mas pode deixar requisições distantes esperando indefinidamente (10.4.2). O SCAN varre o disco de ponta a ponta, o que limita a espera de qualquer requisição a cerca de duas varreduras (10.4.3). No modelo do simulador, a busca custa 1 ms + 0,003 ms por cilindro, então reduzir o deslocamento reduz o tempo de atendimento.

**Configuração:** 2.000 requisições de 8 blocos por carga (sequencial, aleatória, concentrada e em rajadas), disco rígido, conclusão por interrupção. Varia o escalonador (FCFS, SSTF, SCAN). Mede o deslocamento total em cilindros, a resposta média e no percentil 95, a maior espera e a vazão.

**Resultados:**

| Carga | Escalonador | Deslocamento (cil.) | Resposta média (ms) | p95 (ms) | Espera máx. (ms) | Vazão (req/s) |
|---|---|---:|---:|---:|---:|---:|
| sequencial | FCFS | 7.184.093 | 10.241,0 | 19.565,4 | 20.598,1 | 61,5 |
| sequencial | SSTF | 2.336.365 | **17,4** | 32,8 | 37,4 | 167,5 |
| sequencial | SCAN | 2.469.069 | 23,2 | 43,7 | 48,6 | 167,4 |
| aleatória | FCFS | 3.316.472 | 50,1 | 145,1 | 193,5 | 82,5 |
| aleatória | SSTF | 2.631.714 | **21,0** | 48,6 | 116,7 | 82,5 |
| aleatória | SCAN | 3.372.680 | 31,5 | 65,1 | 116,7 | 82,4 |
| concentrada | FCFS | 1.864.164 | 19,8 | 48,6 | 96,0 | 83,8 |
| concentrada | SSTF | 1.613.030 | **15,0** | 37,2 | 130,5 | 83,8 |
| concentrada | SCAN | 3.338.708 | 33,2 | 68,3 | 118,8 | 83,7 |
| rajadas | FCFS | 3.341.490 | 267,0 | 505,3 | 597,3 | 83,5 |
| rajadas | SSTF | 209.811 | **147,5** | 277,7 | 297,0 | 84,4 |
| rajadas | SCAN | 199.955 | 148,6 | 278,7 | 285,4 | 84,4 |

Gráficos: `graficos/X1_resposta_media_ms.png` (escala logarítmica), `graficos/X1_deslocamento_total.png` e `graficos/X1_espera_max_ms.png`.

**Evidências:** `resultados/es.csv` (linhas com experimento=X1); `graficos/X1_resposta_media_ms.png`; `graficos/X1_deslocamento_total.png`; `graficos/X1_espera_max_ms.png`.

**Análise:**
- **Sequencial:** a carga alterna dois processos em regiões distantes do disco (blocos 20.000 e 250.000, cerca de 3.600 cilindros de distância). O FCFS obedece a essa alternância, então toda requisição paga uma busca longa mais a latência rotacional (cerca de 16 ms). Como as chegadas vêm a cada 6 ms em média, a fila cresce sem parar: o disco **satura** (vazão de 61 req/s, contra 167 req/s do SSTF), e a resposta média chega a 10 s. O SSTF e o SCAN atendem várias requisições da mesma região em sequência, que no modelo não pagam rotação. Por isso o ganho foi de quase três ordens de grandeza.
- **Aleatória e rajadas:** o SSTF teve a menor resposta média e cortou a espera máxima pela metade nas rajadas. Nas rajadas (50 requisições chegando juntas), SSTF e SCAN ficaram quase iguais, com deslocamento 16 vezes menor que o do FCFS. Com muitas requisições na fila, os dois fazem praticamente a mesma varredura. Na aleatória, porém, o SCAN deslocou um pouco **mais** que o FCFS (3,37 M × 3,32 M cilindros): com fila curta, ir até a borda do disco a cada inversão custa caro.
- **Concentrada:** 80% dos acessos caem nos primeiros 20% do disco. O SSTF fica preso na região quente e tem a menor média, mas a maior espera máxima (130,5 ms, contra 96,0 ms do FCFS). Essa é a **inanição** prevista: requisições fora da região quente esperam até a região quente esvaziar. O SCAN foi o **pior** nessa carga: o dobro do deslocamento do FCFS e a maior resposta média. A cada varredura ele vai até o cilindro 4.999 mesmo sem requisições lá, justamente o defeito que o LOOK corrige (10.4.5).
- A espera máxima do SCAN só ficou abaixo da do SSTF na concentrada e nas rajadas. Na sequencial ela foi maior, e na aleatória as duas empataram.

**Veredito:** PARCIALMENTE CONFIRMADA

### X2 — Polling × interrupção conforme o dispositivo

**Hipótese:** no disco rígido, o polling vai gastar uma fração muito maior da CPU que a interrupção, porque a CPU espera ocupada durante a busca e a rotação. No dispositivo rápido, cujo atendimento é mais curto que o custo de tratar as interrupções, o polling vai gastar **menos** CPU que a interrupção.

**Fundamentação:** Silberschatz, 13.2.1 e 13.2.2. O polling é eficiente quando o dispositivo responde rápido, porque evita o custo fixo de tratar uma interrupção (troca de contexto). Ele desperdiça CPU quando a espera é longa. No modelo, a interrupção custa 8 × (0,015 + 0,002) = 0,136 ms por requisição de 8 blocos, independentemente do dispositivo. O polling custa a duração inteira do atendimento: no HDD, pelo menos 4,17 ms (rotação) + 0,32 ms (transferência); no dispositivo rápido, 8 × 0,008 = 0,064 ms.

**Configuração:** escalonador FCFS, cargas aleatória e sequencial. Varia o dispositivo (HDD × rápido) e o modo de conclusão (polling × interrupção). Mede a porcentagem do tempo total em que a CPU fica ocupada com E/S (`cpu_es_pct`).

**Resultados:**

| Dispositivo | Carga | Polling (% CPU) | Interrupção (% CPU) | Resposta média (ms) |
|---|---|---:|---:|---:|
| HDD | aleatória | 86,28 | 1,12 | 50,10 |
| HDD | sequencial | 99,998 | 0,84 | 10.241,05 |
| rápido | aleatória | **0,53** | 1,12 | 0,064 |
| rápido | sequencial | **1,07** | 2,28 | 0,064 |

O modo de conclusão não muda o tempo de resposta nem o tempo total. Só muda quanto da CPU fica presa. Gráfico: `graficos/X2_cpu.png`.

**Evidências:** `resultados/es.csv` (linhas com experimento=X2); `graficos/X2_cpu.png`.

**Análise:** no HDD, o polling deixa a CPU ocupada quase o tempo todo. Na carga sequencial com FCFS, o disco está saturado (ver X1), então a CPU fica 99,998% do tempo testando o registrador de estado. A interrupção libera a CPU durante a busca e a rotação e gasta só cerca de 1%. No dispositivo rápido, cada requisição termina em 0,064 ms, menos da metade dos 0,136 ms que as 8 interrupções custam. Por isso o polling gasta cerca de metade da CPU da interrupção. O ponto de equilíbrio do modelo é um tempo de atendimento por bloco de 0,017 ms (custo de interrupção + cópia por bloco): abaixo disso, compensa esperar ocupado. As duas partes da hipótese se confirmaram.

**Veredito:** CONFIRMADA

### X3 — Acesso sequencial × direto

**Hipótese:** o acesso sequencial (compilador) terá um tempo por acesso a disco bem menor que o acesso direto (banco de dados), porque blocos lidos em sequência não pagam busca nem latência rotacional, enquanto cada acesso direto a uma posição arbitrária paga pelo menos a latência rotacional.

**Fundamentação:** Silberschatz, 11.2.1 e 11.2.2 (métodos de acesso sequencial e direto) e 12.4.1 (alocação contígua favorece o acesso sequencial). No modelo do disco, um acesso que começa no bloco seguinte ao último transferido não paga a rotação (4,17 ms), e um acesso no mesmo cilindro não paga a busca. A camada de blocos agrupa blocos consecutivos numa única requisição.

**Configuração:** alocação contígua. Carga `fs_compilador` (cria, lê e escreve arquivos inteiros em sequência; 3.904 operações) × carga `fs_banco_dados` (uma tabela de 64 MiB acessada com `seek` + `read`/`write` em posições aleatórias; 6.602 operações). Mede os acessos e o tempo por operação.

**Resultados:**

| Carga | Operações | Acessos | Tempo total (ms) | Tempo por acesso (ms) | `read` (ms/op) | `write` (ms/op) |
|---|---:|---:|---:|---:|---:|---:|
| compilador (sequencial) | 3.904 | 5.400 | 11.986,65 | **2,22** | 1,48 | 0,91 |
| banco de dados (direto) | 6.602 | 3.610 | 19.846,96 | 5,50 | 5,49 | 5,54 |

O tempo por acesso é o tempo total dividido pelos acessos. Gráfico: `graficos/X3_tempo_por_operacao.png`.

**Evidências:** `resultados/arquivos.csv` e `resultados/arquivos_por_operacao.csv` (linhas com experimento=X3); `graficos/X3_tempo_por_operacao.png`.

**Análise:** cada acesso do banco de dados custa cerca de 5,5 ms: 4,17 ms de latência rotacional, mais a busca dentro da tabela e a transferência. Isso vale tanto para `read` quanto para `write`, porque todos começam em posições aleatórias. No compilador, um `read` custa em média 1,48 ms e um `write` 0,91 ms. Boa parte deles continua do bloco anterior e paga só a transferência (0,04 ms). A média só não fica mais baixa porque as operações de diretório (`open`, `create`, `unlink`, com 3 a 4 acessos cada) quebram a sequência. Um detalhe: o tempo médio *por operação* das duas cargas é quase igual (3,07 × 3,01 ms), porque 3.000 das 6.602 operações do banco são `seek`, que não acessam o disco. Comparar por operação esconderia a diferença; o indicador certo é o tempo por acesso.

**Veredito:** CONFIRMADA

### X4 — Custo de resolver caminhos conforme a profundidade

**Hipótese:** o número de acessos do `open` vai crescer linearmente com a profundidade do caminho (um diretório lido por nível). O tempo do `open` vai crescer na mesma proporção, porque cada nível é mais um acesso ao disco.

**Fundamentação:** Silberschatz, 11.3 (estrutura de diretórios em árvore) e 12.3 (implementação de diretórios). Para abrir `/n1/n2/.../nd/f.txt`, o sistema precisa ler o diretório raiz e cada um dos d diretórios intermediários para achar a próxima entrada: d + 1 leituras, pela regra de custo de `resolver`.

**Configuração:** para cada profundidade d de 1 a 10, cria a cadeia de diretórios `/n1/.../nd`, um arquivo de 4 KiB no último nível e faz 20 `open` desse arquivo. Mede os acessos médios e o tempo médio do `open`.

**Resultados:**

| Profundidade | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Acessos por `open` | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| Tempo do `open` (ms) | 4,25 | 4,29 | 4,33 | 4,37 | 4,41 | 4,45 | 4,49 | 4,53 | 4,57 | 4,61 |

Gráfico: `graficos/X4_open_por_profundidade.png`.

**Evidências:** `resultados/arquivos_por_operacao.csv` (linhas com experimento=X4 e operacao=open); `resultados/arquivos.csv` (experimento=X4); `graficos/X4_open_por_profundidade.png`.

**Análise:** os acessos seguem exatamente d + 1, como previsto. O tempo, porém, cresceu só 0,04 ms por nível, de 4,25 para 4,61 ms (+8,5%), enquanto os acessos foram de 2 para 11. O motivo é a localidade: os diretórios da cadeia foram criados em sequência e, com alocação contígua, ocupam blocos consecutivos no mesmo cilindro. O primeiro acesso do `open` paga a latência rotacional (4,17 ms + 0,04 ms de transferência = 4,21 ms). Cada diretório seguinte é o bloco imediatamente depois do anterior, então só paga a transferência de 0,04 ms. Num disco com os diretórios espalhados (criados em momentos diferentes, ou depois de fragmentação), cada nível pagaria rotação e busca, e o tempo cresceria cerca de 4 a 5 ms por nível. O crescimento linear dos acessos se confirmou; o do tempo, só com uma inclinação muito menor que a esperada.

**Veredito:** PARCIALMENTE CONFIRMADA

### X5 — Tabelas de arquivos abertos com vários processos

**Hipótese:** com vários processos abrindo os mesmos arquivos, a tabela global terá no máximo uma entrada por arquivo distinto (no máximo 12, o número de páginas), enquanto a soma das tabelas por processo será maior que a global, porque cada abertura gera sua própria entrada. O contador de aberturas passará de 1 nos arquivos mais acessados.

**Fundamentação:** Silberschatz, 11.1.2 (operações com arquivos: tabela de arquivos abertos por processo, com posição e modo, e tabela do sistema, com contador de aberturas) e 12.2.1 (estruturas em memória do sistema de arquivos). A tabela global guarda o que é do arquivo (um FCB por arquivo, compartilhado). A tabela do processo guarda o que é de cada abertura.

**Configuração:** carga `fs_servidor_web`: o processo P0 cria `/www` e 12 páginas (21 a 93 KB); 8 processos (P1 a P8) fazem 960 aberturas no total, só para leitura (`r`), leem as páginas e as fecham. Mede o tamanho máximo da tabela global, o maior tamanho de uma tabela por processo, a maior soma das tabelas por processo e o maior contador de aberturas.

**Resultados:**

| Indicador | Valor |
|---|---:|
| Operações | 6.279 (0 erros) |
| Máximo da tabela global | 12 |
| Máximo de uma tabela por processo | 3 |
| Máximo da soma das tabelas por processo | 24 |
| Maior contador de aberturas de um arquivo | 6 |
| Acessos médios por `open` / `read` / `close` | 2,00 / 3,65 / 0,00 |

Gráfico: `graficos/X5_tabelas.png`.

**Evidências:** `resultados/arquivos.csv` e `resultados/arquivos_por_operacao.csv` (linhas com experimento=X5); `graficos/X5_tabelas.png`.

**Análise:** a tabela global chegou a 12 entradas, exatamente uma por página, e nunca passou disso, porque aberturas repetidas do mesmo arquivo reaproveitam a entrada e incrementam o contador (que chegou a 6, ou seja, 6 aberturas simultâneas da mesma página). No pico, as tabelas por processo somaram 24 entradas, o dobro da global: o mesmo FCB era compartilhado por várias aberturas, cada uma com sua posição. Isso mostra por que a posição precisa ficar na tabela do processo. Se ela ficasse no FCB, dois processos lendo a mesma página atrapalhariam a posição um do outro. O `close` custou 0 acessos: as aberturas são só de leitura, então o FCB nunca fica sujo e o diretório pai não precisa ser regravado. O `open` custou 2 acessos (ler `/` e `/www`).

**Veredito:** CONFIRMADA

### X6 — Cache de blocos (M1)

**Hipótese:** (a) a taxa de acerto crescerá com a capacidade até estabilizar quando a cache comportar o conjunto de blocos usados; (b) a LRU acertará mais que a FIFO, com a diferença diminuindo à medida que a capacidade cresce; (c) o write-back fará menos escritas físicas que o write-through, mas perderá blocos sujos numa queda de energia, enquanto o write-through não perde nada; (d) o write-back terá tempo de resposta menor que o write-through, porque tira as escritas do caminho crítico.

**Fundamentação:** Silberschatz, 13.4.3 (caching) e 12.6.2 (desempenho: buffer cache, escrita assíncrona e o risco de perder dados não gravados). A carga `es_reuso` segue uma distribuição de Zipf (poucos blocos muito acessados), e nesse cenário a recência é um bom indicador de reuso, o que favorece a LRU. O write-back agrupa várias escritas no mesmo bloco numa só gravação, mas deixa dados apenas na memória até a próxima sincronização (a cada 5 s no modelo).

**Configuração:** carga `es_reuso`: 3.000 requisições de 1 bloco (1.955 leituras e 1.045 escritas) sobre 992 blocos distintos, FCFS, HDD e interrupção. Queda de energia simulada na metade da carga (t = 11.733 ms). Varia a política (LRU × FIFO), a capacidade (64 a 2.048 blocos) e a escrita (write-through × write-back), além de uma execução sem cache. Mede o acerto, as escritas físicas, os blocos perdidos na queda e o tempo de resposta.

**Resultados:**

| Capacidade | Acerto LRU (%) | Acerto FIFO (%) | Resposta LRU WT (ms) | Resposta LRU WB (ms) | Escritas físicas LRU WT / WB | Perdidos na queda LRU WT / WB |
|---:|---:|---:|---:|---:|---:|---:|
| 64 | 39,6 | 33,1 | 74,7 | 23,4 | 1.045 / 715 | 0 / 28 |
| 128 | 49,1 | 43,9 | 33,4 | 26,2 | 1.045 / 630 | 0 / 51 |
| 256 | 57,7 | 53,3 | 22,0 | 47,6 | 1.045 / 543 | 0 / 55 |
| 512 | 64,2 | 60,1 | 18,2 | 45,4 | 1.045 / 541 | 0 / 55 |
| 1.024 | 67,0 | 67,0 | 16,9 | 38,9 | 1.045 / 541 | 0 / 55 |
| 2.048 | 67,0 | 67,0 | 16,9 | 38,9 | 1.045 / 541 | 0 / 55 |

Sem cache: resposta média de 3.500 ms (o disco satura) e 1.045 escritas físicas. As taxas de acerto da tabela são as do write-back (as mesmas do gráfico `X6_acerto.png`); no write-through elas diferem em no máximo 1,8 ponto percentual, porque a escrita muda a ordem de expulsão. Gráficos: `graficos/X6_acerto.png` e `graficos/X6_escrita.png`.

**Evidências:** `resultados/es.csv` (linhas com experimento=X6); `graficos/X6_acerto.png`; `graficos/X6_escrita.png`.

**Análise:**
- **(a) Capacidade:** o acerto sobe rápido até 512 blocos e estabiliza em 67,0% a partir de 1.024. A carga toca 992 blocos distintos, então com 1.024 cabe tudo e só sobram as faltas compulsórias (a primeira leitura de cada bloco). O teto de 67% não é limitação das políticas, e sim da carga.
- **(b) LRU × FIFO:** a LRU ganhou em todas as capacidades abaixo do conjunto de trabalho (6,5 pontos com 64 blocos, 4,1 com 512), e as duas empataram quando tudo cabe. A FIFO expulsa os blocos mais populares só por serem antigos, mesmo que tenham acabado de ser usados. Na LRU, esses blocos se mantêm no fim da lista. Confirmado.
- **(c) Escrita:** o write-through grava todas as 1.045 escritas. O write-back grava 715 com 64 blocos, 543 com 256 e 541 a partir de 512 (−48%), porque reescritas do mesmo bloco antes da sincronização viram uma gravação só. Em compensação, a queda de energia levou até 55 blocos que só existiam na cache. Confirmado.
- **(d) Tempo de resposta:** só se confirmou com cache pequena. Com 64 blocos, o write-through ainda está perto de saturar o disco (faltas + todas as escritas), e o write-back alivia isso (23,4 × 74,7 ms). A partir de 256 blocos, porém, o write-back foi **pior** (47,6 × 22,0 ms). A sincronização periódica despeja de uma vez todos os blocos sujos acumulados em 5 s, e, com FCFS, as leituras que chegam logo depois esperam a rajada de gravações terminar. O write-through espalha as escritas ao longo do tempo. A hipótese (d) não considerou o efeito da rajada de sincronização.

**Veredito:** PARCIALMENTE CONFIRMADA

## 4. Relação com sistemas reais

- **Escalonamento de disco (X1):** o Linux atual (blk-mq) oferece `mq-deadline`, `bfq`, `kyber` e `none`. O `mq-deadline` ordena as requisições por setor, como uma varredura, mas atribui um prazo a cada uma (500 ms para leituras e 5 s para escritas, por padrão) e atende as vencidas primeiro. É exatamente a correção para a inanição que o SSTF mostrou na carga concentrada. O BFQ distribui a banda entre processos com prioridade para os interativos, e por isso funciona bem em desktops com HDD. Em SSDs e NVMe, as distribuições costumam usar `none`: sem busca nem rotação, reordenar não ajuda. O Windows também não expõe um escalonador configurável, e o ordenamento fica por conta do próprio disco (NCQ) e da prioridade de E/S. O resultado ruim do SCAN na carga concentrada explica por que nenhum sistema real usa o SCAN "puro", que vai até a borda: as variantes LOOK e C-LOOK, que voltam na última requisição, são as que inspiram os escalonadores reais.
- **Polling × interrupção (X2):** os sistemas reais chegaram à mesma conclusão do X2. Para HDDs, usam interrupção e DMA. Para SSDs NVMe, cujo atendimento leva microssegundos, o Linux suporta polling na conclusão (`io_poll`, `io_uring` com `IORING_SETUP_IOPOLL`), e a rede usa o NAPI, que alterna entre interrupção (pouca carga) e polling (muita carga). É a ideia do ponto de equilíbrio medido no X2.
- **Acesso sequencial (X3) e leitura antecipada:** Linux (readahead), Windows (prefetch do cache manager) e macOS detectam acesso sequencial e leem blocos à frente, além de tentar alocar arquivos em extents contíguos (ext4, NTFS e APFS usam extents). É o mesmo efeito que deixou o compilador 2,5 vezes mais barato por acesso no X3.
- **Resolução de caminhos (X4):** no simulador cada nível é uma leitura do disco. Nos sistemas reais, o Linux mantém o **dentry cache** (dcache), e o Windows e o macOS têm caches de nomes equivalentes. Quase toda resolução de caminho acontece em memória, então o custo por nível fica ainda menor que os 0,04 ms observados. O X4 mostra o pior caso, sem essa cache.
- **Tabelas de arquivos abertos (X5):** no Linux, cada processo tem sua tabela de descritores (`files_struct`), que aponta para objetos `struct file` (posição e modo). Estes apontam para o inode, com contagem de referências, a mesma divisão global/por processo do simulador. A semântica do `unlink` com arquivo aberto (os blocos só são liberados no último `close`) é a do POSIX, usada no Linux e no macOS. O Windows, por padrão, recusa apagar um arquivo aberto, a menos que ele tenha sido aberto com `FILE_SHARE_DELETE`.
- **Cache de blocos (X6):** os sistemas reais usam cache unificada (page cache no Linux, cache manager no Windows, unified buffer cache no macOS) com write-back e gravação periódica. No Linux, as threads de flush acordam a cada `dirty_writeback_centisecs` (500 = 5 s, o mesmo intervalo do simulador) e gravam os dados sujos há mais de `dirty_expire_centisecs` (30 s por padrão). O risco medido no X6 (55 blocos perdidos) é a razão de existirem `fsync`/`F_FULLFSYNC` e o modo write-through (`O_SYNC` no Linux, `FILE_FLAG_WRITE_THROUGH` no Windows), usados por bancos de dados. A piora do tempo de resposta por rajadas de sincronização também acontece de verdade. Por isso o Linux não grava tudo de uma vez: ele limita a gravação de fundo (`dirty_background_ratio`) e força os processos que sujam páginas demais a gravar elas mesmas (`dirty_ratio`). A substituição real também não é LRU pura: o Linux usa listas ativa/inativa (uma aproximação de LRU que resiste a varreduras únicas), algo que nem a LRU nem a FIFO do simulador fazem.

## 5. Limitações do simulador

- **Disco simplificado:** a busca é linear na distância (1 ms + 0,003 ms/cilindro), e a rotação é sempre meia volta (4,17 ms), sem modelar a posição angular. Discos reais têm aceleração do braço, zonas com densidades diferentes, cache interna e reordenamento próprio (NCQ). Isso exagera a vantagem do acesso "exatamente em sequência" (X3 e X4) e pode mudar a ordem de SSTF e SCAN em cargas leves.
- **Uma requisição por vez, sem concorrência real:** a camada de blocos do sistema de arquivos atende os acessos em ordem, sem fila nem escalonador. Por isso X3, X4 e X5 não mostram a interação entre processos disputando o disco, que é o que a integração (X12) mediria.
- **Sem cache no caminho do sistema de arquivos:** no X4 cada nível de diretório vai ao disco. Num sistema real, o dentry cache e o page cache eliminariam a maior parte desses acessos, então o X4 mede o pior caso.
- **Cargas sintéticas e uma única semente:** cada experimento roda uma carga fixa. Diferenças pequenas (como a do SCAN × FCFS na aleatória, de 2% no deslocamento) podem não se manter com outras sementes; o grupo não mediu a variância.
- **Queda de energia simplificada:** o X6 conta quantos blocos estavam sujos no instante da queda, mas não modela journaling nem a consistência dos metadados, que nos sistemas reais (ext4, NTFS, APFS) evitam a corrupção do sistema de arquivos mesmo quando dados recentes se perdem.
- **Sincronização em rajada:** o write-back do simulador grava todos os sujos de uma vez a cada 5 s, sem limite de taxa nem prioridade para leituras, o que acentua a piora de resposta vista no X6(d).

## 6. Conclusões

1. Nenhum escalonador é o melhor em tudo. O SSTF teve a menor resposta média nas quatro cargas, mas com inanição na carga concentrada (espera máxima 36% maior que a do FCFS). O SCAN puro foi o pior na carga concentrada porque varre o disco inteiro. Isso justifica os escalonadores com prazos (mq-deadline) e as variantes LOOK.
2. O FCFS pode saturar o disco mesmo com carga moderada quando a ordem de chegada alterna regiões distantes (carga sequencial: 61 × 167 req/s). Reordenar requisições é, nesse caso, a diferença entre funcionar e não funcionar.
3. A escolha entre polling e interrupção depende do dispositivo: interrupção para dispositivos lentos (HDD: ~1% × 86–100% de CPU) e polling para dispositivos cujo atendimento é mais curto que o custo de tratar a interrupção (rápido: 0,5% × 1,1%).
4. Localidade domina o custo do acesso a disco: acesso sequencial custou 2,22 ms por acesso, contra 5,50 ms do direto (X3). Diretórios contíguos fizeram cada nível extra de caminho custar só 0,04 ms (X4).
5. A separação entre tabela global e tabelas por processo é o que permite vários processos lerem o mesmo arquivo com posições independentes (24 entradas por processo para 12 globais no X5).
6. A LRU supera a FIFO enquanto a cache é menor que o conjunto de trabalho. O write-back troca menos escritas (−48%) por risco de perda (até 55 blocos) e, com sincronização em rajada, por pior tempo de resposta.

## 7. Referências

- SILBERSCHATZ, A.; GALVIN, P. B.; GAGNE, G. *Operating System Concepts*. 9. ed. Wiley, 2013. Seções 10.4, 11.1–11.3, 12.1–12.6 e 13.2–13.4.
- Documentação do kernel Linux — BFQ (Budget Fair Queueing): https://docs.kernel.org/block/bfq-iosched.html
- Documentação do kernel Linux — escalonador deadline: https://docs.kernel.org/block/deadline-iosched.html
- Documentação do kernel Linux — `/proc/sys/vm/` (`dirty_writeback_centisecs`, `dirty_expire_centisecs`, `dirty_ratio`): https://docs.kernel.org/admin-guide/sysctl/vm.html
- Documentação do Python — `collections.OrderedDict`: https://docs.python.org/3/library/collections.html#collections.OrderedDict

## 8. Declaração de autoria e uso de IA

**Quem fez o quê:** os dois integrantes participaram do código e do relatório. Lucas Gaelzer Machado fez a maior parte do código (N2, N3 e M1) e registrou os commits; Stefan Augusto Reiznautt Chagas participou da implementação e fez a maior parte do relatório (experimentos, gráficos, análise e validação da entrega), com participação do Lucas.

**Uso de ferramentas de IA:**

| Ferramenta | Finalidade | Onde foi usada (arquivos ou seções) |
|---|---|---|
| Claude (Anthropic) | Tirar dúvidas sobre os algoritmos e a lógica, corrigir a lógica quando necessário e rodar os testes | `simes/es/escalonadores.py`, `simes/es/cpu.py`, `simes/arquivos/sistema.py`, `simes/es/cache.py` |
| Claude (Anthropic) | Conferir as implementações contra as regras do enunciado e encontrar erros no texto do relatório. | `RELATORIO.md` (seções 0 a 7) |
| Claude (Anthropic) | Escrever código pronto: a classe `SSTF` e o custo de CPU por polling e por interrupção | `simes/es/escalonadores.py` (classe `SSTF`), `simes/es/cpu.py` |
| Claude (Anthropic) | Configurar o repositório Git e fazer os commits e pushes do código; preencher os dados do grupo e o cabeçalho do relatório; remover as seções fora do escopo | `grupo.json`, `RELATORIO.md` (cabeçalho e seção 3), repositório |
| Claude (Anthropic) | Rodar os experimentos e resumir os resultados de X1 a X6 | `resultados/`, `RELATORIO.md` (seção 3) |
