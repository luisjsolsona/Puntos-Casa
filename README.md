# 🏠 Puntos de Casa

Aplicación web de gestión de tareas y puntos para toda la familia — adultos y niños — en un **único archivo HTML**, sin backend, sin instalación y con guardado automático en el propio dispositivo.

Pensada para sustituir la típica tabla de tareas en la nevera por algo interactivo, visual y que lleva las cuentas por ti.

---

## ✨ Características

- **Un solo archivo HTML** — sin servidor, sin dependencias que instalar, sin build. Se abre directamente en el navegador.
- **Autoguardado** — todos los datos (personas, tareas, historial de puntos) se guardan solos en `localStorage`, en el dispositivo donde se abra.
- **Miembros de la familia** — añade, edita o elimina a cada persona (adulto o niño/a), con avatar (emoji) y color propios.
- **Tareas totalmente personalizables** — más de 30 tareas predefinidas (positivas y penalizaciones) y más de 40 iconos para crear las tuyas. Cada tarea tiene:
  - Nombre, puntos e icono.
  - Tipo: **ganar puntos** o **penalización**.
  - Opción de **máximo 1 vez al día por persona** — evita que alguien marque la misma tarea varias veces el mismo día.
- **Clasificación en la pantalla de Inicio** — barras comparativas de **Hoy**, **Esta semana** y **Este mes**, todas visibles a la vez, sin tener que cambiar de pestaña.
- **Tareas top** — ranking de las 10 tareas más asignadas, con el número de veces registradas y quién lidera cada una.
- **Actividad reciente** — últimas tareas completadas, con quién y a qué hora, en modo solo lectura.
- **Historial completo protegido con contraseña** — dentro de "Gestor", un apartado con el histórico completo de puntos por persona y **todas** las entradas registradas, con opción de eliminar cualquiera. Requiere contraseña para entrar (ver [Configuración](#-configuración)).
- **Copia de seguridad** — exporta e importa todos los datos en un archivo `.json` desde la propia app.
- **Diseño claro, colorido y con letra/iconos grandes** — pensado para usarse en un móvil, tablet familiar o pantalla táctil sin forzar la vista.
- **Modo "tablet fija"** — sin zoom accidental, sin selección de texto ni menú al mantener pulsado, y un botón para evitar que la pantalla se apague sola (ver más abajo).

---

## 🖼️ Montarla en una tablet vieja / iPad en la cocina

La app está pensada para poder dejarla puesta en una tablet con soporte, siempre visible, como un salvapantallas interactivo.

### Pantalla siempre encendida
Arriba a la derecha de la fecha hay un botón ☀️/🌙. Al tocarlo, la app pide al navegador que **no apague la pantalla** mientras esté abierta (usa la [Screen Wake Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API)). La preferencia se recuerda, así que si la tablet se reinicia o el navegador se cierra, al volver a abrir la app se reactivará sola.

Compatibilidad: funciona en Chrome/Edge/Android con normalidad. En iPad, Safari lo soporta desde iOS 16.4 en adelante; en versiones anteriores puede no estar disponible, y en ese caso conviene combinarlo con el ajuste de "Bloqueo automático" del propio iPad (ver abajo).

### En iPad
1. Abre la app con Safari.
2. Toca el icono de compartir → **"Añadir a pantalla de inicio"**. Así se abre a pantalla completa, sin la barra de direcciones, como una app nativa.
3. En **Ajustes → Pantalla y brillo → Bloqueo automático**, selecciona **Nunca** (recomendable si la tablet está siempre enchufada).
4. Opcional: activa **Ajustes → Accesibilidad → Acceso Guiado**, y actívalo dentro de la app (triple clic en el botón lateral) para que nadie pueda salir a otras apps sin querer.

### En tablet Android
1. Abre la app con Chrome.
2. Menú (⋮) → **"Añadir a pantalla de inicio"** para tener un icono independiente y modo pantalla completa.
3. En los ajustes de pantalla, desactiva el apagado automático o auméntalo al máximo si la tablet está siempre enchufada.
4. Si quieres bloquearla del todo a esta única app, algunos fabricantes tienen un "modo kiosco" nativo, o puedes usar una app de kiosco gratuita de la Play Store.

### Recomendaciones generales
- Deja la tablet **siempre enchufada** al soporte/cargador; el wake lock evita que se apague la pantalla, pero sigue consumiendo batería.
- Usa un soporte con buen ángulo de visión para toda la familia, a la altura de los más pequeños si van a marcar tareas ellos mismos.
- Limpia la pantalla táctil de vez en cuando; con tantos toques de dedos con las manos de cocinar, se ensucia rápido 😉.

---

## 📱 Capturas

| Inicio — Clasificación | Tareas | Inicio — Tareas top | Gestor |
|---|---|---|---|
| ![Clasificación](capturas/captura-inicio-clasificacion.jpg) | ![Tareas](capturas/captura-tareas.jpg) | ![Tareas top](capturas/captura-inicio-top.jpg) | ![Gestor](capturas/captura-gestor.jpg) |

---

## 🚀 Cómo usarlo

### Opción 1 — Abrir directamente
Descarga `puntos_familia.html` y ábrelo con cualquier navegador (móvil, tablet o PC). No necesita internet ni instalación.

### Opción 2 — Servirlo desde tu propio servidor / NAS
Sube el archivo a cualquier servidor web estático (por ejemplo, un contenedor Nginx en Docker, CasaOS, Synology, etc.) y accede a él desde cualquier dispositivo de la red local.

```bash
# Ejemplo rápido con un servidor estático de Python
python3 -m http.server 8080
# Abrir http://<ip-del-servidor>:8080/puntos_familia.html
```

### Opción 3 — GitHub Pages
1. Sube `puntos_familia.html` (puedes renombrarlo a `index.html`) a un repositorio.
2. Activa GitHub Pages en la configuración del repo (rama `main`, carpeta raíz).
3. La app quedará accesible en `https://<usuario>.github.io/<repo>/`.

> ⚠️ Importante: los datos se guardan en el `localStorage` **del navegador que abre la app**, no en un servidor. Si varias personas acceden desde dispositivos distintos, cada uno tendrá su propia copia de los datos, no una compartida en tiempo real.

---

## ⚙️ Configuración

### Contraseña del historial
El acceso al historial completo (con opción de borrar entradas) está protegido por una contraseña simple, pensada como una protección básica frente a toques accidentales de los más pequeños, **no como seguridad real**.

Para cambiarla, edita esta línea dentro del `<script>` del HTML:

```javascript
const HISTORY_PASSWORD = '1234'; // Cámbiala aquí por la que prefieras
```

### Tareas y miembros iniciales
La app incluye datos de ejemplo (3 miembros y ~30 tareas) para empezar a probarla enseguida. Puedes editarlos todos desde la propia interfaz, o modificar el objeto `DEFAULT_STATE` en el código si prefieres definir tus propios valores por defecto antes de publicarla para tu familia.

---

## 🗂️ Estructura de datos

Todo se guarda en un único objeto JSON bajo la clave `puntosCasa_v2` de `localStorage`:

```json
{
  "members": [
    { "id": "m1", "name": "Mamá", "type": "adulto", "avatar": "👩", "color": "#9b5de5" }
  ],
  "tasks": [
    { "id": "t1", "name": "Hacer la cama", "points": 10, "type": "positive", "icon": "🛏️", "daily": true }
  ],
  "log": [
    { "id": "id123", "taskId": "t1", "taskName": "Hacer la cama", "icon": "🛏️", "memberId": "m1", "points": 10, "ts": 1732600000000 }
  ]
}
```

Este mismo formato es el que se usa para exportar/importar copias de seguridad desde la app.

---

## 🛠️ Stack técnico

- HTML + CSS + JavaScript vainilla, sin frameworks ni dependencias externas.
- Fuentes: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) (títulos) y [Nunito](https://fonts.google.com/specimen/Nunito) (texto), vía Google Fonts.
- Persistencia: `localStorage` del navegador.
- Sin build ni empaquetado: es un único archivo `.html` autocontenido.

---

## 📋 Roadmap / ideas futuras

- [ ] Sincronización entre dispositivos (backend ligero opcional).
- [ ] Recompensas canjeables por puntos acumulados.
- [ ] Notificaciones/recordatorios de tareas diarias pendientes.
- [ ] Modo "reinicio semanal" automático programable.

---

## 📄 Licencia

Uso libre para fines personales y educativos. Adáptalo como quieras para tu familia o tu centro.
