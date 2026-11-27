# Hoja de trucos de lsof

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Flsof--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/lsof-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/lsof-cheatsheet/pulls)

¿Te resulta útil? Dale una ⭐ y siéntete libre de abrir issues y pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · **Español** · [Português](README.pt.md)

Una página. Treinta entradas: quién tiene abierto un archivo, un directorio o un puerto; cómo se combinan las selecciones de lsof (OR por defecto, `-a` para AND, las exclusiones con `^` que siguen otras reglas); las formas de salida que leen los scripts (`-t`, `-F`); y el comportamiento de permisos y códigos de salida que decide lo que realmente estás viendo. Nada de folclore: cada entrada se **ejecutó de verdad** contra un proceso real — un proceso Python que mantiene abierto un archivo normal, conserva un archivo ya borrado, escucha en puertos TCP, mantiene un par de conexiones ESTABLISHED, un socket UDP y un listener IPv6 — y se repitió como el usuario sin privilegios `nobody`, con lsof 4.95.0, contrastando la semántica con la página de manual de lsof. Donde esta compilación sorprendió (dos veces), la hoja lo dice.

Documentación oficial: https://github.com/lsof-org/lsof/blob/master/Lsof.8

## Para quién es

- Quien tiene un servicio que no arranca con "Address already in use" y quiere saber ya qué proceso tiene el puerto.
- Quien ve el disco lleno con `df` pero `du` no encuentra los bytes: el clásico archivo borrado pero aún abierto.
- Quien escribe scripts y monitoreo: cómo alimentar `kill` y un parser con `-t`/`-F`, y cuándo fiarse del código de salida.
- Quien ya se quemó con el OR por defecto: añadió `-i` para acotar y obtuvo *más* resultados.

## Cómo usarla

- **Imprímela y pégala en la pared**: una página, diseñada para imprimirse.
- **Guárdala en el teléfono** para incidentes en producción.
- **Úsala como índice**: las treinta entradas cubren el conjunto de trabajo diario de lsof — 9 de fundamentos, 9 de red, 7 de lógica de selección y scripting, 5 de salida, permisos y códigos de salida.

## Pruébalo en 30 segundos

```bash
lsof -v                        # confirma primero la versión (entorno verificado: 4.95.0)
python3 -m http.server 8000 &  # levanta un listener real
lsof -i :8000                  # quién está en el puerto 8000: nombre del proceso y PID
```

## La combinación de oro

```bash
lsof -i :8080    # el primer comando cuando un servicio dice "Address already in use"
```

## Qué incluye

| Sección | Entradas | Contenido |
|---|---|---|
| 🧱 Fundamentos | 9 | Todo lo abierto, quién usa un archivo/directorio, por PID/usuario/comando, borrado pero abierto (+L1), NFS |
| 🌐 Red | 9 | Quién ocupa un puerto, solo listeners, filtros de estado, UDP, IPv4/IPv6, modo numérico, por host, -t para el PID |
| 🧩 Lógica y scripting | 7 | La trampa del OR por defecto, AND con -a, exclusiones ^ como prefiltro, grupos de procesos, por clase de FD, salida -F, repetición -r/+r |
| 🔧 Salida, permisos y códigos | 5 | La columna SIZE/OFF, -b antibloqueo, códigos de salida y -Q, visibilidad root vs. usuario, -w sin avisos |
| **Total** | **30** | |

## Por qué estas 30

1. **El OR por defecto es la trampa n.º 1 de lsof.** Sin `-a`, cada selección que añades *suma* resultados: `-p 1 -i :8080` devuelve la unión, no "los sockets del PID 1". Esta hoja midió la unión, el AND y el prefiltro de exclusiones contra un proceso real.
2. **El código de salida tiene dos sorpresas, justo donde duele en un script.** `+D` puede salir con 1 *aunque imprima coincidencias* (basta un archivo del árbol que nadie tenga abierto); `-Q` convierte "sin coincidencias" en salida 0. Ambas se reprodujeron dos veces en esta máquina antes de escribirlas.
3. **"Borrado pero abierto" es el caso insignia de lsof.** `df` dice lleno, `du` no encuentra nada: un proceso conserva un archivo enorme ya borrado. El proceso de prueba mantiene uno a propósito; `+L1` y el listado `-p` lo delatan, con ` (deleted)` tras el nombre.
4. **Las exclusiones `^` no participan en el OR/AND.** Son un prefiltro que se aplica antes, y pueden vaciar en silencio un resultado que "debería" coincidir — si una consulta sale vacía, busca primero un `^` que se haya comido tu objetivo.

## Se aceptan PR

¿Encontraste un error o un caso que vale la pena añadir? Abre un issue o un PR. Antes de enviar un comando, ejecútalo de verdad y anota tu versión de `lsof -v`: esta hoja solo imprime lo que se ha ejecutado.

## Más hojas del mismo autor

- [Hoja de trucos de grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 afirmaciones verificadas
- [Hoja de trucos de awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 afirmaciones verificadas
- [Hoja de trucos de find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 afirmaciones verificadas
- [Hoja de trucos de systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 afirmaciones verificadas
- [Hoja de trucos de kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 afirmaciones verificadas
- [Hoja de trucos de tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 afirmaciones verificadas
- [Hoja de trucos de expresiones regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 afirmaciones verificadas
- [Hoja de trucos de jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 afirmaciones verificadas
- [Hoja de trucos de curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 afirmaciones verificadas
- [Hoja de trucos de Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 afirmaciones verificadas
- [Hoja de trucos de ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 afirmaciones verificadas
- [Hoja de trucos de Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 afirmaciones verificadas
- [Hoja de trucos de SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 afirmaciones verificadas
- [Hoja de trucos de SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 afirmaciones verificadas
- [Hoja de trucos de Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 afirmaciones verificadas

## Licencia

MIT © 2026 Guangyi Zhao

---

📬 Discusión y avisos de nuevas hojas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (nuevas hojas, correcciones y votaciones de temas)
