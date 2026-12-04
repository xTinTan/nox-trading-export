# nox-trading-export

Resumo diário, **só números**, de um registo de trading em papel (paper trading) e da infraestrutura de recolha de dados.

- Gerado automaticamente pelo servidor `nox-server` todos os dias por volta das 06:30 UTC.
- **Sem segredos:** sem chaves, credenciais, wallets, endereços de tokens, IPs, caminhos ou nomes de utilizador. Antes de cada push um verificador bloqueia o envio se encontrar algo parecido com um segredo (valores de configuração secretos, sequências base58/hex com 32 ou mais caracteres, blocos de chave privada PEM, caminhos absolutos do servidor, endereços IP).
- Não é aconselhamento financeiro. Os livros são simulados (paper), com regras congeladas antes do início.

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `latest.json` | Último resumo. |
| `history/AAAA-MM-DD.json` | Cópia diária (data UTC de `generated_at`). |

## Schema (`schema_version: 2`)

Datas em `AAAA-MM-DD`, instantes em ISO 8601 UTC (`...Z`). Montantes em EUR. Campos sem dados ficam a `0`, `[]` ou `null`: nunca são omitidos. Se uma secção não puder ser lida, aparece com `"erro": "<tipo>"`. Exceção: `forward.livros["B-short"].funding` fica a `null` quando a API externa não responde (ver abaixo).

**Mudanças na versão 2** (só acrescentos, só observação; as regras e decisões do registo forward não mudam): `regime` no topo; em cada livro, as listas `sinais` e `trades` e o campo `regime_entrada`; `funding` no livro `B-short`.

### Topo

| Campo | Descrição |
|---|---|
| `schema_version` | Versão deste formato (muda só se campos existentes mudarem de significado). |
| `generated_at` | Instante da geração (UTC). |
| `host` | Sempre `nox-server`. |
| `versoes.forward` | Identificador do código congelado do registo forward (16 hex do sha256 do ficheiro de hashes). |
| `versoes.forward_codigo_integro` | `true` se todos os ficheiros congelados continuam iguais ao registado. |
| `versoes.universe` | 16 hex do sha256 da lista de ativos. |
| `versoes.scanner` | Versão do código do scanner. |
| `regime` | Etiqueta de regime do mercado cripto no último dia com vela de BTC (ver secção `regime`). |
| `alertas` | Lista de frases curtas geradas por regras simples (vazia = tudo normal). |

### `forward` — livros em papel

`forward.livros` tem uma entrada por livro: `C` (ETFs, setup C1), `B` (cripto, B2), `B-short` (cripto short experimental, B3).

| Campo | Descrição |
|---|---|
| `setup`, `data_inicio` | Setup do livro e primeira vela do registo forward. |
| `ultimo_dia_processado`, `dias_processados` | Último dia de vela processado e total de dias. |
| `capital_inicial`, `equity`, `caixa` | Capital inicial; capital marcado a mercado; capital realizado (inicial + resultados fechados − custos pagos). |
| `pnl_aberto`, `nocional_aberto`, `retorno_pct` | Resultado latente das posições abertas, nocional a preço de entrada, retorno total em %. |
| `posicoes_abertas[]` | `ativo` (símbolo), `setup`, `direcao` (long/short), `entrada`, `stop`, `alvo`, `data_sinal`, `data_entrada`, `regime_entrada`. |
| `trades[]` | Cada trade fechado: `ativo`, `setup`, `direcao`, `data_sinal`, `data_entrada`, `data_saida`, `motivo_saida` (stop/alvo/tempo), `dias`, `r_liquido` (R líquido de custos, sem funding), `pnl_eur`, `regime_entrada`. |
| `sinais[]` | Cada sinal processado: `data_sinal`, `ativo`, `decisao` (aceite/rejeitado), `motivo` (da rejeição), `regime_entrada`. |
| `trades_fechados` | `n`, `r_medio` (R líquido de custos), `win_rate_pct`, `resultado_liquido_eur` (depois de custos), `custos_eur`, `drawdown_max_eur`, `drawdown_max_pct` (curva diária). |
| `hoje` | `sinais_gerados` e `sinais_aceites` processados hoje. |
| `desde_corrida_anterior` | Trades abertos e fechados pela última corrida do forward. |
| `trades_por_setup` | Por setup: `fechados`, `abertos`, `progresso_trades_pct` (face a 30 trades fechados). |
| `progresso` | `semanas_decorridas`, `semanas_alvo` (8), `progresso_semanas_pct`, `trades_alvo_por_setup` (30), `criterios_cumpridos` (8 semanas **e** 30 trades fechados por setup — só então se avalia o resultado). |

Também: `forward.avisos_total`, `forward.avisos_hoje` (avisos de dados registados pelo motor).

`regime_entrada` é o objeto `regime` (mesmos campos) do **dia do sinal**, ou seja, da última vela de BTC fechada antes da entrada (sem olhar para o futuro). Fica `null` se não houver dados.

### Forward v2 (desde 17/11/2026): C1 arquivado, C1R e C1R-placebo

Só acrescentos. Nenhum campo existente mudou de nome ou significado.

- `versoes.forward_rotulo`: rótulo da versão do código congelado (`"v2"`).
- `forward.livros.<livro>.estado`: `"ativo"` ou `"arquivado"`. `forward.livros.C.arquivado_desde` é a primeira vela sem entradas novas do C1. A posição que estava aberta fecha pelas regras do C1.
- `forward.livros_novos`: tem os livros `C1R` (C1-ATR alargado: 20 ETFs + 130 ações, filtro SPY acima da SMA200, stop 1,5×ATR14, alvo 2R, risco de 1% do capital da Conta C) e `C1R-placebo` (sombra: mesmas regras, entradas sorteadas, capital fictício que não conta para a Conta C).
  - Têm os mesmos campos de um livro de `forward.livros`, com uma exceção: `sinais_ultimo_dia` (só os sinais do último dia processado) substitui a lista `sinais` completa.
  - Campos extra: `estado` (`ativo`/`parado_drawdown`), `sombra` (bool), `seed` (no placebo; `null` no C1R) e `universo_n`.
  - Em `progresso`: `semanas_alvo` e `progresso_semanas_pct` ficam `null`, e `criterios_cumpridos` é ter 30 trades fechados.
- `forward.conta_c`: Conta C combinada (capital inicial + P&L do C1 + P&L do C1R).
  - Campos: `capital_inicial`, `caixa`, `equity`, `pnl_c1`, `pnl_c1r`, `nocional_aberto`.
  - `drawdown_pct`: maior queda em % desde 17/11, com pico inicial no capital de 16/11.
  - `drawdown_limite_pct`: 15.
  - `paragem`: `true` quando o drawdown passou o limite e o C1R e o placebo deixaram de abrir posições.
- `forward.filtro_regime_spy`: `data`, `spy_fecho`, `spy_sma200`, `acima` (o C1R só abre posições novas com `acima: true`).
- `forward.avaliacao_c1r`: avaliação pré-registada ao fim de 30 trades fechados do C1R.
  - Campos: `trades_fechados`, `trades_alvo` (30), `pronta`, `data_avaliacao`, `r_medio`, `ic90_lo`, `ic90_hi` (bootstrap por dia de entrada), `r_medio_placebo`, `retorno_c1r_pct`, `retorno_spy_pct` (comprar e manter SPY desde 17/11).
  - `passa` fica `null` até haver 30 trades. Depois é `true` só se o IC 90% estiver acima de 0, o R médio for maior que o do placebo e o retorno for ≥ ao do SPY.
- Alertas novos: `C1R: paragem por drawdown (Conta C acima de 15%)`, `C1R: avaliacao pronta (30 trades fechados)`, `filtro SPY indisponivel`, `forward v2: erro em <secção>`.

### Forward v3 (desde 24/11/2026): C1R e C1R-placebo entram à abertura de D+1

Só acrescentos. Nenhum campo existente mudou de nome ou significado.

- `versoes.forward_rotulo` passa a `"v3"`.
- Os sinais de D ≥ 2026-11-23 entram à abertura de D+1. O stop é abertura − 1,5×ATR14(D) e o alvo 2R. Não há entrada se a abertura já estiver abaixo do stop calculado com o fecho de D.
  - As posições abertas na v2 fecham pelas regras com que abriram.
- `forward.livros_novos.<livro>.entrada`: `"abertura_D1"` (v3) ou `"fecho_D"`.
- `forward.livros_novos.<livro>.entrada_abertura_desde_sinal`: primeiro dia de sinal com entrada à abertura.
- Em cada elemento de `trades` e `posicoes_abertas`, de todos os livros:
  - `versao`: rótulo da versão do forward com que o trade abriu (`"v1"`, `"v2"`, `"v3"`);
  - `versao_id`: o id dessa versão.
- `forward.avaliacao_c1r` conta os trades do C1R das duas versões (v2 e v3), como no pré-registo v3.
- Na tabela de sinais, um candidato que não entra pela regra da abertura aparece como `rejeitado`, com motivo `abertura_abaixo_stop` ou `sem_d1` (sem vela do ativo na sessão seguinte).

### `entra_proxima_abertura` — entradas previstas para a próxima abertura

Só observação: as regras e as decisões do registo forward não mudam. Os livros `B`, `B-short` (em `forward.livros`), `C1R` e `C1R-placebo` (em `forward.livros_novos`) entram à abertura de D+1. O motor só regista as decisões sobre os sinais de D na corrida que processa a vela de D+1, ou seja, um dia depois da entrada. Este campo antecipa essas decisões com o estado registado até ao fecho de D. Usa as mesmas regras do motor (ordem, vagas, limite diário, máximo por grupo, ativo ocupado, tamanho, exposição, filtro SPY, paragem), aplicadas só para ler e calcular.

| Campo | Descrição |
|---|---|
| `data_sinal` | D: último dia processado pelo livro. |
| `data_entrada_prevista` | D+1: sessão NYSE seguinte (C1R e placebo) ou dia seguinte (cripto). |
| `abertura_prevista_utc` | 09:30 de Nova Iorque em UTC (ações/ETFs) ou 00:00 UTC (cripto). |
| `abertura_ja_ocorreu` | `true` se essa hora já passou quando o export foi gerado (na cripto é sempre o caso às 06:30). |
| `estado` | `com_candidatos`, `sem_candidatos`, `vagas_cheias` (placebo com as vagas todas ocupadas: só suplentes), `filtro_spy_abaixo_sma200`, `paragem_drawdown`, `entrada_ao_fecho`, `arquivado`, `antes_do_inicio` ou `sem_dias_processados`. |
| `entrada_estimada_com` | `fecho_D`: a abertura de D+1 ainda não existe, por isso a entrada é estimada com o fecho de D. |
| `previstos_aceites` | Ativos que entram se a abertura real o permitir. |
| `n_candidatos`, `motivos` | Total de candidatos e contagem por motivo de rejeição prevista. No placebo, `suplente_<motivo>` conta os suplentes. |
| `max_posicoes`, `max_novos_dia`, `max_por_grupo` | Limites do livro. |
| `capital_base_eur`, `risco_por_trade_eur`, `posicoes_abertas_n`, `vagas_livres`, `nocional_aberto_eur` | Capital usado para o tamanho e estado das vagas antes das entradas. No C1R inclui a Conta C partilhada. |
| `regime_spy`, `drawdown_conta_c_pct` | Só no C1R e no placebo: filtro SPY de D e drawdown da Conta C ao fecho de D. |
| `lista[]` | Candidatos por ordem de prioridade: ret20 decrescente no C1R, ordem sorteada no placebo, volume médio 20 d no B e no B-short. Tem no máximo 15; `lista_omitidos` diz quantos ficaram de fora (contam em `motivos`). |
| `nota` | Como ler a previsão para o livro. |

Campos de `lista[]`:

- `ordem`, `ativo`, `grupo`, `fecho_D`, `atr14_D`; `ret20_pct` (C1R e placebo) ou `vol_usd20` (cripto).
- `entrada_ref`: entrada estimada (o fecho de D).
- `stop_ref`, `alvo_ref`:
  - C1R: fecho − 1,5×ATR14 e fecho + 2×1,5×ATR14.
  - B e B-short: stop e alvo da regra do setup, que não dependem da abertura.
- `abertura_valida` `{min, max}`: intervalo de abertura em que a entrada se mantém.
  - C1R: abertura acima de `stop_ref`.
  - B: entre o stop e (alvo + 2×stop)/3.
  - B-short: entre (alvo + 2×stop)/3 e o stop.
- `stop_previsto`, `alvo_previsto`: com a entrada estimada. No C1R, os reais são abertura − 1,5×ATR14(D) e abertura + 2R.
- `unidades_estimadas`, `nocional_estimado_eur`, `risco_eur_estimado`, `reduzido_por`.
- `previsto`: `aceite`, `rejeitado` ou `suplente`.
  - `suplente` só existe no placebo: o candidato entra se um aceite anterior ficar de fora à abertura.
- `motivo`: `ativo_ocupado`, `max_posicoes`, `grupo`, `exposicao` ou `limite_diario`.
  - Na cripto também pode ser `rr_abaixo_2`: há sinal, mas com a entrada estimada o alvo fica a menos de 2R. Este caso não chega à tabela de sinais do motor.

A entrada real pode ser diferente da prevista:

- No C1R não há entrada se a abertura ficar ≤ `stop_ref`. Nesse caso a vaga passa ao candidato seguinte que cumpra as regras.
- O nocional e a exposição dependem do preço de abertura.

Com a abertura real dada, a previsão é igual à decisão que o motor regista (verificado nos testes e com os dados de 01–02/12/2026).

### `sinais_ultimo_dia` e `hoje_detalhe`

- `forward.livros_novos.<livro>.sinais_ultimo_dia` são os sinais do último dia **já decidido** pelo motor.
  - Com entrada à abertura (v3), é o penúltimo dia processado: os sinais do último estão em `entra_proxima_abertura`.
  - Antes desta mudança mostrava o último dia com sinais registados. Por isso, com o filtro SPY desligado, podia mostrar sinais de há semanas.
- Campos novos:
  - `sinais_ultimo_dia_data`: o dia decidido.
  - `sinais_ultimo_dia_motivo_vazio`: `null`, ou `filtro_spy_abaixo_sma200` / `paragem_drawdown` / `sem_sinais` quando a lista está vazia.
  - `ultimo_dia_com_sinais`: o valor antigo.
- `hoje` não muda: conta as decisões registadas na corrida de hoje. Com entrada à abertura, são decisões sobre sinais de dias anteriores, já executadas. Em cada livro, `hoje_detalhe.datas_sinal` e `hoje_detalhe.datas_entrada` dizem a que dias se referem.

### `a_aguardar` (desde 18/11/2026)

Só acréscimo. Cada livro de `forward.livros` e de `forward.livros_novos` tem `a_aguardar`:

- `null`: o motor não ficou à espera de nada na última corrida.
- `{"data", "faltam", "corrida_forward"}`: o motor não processou `data` porque faltam velas de `faltam` (lista de símbolos). Espera até haver velas 2 dias mais recentes e depois processa sem esses ativos. `corrida_forward` é a hora UTC da corrida do forward que o registou.
- `{"erro": "<tipo>"}`: não foi possível ler o log do forward.

Explica, por exemplo, um livro com `dias_processados` a 0 ou um `ultimo_dia_processado` atrasado.

### `forward.livros["B-short"].funding` — funding real (Hyperliquid)

Só observação: o livro continua a usar a sua suposição fixa de funding; isto mede o que um short perpétuo teria realmente recebido ou pago.

| Campo | Descrição |
|---|---|
| `por_posicao[]` | Uma entrada por posição aberta e por trade fechado do livro (ver abaixo). |
| `total_eur` | Soma do funding em EUR das posições com dados. |
| `total_r` | Soma do funding em R das posições com dados. |
| `fonte` | Sempre `hyperliquid`. |
| `sem_dados` | Símbolos sem mercado perpétuo ativo na Hyperliquid (não entram nos totais). |

Campos de `por_posicao[]`: `ativo`, `moeda_hyperliquid` (ex.: SHIB → `kSHIB`), `estado` (`aberta`/`fechada`), `data_entrada`, `data_saida`, `horas` (horas na janela), `horas_com_taxa` (horas com taxa publicada; menor que `horas` se o mercado ainda não existia), `funding_eur`, `funding_r`, `r_bruto`, `r_liquido`. Posições sem dados levam `"sem_dados": true` e os valores a `null`.

Cálculo:

- **Fonte:** `POST https://api.hyperliquid.xyz/info` com `{"type": "fundingHistory"}`. É uma API pública, sem chave, e devolve uma taxa por hora.
- **Funding:** `funding_eur = Σ taxa_horária × nocional × (−direção)`. Um short **recebe** quando a taxa é positiva e paga quando é negativa.
  - O nocional é o de entrada, fixo.
  - Os preços são tratados como EUR, sem conversão cambial, como no resto do registo.
- **Janela:** de 00:00 UTC do dia de entrada (entrada à abertura) até ao fim do dia de saída, ou até à última hora fechada se a posição estiver aberta. A hora exata de saída dentro do dia não é conhecida, por isso conta-se o dia inteiro.
- **R:** `funding_r = funding_eur / risco da posição`.
  - `r_bruto`: R líquido de custos e sem funding (fechados: valor registado; abertos: R se fechasse ao último fecho).
  - `r_liquido = r_bruto + funding_r`.
- **Se a API falhar:** uma única tentativa por corrida. Se falhar, `funding` fica `null` e aparece um alerta; o resto do export sai normalmente.
- **Cache:** as taxas já obtidas ficam em cache local.

### `regime` — etiqueta de regime (BTC)

Calculada a partir das velas diárias de BTC, usando só velas até ao dia em causa.

| Campo | Descrição |
|---|---|
| `data` | Dia da vela de BTC usada. |
| `btc_vs_sma50`, `btc_vs_sma200` | Fecho `acima` ou `abaixo` da média simples de 50 / 200 fechos. |
| `var_20d_pct` | Variação do fecho face a 20 velas antes, em %. |
| `atr_pct` | ATR14 (Wilder) em % do fecho. |
| `tendencia` | `subida` se o fecho estiver acima das duas médias **e** `var_20d_pct > 0`; `descida` se estiver abaixo das duas **e** `var_20d_pct < 0`; `lateral` nos restantes casos. |
| `volatilidade` | `alta` se `atr_pct` for maior que a mediana do `atr_pct` dos últimos 250 dias (inclui o dia); senão `normal`. |

Com histórico insuficiente (menos de 200 velas para as médias, 264 para a volatilidade), os campos ficam `null`.

### `forward_ran`

`ultima_corrida` (UTC), `estado` (`ok`, `em_curso`, `falhou`, `recusou_codigo_alterado`, `outra_corrida_em_curso`, `nunca_correu`), `origem` (`systemd` ou `manual`), `correu_hoje`.

### `recolha` — descarregamento diário de velas

`ultima_corrida`, `fim`, `estado`, `modo`, `correu_hoje`, `systemd_resultado`, `ativos_total`, `ativos_com_dados_de_ontem` (última vela esperada: ontem na cripto, última sessão NYSE em ETFs/ações), `ativos_desatualizados` (só símbolos), `falhas`, `ativos_falhados`, `incompletos`, `ok_com_avisos`.

### `scanner` — recolha de lançamentos de tokens

`estado` (`ativo`/`pausado`), `pausado_desde` (data, ou `null`), `motivo_pausa`, `container_estado`, `container_saude`, `container_saudavel`, `tamanho_db_mb`, `snapshots_24h`, `tokens_vistos` (total), `tokens_24h`, `quote_budget_esgotado_24h` (snapshots sem preço USD por orçamento de consultas esgotado), `checkpoints_extra_24h` (`15m`, `30m`, `2h`, `4h`), `checkpoints_extra_24h_total`, `checkpoints_extra_saltados_24h`. Nunca inclui endereços de tokens.

Com `estado = "pausado"` (pausa decidida, desde 2026-11-23: as hipóteses pré-registadas não passaram) a recolha está parada de propósito: os contadores ficam a `null`/`0`, `versoes.scanner` mostra a última versão que correu e não há alertas do scanner.

### `backup`

`estado` (`ativo`/`pausado`), `pausado_desde`, `ultima_linha_em`, `resultado` (`ok`/`falha`), `integrity_check_ok`, `idade_horas` da última linha do log de backup da base do scanner. Com o scanner pausado, o backup próprio dele também está desativado: os valores são só informativos e não geram alertas.

## Alertas (regras)

forward não correu hoje · forward falhou/recusou · código forward alterado · recolha não correu hoje · N ativos sem dados · N ativos falhados · container não saudável · scanner sem snapshots em 24 h · último backup falhou / sem integrity_check · backup com mais de 26 h (estes alertas do scanner e do backup não se aplicam com `scanner.estado = "pausado"`) · avisos novos no forward · regime: dados de BTC indisponíveis · funding B-short: API Hyperliquid indisponível / erro a calcular / sem dados para <símbolos> · proxima abertura: erro em <livro>.
