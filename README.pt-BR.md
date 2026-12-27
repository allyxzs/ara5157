# Cronista de Jogos Mobile Casuais · ARA 5157

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5157/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5157/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Jogos Mobile Casuais logo">

**Cronista de jogos mobile casuais com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de jogos mobile casuais com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva o diário de jogo enquanto está quente: o que leu claro, o que confundiu e a nota que você agradecerá na próxima fase.
- Jogo mobile casual cabe no ônibus: sessões de um polegar, offline primeiro e sequências que perdoam um dia perdido em vez de punir.
- Progresso é informação, não pressão: uma semana de jogo mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus saves, notas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:51570> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Memórias a registrar (sessões mobile casuais)** = `26.0`
- **Já registradas** = `6.5`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `7.0`

Saídas:

- **Falta registrar**: `19.5`
- **Necessário por semana**: `2.79`
- **Projeção de registradas**: `26.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5157 demo
Casual Mobile Games Chronicler
{"agent": "ara5157", "name": "Casual Mobile Games Chronicler", "inputs": [26.0, 6.5, 3.0, 7.0], "result": [19.5, 2.79, 26.0, 25.0]}
$ ./bin/ara5157 calculate 26.0 6.5 3.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5157","port":51570}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Sem apostas e sem dinheiro real: registros, rankings e recordes pessoais são só notas de jogo. Conteúdo de jogos protegidos só como referência breve; jogue e compartilhe só o que é seu ou licenciado para você. Jogo mobile casual cabe no ônibus: sessões de um polegar, offline primeiro e sequências que perdoam um dia perdido em vez de punir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (51xx · Videogames, Mundos Digitais & Play).
