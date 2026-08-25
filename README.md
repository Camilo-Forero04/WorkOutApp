# Guía Completa: Bitácora de Entrenamiento en tu Celular

Esta guía te lleva paso a paso desde descargar los archivos hasta tener la app instalada en tu celular como si fuera cualquier otra app — funcionando 100% sin internet.

---

## Paso 1: Descargar los 5 archivos

Necesitas estos 5 archivos juntos en una carpeta:

1. **Plan_Entrenamiento_Interactivo.html** — la app principal
2. **manifest.json** — configuración de instalación
3. **service-worker.js** — caché offline
4. **icon-192.png** — ícono pequeño
5. **icon-512.png** — ícono grande

**¿Dónde están?** Los encuentras en los archivos que Claude te pasó. Si los descargaste desde Claude, deberían estar en tu carpeta de Descargas.

**Verificar:** abre la carpeta y confirma que todos 5 archivos estén ahí. Los nombres deben ser exactamente así (mayúsculas, puntos, etc.).

---

## Paso 2: Personalizar el Plan (OPCIONAL)

Si quieres cambiar el plan según tu objetivo específico, puedes pedirle a Claude que lo modifique.

### ¿Cuándo hacer esto?

- Si tu objetivo es diferente (ganar músculo en lugar de perder grasa).
- Si tienes más o menos días disponibles para entrenar.
- Si hay ejercicios que no puedes hacer por lesión.
- Si quieres cambiar el nombre/duración del programa.

### Cómo hacerlo:

1. **Sube uno de los 5 archivos a Claude** (por ejemplo, Plan_Entrenamiento_Interactivo.html).
2. **Cuéntale qué quieres cambiar:**
   - "Cambiar de pérdida de grasa a ganar músculo"
   - "Tengo solo 2 días en lugar de 3"
   - "No puedo hacer sentadillas por lesión, reemplazar por X"
   - "Cambiar el nombre del plan"
   - Lo que sea necesario.

3. **Claude te descargará un archivo actualizado.**
4. **Descarga ese archivo actualizado.**
5. **Reemplaza el original en tu carpeta de 5 archivos.**

**Importante:** Solo reemplazas el HTML si le hiciste cambios al plan. Los otros 4 archivos (manifest, service-worker, íconos) NO necesitan cambios — déjalos como están.

---

## Paso 3: Subir a Netlify (Hosting Gratuito)

Netlify es un servicio que aloja tu app en internet de forma gratis. Desde ahí la descargas a tu celular.

### En tu computadora:

1. **Abre un navegador** (Chrome, Firefox, Safari, etc.)

2. **Ve a:** `app.netlify.com/drop`
   - Si no funciona el link directo, busca "netlify drop" en Google y abre el primer resultado.

3. **NO necesitas registrarte.** Verás una zona que dice algo como "Drag and drop your site here" (arrastra tu sitio aquí).

4. **Arrastra la carpeta con los 5 archivos** dentro de esa zona.
   - O si prefieres, puedes hacer click y seleccionar los 5 archivos uno por uno (menos recomendado porque es más lento).

5. **Espera a que termine de subir** — verás un progreso. Toma menos de 1 minuto.

6. **Cuando termine, Netlify te dará un link** algo como:
   - `https://silly-name-12345.netlify.app`
   - Los nombres son aleatorios (ej. "sleepy-cat-5678", "shiny-penguin-9999", etc.)

7. **Copia ese link.** Es tu app en internet.

---

## Paso 4: Abre en tu Celular y Descárgalo

Ahora vas a abrir el link en tu celular y lo instalas como una app real.

### En tu celular (Android o iPhone):

1. **Abre el navegador** (Chrome, Safari, o el que uses).

2. **Pega el link** que Netlify te dio en la barra de direcciones.
   - Ej: `https://silly-name-12345.netlify.app`

3. **Espera a que cargue** (toma unos segundos, conecta internet).
   - Verás la bitácora cargando: el logo, los tabs de días, todo.

4. **Una vez cargada, busca la opción "Instalar" o "Agregar a pantalla de inicio":**

   **En Android (Chrome):**
   - Toca el icono de **⋮** (tres puntos) arriba a la derecha.
   - Busca "Instalar aplicación" o "Install app".
   - Toca.
   - Confirma.

   **En iPhone (Safari):**
   - Toca el icono de **compartir** (la caja con flecha hacia arriba).
   - Busca "Agregar a pantalla de inicio" (Add to Home Screen).
   - Dale un nombre (ej. "Carga Progresiva").
   - Toca "Agregar".

5. **Listo.** La app va a aparecer en tu pantalla de inicio como cualquier otra — con su ícono (la barra con discos).

6. **Desde ahora:**
   - Toca el ícono en pantalla de inicio para abrir la app.
   - Funciona 100% sin internet (después de la primera carga).
   - Tu progreso se guarda automáticamente en el teléfono.
   - Si desinstalar la app (deslizar y eliminar ícono), pierdes el historial — ten cuidado.

---

## Paso 5: Usa la App

### Primer día de uso:

1. Selecciona el día (A, B o C) que vas a entrenar.
2. Tocas cada serie cuando la terminas (círculos numéricos → se convierten en ✓).
3. Ajusta el peso de los 3 levantamientos principales (sentadilla, press banca, peso muerto) si cambiaste.
4. Toca "Terminar sesión" para guardar.
5. Mira cómo subes de nivel, la barra se carga, el gráfico de progreso se llena.

### Notas útiles:

- **Slider de semana:** puedes ver semanas futuras para planear, pero solo puedes registrar sesiones en tu semana actual. Completa los 3 días de una semana para desbloquear la siguiente.
- **Histórico:** desliza hacia abajo para ver todas tus sesiones guardadas. Cada una muestra XP, volumen movido y bloque del plan.
- **PRs:** cuando superes tu mejor marca en sentadilla/banca/muerto, verás un aviso especial.
- **Peso sugerido:** si completaste todas las series la última vez, la app te sugiere automáticamente +2.5kg. Puedes ignorarlo y cambiar manualmente con los botones +/−.
- **Botón ✕ en historial:** si marcas algo por error, puedes eliminarlo de ahí.

---

## Troubleshooting

### "No me aparece la opción de instalar en mi celular"

**Causa:** No estás usando la URL de Netlify, o estás abriendo el archivo local del celular.

**Solución:** 
- Abre el link de Netlify (ej. `https://silly-name-12345.netlify.app`) desde el navegador del celular con internet.
- La opción de instalar aparece solo desde una URL en internet, no desde archivos locales.

### "Funciona pero sin internet no puedo abrir"

**Causa:** Es la primera vez que lo abres — el Service Worker aún no cachea todo.

**Solución:**
- Abre la app 1-2 veces con internet conectado para que se descargue completa en tu celular.
- Después funciona offline.

### "Pierdo mi progreso cuando deslizo en pantalla"

**Causa:** Accidentalmente eliminaste la app (la deslizaste hacia arriba o presionaste "desinstalar").

**Solución:**
- Tu progreso se guarda en la app, no en la nube.
- Si desinstalas, lo pierdes.
- Por eso es bueno saber: si alguna vez cambias de teléfono, tendrías que recomenzar (o hacer que Claude te exporte los datos).

### "El link de Netlify desaparece después de 24 horas"

**Realidad:** NO desaparece. Tu link de Netlify funciona para siempre mientras no hagas nada.

**Pero:** si vuelves a subir a Netlify Drop, te da un link nuevo (y el viejo sigue funcionando).

---

## Extra: Si quieres cambiar el plan después

Si más adelante quieres cambiar algo del plan (ejercicios, bloques, etc.):

1. Sube el HTML actualizado nuevamente a Netlify (Paso 3).
2. Netlify te da un link nuevo.
3. Abre ese link en tu celular.
4. Vuelve a instalar (agregar a pantalla de inicio) — sobrescribe el anterior.
5. Tu historial de sesiones se conserva (está en `localStorage` de tu navegador, no en el archivo).

---

## Resumen rápido

| Paso | Acción |
|------|--------|
| 1 | Descarga los 5 archivos |
| 2 | (Opcional) Pídele a Claude que modifique el plan |
| 3 | Sube a Netlify Drop — obtén el link |
| 4 | Abre el link en tu celular y instala |
| 5 | ¡Usa la app! |

---

## Ejemplos: Cómo pedir cambios a Claude

Si quieres que Claude modifique el plan, aquí hay ejemplos específicos que puedes usar:

### Ejemplo 1: "Cambiar de objetivo"

**Sube el HTML a Claude y di:**

> Tengo 4 días disponibles en lugar de 3. Quiero cambiar el plan para entrenar lunes, martes, jueves y viernes (descansa miércoles, sábado, domingo). Mantén el objetivo de pérdida de grasa, nivel intermedio.

Claude te dará un plan ajustado con 4 días — quizá agregando un día de olimpico/técnica o aumentando volumen.

### Ejemplo 2: "Reemplazar ejercicios por lesión"

**Sube el HTML y di:**

> Tengo lesión en la rodilla y no puedo hacer sentadillas. Reemplaza todas las sentadillas (Bloque 1, 2 y 3) por leg press en máquina. Mantén todo lo demás igual.

Claude reemplaza el ejercicio en toda la rutina — tu progreso en leg press se trackea igual.

### Ejemplo 3: "Ganar músculo en lugar de perder grasa"

**Sube el HTML y di:**

> Cambiar el objetivo a ganar músculo (body recomposition). Aumenta el volumen total en un 20-30%. Mantén los 3 días, estructura full body, pero agrega más series en accesorios de brazos y espalda.

Claude modifica los sets/reps, ajusta los bloques de progresión.

### Ejemplo 4: "Solo cambiar el nombre/descripción"

**Sube el HTML y di:**

> Cambia el nombre del plan de "Carga Progresiva" a "Mi Rutina de Fuerza 2026". Mantén todo lo demás igual.

Claude ajusta solo textos, mantiene toda la lógica.

### Ejemplo 5: "Cambiar la duración"

**Sube el HTML y di:**

> Quiero un plan de 8 semanas en lugar de 12 (2 bloques en lugar de 3). Ajusta los bloque de progresión. Nivel intermedio, 3 días, pérdida de grasa.

Claude crea 2 bloques comprimidos con progresión más agresiva.

---

## Después de pedir cambios

Una vez que Claude te devuelve el archivo modificado:

1. **Descarga el archivo actualizado.**
2. **Reemplaza el HTML original** en tu carpeta de 5 archivos (los otros 4 NO cambian).
3. **Vuelve a subir a Netlify Drop** — sigue el Paso 3 de nuevo.
4. **Obtén el nuevo link de Netlify.**
5. **Abre en tu celular y re-instala** (sobrescribe la app anterior).

Tu historial de sesiones se mantiene (está guardado en tu celular, no en los archivos).

---

## Cosas que Claude PUEDE cambiar fácilmente

✅ Agregar/quitar días de entrenamiento  
✅ Reemplazar ejercicios específicos  
✅ Cambiar sets/reps en cualquier ejercicio  
✅ Modificar la duración (8 semanas, 16 semanas, etc.)  
✅ Cambiar el objetivo (fuerza, hipertrofia, resistencia)  
✅ Ajustar la dificultad de los bloques  
✅ Cambiar nombres/descripciones  
✅ Agregar ejercicios nuevos  
✅ Cambiar los levantamientos a trackear (en lugar de sentadilla/banca/muerto, otros)  

---

## Cosas que Claude NO puede cambiar fácilmente (o requieren más trabajo)

❌ Cambiar el sistema de gamificación (XP, niveles, PRs)  
❌ Agregar sincronización con la nube (Cloud Backup)  
❌ Cambiar cómo se ve la interfaz (colores, tipografías)  
❌ Exportar datos a formato Excel/PDF  

Si necesitas algo de estas, cuéntale a Claude igual — él te puede decir si es posible o sugerir alternativas.

---

## Preguntas Frecuentes (FAQ)

### P: ¿Necesito una cuenta en Netlify?
**R:** No. Netlify Drop es completamente gratuito y sin cuenta. Solo arrastra y listo.

### P: ¿El link de Netlify vence?
**R:** No vence. Tu link funciona para siempre. Pero es un nombre aleatorio (ej. "silly-cat-5678"), no personalizado.

### P: ¿Puedo cambiar el link a algo más corto o personalizado?
**R:** Solo si creas una cuenta en Netlify y pagas un plan premium. Por ahora, con el link aleatorio está bien.

### P: ¿Qué pasa si cambio de teléfono?
**R:** Tu progreso se guardó en el teléfono viejo, no en la nube. Si cambias de teléfono:
- Abre el mismo link de Netlify en el teléfono nuevo.
- Instala de nuevo.
- Empezarás desde cero (sin historial anterior).
- Si quieres recuperarlo, Claude puede ayudarte a exportar/importar datos (avanzado).

### P: ¿Funciona en iPad/Tablet?
**R:** Sí, exactamente igual. Los pasos son los mismos.

### P: ¿Puedo compartir el link con mi amigo?
**R:** Sí, pero cada quien tendrá su progreso independiente (está guardado en cada celular por separado).

### P: ¿Puedo usar la app sin descargarla en pantalla de inicio?
**R:** Sí, puedes simplemente guardar el link como favorito. Pero la versión instalada (con ícono) es más cómoda.

### P: ¿Qué pasa si cierro la app a mitad de una sesión?
**R:** Pierdes los checkmarks de esa sesión (no se guardó nada). Cuando abras de nuevo, comienza limpio. Tus sesiones completadas anteriormente no se afectan.

### P: ¿Puedo editar manualmente mis sesiones guardadas?
**R:** No desde la interfaz de la app. Pero si Claude te lo pide, puede exportar tus datos y modificarlos.

### P: La app funciona muy lento en mi celular
**R:** Debería ser rápida. Si va lento:
- Cierra otras apps.
- Limpia la caché del navegador (Settings → Apps → Navegador → Storage → Clear Cache).
- Reinstala la app (desinstala y vuelve a instalar desde el link).

### P: ¿Qué pasa si Netlify cierra o cambia?
**R:** Muy poco probable, pero si eso ocurre, puedes subir el mismo archivo a GitHub Pages o Vercel (gratis también).

---

## Contacto y Soporte

**¿Algo no funciona?**
1. Lee esta guía de nuevo (a veces está la respuesta).
2. Pregúntale a Claude el error exacto que ves.
3. Claude puede ayudarte a diagnosticar o pedirte screenshots.

**¿Quieres una función nueva?**
- Cuéntale a Claude qué quieres agregar.
- Él puede intentar modificar la app o explicarte si es muy complejo.

**¿Quieres hacer un backup de tu progreso?**
- Claude puede ayudarte a exportar tus datos (como archivo JSON o foto).
- Esto es para "por si acaso" pierdes el teléfono.

---

## Próximos Pasos (después de instalar)

1. **Completa la primera sesión** para sentir cómo funciona.
2. **Explora:** slider de semanas, botón de PRs, historial.
3. **Registra peso** en los 3 levantamientos principales (sentadilla, banca, muerto).
4. **Mira cómo sube de nivel** cada sesión (XP) y se carga la barra (progreso del programa).
5. **Si algo no te gusta:** cuéntale a Claude y lo cambiamos.

---

¡Listo para entrenar! 💪🏋️

Última cosa: **guarda este archivo (GUIA_INSTALACION.md)** en tu computadora o nube (Google Drive, etc.). Te va a servir para consultar en el futuro, o compartir con otros si quieren usar la misma app.

