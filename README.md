## JavaScript for React — 32 ejercicios de aprendizaje

Este repositorio contiene 32 ejercicios de JavaScript diseñados para aprender conceptos fundamentales y prepararlos para migrar a React. Los ejercicios están en la carpeta `js/` como archivos numerados (`01.js` ... `32.js`) y hay un archivo `funciones.js` con utilidades que algunos ejercicios usan.

## Contenido

- `index.html` / `DOM.html`: páginas HTML de ejemplo para ejecutar los ejercicios en el navegador.
- `css/`: estilos (ej. `output.css`).
- `js/`: los 32 ejercicios:
  - `01.js` — `32.js`: ejercicios numerados. Cada archivo contiene el código del ejercicio y normalmente una pequeña demostración que interactúa con el DOM.
- `funciones.js`: funciones auxiliares reutilizables.

## Objetivo

Proveer ejercicios prácticos que cubren:

- Manipulación del DOM
- Eventos
- Funciones, ámbito y cierre (closures)
- Arrays y objetos
- Promesas y asincronía básica
- Buenas prácticas para modularizar código

Además, el README incluye recomendaciones para convertir estos ejercicios a un proyecto React.

## Contrato rápido (inputs/outputs)

- Inputs: archivos JS independientes (`js/01.js` ... `js/32.js`) que interactúan con `index.html`.
- Outputs: comportamiento visible en el navegador (consola, cambios en DOM, alertas), módulos reutilizables para React.
- Modo de fallo: código pensado para aprendizaje — algunos ejercicios asumen ejecución en navegador y acceso a elementos del DOM.

## Cómo usar (rápido)

1. Abrir `index.html` o `DOM.html` en tu navegador (doble clic o servidor local).
2. Ver la consola del navegador (F12) para mensajes y depuración.

Si quieres servir el proyecto con un servidor simple desde la raíz del proyecto (opcional):

```bash
# desde la carpeta del proyecto
python3 -m http.server 8000
# luego abrir http://localhost:8000
```

O usar una extensión como Live Server en VS Code.

## Mapeo de ejercicios

Cada archivo `js/0X.js` contiene un ejercicio independiente. Recomendación de lectura rápida:

- 01–05: fundamentos (variables, operadores, funciones básicas)
- 06–12: DOM y eventos
- 13–20: arrays y objetos
- 21–25: funciones avanzadas, closures
- 26–30: asincronía, promesas y fetch (si aplica)
- 31–32: retos de integración / proyectos pequeños

(Abre los archivos en `js/` para ver la descripción y comentarios dentro de cada ejercicio.)

## Cómo preparar estos ejercicios para React

Estos ejercicios fueron escritos para ejecutarse directamente en el navegador con scripts sueltos. Para usarlos en React te recomiendo el siguiente flujo:

1. Crear un proyecto React (por ejemplo, con Vite o Create React App).
2. Mover cada ejercicio a un componente React o a módulos utilitarios:
   - Convertir funciones y lógica a exportaciones (ES Modules). Ejemplo:

```js
// Antes (ejemplo en js/01.js)
function saludar() {
  console.log('Hola desde ejercicio 01');
}
saludar();

// Después (src/utils/ejercicio01.js)
export function saludar() {
  console.log('Hola desde ejercicio 01');
}

// En un componente React
import { useEffect } from 'react'
import { saludar } from '../utils/ejercicio01'

function Ejercicio01() {
  useEffect(() => {
    saludar()
  }, [])
  return <div>Ejercicio 01 — abre la consola</div>
}

export default Ejercicio01
```

3. Evitar acceder directamente al DOM con document.getElementById o querySelector en componentes React; usa refs (`useRef`) o handlers de React cuando necesites manipular elementos.
4. Para interacciones simples (por ejemplo, mostrar resultados), convierte la salida a estado (`useState`) en lugar de manipular el DOM manualmente.

### Estructura sugerida para un proyecto React

src/
- components/
  - Ejercicio01.jsx
  - Ejercicio02.jsx
- utils/
  - ejercicio01.js
  - funciones.js (migrar utilidades desde `funciones.js`)
App.jsx

### Ejemplo breve de migración

- Mueve las funciones puras a `src/utils/` como módulos exportados.
- Crea componentes que importen esas funciones y las ejecuten en `useEffect` o en respuesta a eventos.

## Buenas prácticas al migrar

- Separar lógica (funciones puras) de la presentación (JSX).
- Escribir pruebas unitarias para las funciones en `utils/` si planeas expandir el proyecto.
- Mantener cada ejercicio como componente pequeño y enfocarlo a un único concepto.

## Tests sugeridos (rápido)

- Agrega pruebas unitarias con Jest para funciones puras en `funciones.js`.
- Prueba el comportamiento de utilidades con entradas típicas y casos límite (arrays vacíos, null, undefined).

## Casos borde a considerar

- Ejercicios que acceden a elementos del DOM cuando el elemento no existe (asegurar existencia antes de usar).
- Llamadas asíncronas sin manejo de errores (wrap en try/catch o .catch).
- Entradas de usuario no validadas (sanitizar o validar antes de usar).

## Contribuir

- Si quieres mejorar la migración a React, crea una rama nueva `feature/migrate-ejercicio-XX` y abre un PR.
- Incluye pruebas y actualiza el README con instrucciones específicas si añades nuevos pasos.

## Licencia

Puedes añadir la licencia que prefieras. Si no estás seguro, `MIT` es una opción permisiva para proyectos de aprendizaje.

## Próximos pasos recomendados

1. Migrar 1–3 ejercicios a React como prueba de concepto.
2. Crear una pequeña app que liste los ejercicios y permita abrir cada uno en una ruta separada.
3. Añadir tests unitarios para utilidades.

---

Si quieres, puedo:

- Migrar los primeros 3 ejercicios a componentes React como ejemplo (puedo generar los archivos y la estructura).
- Añadir un `package.json` y configuración de Vite/CRA básica para arrancar rápidamente.

Indica qué prefieres y lo hago por ti.
# JavaScript-for-React
