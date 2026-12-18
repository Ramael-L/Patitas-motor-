# Patitas Motor · Semana 2

Proyecto de práctica de JavaScript para administrar historiales clínicos de mascotas, atender turnos, corregir errores y consultar un catálogo de servicios.

Para ejecutar el proyecto solo necesitas Node.js. Abre una terminal en la raíz del repositorio. No requiere `npm install`.

## Día 1 · v0.1: historial clínico

```bash
node pruebas/nodos.js
node pruebas/lista.js
node pruebas/correcciones.js
node src/reporte.js
```

El reporte muestra los historiales y los totales de la muestra: Lola $275.000, Toby $265.000 y Mía $280.000.

## Día 2 · v0.2: recepción y edición

```bash
node pruebas/cola.js
node pruebas/medir-cola.js
node pruebas/recepcion.js
node pruebas/editor.js
node src/simulacion.js
```

La simulación del sábado atiende siete mascotas. Las urgencias tienen prioridad y cada cola respeta el orden de llegada. El editor usa pilas para deshacer y rehacer correcciones.

## Día 3 · v1.0: catálogo y recursión

```bash
node pruebas/catalogo.js
node pruebas/recursion.js
node pruebas/todo.js
```

El catálogo tiene nueve servicios, profundidad 3 y un paquete de Cirugías de $702.000. La prueba de 100.000 nodos captura el `RangeError` cuando se alcanza el límite de la pila de llamadas; la prueba no se detiene por ese error controlado.

## Estructura

- [`src/estructuras/`](src/estructuras): nodo, lista enlazada, cola y pila.
- [`src/dominio/`](src/dominio): historial, recepción, editor y catálogo. Los archivos de acceso en `src/` conservan rutas compatibles sin duplicar las clases.
- [`pruebas/`](pruebas): verificaciones por tema y [batería final](pruebas/todo.js).
- [`bitacora.md`](bitacora.md): los doce MiniRetos, sus decisiones y casos borde.

## ¿Qué hace cada estructura?

| Estructura | Uso | Operaciones importantes | Tiempo |
|---|---|---|---|
| Nodo | Guardar dato y enlace | Creación | O(1) |
| Lista enlazada simple | Historial secuencial | Agregar al inicio y al final (con cola) | O(1) |
| Lista enlazada simple | Historial secuencial | Buscar o eliminar por condición | O(n) |
| Cola | Recepción FIFO | Encolar, desencolar, ver frente | O(1) |
| Pila | Deshacer y rehacer LIFO | Apilar, desapilar, ver tope | O(1) |
| Map | Índice de mascotas | Buscar por nombre | O(1) promedio |
| Catálogo anidado | Servicios y subcategorías | Recorrido recursivo | O(n) nodos y servicios |

## Procedencia

Esta versión se preparó con apoyo de IA a partir de la [implementación de referencia](https://github.com/Ramael-L/Motor_Patitas_I.A). Los 12 commits de estudio se organizaron por MiniReto; no corresponden al historial original. No hay constancia de revisión de pares ni de sustentación.
