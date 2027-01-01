---
title: "TR Portfolio: mi cartera de Trade Republic sin subirla a ningún servidor"
date: 2027-01-01T08:23:00+01:00
draft: false
description: "Una app nativa de macOS, open source y 100 % local para analizar mi cartera de Trade Republic: dashboard, fiscalidad FIFO y las pruebas que tuve que hacer antes de ofrecerla a nadie."
tags: ["Herramientas", "Privacidad", "macOS"]
categories: ["Tecnología"]
summary: "Por qué construí TR Portfolio en SwiftUI, qué hace, qué datos salen de mi Mac y cuáles no, y el momento en que me di cuenta de que estaba verde: mi CSV no tenía ni una venta."
---

Cuando abro la app de **Trade Republic** hay cosas que me gustan y cosas que no. Por ejemplo, no me gusta tener que entrar en cada activo, hacer otro clic para ver la posición, deslizar hacia abajo, volver a hacerlo, meterme en otro activo que quiera consultar y así con cada uno. Tampoco me gusta no tener a mano de un simple vistazo todas las compras que he hecho de ese activo y así podría seguir un rato.

Para analizar mi cartera de **Trade Republic** tenía dos opciones, y ninguna me gustaba: una hoja de cálculo que se vuelve inmantenible con decenas de aportaciones periódicas, o una web comercial de seguimiento a la que subir mi historial financiero —o peor, conectar mis credenciales—.

No quería cuentas ni suscripciones, y desde luego no quería que mis datos vivieran en el servidor de nadie. Quería una herramienta rápida, cuidada y **local**, que viviera en mi Mac. Así nació **[TR Portfolio](https://github.com/sfrutosr/tr-portfolio)**: una app nativa de macOS en SwiftUI, de código abierto (GPL-3.0), que importa el CSV que exporta Trade Republic y lo procesa todo en mi equipo. Iterando con agentes de IA y poniendo yo el criterio —qué debe calcular, qué no debe salir de casa y cuándo está verde—, en apenas dos días ha llegado a la **v1.6.2**.

![Resumen de TR Portfolio con el Modo Privacidad activado](/images/tr-portfolio/resumen-oscuro.png)

## Las tres reglas

Desde el principio me impuse tres reglas:

1. **Privacidad por arquitectura.** No hay backend ni cuentas. Importas el CSV y todo se guarda en un JSON local en tu Mac, con opción de sincronizarlo por tu cuenta mediante iCloud Drive si lo activas. El matiz importante: para actualizar cotizaciones la app sí consulta fuera, en OpenFIGI y Yahoo Finance, los ISIN de tus activos. Lo que nunca sale de tu equipo es tu cartera: ni operaciones, ni saldos, ni el CSV.
2. **Nativa de verdad.** Fluidez, atajos de teclado y materiales translúcidos de macOS, sin frameworks pesados. Se compila y empaqueta en un `.app` real con un script propio usando solo las Command Line Tools, sin instalar Xcode completo.
3. **Open source desde el día uno.** Cualquiera puede auditar el código y revisar cómo se calcula cada métrica.

## Qué hace

- **Dashboard de un vistazo:** gráfico de valor y rendimiento con comparativa contra benchmark (S&P 500 o MSCI World), objetivo patrimonial con barra de progreso, KPIs clave (XIRR, TWR, drawdown máximo, dividendos) y reparto por tipo de activo y divisa.
- **Perfiles aislados:** puedes llevar la información de inversiones de varias personas de la familia sin mezclarlas, y antes de importar un CSV nuevo la app te enseña qué transacciones son nuevas, cuáles son duplicadas y si hay errores, para confirmar o cancelar sin tocar nada.
- **Fiscalidad FIFO:** ventas cerradas por método FIFO incluyendo splits y comisiones, resumen anual de dividendos e intereses, y exportación a PDF y CSV para la campaña de la Renta.
- **Planificación:** rebalanceo con la próxima aportación recomendada sin vender, simulador a 60 años con ajuste de inflación, notas o diario de inversión por activo y alertas locales de precio y desviación.
- **Modo Privacidad (`⌘P`):** oculta los importes en euros y mantiene los porcentajes. Ideal para enseñar la app —o sacar capturas como las de este artículo— sin exponer datos reales.

![Mapa de calor de posiciones con el Modo Privacidad activado](/images/tr-portfolio/posiciones-treemap.png)

## El momento en que me di cuenta de que estaba verde

La app se veía muy bien con mi cartera real. Demasiado bien. Y entonces caí: **en mi CSV no hay ni una sola venta**. Todo el motor fiscal, el FIFO, las ganancias realizadas… estaba sin probar en el caso que más importa, porque yo todavía no he vendido nada.

Antes de ofrecérsela a nadie, tocó fabricar el problema: CSV sintéticos con ventas parciales, varios lotes FIFO, venta total con pérdida y recompra, venta tras un split, participaciones de Saveback, dividendos antes y después de vender, e incluso una venta imposible por encima de las participaciones disponibles, que la app debe rechazar con un aviso claro en vez de mostrar números negativos. Las cuentas salieron, pero la lección quedó: que algo funcione con tus datos no significa que funcione.

De ahí salió también la **cartera Demo**: 64 operaciones realistas entre 2024 y 2026 —compras, ventas FIFO, dividendos, intereses, Saveback— para que cualquiera pueda probar el dashboard, el mapa de calor y la fiscalidad en un segundo, sin buscar su CSV y sin tocar sus datos reales. Casi nadie se molesta en buscar un archivo solo para curiosear un proyecto open source; la demo elimina esa excusa.

## Los peajes

Construir a base de iterar rápido tiene sus costes. Conseguir que las transparencias de SwiftUI mostraran vibrancy real en lugar de un fondo gris opaco, y recuperar la barra de herramientas tras rediseñar el dashboard, costó bastantes pruebas. Y la auto-actualización en un clic —la app consulta GitHub Releases, descarga el zip, sustituye el `.app` y se relanza sola— tiene una letra pequeña que prefiero decir yo antes de que la descubra otro: la app va firmada ad-hoc, sin notarizar por Apple, y el actualizador limpia la cuarentena de macOS. Si eso no te da confianza, la alternativa está en el propio repositorio: compilarla tú mismo desde el código fuente. Para eso es open source.

## Próximos pasos

Toca rodarla en el día a día y pulir lo que salga con el uso real y con las pegas de quien la pruebe. Más adelante, si hay interés, un importador CSV genérico con mapeo de columnas para abrirla a otros brókers.

Si usas macOS y Trade Republic y te apetece probarla —o directamente intentar romperla y abrir un *issue*—, tienes el código y la descarga en **[github.com/sfrutosr/tr-portfolio](https://github.com/sfrutosr/tr-portfolio)**. Y si tu CSV sí tiene ventas, mejor todavía: eres exactamente el probador que necesito.
