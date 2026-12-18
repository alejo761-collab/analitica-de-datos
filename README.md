# Riwi Asistencia BD & Dashboard

Proyecto de registro, validación y análisis de asistencia de coders en Google Sheets y Looker Studio.

**Autor:** Diego Alejandro Agudelo Torres

## Enlaces

- **Google Sheets:** https://docs.google.com/spreadsheets/d/1wSWuEhWsTRGgswvMVVHksP-sayUs7c9JL-CIstDBYyg/edit?usp=sharing
- **Looker Studio:** https://datastudio.google.com/reporting/114c9ef5-88b8-4cf9-9483-810dd30e9fb3

## Actividad 1: Base de datos en Google Sheets

- **Estructura:** Hojas `Coders`, `Clanes`, `Sesiones`, `Asistencias`, `Catalogos` y `KPIs`.
- **Calidad:** Validación de datos en `Asistencias` (Estado, CoderID y HoraLlegada) y protección de `Catalogos`.
- **Captura:** Google Form «Registro de asistencia» vinculado con 5 registros de prueba.
- **Datos simulados:** 30 coders (`C001`–`C030`), 3 clanes, 12 sesiones y 360 registros pegados como valores.
- **Columnas calculadas:** `Clan` (`BUSCARX`), `DiaSemana` (`TEXTO`) y `EsAsistencia` (`SI/O`).
- **KPIs:** `% asistencia`, `% puntualidad`, promedio de retraso, ausencias por coder (`QUERY`), tabla dinámica por clan/día y formato condicional para ≥3 ausencias.

## Actividad 2: Dashboard en Looker Studio

- **Conexión y campos:** Conectado a `Asistencias` (combinado con `Coders` por `CoderID`) con campos calculados `Asistio`, `Puntual`, `% Asistencia` y `% Puntualidad`.
- **KPIs y gráficos:** 4 tarjetas con comparación al periodo anterior, serie temporal semanal y barras de `% Asistencia` por clan y día.
- **Detalle y filtros:** Tabla con mapa de calor de ausencias/retrasos, filtros (fecha, clan, jornada, ruta) y filtro cruzado.
- **Entrega:** Página 2 «Coders en seguimiento» (≥3 ausencias) y dashboard compartido con el TL como lector.