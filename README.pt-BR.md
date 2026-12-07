# NFL Big Data Bowl 2027 — do Combine ao desempenho na NFL

[![CI](https://github.com/ptkguedes/NFL-BigDataBowl2027/actions/workflows/ci.yml/badge.svg)](https://github.com/ptkguedes/NFL-BigDataBowl2027/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.12-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

> Versão curta em inglês, para leitura rápida: [README.md](README.md). O texto de métodos em inglês está em [docs/METHODS.md](docs/METHODS.md). Este arquivo é a documentação completa em português.

Análise reproduzível, com testes, para o [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027) (tema: *Combine to NFL Performance*). A pergunta é se um número tirado do rastreamento de 10 Hz do Combine aparece no resultado da temporada regular, e se esse número se repete no mesmo jogador antes de qualquer correlação com ele ser levada a sério.

O rascunho da submissão está em [docs/WRITEUP_DRAFT.md](docs/WRITEUP_DRAFT.md) (a Parte A foi reescrita em 2026-11-27).

## Achados principais

Os valores abaixo são os arredondamentos da Parte A do write-up. A Parte B guarda mais casas decimais da mesma varredura. As tabelas agregadas estão em `notebooks/aggregates/` (`reliability.csv`, `game_metric_reliability.csv`, `forty_split_reliability.csv` e `candidates.csv`). Não têm linhas de jogador. A linha de comando não as recalcula. O notebook de submissão desenha a Figura 1, o mapa de confiabilidade, a partir das três primeiras. A ferramenta continua rodando a família anterior de seis testes, descrita mais abaixo.

- **O rastreamento do Combine repete a velocidade máxima, não o primeiro passo.** Depois de tirar a média da classe de draft, a concordância entre tentativas é 0,99 para a velocidade máxima das 40 jardas e 0,98 para o split voador de 10 a 20 jardas (375 jogadores com dois reps utilizáveis). Nos drills com duas tentativas, a concordância mediana é 0,27 para o pico de aceleração no primeiro segundo, 0,17 para a distância coberta nesse segundo e 0,14 para o tempo até 3 jardas por segundo.
- **Uma correlação forte de defensive back não sobrevive à própria régua.** A velocidade mantida na quebra do backpedal de 45 graus acompanha o EPA permitido em cerca de -0,60 (intervalo -0,81 a -0,25, 26 backs). Dentro desta amostra não é o acaso de um jogador só: as correlações parciais ficam em cerca de -0,57 a -0,60 depois da posição no draft e depois do tempo das 40 jardas, e tirar qualquer jogador deixa a correlação entre -0,71 e -0,52. A medida em si não se repete. Duas tentativas válidas concordam em 0,17 (10 pares, intervalo -0,56 a 0,75). De 241 tentativas, 171 (71%) não mostram quebra dentro da janela de busca, então não têm número de retenção. Uma medida que concorda consigo mesma em 0,17 não sustenta correlação mais forte que cerca de 0,41 nem com um desfecho perfeito, e -0,60 está acima desse teto. No domingo ela também não aparece onde deveria: a separação permitida é -0,03 (26 backs), e a velocidade de fechamento no lançamento é +0,17 (20 corners), o sentido errado. O write-up trata -0,60 como acaso, não como traço para draftar.
- **Nenhum candidato de rastreamento do Combine sobrevive à correção para testes múltiplos.** Sete candidatos, do drill ao resultado da temporada, foram testados com correção de Holm. Nenhum passa. O que mais chegou perto foi a velocidade máxima do drill de pass rush contra a taxa de pressão (correlação +0,31, 69 jogadores, probabilidade de Holm 0,067). O resultado de retenção acima é um oitavo olhar, de uma passagem anterior, e não entra nesses sete.
- **O elo que se sustenta é o do jogo, e o cronômetro já o tem.** Um get-off mais rápido na linha defensiva acompanha uma taxa de pressão mais alta (correlação -0,45, intervalo -0,62 a -0,23, 69 linemen), depois do peso e de quanto o jogador alinha na borda. O próprio get-off se repete em 0,97. A Next Gen Stats já publica esse tempo. Em 54 desses linemen, com os mesmos controles, o split eletrônico oficial de 10 jardas acompanha mais pressões (-0,36, intervalo -0,58 a -0,10) e um get-off mais rápido (+0,32, intervalo +0,05 a +0,55). Versões de rastreamento da largada não acrescentam nada quando esse split oficial já está no modelo.

## Por que o código é assim

O pacote responde duas perguntas pré-registradas. Tight ends: explosividade e frenagem do Combine (split de 10 jardas, 3-cone e o drill de posição) acompanham a separação de rota e o resultado quando o jogador é alvo? Defensive backs: a transição do backpedal para a quebra (`BACK_PEDAL_AND_TRANSITION_45_DEGREE_REACTION`) acompanha a separação permitida, as completações permitidas e o EPA permitido?

As emendas datadas A1-A6 (2026-11-15) estão em `src/bdb2027/preregistration.py`. As comparações são dentro da classe de draft, com intervalo de Fisher e um limiar de Bonferroni para a família de seis testes (`0,05 / 6`). Uma linha com menos de 20 jogadores fica marcada como `small_n`.

A varredura de confiabilidade de 2026-11-27 é uma passagem posterior. Não é mais uma flag da linha de comando. O notebook de submissão desenha a Figura 1 a partir das tabelas agregadas em `notebooks/aggregates/`. Ele não desenha o gráfico antigo de retenção, um ponto por jogador, como figura da submissão. As figuras precisam de `matplotlib`, que está em `requirements-dev.txt`.

## Stack

O CI roda em Python 3.12. O pacote exige Python 3.11+. Em tempo de execução: NumPy e pandas. Em desenvolvimento: pytest, ruff e matplotlib (só para as figuras). O GitHub Actions roda ruff e pytest em todo push e pull request.

## Como rodar

Os dados da competição não estão incluídos. Aceite as regras do Kaggle, baixe os nove CSVs e coloque-os em `data/` (a pasta está no gitignore). Não faça commit deles e não os redistribua.

```bash
python3 -m venv .venv
.venv/bin/pip install -e . -r requirements-dev.txt
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv
```

O comando grava `outputs/effects.csv` e `outputs/effects_sensitivity.csv` (os testes de defensive back sem a classe de 2024). Não grava um arquivo de submissão de previsão. Se faltar arquivo em `data/`, o processo sai com status 1 e diz quais faltam.

Passagens opcionais gravam mais tabelas agregadas. `--robustness` e `--scenarios` são checagens extras da métrica de retenção de velocidade, que o write-up já não trata como achado. `--cb-exploratory` roda as tabelas de man/zone de cornerback e o modelo de ameaça. `--cb-bootstrap-draws` define o bootstrap por cluster desse modelo (padrão 200).

```bash
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv --robustness --scenarios
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv --cb-exploratory
```

O esqueleto do notebook do Kaggle é `notebooks/bdb2027_combine_to_nfl.ipynb`.

Um arquivo externo de ratings só entra com `--enable-external-benchmark`. Ratings do Madden não foram verificados contra a regra de dados externos da competição. A comparação não baixa, não faz scrape e não grava ratings. Não faça commit de um arquivo de ratings. O detalhe está na seção de ratings externos abaixo.

### Testes

```bash
.venv/bin/ruff check .
.venv/bin/pytest
```

45 funções de teste. Elas não leem os dados da competição. Uma confere se a Figura 1 marca a velocidade máxima das 40 jardas e o get-off nas tabelas agregadas publicadas. `tests/test_writeup.py` também confere se o texto da submissão fica em no máximo 2.000 palavras e em menos de 10 tabelas e figuras.

## Layout

```text
src/bdb2027/      carga, features de drill, desfechos, ligação, robustez, análises exploratórias de CB
notebooks/        notebook do Kaggle
tests/            testes unitários em fixtures sintéticos
docs/             rascunho do write-up, checklist de regras, métodos
```

## Limitações

- As amostras são pequenas. A checagem de retenção usa 26 defensive backs, e a concordância entre tentativas dessa medida usa 10 pares.
- "Quebra" não é um evento oficial do Combine. O código define como uma mudança de 45 graus no rumo depois que o atleta já está em movimento.
- O rastreamento cobre só as classes de draft de 2023 a 2025. O rastreamento de jogo cobre os 510 draftados dos arquivos da competição.
- Os testes não recalculam a varredura de confiabilidade. Eles checam o pipeline em fixtures sintéticos e os limites de tamanho do write-up.

## Dados e licença

Os dados da competição estão sob [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Não estão neste repositório e não podem ser redistribuídos. As regras também proíbem entregá-los a quem não aceitou as regras da competição. Os nove arquivos:

- `players.csv`
- `combine_results.csv`
- `combine_tracking.csv`
- `player_play.csv`
- `games.csv`
- `player_career_successes.csv`
- `game_tracking_2023.csv`
- `game_tracking_2024.csv`
- `game_tracking_2025.csv`

Coloque-os em `data/` na máquina local, ou deixe um notebook do Kaggle ler `/kaggle/input/nfl-big-data-bowl-2027/`. O que foi conferido nas regras está em [docs/RULES_CHECKLIST.md](docs/RULES_CHECKLIST.md). Os arquivos foram conferidos num `data/` local em WSL em 2026-11-15. A pasta `data/` está no gitignore.

O código e a documentação deste repositório estão sob a [licença MIT](LICENSE), copyright 2026 Patrick Guedes de Melo. A licença MIT não cobre os dados da competição.

## Família pré-registrada

As duas perguntas foram fixadas antes das correlações de desfecho e emendadas em 2026-11-15, depois de um primeiro olhar. As emendas são A1-A6 em `src/bdb2027/preregistration.py`, e o write-up precisa dizer que elas vieram depois desse olhar.

A família tem seis testes. Dois são primários (`te_primary_decel_separation`, `db_primary_break_separation`). Os outros quatro são secundários e compartilham um limiar de Bonferroni, `0,05 / 6`. O código reporta a correlação agregada dentro da classe, um intervalo de Fisher de 95%, as contagens por classe e `small_n` quando entram menos de 20 jogadores. O teste de 3-cone de tight end permanece na família e é marcado `underpowered` (emenda A5).

`--robustness` grava `<output>_robustness.csv`, checagens agregadas de robustez da linha de retenção de velocidade do defensive back contra EPA permitido.

`--scenarios` grava `<output>_scenarios.csv` e `<output>_cushion.csv`. A tabela de cenários é um posterior por bootstrap dentro da classe, com priori plana (4.000 sorteios, semente 2027) e faixas de 90% (percentis 5 e 95). Ela reporta a fração de sorteios com inclinação negativa, a probabilidade de um back no percentil 75 ou 25 de retenção dentro da classe permitir menos EPA por alvo do que a mediana da classe, e a diferença alto-menos-baixo por alvo e por temporada. A figura de temporada usa `ASSUMED_TARGETS_PER_SEASON = 60` em `src/bdb2027/scenarios.py`, uma suposição sobre um titular de tempo integral, e também reporta a mediana observada de alvos creditados. A tabela de cushion compara o alinhamento de quebras censuradas e de quebras detectadas.

O write-up já não trata a retenção de velocidade como achado, porque a medida falha na checagem entre tentativas. Essas duas flags recalculam a métrica. Elas não mudam essa conclusão. Estimativas ajustadas de cenário que apareciam num lead anterior do README não estão guardadas neste repositório, então não são repetidas aqui.

## Ratings externos opcionais

Um arquivo externo de rating só é permitido quando está disponível publicamente para todos os participantes sem custo, ou quando cumpre o Reasonableness Standard do organizador. Veja a seção 2.6 das regras em [docs/RULES_CHECKLIST.md](docs/RULES_CHECKLIST.md). Ratings do Madden não foram verificados contra esse teste. A comparação está implementada e desligada por padrão. Ela não baixa, não faz scrape e não grava ratings. Não faça commit de um arquivo do Madden.

```bash
python -m bdb2027 --data-dir data --enable-external-benchmark \
  --external-benchmark /path/outside/the/repo/ratings.csv
```

As colunas esperadas são `nfl_id` e qualquer uma entre `speed`, `acceleration`, `agility`, `change_of_direction`, `route_running`, `release`, `man_coverage` e `zone_coverage`.

## Cornerbacks exploratórios

Não é pré-registrado. Os testes de defensive back ainda juntam CB, SS, FS, DB e S. Esta passagem fica só com `nfl_position == CB`, nos mesmos jogos de temporada regular e na mesma regra de crédito de cobertura (um draftado adversário com atribuição ativa, o mais próximo em `pass_forward`, a até 5 jardas). Os safeties ficam nos testes originais e fora destas tabelas.

A divisão é a `coverage_assignment` do próprio corner, não `team_coverage_man_zone`.

A atribuição é a tarefa que aquele corner recebeu na jogada. A coluna do time é o shell defensivo, e é a mesma para todo defensor naquela jogada. Um shell Cover-1 é marcação com uma zona profunda atrás. Um shell Cover-3 é zona, e os dois corners não fazem o mesmo trabalho. A regra de crédito já exige uma `coverage_assignment` ativa, então a divisão usa essa mesma coluna. O shell do time entra só como auditoria de concordância.

Um token que contém MAN e não contém uma palavra de zona é man (`MAN`, `MAN_MATCH`, `2_MAN`). Um token que contém uma palavra de zona e não contém MAN é zone (`ZONE`, `DEEP_FREE`, `CURL_FLAT_LEFT` e a mesma família: FLAT, HOOK, SEAM, QUARTER, HALF, THIRD, BRACKET, PALM). Um token que nomeia os dois, ou nenhum (`MAN_ZONE`, `COVER_3`, `NO_ASSIGNMENT`), é `other` e fica de fora das linhas de man e de zone. A checagem antiga de robustez da retenção é outra regra, `MAN` exato contra todo o resto, e não muda.

A tabela tem uma linha por cornerback e tipo de cobertura com pelo menos um alvo creditado. Ela reporta alvos, taxa de completação permitida, EPA permitido e separação permitida. Cada célula tem a média crua (`mean_epa`, `mean_separation`, `completion_rate`) ao lado da estimativa encolhida por Bayes empírico. Completação usa um modelo beta-binomial. EPA e separação usam um modelo normal-normal com variância entre cornerbacks de DerSimonian-Laird, guardada em `epa_tau2` e `separation_tau2`. Os intervalos de 95% plugam esses hiperparâmetros, então não incluem a incerteza sobre a própria priori.

Quando essa variância entre cornerbacks é estimada em 0, `epa_pooling` ou `separation_pooling` fica `complete`. Todo cornerback naquela cobertura passa a ter o mesmo valor encolhido e o mesmo intervalo: a média compartilhada. Uma amostra de zone em que os corners se parecem depois do ruído dentro da jogada faz isso, e a coluna de EPA encolhido fica idêntica nas linhas de zone. A média crua do jogador em `mean_epa` não muda. O arquivo de resumo conta essas linhas (`n_zone_epa_complete_pool` e os equivalentes de man e de separação) e repete a explicação em `complete_pool_note`. `partial` significa que o valor encolhido é puxado para a média da cobertura, mas ainda difere por cornerback. A figura desenha o EPA encolhido das linhas que passam do piso, então o pooling completo empilha esses pontos. Leia `mean_epa` para o valor do jogador sem pooling.

Uma linha com menos de 5 alvos fica marcada `meets_floor=False`. `small_n` liga abaixo de 20 alvos, o mesmo limiar das tabelas pré-registradas.

### Probabilidade de ameaça

Um confronto creditado é ameaça quando o `pass_result` do recebedor alvo é `C`. Completação é o evento que o rep deve impedir, e é registrada depois do lançamento. EPA positivo foi deixado de lado porque mistura jardas depois da recepção. Um corte de separação na recepção foi deixado de lado porque aquele frame é depois do lançamento e repete a geometria do rastreamento.

O modelo é uma regressão logística com penalidade L2 e um intercepto normal por cornerback. As inclinações são log-odds por 1 desvio-padrão da amostra de estimação, e a tabela também reporta a mudança média na probabilidade de completação para um aumento de 1 desvio-padrão. A penalidade é escolhida por validação cruzada agrupada, que pontua corners deixados de fora com o intercepto em zero. Traços do Combine não variam dentro de um cornerback, então um intercepto sem penalidade engoliria envergadura, broad jump e vertical. Pontuar um corner deixado de fora com intercepto zero preserva coeficientes de traço que preveem alguém que o ajuste não viu. Os intervalos são percentis de um bootstrap por cluster que reamostra corners e reajusta com aquela penalidade fixa. Ficam em branco quando menos de 20 ajustes de bootstrap dão certo. A calibração (Brier, log loss, bins de confiabilidade, ECE) é a validação cruzada agrupada, comparada com um modelo só de intercepto nas mesmas dobras.

Features, todas conhecidas no lançamento ou antes:

- separação entre o cornerback e o recebedor creditado em `pass_forward`
- velocidade de fechamento, positiva quando essa distância está diminuindo (direção NGS: 0 graus é +y, 90 graus é +x)
- erro de quadril, o ângulo entre a orientação `o` e a direção até o recebedor
- erro de movimento, o mesmo ângulo para a direção de deslocamento `dir`
- velocidade `s` do cornerback e magnitude da aceleração `a` (os arquivos não assinam `a`)
- mudança na velocidade do cornerback a partir de cerca de 0,5 segundo antes do lançamento
- `wing_span`, `broad_jump` e `vertical` do Combine

Altura, peso e comprimento de braço ficam de fora para a envergadura não ser dividida com o comprimento de braço.

Jogadas sem timestamp de `pass_forward` são descartadas. Nomes de evento que registram o resultado do lançamento (`pass_outcome_*`, `pass_arrived`, tackle, touchdown e a mesma família) são descartados. Todo outro frame só é mantido em `pass_forward` ou antes.

### Arquivos

`--cb-exploratory` grava:

- `outputs/effects_cb_coverage.csv` — a tabela man/zone no nível do jogador, com médias cruas ao lado dos valores encolhidos e a flag `epa_pooling` (`complete` quando tau^2 é 0). Não faça commit.
- `outputs/effects_cb_coverage_audit.csv` — strings de atribuição, o rótulo man/zone/other e a concordância com o shell do time. Sem ids de jogador.
- `outputs/effects_cb_coverage_summary.csv` — a escolha do rótulo, o piso e a taxa de concordância.
- `outputs/effects_cb_threat_effects.csv` — coeficientes, razões de chance e diferenças de probabilidade, com intervalos.
- `outputs/effects_cb_threat_calibration.csv` — bins de confiabilidade da validação cruzada agrupada.
- `outputs/effects_cb_threat_metrics.csv` — Brier, log loss, ECE, tamanho de amostra e a definição de ameaça.

A seção "Exploratory cornerbacks" pode desenhar `bdb2027.figures.figure_cb_coverage` e `figure_threat_effects`. A figura de cobertura tem um ponto por jogador. Não exporte isso para fora do Kaggle. O notebook de submissão não a desenha. A Figura 1 do write-up é o mapa agregado de confiabilidade.

Limites para ter em mente: a regra de crédito ainda vê só alvos de draftado contra draftado, as amostras por cornerback são pequenas, os intervalos tratam a priori de encolhimento como conhecida, e nada aqui ajusta por adversário, qualidade do lançamento ou drops. Não é um dos seis testes pré-registrados.

## Notas de método que afetam os números

- Desaceleração é a queda de velocidade por segundo. A coluna `a` nunca é negativa nos arquivos, então não é usada como freio com sinal.
- "Quebra" não é um evento oficial no rastreamento do Combine. É o primeiro frame, depois que o atleta está em movimento, em que o rumo mudou 45 graus em relação ao rumo inicial. O limiar está pré-registrado em `src/bdb2027/preregistration.py`.
- A separação de tight end é `separation_at_pass_forward` em jogadas em que ele é alvo e `lined_up_position` é TE.
- Os desfechos usam só jogos da temporada regular (emenda A1, 2026-11-15).
- O rastreamento de jogo cobre só os 510 draftados. Um defensive back draftado recebe o crédito de um alvo quando o recebedor alvo é um draftado rastreado e o defensive back é o defensive back adversário mais próximo com `coverage_assignment` ativa, a até 5 jardas em `pass_forward` (emenda A2). A separação permitida é o `separation_at_pass_forward` do recebedor. Completações permitidas e EPA permitido vêm dessa jogada. São definições de análise, não colunas publicadas de defensor.
- A quebra só é procurada nos primeiros 5,5 s de cada tentativa, porque as tentativas de backpedal de 2024 são cortadas em cerca de 6 s (emenda A3). Tentativas sem quebra até lá são censuradas em 5,5 s, e os dois testes de tempo de quebra de defensive back usam uma correlação de Spearman dentro da classe (emenda A6). Retenção de velocidade só existe para quebras detectadas. A linha de comando também grava `<output>_sensitivity.csv` com os testes de defensive back sem a classe de 2024.
- Os intervalos de Fisher usam `n - 3 - (k - 1)` graus de liberdade para `k` classes de draft (A4). O teste de 3-cone de tight end é marcado `underpowered` (A5).
- Jogadas com `play_nullified_by_penalty` igual a `Y` são descartadas.
- A classe de draft é `draft_year`. Preditores e desfechos são centrados na média dentro da classe antes da correlação.
