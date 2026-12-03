# Dengue en el Perú — EnLínea.pe

Interactivo accesible con los casos de dengue de la sala situacional diaria del
CDC-MINSA (https://app7.dge.gob.pe/maps2/sala_diaria_dengue.html), actualizado
automáticamente cada 10 minutos en Netlify.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El interactivo (buscador, cifras, gráfico y tablas) |
| `netlify/functions/actualizar-dengue.mjs` | Consulta la fuente del Minsa cada 10 minutos |
| `netlify/functions/api-dengue.mjs` | Publica la API `/api/dengue/...` |
| `parser.js` | Convierte la página del Minsa en datos |
| `netlify.toml` | Configuración de Netlify (no hay que tocar nada) |
| `package.json` | Lista de dependencias |
| `extractor.js`, `server.js` | Solo si algún día se usa un servidor propio en vez de Netlify |

## Subirlo a GitHub (desde el navegador)

1. Descomprima el ZIP en su computadora.
2. En GitHub: **+ → New repository**, nombre por ejemplo `dengue-enlinea`, sin README. **Create repository**.
3. Haga clic en **uploading an existing file**.
4. Abra la carpeta `dengue-enlinea` y **arrastre con el mouse todo lo que hay dentro**
   (Ctrl + A), incluida la carpeta `netlify`. Pulse **Commit changes**.
5. Compruebe en la página del repositorio que se ven `index.html`, `netlify.toml`,
   `package.json`, `parser.js` **y la carpeta `netlify`** (dentro: `functions` con dos
   archivos `.mjs`). Si falta la carpeta `netlify`, súbala de nuevo arrastrándola sola
   (**Add file → Upload files**).

## Publicarlo en Netlify

1. **Add new project → Import an existing project → GitHub** y elija el repositorio.
2. No cambie nada (Netlify lee `netlify.toml`) y pulse **Start building** / **Deploy**.
3. **Haga público el sitio:** los proyectos nuevos de Netlify empiezan privados.
   Vaya a **Project configuration → General → Visitor access → Project visibility**
   y elija **Public** para producción.
4. Opcional: en **Environment variables** cree `CORS_ORIGIN` = `https://enlinea.pe`.
5. En la siguiente hora múltiplo de 10 (:00, :10, :20…) abra
   `https://SU-SITIO.netlify.app/api/dengue/estado`. Debe decir `"resultado":"datos nuevos"`.
6. El interactivo queda en `https://SU-SITIO.netlify.app/`. Si no ve un cambio, recargue
   con **Ctrl + F5**.

## Insertarlo en enlinea.pe

En WordPress, agregue un bloque **HTML personalizado** con:

```html
<iframe src="https://SU-SITIO.netlify.app/" title="Dengue en el Perú: casos y fallecidos"
        style="width:100%;height:2400px;border:0" loading="lazy"></iframe>
```

## API

```
/api/dengue/resumen                 datos para el interactivo (incluye distritos)
/api/dengue                         todo
/api/dengue/nacional
/api/dengue/departamentos/piura
/api/dengue/diris/diris-lima-norte
/api/dengue/estado                  última consulta y fecha de corte
/api/dengue/historico               fechas guardadas
/api/dengue/historico/2026-12-02    datos de un día
```

## Cosas a saber

- El Minsa actualiza la sala de lunes a viernes (excepto feriados), normalmente por la
  tarde, con fecha de corte 08:00. El sitio la recoge en los 10 minutos siguientes.
- Cada ejecución en Netlify tiene un límite de 30 segundos. Si en `/api/dengue/estado`
  aparece un error de tiempo, avise para cambiar el método de consulta.
- Fuente que debe citarse: Centro Nacional de Epidemiología, Prevención y Control de
  Enfermedades (CDC-MINSA).
