# 4. Leer las métricas de Ads Manager

Los informes sirven para entender qué pasó con el presupuesto. No todas las métricas se actualizan al mismo tiempo.

## Qué significa cada métrica

| Métrica | Qué mide | Pregunta útil |
|---|---|---|
| **Gastado** | Créditos publicitarios consumidos por la campaña. | ¿Estoy dentro del límite previsto? |
| **Impresiones** | Veces que se mostró el anuncio. | ¿Está llegando a jugadores? |
| **Clics** | Veces que se hizo clic en el anuncio. | ¿El creativo despierta interés? |
| **Jugadas** | Veces que los jugadores entraron y comenzaron a jugar como resultado del anuncio. | ¿Los clics se convierten en sesiones? |
| **CPP** | Coste medio por jugada. Se calcula como gasto de la campaña dividido entre jugadas. | ¿Cuánto estoy pagando por cada jugada atribuida? |
| **Tiempo de juego** | Tiempo total jugado como resultado de los anuncios durante el período. | ¿El anuncio trae actividad real? |
| **Tiempo promedio de sesión** | Duración media de las sesiones de los jugadores de la campaña. | ¿Los jugadores se quedan después de entrar? |
| **Ganancias** | Ganancias atribuidas a la campaña según los criterios de Roblox. | ¿La campaña genera valor atribuido? |
| **ROAS** | En campañas de Ganancias, valor en USD de ganancias atribuidas dividido por el gasto del período. | ¿Qué retorno atribuido muestra la campaña? |

## Fórmulas útiles

**CPP (coste por jugada):**

```text
CPP = gasto publicitario / número de jugadas atribuidas
```

**Tasa de clics aproximada (CTR):**

```text
CTR (%) = clics / impresiones × 100
```

**Conversión aproximada de clic a jugada:**

```text
Clic a jugada (%) = jugadas atribuidas / clics × 100
```

Estas dos últimas fórmulas son cálculos propios para comparar campañas; no sustituyen las definiciones ni la atribución oficial de Roblox. Si el denominador es cero, no calcules el porcentaje.

## Espera a que los datos maduren

Según Roblox:

- Las impresiones y los clics se actualizan en tiempo real.
- Las jugadas y las ganancias requieren procesamiento adicional y pueden tardar hasta 48 horas en aparecer.
- El día más reciente puede cambiar a medida que llegan nuevos datos.
- La atribución de jugadas y ganancias puede incluir eventos hasta 30 días después de que se haya mostrado un anuncio, según el tipo de usuario y la regla de atribución.

Por eso, una campaña que parece tener pocas jugadas hoy puede mostrar datos distintos más adelante. Anota cuándo revisaste el informe y evita comparar períodos incompletos como si fueran definitivos.

## Retención

El tiempo promedio de sesión de campaña ayuda a saber cuánto permanecen los jugadores que llegan por anuncios. Para la retención de Día 1 y Día 7, Roblox remite a Creator Analytics; esas cifras cubren a todos los jugadores y no solamente a los jugadores de una campaña específica.

## Cómo comparar dos campañas

1. Asegúrate de que ambas persiguen un objetivo comparable.
2. Utiliza el mismo período de análisis cuando sea posible.
3. Compara gasto, impresiones, clics, jugadas, CPP y duración media.
4. Revisa el desglose por creativo.
5. Anota si los datos aún están procesándose.
6. Decide qué cambiarás en la siguiente prueba y por qué.

No elijas una campaña únicamente por el menor CPP: una jugada barata que dura unos segundos puede ser menos valiosa para tu juego que una jugada algo más cara con una sesión más larga.