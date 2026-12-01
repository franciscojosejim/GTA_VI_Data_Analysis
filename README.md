# GTA VI en datos: del hype a la bolsa y a la caja

Análisis del lanzamiento de *Grand Theft Auto VI* (19 de noviembre de 2026) en dos partes:

1. **¿Mueve el hype la bolsa?** Cómo reaccionó la acción de Take-Two (dueña de Rockstar Games) a 21 eventos clave desde 2022: tráilers, retrasos, resultados, críticas y el lanzamiento.
2. **Del hype a la caja.** Cómo evolucionó el interés en Google, cómo crecieron las reservas y cómo se compara el lanzamiento con otros grandes estrenos del entretenimiento.

## Principales hallazgos

### Parte 1: la bolsa

![Reacción de la acción de Take-Two a cada evento](images/event_study.png)

- **Los tráilers apenas movieron la acción:** +0,7 % de media, por debajo de su movimiento diario habitual (1,4 %).
- **Los retrasos la hundieron:** -7,4 % de media.
- **Lo que mueve la acción son las noticias sobre fechas y dinero:** resultados trimestrales, previsiones de ventas y confirmación de fechas (hasta +14 %).
- **Compra con el rumor, vende con la noticia:** las críticas subieron la acción un 6,2 % la víspera del lanzamiento, y el día del lanzamiento cayó un 3,7 %.

### Parte 2: las ventas

![Reservas estimadas frente a la cifra oficial](images/preorders.png)

- **GTA V, un juego de 2013, se buscó más en Google que GTA VI hasta junio de 2026**, el mes en que abrieron las reservas.
- **Con el lanzamiento, las búsquedas de GTA V casi se triplicaron:** la secuela también reactivó el interés por el juego anterior.
- **El 69 % de las reservas estimadas llegó en los últimos 9 días** antes del lanzamiento.
- **Las estimaciones de Sensor Tower (24,5 M de copias) captaron el 75 % de la cifra oficial (32,5 M).**
- **3.790 M$ en el primer día, según Take-Two:** 4,7 veces el primer día de GTA V.

## Estructura del proyecto

| Carpeta / archivo | Contenido |
|---|---|
| `data/raw/` | Datos originales, sin modificar |
| `data/processed/` | Cotización limpia desde 2022, con la rentabilidad diaria |
| `notebooks/01_EDA.ipynb` | Exploración de la cotización y de los días con más movimiento |
| `notebooks/02_event_study.ipynb` | Estudio de eventos: reacción de la acción a cada noticia |
| `notebooks/03_google_trends.ipynb` | Interés de búsqueda: GTA VI frente a GTA V, últimos 90 días y países |
| `notebooks/04_sales.ipynb` | Curva de reservas y comparación con otros lanzamientos |

## Cómo ejecutarlo

```bash
git clone <url-del-repositorio>
cd gta6-launch-analysis
python -m venv .venv
# Windows: .venv\Scripts\activate   ·   Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Ejecuta los notebooks en orden: el 01 genera el archivo de `data/processed/` que usa el 02.

## Fuentes de datos

- **Cotización de Take-Two (TTWO):** [Stooq](https://stooq.com/q/d/?s=ttwo.us), datos diarios.
- **Eventos (`events.csv`):** comunicados de Take-Two y Rockstar Games y noticias públicas. Si un evento se anunció con la bolsa cerrada, se usa el siguiente día de bolsa.
- **Interés de búsqueda:** [Google Trends](https://trends.google.es), en todo el mundo.
- **Reservas (`preorders_estimates.csv`):** estimaciones de Sensor Tower y Newzoo, y la cifra oficial de Take-Two. Cada fila incluye el enlace a su fuente.
- **Lanzamientos (`launches.csv`):** cifras oficiales de cada empresa (Take-Two, Disney, Activision). Cada fila incluye el enlace a su fuente.

## Limitaciones

- **Pocos eventos de cada tipo:** las conclusiones son indicios, no resultados estadísticamente sólidos.
- **No se descuenta el movimiento general del mercado.** Una mejora natural sería calcular la rentabilidad anormal frente al S&P 500.
- **Sesgo de selección:** los eventos ajenos a GTA VI se eligieron por ser los días más extremos.
- **Google Trends da un índice relativo** (100 = máximo del periodo), no búsquedas absolutas.
- **Las reservas son estimaciones de terceros** y Sensor Tower solo mide las ventas digitales en consola.
- **Las cifras de ventas las declaran las propias empresas**, no están ajustadas por inflación y comparan periodos y precios distintos (un juego de 80 $ frente a una entrada de cine).

## Herramientas

Python · pandas · seaborn · matplotlib · Jupyter
