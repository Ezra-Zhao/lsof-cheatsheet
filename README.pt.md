# Folha de consulta do lsof

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Flsof--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/lsof-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/lsof-cheatsheet/pulls)

Achou útil? Deixe uma ⭐ e fique à vontade para abrir issues e pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · [Español](README.es.md) · **Português**

Uma página. Trinta entradas: quem tem aberto um arquivo, um diretório ou uma porta; como as seleções do lsof se combinam (OR por padrão, `-a` para AND, as exclusões com `^` que seguem outras regras); os formatos de saída que os scripts leem (`-t`, `-F`); e o comportamento de permissões e códigos de saída que decide o que você realmente está vendo. Nada de folclore: cada entrada foi **executada de verdade** contra um processo real — um processo Python que mantém aberto um arquivo comum, guarda um arquivo já apagado, escuta em portas TCP, mantém um par de conexões ESTABLISHED, um socket UDP e um listener IPv6 — e repetida como o usuário sem privilégios `nobody`, com lsof 4.95.0, conferindo a semântica com a página de manual do lsof. Onde esta compilação surpreendeu (duas vezes), a folha diz isso.

Documentação oficial: https://github.com/lsof-org/lsof/blob/master/Lsof.8

## Para quem é

- Quem tem um serviço que não sobe com "Address already in use" e quer saber na hora qual processo detém a porta.
- Quem vê o disco cheio no `df`, mas o `du` não encontra os bytes: o clássico arquivo apagado mas ainda aberto.
- Quem escreve scripts e monitoramento: como alimentar o `kill` e um parser com `-t`/`-F`, e quando confiar no código de saída.
- Quem já se queimou com o OR padrão: adicionou `-i` para restringir e obteve *mais* resultados.

## Como usar

- **Imprima e cole na parede**: uma página, feita para imprimir.
- **Guarde no celular** para incidentes em produção.
- **Use como índice**: as trinta entradas cobrem o conjunto de trabalho diário do lsof — 9 de fundamentos, 9 de rede, 7 de lógica de seleção e scripting, 5 de saída, permissões e códigos de saída.

## Experimente em 30 segundos

```bash
lsof -v                        # confirme primeiro a versão (ambiente verificado: 4.95.0)
python3 -m http.server 8000 &  # levante um listener real
lsof -i :8000                  # quem está na porta 8000: nome do processo e PID
```

## A combinação de ouro

```bash
lsof -i :8080    # o primeiro comando quando um serviço diz "Address already in use"
```

## O que inclui

| Seção | Entradas | Conteúdo |
|---|---|---|
| 🧱 Fundamentos | 9 | Tudo o que está aberto, quem usa um arquivo/diretório, por PID/usuário/comando, apagado mas aberto (+L1), NFS |
| 🌐 Rede | 9 | Quem ocupa uma porta, só listeners, filtros de estado, UDP, IPv4/IPv6, modo numérico, por host, -t para o PID |
| 🧩 Lógica e scripting | 7 | A armadilha do OR padrão, AND com -a, exclusões ^ como pré-filtro, grupos de processos, por classe de FD, saída -F, repetição -r/+r |
| 🔧 Saída, permissões e códigos | 5 | A coluna SIZE/OFF, -b antibloqueio, códigos de saída e -Q, visibilidade root vs. usuário, -w sem avisos |
| **Total** | **30** | |

## Por que estas 30

1. **O OR padrão é a armadilha n.º 1 do lsof.** Sem `-a`, cada seleção que você adiciona *soma* resultados: `-p 1 -i :8080` devolve a união, não "os sockets do PID 1". Esta folha mediu a união, o AND e o pré-filtro de exclusões contra um processo real.
2. **O código de saída tem duas surpresas, bem onde dói num script.** O `+D` pode sair com 1 *mesmo imprimindo correspondências* (basta um arquivo da árvore que ninguém tenha aberto); o `-Q` transforma "sem correspondências" em saída 0. Ambas foram reproduzidas duas vezes nesta máquina antes de serem escritas.
3. **"Apagado mas aberto" é o caso emblemático do lsof.** O `df` diz cheio, o `du` não acha nada: um processo guarda um arquivo enorme já apagado. O processo de teste mantém um de propósito; o `+L1` e a listagem `-p` o denunciam, com ` (deleted)` após o nome.
4. **As exclusões `^` não participam do OR/AND.** São um pré-filtro aplicado antes, e podem esvaziar em silêncio um resultado que "deveria" corresponder — se uma consulta volta vazia, procure primeiro um `^` que tenha engolido o seu alvo.

## PRs são bem-vindos

Encontrou um erro ou um caso que vale acrescentar? Abra uma issue ou um PR. Antes de enviar um comando, execute-o de verdade e anote a sua versão do `lsof -v`: esta folha só imprime o que foi executado.

## Mais folhas do mesmo autor

- [Folha de consulta do grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 afirmações verificadas
- [Folha de consulta do awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 afirmações verificadas
- [Folha de consulta do find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 afirmações verificadas
- [Folha de consulta do systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 afirmações verificadas
- [Folha de consulta do kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 afirmações verificadas
- [Folha de consulta do tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 afirmações verificadas
- [Folha de consulta de expressões regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 afirmações verificadas
- [Folha de consulta do jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 afirmações verificadas
- [Folha de consulta do curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 afirmações verificadas
- [Folha de consulta do Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 afirmações verificadas
- [Folha de consulta do ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 afirmações verificadas
- [Folha de consulta do Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 afirmações verificadas
- [Folha de consulta do SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 afirmações verificadas
- [Folha de consulta do SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 afirmações verificadas
- [Folha de consulta do Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 afirmações verificadas

## Licença

MIT © 2026 Guangyi Zhao

---

📬 Discussão e avisos de novas folhas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (novas folhas, correções e votações de temas)
