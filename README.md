# NutriCheck

Aplicación web desarrollada con Angular para consultar información nutricional, ingredientes, alérgenos y puntuación Nutri-Score de productos alimentarios mediante búsqueda.

**[Ver Demo en Vivo](https://ilopezgonzalez.github.io/NutriCheck/)**

> **Aviso:** Proyecto con fines exclusivamente educativos y de demostración. La información procede de una base de datos colaborativa que puede contener errores o estar desactualizada, y no sustituye al etiquetado oficial del producto ni al consejo de un profesional sanitario. Si tienes alergias o intolerancias, comprueba siempre el envase original.

---

## Características principales

- **Búsqueda instantánea:** consulta de productos por nombre mientras escribes.
- **Productos de España:** solo se muestran productos comercializados en España.
- **Control de alérgenos:** selección entre los 14 alérgenos de declaración obligatoria, aviso en cada producto y filtro para ver solo los aptos.
- **Filtro por supermercado:** posibilidad de elegir varios a la vez.
- **Comparador:** comparación de hasta 3 productos.
- **Desglose nutricional:** visualización clara de calorías, macronutrientes, ingredientes, alérgenos y trazas.
- **Indicadores visuales:** etiquetas Nutri-Score y nivel de procesamiento (NOVA).
- **Diseño responsive:** adaptado tanto a escritorio como a dispositivos móviles.

---

## Tecnologías utilizadas

- **Framework:** Angular
- **Lenguaje:** TypeScript
- **Estilos:** CSS3
- **API externa:** [Open Food Facts API](https://world.openfoodfacts.org/data)
- **Despliegue:** GitHub Pages
- **Asistencia al desarrollo:** Claude Code (Anthropic)

---

## Instalación y uso local

Para ejecutar este proyecto en tu máquina local necesitas tener instalado [Node.js](https://nodejs.org/). Angular CLI se instala junto con las dependencias del proyecto.

1. **Clona el repositorio:**

   ```bash
   git clone https://github.com/ilopezgonzalez/NutriCheck.git
   ```

2. **Entra en la carpeta del proyecto:**

   ```bash
   cd NutriCheck
   ```

3. **Instala las dependencias:**

   ```bash
   npm install
   ```

4. **Arranca el servidor de desarrollo:**

   ```bash
   npm start
   ```

5. Abre `http://localhost:4200/` en el navegador.

---

## Despliegue

Cada `push` a la rama `main` publica automáticamente la aplicación en GitHub Pages mediante GitHub Actions.

---

## Datos y atribución

Datos e imágenes de productos obtenidos de [Open Food Facts](https://world.openfoodfacts.org/) (ODbL / CC-BY-SA).

---

## Autor y licencia

© 2026 José Ignacio López González.

El código de este proyecto se distribuye bajo la [licencia MIT](LICENSE).

La licencia MIT cubre únicamente el código. Los datos e imágenes de Open Food Facts conservan sus propias licencias, y los nombres y logotipos de los supermercados son marcas de sus respectivos propietarios.
