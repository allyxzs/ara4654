# Curador de Automação Residencial DIY · ARA 4654

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4654/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4654/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Automação Residencial DIY logo">

**Curador de automação residencial diy com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de automação residencial diy com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela bancada que você realmente tem: peças à mão, minutos e prática vencem qualquer top dez global.
- Automatize primeiro o que é baixa tensão: sensores, luzes a bateria e relés USB. Qualquer coisa dentro da parede ou na rede elétrica é trabalho de eletricista habilitado, não experimento de fim de semana.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a checagem de segurança vem antes da pressa na bancada.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus projetos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:46540> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (projetos de automação residencial)** = `30.0`
- **Já classificados** = `7.5`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `6.0`

Saídas:

- **Falta classificar**: `22.5`
- **Necessário por semana**: `3.75`
- **Projeção de classificados**: `19.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4654 demo
DIY Home Automation Curator
{"agent": "ara4654", "name": "DIY Home Automation Curator", "inputs": [30.0, 7.5, 2.0, 6.0], "result": [22.5, 3.75, 19.5, 25.0]}
$ ./bin/ara4654 calculate 30.0 7.5 2.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4654","port":46540}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados maker nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: eletrônica só em baixa tensão (bateria e USB), sem contas e sem rastreamento. Nunca mexa na rede elétrica da casa: isso é trabalho de profissional habilitado, e voo de drone segue as regras locais. Automatize primeiro o que é baixa tensão: sensores, luzes a bateria e relés USB. Qualquer coisa dentro da parede ou na rede elétrica é trabalho de eletricista habilitado, não experimento de fim de semana.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (46xx · Robótica, Eletrônica & Cultura Maker).
