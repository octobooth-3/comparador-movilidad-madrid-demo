# Vamos Madrid

Prototipo web adaptable para comparar **Uber, Cabify, Bolt y FreeNow** en Madrid. HTML, CSS y JavaScript sin dependencias, fuentes externas ni descargas.

## Demo publicada

Abre **https://octobooth-3.github.io/comparador-movilidad-madrid-demo/** desde el móvil o el ordenador.

La demo se publica con GitHub Pages desde la raíz de `main` del repositorio público [octobooth-3/comparador-movilidad-madrid-demo](https://github.com/octobooth-3/comparador-movilidad-madrid-demo). El repositorio original permanece privado: su plan no permite Pages para repositorios privados. La publicación no añade integraciones reales ni almacenamiento de datos.

Para actualizar la demo desde este checkout, con los cambios revisados y confirmados en Git:

```sh
git push demo HEAD:main
```

El remoto `demo` debe apuntar a `https://github.com/octobooth-3/comparador-movilidad-madrid-demo.git`. GitHub Pages vuelve a desplegar al actualizar `main`; puede tardar unos minutos. Comprueba la URL después de cada despliegue.

## Abrir y usar

Abre `index.html` directamente en un navegador moderno. No requiere instalación, servidor, conexión a Internet ni claves API.

1. Escribe origen y destino o pulsa **Probar Sol → Atocha**. Las sugerencias son lugares de Madrid; también se admite texto libre.
2. Pulsa **Comparar precios**. Compara los cuatro importes ficticios, ordena por precio o espera y elige un proveedor. Cambiar o intercambiar los lugares invalida la comparación anterior.
3. En **Mis cuentas** puedes simular el acceso a cada cuenta existente con la identidad predefinida **Viajero demo**, sin introducir credenciales. Alternativamente, **Simular alta en los 4 proveedores** simula crear un usuario en todos y sustituye las conexiones de prueba anteriores. Puedes desconectar cada cuenta.
4. Para reservar necesitas la cuenta de prueba del proveedor elegido. Revisa proveedor, trayecto e importe y pulsa **Confirmar reserva simulada**. Se muestra una referencia `DEMO-…` y la reserva aparece en el historial, donde puedes simular su cancelación.
5. **Reiniciar demostración** borra cuentas y reservas de prueba. Recargar o cerrar la página también borra todos los datos.

## Límites y privacidad

- **Todo es simulado**: no se crean cuentas reales, no hay vehículos en camino, no se realizan reservas, cancelaciones ni cargos reales.
- Nunca introduzcas datos personales, contraseñas, tokens ni información de pago. No hay campos de credenciales: el acceso se representa mediante una identidad ficticia.
- El estado solo vive en memoria. No hay cookies, almacenamiento persistente, analítica, peticiones de red ni comunicación con proveedores.
- Los lugares no se geocodifican ni se comprueba que estén en Madrid. La distancia es un valor ficticio determinista de 2 a 23,9 km calculado a partir del texto; no representa una ruta real. Los tiempos y precios se derivan de ese valor con parámetros de demostración, **no de tarifas oficiales**.
- El mapa es una ilustración estática decorativa. No representa el trayecto introducido.
- No se contempla tráfico, disponibilidad, suplementos, categorías adicionales, accesibilidad de vehículos ni condiciones de los proveedores. La aplicación es independiente y no está afiliada a sus marcas.
- Una integración real requeriría autorización y acuerdos de cada proveedor, APIs compatibles, autenticación segura y gestión de consentimiento. El prototipo no presupone que existan APIs para registrar usuarios o reservar.

## Comprobación manual

En escritorio y móvil: compara un trayecto, comprueba cuatro ofertas y ambos órdenes; rechaza lugares vacíos o iguales (también con diferencias de mayúsculas, espacios o acentos); modifica o intercambia lugares y verifica que se oculten los precios anteriores. Prueba acceso individual, desconexión y alta de los cuatro usuarios. Comprueba que no se pueda continuar sin la cuenta del proveedor elegido; cierra la revisión sin confirmar y verifica que no aparezca una reserva. Confirma una reserva, cancélala, reinicia y recarga. Todo debe funcionar sin conexión y sin introducir datos personales.
