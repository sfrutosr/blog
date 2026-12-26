---
title: "Migrar dieticia.com de WordPress en cdmon a GitHub Pages, Hugo e iCloud+: guía real paso a paso"
date: 2026-12-26T11:00:00+01:00
draft: false
description: "Cómo migramos por completo dieticia.com (web, blog y correo electrónico) desde un hosting WordPress en cdmon a GitHub Pages, Hugo + PaperMod e iCloud+, con 0 cookies, 0 trackers y sin costes de servidor."
tags: ["hugo", "github-pages", "dns", "cdmon", "icloud", "migracion", "privacidad"]
categories: ["Tecnología", "Web"]
summary: "Del hosting WordPress tradicional a una web estática con blog en Hugo y correo en iCloud+. El paso a paso real, con la limpieza de DNS, el susto del CSS y la configuración de SPF, DKIM y DMARC."
cover:
  image: "https://sergiofrutos.es/og-image.jpeg"
  hiddenInSingle: true
  hiddenInList: true
---

Después de montar mi propia web y este blog sobre arquitectura estática, tocaba dar el mismo paso con [dieticia.com](https://dieticia.com): sacarla por completo de un hosting WordPress tradicional en cdmon, con sus cuotas, actualizaciones y mantenimiento, para pasar la web a GitHub Pages, el blog a Hugo + PaperMod y el correo electrónico a iCloud+.

El objetivo era claro: 0 cookies, 0 trackers, carga instantánea y dejar de pagar un hosting que ya no hacía falta y que además me estaba empezando a generar problemas. Curiosamente desde la proliferación del uso de IA, el tráfico de la web se había incrementado notablemente y con 1 GB que incluye el plan junior empezaba a no ser suficiente. Por lo que la migración cumplía 3 objetivos, mejorar en capacidad de tráfico, abandonar WordPress y montar una web propia con blog incluido y ahorrarme el hosting. 

Este es el recorrido exacto que seguí, incluyendo los pequeños tropiezos reales que aparecen al tocar DNS en producción, por si te sirve como hoja de ruta.

Antes de empezar, una cosa que hice y que recomiendo siempre: una copia de seguridad completa de la web antigua, descargada y guardada en local. Si algo salía mal, había vuelta atrás.

## Parte 1: La web y el blog (de WordPress a GitHub Pages + Hugo)

### 1. Conectar el dominio en GitHub Pages

Antes de tocar los DNS en el registrador, preparamos el repositorio en GitHub (`sfrutosr/dieticia`):

1. Entrar en **Settings → Pages → Custom domain**.
2. Escribir `dieticia.com` y pulsar **Save**.

En ese momento es completamente normal que GitHub muestre un aviso de `DNS check`, porque el dominio todavía apunta al hosting antiguo.

### 2. Apuntar los registros DNS web en cdmon

Antes de cambiar nada, capturas de pantalla de toda la tabla DNS, a modo de copia de seguridad (no encontré la forma de descargar una copia de seguridad). En ese primer paso la regla de oro fue no tocar ningún registro de correo (`MX`, `SRV`, `TXT` de correo ni `google-site-verification`) y modificar únicamente los de la web:

- Eliminar el registro `A` de `@` que apuntaba a la IP del hosting antiguo.
- Añadir los 4 registros `A` oficiales de GitHub Pages para `@`.
- Editar el registro `CNAME` de `www` para apuntarlo a `sfrutosr.github.io`.

Anécdota real: al añadir el primer registro `A` (`185.199.108.153`), cdmon devolvió un error `duplicate record`. Nada grave: el panel ya lo había guardado porque edité el registro antiguo y lo olvidé, así que bastó con añadir solo las tres IP restantes.

En pocos minutos GitHub Pages pasó a «DNS check successful», emitió el certificado TLS y pudimos marcar **Enforce HTTPS**.

### 3. Redirección 301 del dominio secundario (dieticia.es)

Para proteger la marca y evitar contenido duplicado en Google, dejé `dieticia.com` como dominio principal y configuré `dieticia.es` en cdmon, desde su apartado de redirecciones web:

- **Origen:** `@` y `www` de `dieticia.es`.
- **Destino:** `https://dieticia.com`, directo con HTTPS y sin `www`, para evitar saltos extra.
- **Tipo:** permanente (301), en lugar de la redirección 302 temporal que venía por defecto.

### 4. El susto post-migración: el blog cargando sin CSS

Al abrir `https://dieticia.com/blog/` justo tras el cambio, el contenido cargaba… pero en Times New Roman y sin estilos. El clásico síntoma de que el HTML carga pero el CSS de PaperMod no.

Cuando ocurre justo después de pasar a dominio propio en Hugo, el culpable suele ser la variable `baseURL`, que seguía apuntando a la ruta de pruebas en lugar de a la definitiva:

```yaml
baseURL: "https://dieticia.com/blog/"
```

Tras corregirla, recompilar y forzar recarga sin caché (`Cmd + Shift + R`), el diseño volvió a su sitio al instante.

### 5. Remates finales en la web

- **Ajuste móvil:** `padding-inline: 16px`, `white-space: nowrap` y tamaño compacto en el menú superior, para que los enlaces y el selector de tema no se peguen a los bordes en pantallas estrechas.
- **Previsualización social:** etiquetas Open Graph y X/Twitter (`og-image.png` de 1200 × 630 px) tanto en la portada como en `hugo.yaml`.
- **Privacidad y aviso legal minimalista:** página estática `/legal/` aclarando el carácter exclusivamente divulgativo, sin consultas ni formularios externos, derivando el contacto a X e Instagram, y el uso de 0 cookies (`localStorage` solo para recordar el tema claro u oscuro).
- **SEO y documentación:** envío de ambos sitemaps (`sitemap.xml` y `blog/sitemap.xml`) en Google Search Console y creación del `README.md` en GitHub.

Sobre el SEO, un matiz honesto: las URL antiguas de WordPress no se han redirigido una a una, así que alguna visita vieja puede caer en un 404. A cambio, los sitemaps nuevos ya están enviados y Google irá reindexando la estructura nueva. Para una web pequeña y divulgativa, nos pareció un precio asumible frente a mapear cada URL histórica.

## Parte 2: Migrar el correo de cdmon a iCloud+

Con la web fuera de cdmon, el último paso para poder jubilar el hosting era sacar el correo de `@dieticia.com` y llevarlo a iCloud+, que incluye dominios personalizados sin coste adicional si ya pagas el plan.

### 1. Activar el dominio en iCloud+ (desde el iPhone)

Hacerlo desde **Ajustes → tu nombre → iCloud → Mail de iCloud → Dominio de correo electrónico personalizado** resulta mucho más directo que desde la web:

1. Si tu ID de Apple usa Gmail (o cualquier otra dirección de correo) y nunca habías creado una dirección `@icloud.com`, Apple te pedirá crear una primero. Es obligatorio para habilitar la bandeja de iCloud, aunque no la vayas a usar.
2. Seleccionar «Añadir un dominio que ya posees» e introducir `dieticia.com`.
3. Elegir «Añadir direcciones de correo electrónico existentes» y dar de alta las cuentas que ya existían en cdmon, para no perder ningún correo nuevo durante la transición.
4. En el paso final, pulsar **Ver** para obtener los registros DNS exactos que pide Apple.

### 2. Limpieza de registros antiguos y alta de los de iCloud+ en cdmon

Con los 4 registros `A` de `@` y el `CNAME` de `www` de GitHub Pages intactos, sustituí únicamente la configuración de correo en cdmon.

Registros antiguos de correo borrados: el `MX` antiguo (`mail.dieticia.com`), el `TXT` de SPF antiguo (`v=spf1 include:_spf.srv.cat ~all`), el `TXT cdkim._domainkey`, los registros `A` de servicios (`imap`, `mail`, `roundcube`, `smtp`, `pop3`, `webmail`, `sogo`…) y los `SRV` y `TXT` de SOGo, CalDAV y CardDAV.

Nuevos registros de iCloud+ añadidos:

- **Dos `MX` en `@`:** `mx01.mail.icloud.com` y `mx02.mail.icloud.com`, ambos con prioridad 10 y TTL 900.
- **Un `TXT` en `@`:** el registro de verificación único que empieza por `apple-domain=`.
- **Un `TXT` en `@` de SPF:** `v=spf1 include:icloud.com ~all`.
- **Un `CNAME` en `sig1._domainkey`:** apuntando a `sig1.dkim.dieticia.com.at.icloudmailadmin.com`.

### 3. DMARC y verificación final

Para cuidar la reputación y evitar suplantaciones, mantuve el registro `TXT _dmarc` ya existente: `v=DMARC1; p=quarantine; aspf=s; adkim=r`.

Tras unos minutos de propagación DNS, pulsamos **Verificar** en el iPhone y el dominio quedó activo y operativo en iCloud+. Envié un correo de prueba de entrada y otro de salida, y ambos llegaron bien. Todo se puede comprobar desde la Terminal en cualquier momento:

```bash
dig +short MX dieticia.com
dig +short TXT dieticia.com
dig +short TXT _dmarc.dieticia.com
dig +short CNAME sig1._domainkey.dieticia.com
```

## Últimos dos pasos antes de cancelar el hosting en cdmon

1. **Copia de seguridad local:** exportar los buzones antiguos por IMAP a archivos `.mbox` desde la app Mail en el Mac, y revisar contactos y calendarios en el webmail SOGo de cdmon si se usaban.
2. **Baja del hosting:** tras comprobar un par de días que todos los correos entran y salen bien por iCloud+, cancelar únicamente el plan de hosting, manteniendo la renovación del dominio y su zona DNS en cdmon.

Un matiz de coste, para ser justos: el servidor pasa a costar 0 €, pero el dominio se sigue renovando en cdmon y iCloud+ es un plan que ya pagábamos. No es gratis en términos absolutos; es dejar de pagar por un hosting que ya no aporta nada.

Si tienes una web pequeña o un blog en WordPress y ya pagas iCloud+, la combinación HTML estático + Hugo + GitHub Pages + iCloud+ es difícil de superar: coste mínimo, velocidad instantánea, cero mantenimiento y privacidad total. Una cosa menos de la que preocuparse.
