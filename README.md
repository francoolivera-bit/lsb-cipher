# LSB.cipher 🔐

> Esteganografía AES-256-GCM · 100% en el navegador

Oculta mensajes cifrados dentro de imágenes PNG usando **esteganografía LSB** (Least Significant Bit) con cifrado **AES-256-GCM** y derivación de clave **PBKDF2-SHA256**. Todo el procesamiento ocurre localmente — ningún dato sale de tu dispositivo.

---

## Demo

Abrí el archivo `index.html` desde un servidor local o desplegalo en **GitHub Pages**.

> ⚠️ Requiere ser servido desde `localhost` o `HTTPS` para que la **WebCrypto API** esté disponible. No funciona abriéndolo directamente con `file://`.

---

## ¿Cómo funciona?

```
Mensaje de texto
      │
      ▼
  AES-256-GCM  ◄──── PBKDF2-SHA256(contraseña, salt)
      │
      ▼
 [4B longitud][16B salt][12B nonce][ciphertext + GCM tag]
      │
      ▼
   LSB Write → Bits escritos en canales R, G, B de cada píxel
      │
      ▼
   PNG portador con mensaje oculto
```

### Esquema del payload oculto

| Campo | Tamaño | Descripción |
|-------|--------|-------------|
| `len` | 4 bytes | Longitud del payload (big-endian uint32) |
| `salt` | 16 bytes | Salt aleatoria para PBKDF2 |
| `nonce` | 12 bytes | Nonce único para AES-GCM |
| `ciphertext + tag` | N + 16 bytes | Datos cifrados con tag de autenticación GCM |

---

## Especificaciones técnicas

| Parámetro | Valor |
|-----------|-------|
| Cifrado | AES-256-GCM |
| KDF | PBKDF2-HMAC-SHA256 |
| Iteraciones | 600,000 (OWASP 2023) |
| Salt | 16 bytes aleatorios (por operación) |
| Nonce | 12 bytes aleatorios (por operación) |
| Portador | PNG · canales R, G, B (1 bit por canal) |
| API criptográfica | WebCrypto (`crypto.subtle`) — nativa del navegador |
| Datos enviados al servidor | **Ninguno** |

---

## Características

- 🔒 **Cifrado autenticado** — AES-GCM verifica integridad: cualquier modificación de la imagen o contraseña incorrecta es detectada
- 🎲 **Salt y nonce únicos** por cada operación de cifrado
- 🔑 **Clave no exportable** — derivada en memoria, nunca almacenada
- 🖼️ **Compatible con cualquier formato de imagen** (PNG, JPEG, WebP, BMP)
- 📏 **Validación de capacidad** — verifica que la imagen tenga espacio suficiente antes de cifrar
- 🛡️ **CSP estricto** — Content Security Policy que bloquea recursos externos no autorizados
- 🚫 **Sin dependencias externas de JS** — solo WebCrypto API nativa
- 🐍 **Compatible con script Python** — mismo esquema de payload

---

## Uso

### Cifrar un mensaje

1. Arrastrá o seleccioná una imagen portadora (PNG recomendado)
2. Escribí el mensaje secreto
3. Elegí una contraseña segura
4. Hacé clic en **Cifrar y generar PNG**
5. Descargá el PNG generado — visualmente idéntico al original

### Descifrar un mensaje

1. Cargá el PNG generado previamente
2. Ingresá la misma contraseña usada para cifrar
3. Hacé clic en **Descifrar mensaje**
4. El mensaje original aparece en pantalla

---

## Ejecutar localmente

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Luego abrí `http://localhost:8080` en el navegador.

---

## Capacidad de ocultamiento

La capacidad en bytes de una imagen es:

```
capacidad = (ancho × alto × 3) / 8
```

| Resolución | Capacidad aproximada |
|------------|----------------------|
| 800 × 600 | ~180,000 bytes (~175 KB) |
| 1920 × 1080 | ~777,600 bytes (~760 KB) |
| 3840 × 2160 | ~3,110,400 bytes (~3 MB) |

---

## Seguridad

Este proyecto fue auditado contra **OWASP Top 10 2021** y **OWASP ASVS v4.0**.

### ✅ Controles implementados

- Cifrado autenticado (AES-256-GCM) con tag de 128 bits
- KDF con sal aleatoria por operación (PBKDF2-SHA256, 600k iter)
- Claves no exportables (`extractable: false`)
- Sin almacenamiento persistente de claves (no `localStorage`, no cookies)
- Validación de tipo MIME y tamaño de archivo
- Renderizado XSS-safe con DOM API (sin `innerHTML` de datos del usuario)
- Content Security Policy con `frame-ancestors 'none'` (anti-clickjacking)
- Referrer-Policy `no-referrer`
- `autocomplete` semántico en campos de contraseña

### ⚠️ Consideraciones

- La seguridad del mensaje depende completamente de la fortaleza de la contraseña elegida
- La esteganografía LSB **no es invisible** ante análisis estadístico (steganalysis); protege el _contenido_, no la existencia del mensaje
- No usar imágenes que hayan sido recomprimidas con JPEG tras el incrustado (JPEG es lossy y destruye los LSB)

---

## Estructura del proyecto

```
Cifrador/
└── index.html          # Aplicación completa (HTML + CSS + JS en un solo archivo)
```

---

## Compatibilidad

| Navegador | Soporte |
|-----------|---------|
| Chrome / Edge 80+ | ✅ |
| Firefox 75+ | ✅ |
| Safari 14+ | ✅ |
| Opera 67+ | ✅ |
| IE / Edge Legacy | ❌ |

---

## Licencia

MIT © 2026
