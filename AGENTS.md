# PokeTypes

Calculadora de efectividades Pokémon (Gen 9), análisis de tipos, formas, habilidades, equipos y cobertura. PWA bilingüe; integra SSR, SEO y accesibilidad sin duplicar Pokepedia ni PokeStudio.

## Entorno y comandos
- Astro 5 SSR, Tailwind 4, JavaScript ES modules, Cloudflare. CI Node 22: `npm ci`, `npm run check`, `npm test`, `npm run build`.
- `npm run dev`; `npm run preview` no funciona con este adapter. Para servir el build: `npm run build && npx wrangler pages dev dist --port 4399 --compatibility-date=2025-01-01 --compatibility-flag=nodejs_compat`.
- Tests Vitest en Node: para módulos que leen localStorage, stub antes de importar. Por cambio, casos manuales y resultados esperados; Lighthouse/axe manuales.
- `node scripts/ssr-snapshot.mjs`: captura/diff de HTML SSR para refactors. `node scripts/manual/history-check.mjs` y `node scripts/manual/es-pilot-check.mjs`: requieren build servido localmente y puppeteer-core sin guardar dependencia.

## Restricciones críticas
- `src/lib/type-engine/` es fuente única de cálculo puro, sin DOM, compartido SSR/cliente/tests. Ataque usa máximo; defensa multiplica; nombres almacenados capitalizados, búsquedas en minúsculas.
- `/tipo/*` y `/pokemon/*` son SSR; rutas delgadas delegan a `src/components/pages/`. `src/js/main.js` hidrata y organiza estado.
- URL canónica única por combinación, orden del type chart y sin duplicados; variantes redirigen 301, inválidas 404. Preservar URLs inglesas, canonical, sitemap y robots.
- `ES_PILOT_ENABLED = false` en `src/lib/i18n-pilot.js`: no activar ni commitear el switch; mientras esté apagado, SSR inglés y /es/* 404. Con piloto activado solo URLs existentes, hreflang recíproco y sin claves pendientes de revisión.
- Textos en `src/js/lang/messages.js`, ambas lenguas; cliente `i18n.t`, servidor `createT(lang)`; no inglés hardcoded. Mantener `data-i18n`.
- Estado y URL: `src/lib/app-state.js`, `history.pushState` sin duplicados, restaurar `popstate`; links compartidos versionados en `src/lib/share-team.js`.
- Contraste WCAG AA con `contrast` de `src/data/type-data.json`; un main, jerarquía de encabezados y foco accesible. Tailwind antes que CSS personalizado.
- Datos activos en `src/data/`; `public/data/*.json` obsoletos, no editar. Datos iniciales vía /api/app-data.json, Pokédex completa diferida por /api/pokedex.json; robots permite solo esos dos endpoints.
- Scripts: `sync-pokedex.cjs`, `sync-abilities.js`, `es-dictionary.mjs --check`, `audit-ability-descriptions.mjs --pilot`, `verify-types.js`, `audit-images.js` (todos bajo scripts/). Consultar fuentes Smogon/Showdown/PokéAPI.
- `src/lib/i18n-routes.js`, `es-routes.js`, `lang-switch.js`, `lang-notice.js`: modelo de URLs y piloto; `src/lib/type-render.js`, `seo.js`: render y SEO compartidos; `src/js/modules/`: cliente.

## Git
- Gitflow: main producción, develop integración; feature/* y fix/* desde develop, hotfix/* desde main. Merge no-ff con mensaje explícito; conservar ramas.
- Release solo por petición explícita: release/vX.Y.Z desde develop, actualizar CHANGELOG.md, package.json y CACHE_NAME de public/sw.js manualmente (scripts/release.cjs no existe), merge no-ff a main y develop, tag y GitHub Release.
- No publicar ni fusionar a main para probar.

## Dónde está cada cosa
- Tareas: Linear, equipo Engineering (ENG), proyecto «PokeTypes». `TODO.md` conserva el historial y lo aplazado: no añadas tareas ahí.
- Roadmap: ROADMAP.md. Motor: docs/type-engine.md; analítica: docs/analytics-events.md. Diccionario: docs/i18n/es-dictionary.csv. Estrategia de marketing: comprobar docs/Estrategia_Marketing.md antes de usarla.
