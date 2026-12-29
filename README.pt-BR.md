# Cronista de Festas e Tradições do Bairro · ARA 6088

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6088/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6088/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Festas e Tradições do Bairro logo">

**Diário de festas e quermesses frequentadas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Diário de festas e quermesses frequentadas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Registre quem cozinhou, quem tocou e o que mudou: as pessoas são a tradição, não só a data.
- Peça antes de fotografar pessoas e credite a comunidade que mantém cada festa viva.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60880> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Festas a registrar no diário** = `40.0`
- **Já registradas** = `10.0`
- **Registradas por mês** = `3.0`
- **Meses de diário** = `8.0`

Saídas:

- **Falta registrar**: `30.0`
- **Necessário por mês**: `3.75`
- **Projeção de registradas**: `34.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara6088 demo
Neighborhood Festivals & Traditions Chronicler
{"agent": "ara6088", "name": "Neighborhood Festivals & Traditions Chronicler", "inputs": [40.0, 10.0, 3.0, 8.0], "result": [30.0, 3.75, 34.0, 25.0]}
$ ./bin/ara6088 calculate 40.0 10.0 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6088","port":60880}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só a `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes fixam os três nos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Respeite o patrimônio, as regras locais e as autorizações; em multidão ou emergência, siga as autoridades locais e ligue para os serviços de emergência. Peça antes de fotografar pessoas e credite a comunidade que mantém cada festa viva.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
