# Errores conocidos

Fallos concretos **sin corregir**. Al corregir uno, se borra de aquí y se apunta en el [CHANGELOG](../CHANGELOG.md). Lo que funciona pero está mal resuelto va en [DEUDA_TECNICA.md](DEUDA_TECNICA.md).

**Gravedad:** 🔴 pierde dinero o datos · 🟠 comportamiento incorrecto · 🟢 detalle.

| ID | Error | Área | Gravedad | Falta |
|---|---|---|---|---|
| E-01 | `ng build` falla al generar las páginas por adelantado (`Cannot destructure property routes`); con `--prerender=false` compila | Compilación | 🟢 | Revisar `src/main.server.ts` y las versiones de Angular SSR |
