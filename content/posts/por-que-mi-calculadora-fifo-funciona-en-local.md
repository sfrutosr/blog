---
title: "Por qué mi calculadora FIFO/IRPF funciona 100 % en local"
date: 2026-12-20T07:10:00+01:00
draft: false
description: "Cómo diseñé una calculadora FIFO e IRPF para criptomonedas en Crypto.com que funciona 100 % en local en tu navegador, sin servidores ni subida de datos."
categories: ["Tecnología", "Privacidad"]
tags: ["privacidad", "tecnologia", "herramientas", "irpf"]
summary: "Calcular plusvalías de criptomonedas no debería obligarte a subir tu historial financiero a un servidor. Así construí una herramienta que trabaja solo en tu navegador."
cover:
  image: "https://sergiofrutos.es/og-image.jpeg"
  hiddenInSingle: true
  hiddenInList: true
---

Cada año, cuando llega el momento de hacer la declaración de la renta, se me empieza a hacer un nudo en el estómago. Me refiero a las operaciones con criptomonedas, y ni siquiera es por tener una gran cantidad de operaciones: es no saber si estoy haciendo bien los cálculos lo que me quita el sueño.

En el pasado había utilizado herramientas como Koinly o Finect, pero sus planes gratuitos están muy limitados y, además, hay datos que no me apetece subir a ningún sitio. Mi historial completo de compras, ventas, staking y cashback en criptomonedas es uno de ellos.

El año pasado acabé haciéndolo a mano: me tiré horas editando el CSV y categorizando cada registro para ver a qué casilla iba. Ahí fue cuando pensé que tenía que haber una forma mejor, y que esa forma no pasaba por subir mis datos a la nube de nadie.

Por eso, cuando construí [Crypto.com Fiscal ES](https://sergiofrutos.es/cryptocom-fiscal-es/), tomé una decisión antes que ninguna otra: **todo el cálculo tenía que ocurrir en el navegador de quien lo usa**. Sin servidor, sin envío de datos y sin persistencia por defecto, en la misma línea de [cómo monté mi web y este blog](https://blog.sergiofrutos.es/): cero servidores también aquí.

## El problema

Hacer la declaración con operaciones de criptomonedas en España tiene dos partes incómodas.

La primera es el criterio FIFO: cada venta consume primero las adquisiciones más antiguas, y eso hay que aplicarlo moneda a moneda, operación a operación. Con permutas de por medio —cambiar una cripto por otra—, cada intercambio genera una venta y una nueva adquisición. Y las recompensas de staking o cashback fijan su valor de recepción como coste, para no tributar dos veces por lo mismo.

La segunda es traducir el resultado a Renta Web: qué va a la base del ahorro, qué va a la base general y en qué casillas (1800–1806, 0033 y 0304, en mi caso).

Las herramientas que resuelven esto suelen pedirte que subas tu extracto completo a su nube. Funciona, pero a cambio entregas el mapa entero de tus finanzas a un tercero.

## La solución: que los datos no salgan de tu navegador

Mi calculadora carga uno o varios CSV exportados desde la app de Crypto.com —puedes mezclar varios años y los duplicados por solapamiento se eliminan solos— y hace todo el trabajo en local:

- Desglose por moneda con plusvalías y minusvalías FIFO.
- Mapa de casillas para Renta Web, separando base del ahorro y base general.
- Informe justificativo operación por operación, exportable en PDF, CSV o TXT, listo para descargar o imprimir.

Eso sí, con una limitación clara: solo trabaja con el CSV que exporta Crypto.com. Es la plataforma que uso y preferí hacer una herramienta que resolviera bien mi caso antes que una genérica que lo resolviera todo a medias.

No usa `localStorage` ni `sessionStorage` salvo que pulses explícitamente «Guardar sesión». Si cierras la pestaña, tus datos desaparecen con ella. El código es abierto, así que cualquiera puede comprobar que esto es así y no tiene que fiarse de mi palabra.

## Lo que aprendí haciéndola

Que la privacidad, bien planteada, no es una limitación: es una decisión de arquitectura que simplifica. Sin servidor no hay cuentas, ni contraseñas, ni base de datos que proteger, ni costes de alojamiento que mantener. La herramienta es un puñado de archivos estáticos que seguirán funcionando igual dentro de cinco años.

Y que «100 % en local» es también una forma de respeto hacia quien la usa: tu información fiscal es tuya, y el cálculo no necesita salir de tu ordenador para ser correcto.

---

*Esto no es asesoramiento fiscal: es la herramienta que construí para mi propio caso. Si tu situación es compleja, contrástala con un asesor.*
