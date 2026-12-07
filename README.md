# Vectra Lab — punto 2: desarrollo de software

Aplicación web de simulación de movimiento vertical para el taller de Física Aplicada a ADSO.

## Ejecución
Abre `index.html` en un navegador moderno. Crea una cuenta con correo y contraseña de prueba y luego inicia la simulación. Para comparar, pulsa «Guardar para comparar», cambia las variables y ejecuta nuevamente. La gráfica muestra el escenario actual en azul y el guardado en naranja. Haz una captura de pantalla durante la simulación o después de ella para adjuntarla a la entrega.

## Variables y modelo
- Masa `m` en kg, estrictamente positiva.
- Altura inicial `y₀` en m, no negativa.
- Velocidad inicial `v₀` en m/s: positiva hacia arriba.
- Aceleración adicional `a adicional` en m/s² y fuerza aplicada `F` en N: con signo, positivas hacia arriba. Son aportes independientes, por lo que no debe introducirse dos veces el mismo efecto físico.
- Gravedad `g` en m/s²: magnitud no negativa dirigida hacia abajo.
- Tiempo máximo en segundos.

Con aceleración constante, `a = a adicional + F/m − g`, `y(t) = y₀ + v₀t + ½at²` y `v(t) = v₀ + at`. Se detiene en el primer impacto descendente con el suelo o al llegar al tiempo máximo; no hay rebote ni resistencia del aire. La velocidad de impacto corresponde al instante anterior al contacto. En caída libre ideal la masa no modifica la aceleración gravitatoria; sí modifica el efecto de una fuerza aplicada fija.

## Seguridad y alcance
El registro e inicio de sesión son una demostración local: las cuentas y contraseñas se almacenan en texto claro en el almacenamiento local del navegador, no en un servidor. No usar contraseñas reales ni desplegar como sistema de producción. Para producción se requiere un backend, contraseñas con hash robusto (Argon2 o bcrypt), sesiones seguras, HTTPS y controles de seguridad. La comparación vive en memoria y se pierde al cerrar sesión o recargar.

El taller también solicita respuestas del punto 1 y una captura de pantalla: no se incluyen automáticamente en este proyecto.
