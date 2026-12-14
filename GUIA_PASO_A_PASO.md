# Guía para estudiar los 12 MiniRetos — Patitas Motor Semana 2

## Antes de copiar código

Esta versión utiliza clases sencillas, ciclos `while`, `for...of`, `if` y funciones. No se necesitan bibliotecas externas. **Este es un proyecto INDEPENDIENTE. No pegues este ZIP en `Patitas-Motor`**: abre cada archivo, escríbelo o compáralo y ejecútalo. En particular, los comandos de este repositorio usan rutas en minúscula para las pruebas: `src/lista.js`, `pruebas/nodos.js`, `pruebas/lista.js` y `bitacora.md`.

**Importante:** la portada y parte del cierre de Moodle dicen PSeInt, pero los enunciados detallados piden archivos JavaScript y comandos Node.js. Esta solución sigue los enunciados numerados.

El MiniReto 12 obliga a reorganizar el código en `src/estructuras` y `src/dominio`. Por eso el ZIP incluye **archivos de compatibilidad de una línea** con tus nombres previos y la clase completa en la carpeta nueva. No son dos implementaciones de la misma clase.

## MiniReto 1 — Nodo manual

**Estudia:** `src/estructuras/Nodo.js` (y su acceso `src/Nodo.js`). **Ejecuta:** `node pruebas/nodos.js`. El archivo de demostración `pruebas/nodos.js` contiene tres nodos, enlaces, dos `while`, total $275.000 y prueba de enlace roto. **Concepto:** `siguiente` es una referencia; `cabeza` señala el primero. El enlace debe romperse DESPUÉS de imprimir/sumar, de lo contrario el total sería incompleto.


## MiniReto 2 — Lista enlazada

**Estudia:** `src/estructuras/ListaEnlazada.js` (nombres compatibles: `src/lista.js` y `src/ListaEnlazada.js`). **Ejecuta:** `node pruebas/lista.js`.

Seis casos: inicio y final con lista vacía, de un nodo y de varios nodos. `cabeza` y `cola` son el mismo nodo si solo hay uno. Al agregar al final, cambian `cola.siguiente` y `cola`. Al inicio, cambian `nuevo.siguiente` y `cabeza`. Ambas inserciones O(1), sin ciclos.


## MiniReto 3 — Buscar, insertar y eliminar

**Estudia:** los métodos `buscar`, `insertarDespuesDe` y `eliminar` en `src/estructuras/ListaEnlazada.js`. **Ejecuta:** `node pruebas/correcciones.js`.

La variable `anterior` permite saltar el nodo eliminado. Si se elimina la cabeza, `cabeza` pasa al siguiente. Si se elimina la cola, `cola` pasa a `anterior`. Al borrar el último, ambas referencias quedan en `null`. **Buscar/eliminar O(n)**; no se puede retroceder desde una cola de lista simplemente enlazada.


## MiniReto 4 — Registro clínico v0.1

**Estudia:** `src/dominio/RegistroClinico.js`, `src/dominio/datosClinicos.js` y `src/reporte.js`. **Ejecuta:** `node src/reporte.js`.

`Map` relaciona cada mascota con su propia `ListaEnlazada`. `registrarAtencion` crea la lista solo si no existe. Totales: Lola 275000, Toby 265000, Mía 280000. Última vacunación: se recorre buscando la última referencia y se consulta por `buscar`, no por índice.


## MiniReto 5 — Cola FIFO

**Estudia:** `src/estructuras/Cola.js` (nombre compatible `src/Cola.js`). **Ejecuta:** `node pruebas/cola.js` y `node pruebas/medir-cola.js`.

FIFO = primero en entrar, primero en salir. La cola mantiene `frente` y `final`; `encolar` y `desencolar` cambian referencias, no recorren toda la cola. El archivo de medición utiliza exactamente **100.000** elementos y `console.time`.


## MiniReto 6 — Urgencias primero

**Estudia:** `src/dominio/Recepcion.js` y `src/simulacion.js`. **Ejecuta:** `node pruebas/recepcion.js` y `node src/simulacion.js`.

Una cola de urgencias y otra de generales. Al quedar libre el consultorio se registran **primero todas las llegadas hasta ese minuto** y luego se selecciona la urgencia más antigua, o la general más antigua. No se interrumpe una atención ya iniciada.

Orden: Toby, Luna, Kira, Rocky, Max, Simón, Nala. Promedio de urgencias = 25/3 = 8,33; generales = 235/4 = 58,75 minutos.


## MiniReto 7 — Pila y editor

**Estudia:** `src/estructuras/Pila.js`, `src/dominio/Editor.js`. **Ejecuta:** `node pruebas/editor.js`.

LIFO = último en entrar, primero en salir. La pila usa nodos y todas las operaciones solicitadas son O(1). El editor usa dos pilas: una para deshacer y otra para rehacer. Cada acción nueva vacía la pila de rehacer.

Se ejecutan los **ocho pasos exactos** del enunciado: agregar A, agregar B, eliminar A, deshacer, deshacer, rehacer, agregar C, rehacer. El último no hace nada.


## MiniReto 8 — Patitas v0.2

**Estudia:** `src/simulacion.js`, especialmente el bloque que registra la atención por `Editor`. **Ejecuta:** `node src/simulacion.js`.

Al terminar cada consulta se registra una atención en el historial de la mascota. Para Luna, el programa la registra temporalmente en Toby, deshace y registra correctamente en Luna. Al final hay **siete historiales con una atención cada uno** y llamar con sala vacía devuelve `null`.


## MiniReto 9 — Recursión sobre el catálogo

**Estudia:** `src/dominio/catalogo.js`. **Ejecuta:** `node pruebas/catalogo.js`.

`contarServicios` suma los servicios del nivel actual y los de cada subcategoría; `listarCatalogo` imprime su sangría usando `" ".repeat(nivel * 2)`; `profundidad` devuelve el mayor nivel. Cada una llama a sí misma sobre estructuras más pequeñas, hasta llegar a una categoría sin subcategorías.

**Catálogo confirmado:** `src/dominio/catalogo.js` contiene exactamente los servicios proporcionados por el profesor. Original: 9 servicios y 3 niveles. Al agregar Oftalmología bajo Especializada: 10 servicios y 4 niveles.


## MiniReto 10 — Recursión para buscar

**Estudia:** cuatro funciones en `src/dominio/catalogo.js`: `buscarServicio`, `rutaDeServicio`, `precioPaquete`, `serviciosEnRango`. **Ejecuta:** `node pruebas/catalogo.js`.

- `buscarServicio`: retorna enseguida el primer objeto encontrado.
- `rutaDeServicio`: construye la ruta desde las categorías hasta el servicio.
- `precioPaquete`: suma primero todo, luego descuenta una sola vez el 10 %.
- `serviciosEnRango`: reúne servicios entre dos precios inclusive.

Con el catálogo oficial: Cirugías 780000 antes del descuento, 702000 después; rango 80000–150000 contiene 5 servicios.


## MiniReto 11 — Recursión en la lista

**Estudia:** `tamanioRecursivo`, `costoTotalRecursivo`, `buscarRecursivo`, `imprimirAlReves` en `src/estructuras/ListaEnlazada.js`. **Ejecuta:** `node pruebas/recursion.js`.

El caso base es `nodo === null`. Cada llamada trabaja con `nodo.siguiente` hasta terminar. En `imprimirAlReves`, primero se recurre y luego se imprime: la propia pila de llamadas conserva el orden inverso. Con 100.000 nodos puede surgir `RangeError` por agotar memoria de la pila de llamadas; la prueba lo detecta sin romper el programa.


## MiniReto 12 — Patitas v1.0

**Estudia:** `demo.js`, `pruebas/todo.js`, `README.md` y `bitacora.md`.

**Ejecuta:** `node demo.js` (cinco secciones); `node pruebas/todo.js` (todas las pruebas muestran OK). Las clases finales viven en `src/estructuras/` y `src/dominio/`, y los nombres anteriores continúan funcionando mediante accesos compatibles.


## Git para cada MiniReto (desde la raíz del proyecto)

```bash
git rev-parse --show-toplevel
git remote -v
git status
# Si la raíz NO es Patitas Motor Semana 2, detente: no ejecutes git add.
git add <solo-los-archivos-de-este-minireto>
git commit -m "Mensaje del MiniReto actual"
git push origin main
```

Los comandos entre `< >` son un ejemplo, **no se copian literalmente**. Para mantener doce commits, integra cada etapa y haz commit antes de añadir el código de la siguiente; esta copia independiente SÍ incluye un historial local de doce commits. El repositorio original es totalmente distinto y no se toca.

## Preguntas frecuentes para una exposición

1. **¿Por qué O(1) al insertar al final?** Porque guardamos `cola`, sin recorrer nodos.
2. **¿Por qué eliminar la cola es O(n)?** Porque necesitamos encontrar el nodo que apunta a ella y solo hay enlaces hacia adelante.
3. **¿Qué es FIFO?** El primero que llega es el primero que sale de su cola.
4. **¿Qué es LIFO?** La última acción guardada es la primera que se deshace.
5. **¿Por qué Rocky pasa antes que Max a las 9:00?** Porque Rocky ya llegó al instante en que el consultorio quedó libre y las urgencias tienen prioridad.
6. **¿Qué significa un caso base recursivo?** Una situación donde la función deja de llamarse a sí misma; aquí, cuando el nodo es `null` o no hay subcategorías.
7. **¿Por qué falla con 100.000 llamadas?** La recursión conserva una llamada pendiente por nodo y agota la pila de ejecución.
8. **¿Por qué no aplicar el descuento en cada función recursiva?** Se descontaría repetidamente en las ramas; la regla exige descontar una sola vez al total final.
9. **¿Qué es un callback?** Una función que se pasa como argumento para decidir qué hacer durante el recorrido.
10. **¿Qué hace `module.exports`?** Permite importar la clase o funciones desde otro archivo con `require`.


## Estudiarlo en tres sesiones

1. **Retos 1–4.** Dibuja tres cajas con flechas. Traza qué pasa cuando borras la primera, la última o la única atención. Después ejecuta el reporte clínico y comprueba el total de Lola.
2. **Retos 5–8.** Dibuja dos filas, urgencias y generales, y simula un consultorio. Luego traza dos pilas: agrega una atención, deshazla y reházla. Pregunta: ¿qué se borra de la pila de rehacer si haces una edición nueva?
3. **Retos 9–12.** Dibuja la raíz, una categoría y dos servicios. Define el caso base antes de buscar o sumar. Compara el recorrido recursivo de una lista corta con el iterativo de 100.000 nodos. Termina con la demostración y las pruebas.

### Cómo comprobar que sí lo entendiste

Antes de correr cada comando, predice un resultado. Si cambia la referencia de cabeza o cola, dibuja el antes y el después. Si haces una llamada recursiva, escribe qué recibe y cuándo termina. Usa [el mapa de retos](MAPA_DE_ENUNCIADOS_Y_RUTAS.md) para rastrear cada criterio hasta su archivo y [la bitácora](bitacora.md) para contrastar los resultados.

Ejemplo de commit al resolver un punto: `feat(minireto-05): implementar cola FIFO con frente y final`.
