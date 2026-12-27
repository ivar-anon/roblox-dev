# roblox-dev

**Un plugin de Claude Code para desarrollo de juegos en Roblox.** Skills que
hacen que Claude escriba código Roblox/Luau como lo escriben los ingenieros
con experiencia real en Roblox: remotes a prueba de exploits, DataStores que
no pierden el progreso de los jugadores, loops de frame que no fugan memoria,
y tipado `--!strict` por defecto.

*Read in English: [README.md](README.md)*

## Antes / después

Un remote de compra como lo suele escribir el código de IA genérico:

```lua
--!strict
BuyItem.OnServerEvent:Connect(function(player, itemId, quantity, price)
	Shop.charge(player, price * quantity)
	Shop.grant(player, itemId, quantity)
end)
```

> **Lo que marca `roblox-security`:** el cliente elige el `price` (manda `0`
> o `-1000` y le pagan), `quantity` acepta `NaN`, `math.huge` y
> decimales, cualquier `itemId` pasa, y nada impide que un cliente lo dispare
> 1.000 veces por segundo.

El mismo remote con el plugin instalado, usando
[`SafeRemote`](skills/roblox-security/references/safe-remote.md) (rate limit → tipo → rango → catálogo
del servidor → precio del servidor):

```lua
--!strict
local Catalog: { [string]: { price: number } } = {
	Sword = { price = 250 },
	Potion = { price = 40 },
}

SafeRemote.on("BuyItem", {
	rate = { perSecond = 3, burst = 5 },
	args = { SafeRemote.isStringUpTo(32), SafeRemote.isIntegerIn(1, 100) },
}, function(player, itemId, quantity)
	local item = Catalog[itemId]
	if item and Shop.charge(player, item.price * quantity) then -- server-side price
		Shop.grant(player, itemId, quantity)
	end
end)
```

## Por qué

Claude escribe buen Lua. Pero Roblox no es Lua: es un entorno de red hostil
donde cada cliente es un exploiter potencial, las llamadas a DataStore fallan
con regularidad, y una conexión de evento fugada por respawn termina en un
servidor caído. El código Roblox generado por IA genérica falla en estas
cosas de formas que solo descubrís en producción.

Este plugin codifica los patrones de los que un juego de Roblox en producción
vive o muere — extraídos de desarrollo real — para que Claude los aplique
automáticamente cada vez que trabajás en código Luau.

## Instalación

```
/plugin marketplace add ivar-anon/roblox-dev
/plugin install roblox-dev@roblox-dev
```

Para probarlo por una sesión sin instalarlo, descargá este repositorio y abrí
Claude Code con la opción `--plugin-dir` apuntando a su carpeta.

### Otros agentes (Codex, Cursor, Gemini CLI, Copilot…)

Las skills siguen el formato abierto [Agent Skills](https://agentskills.io),
así que cualquier agente compatible las puede cargar. Copiá las carpetas que
quieras de [`skills/`](skills) al lugar de donde tu agente lee sus skills; la
documentación del agente dice cuál es.

Las siete skills de conocimiento funcionan en todos lados. `setup`,
`new-system` y `review` están escritas como comandos de Claude Code: en otros
agentes se instalan como skills comunes, y `review` depende del agente
`roblox-reviewer` de Claude Code.

## Qué incluye

### Skills (se activan solas mientras trabajás)

| Skill | Qué hace bien Claude con ella |
| --- | --- |
| **roblox-security** | Autoridad del servidor, la escalera completa de validación de remotes (tipo → rango → permiso → plausibilidad), payloads NaN/infinito, rate limiting, chequeos de distancia, checklist de superficies de exploit |
| **roblox-datastores** | `UpdateAsync` en vez de Get+Set, reintentos con backoff, session locking, `BindToClose`, versionado y migración de esquemas, "carga fallida ≠ jugador nuevo" |
| **roblox-performance** | Prevención de fugas de conexiones con disciplina de cleanup, reglas de asignación por frame, batching de red, UnreliableRemoteEvents, supervivencia con StreamingEnabled, flujo de profiling |
| **luau-strict-typing** | `--!strict` por defecto, idiomas de narrowing de `Instance?`, declaraciones adelantadas, payloads de remotes tipados, el idioma de tipado OOP con metatables, arreglos de errores comunes |
| **roblox-architecture** | Bootstrap con un solo punto de entrada (init/start en dos fases), ModuleScripts en vez de `_G`, remotes como frontera de API tipada, managers con CollectionService, tabla de decisión de dónde vive el código |
| **roblox-ui** | Layout responsivo con Scale, vocabulario de animación con TweenService, clipping/fades con CanvasGroup, encuadre de ViewportFrames por bounding box, trampas de partículas, cheatsheet de game feel |
| **roblox-testing** | Cheat remotes con gate de servidor (y por qué la barra de comandos de Studio te miente), diseño núcleo-puro/cáscara-fina, specs con TestEZ, checklist de playtest multi-cliente |

### Comandos

- **`/roblox-dev:setup [nombre]`** — arma un proyecto Rojo + Wally + Selene +
  StyLua con CI, puntos de entrada en modo estricto y el layout canónico.
- **`/roblox-dev:new-system <Nombre>`** — genera una rebanada vertical
  completa: tipos compartidos + módulo de servidor validado + controlador de
  cliente + registro de remotes + cheats de QA. Nunca un solo archivo
  inseguro.
- **`/roblox-dev:review [objetivo]`** — auditoría estructurada (seguridad /
  datos / performance / tipado) con hallazgos ordenados por severidad.

### Agente

- **roblox-reviewer** — un auditor de solo lectura que Claude puede lanzar
  por su cuenta después de tocar código de gameplay, con las mismas cuatro
  lentes.

## Ejemplo

[`SafeRemote`](skills/roblox-security/references/safe-remote.md) es un wrapper
de remotes con tipado estricto que implementa la escalera de validación del
plugin (límite de frecuencia y validadores a prueba de NaN e infinito), listo
para pegar en Studio. Muestra el estilo de código que empuja cada skill. Sus
tests y herramientas están en la rama
[`lab`](https://github.com/ivar-anon/roblox-dev/tree/lab).

## Filosofía

1. **El servidor es dueño de la verdad.** Cada sistema generado asume
   clientes hostiles.
2. **Perder datos es una falla de diseño**, no mala suerte.
3. **El cleanup se escribe junto con la conexión**, no "después".
4. **El modo estricto es el default**, no una mejora.
5. **Si Claude no puede llegar rápido a un estado del juego, no puede ayudarte
   a testearlo** — el tooling de QA es parte de cada sistema.

## Contribuir

Issues y PRs bienvenidos — en especial patrones de exploits reales, historias
de fallas de DataStore y trampas de performance que hayas sufrido. Ver
[CONTRIBUTING.md](CONTRIBUTING.md). Las contribuciones de documentación en
español son de primera clase: este plugin se mantiene bilingüe.

## Licencia

[MIT](LICENSE.md)

roblox-dev es un proyecto independiente de la comunidad. No está afiliado ni
respaldado por Roblox Corporation ni por Anthropic.
