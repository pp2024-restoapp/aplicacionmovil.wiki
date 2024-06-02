# Testing

## Casos de prueba de sitio web Restobar App

**Objetivo:** El objetivo de estas pruebas, es evaluar la página web de Restobar App para verificar su correcto funcionamiento, validar que satisfaga las expectativas del cliente y de los usuarios y reportar posibles errores, como así también posibles mejoras

**Alcance:** Se verificará la correcta funcionalidad de varios botones y acceso a varias secciones de la misma

**Pruebas realizadas por:** Equipo de desarrollo y pruebas de Restobar App

**Estrategia:** Las pruebas son realizadas de forma manual con frontend y backend funcionando con normalidad



| ID  | Objetivo          | Prioridad | Trazabilidad                     | Precondiciones | Entradas       | Resultados esperados | Resultados reales |
|-----|-------------------|-----------|----------------------------------|----------------|----------------|----------------------|-------------------|
| 1   | Visualizar la carta digital | Media | <ol><li>Ingresar a la web</li> <li>Presionar el botón “Consumir en el local”</li> <li>Acceder a la lista de categorías disponibles</li></ol>     | Ser usuario visitante del sitio |<ul><li> Página principal del sitio web</li><li> Restobar App Botón: Carta Digital disponible</li></ul>| Visualizar las categorías correspondientes de la carta digital | Visualización de las categorías correspondientes de la carta digital |
| 2   | Agregar un producto de categoría “Promociones” al carrito de compras | Media | <ol><li>Ingresar a la web Presionar el botón “Consumir en el local”</li><li>Acceder a la lista de categorías disponibles <li> Apretar botón de categoría “Promociones”</li><li> Seleccionar un producto y apretar botón “Agregar al carrito”</li><li> Chequear que se haya añadido presionando el ícono “carrito” situado en la navbar, del lado izquierdo de la misma</li></ol> | <ul><li>Ser usuario visitante del sitio</li><li> Acceder a la carta digital</li><li> Seleccionar al menos un producto de la carta</li></ul> | <ul><li>Página principal del sitio web</li><li> Restobar App Botón: Carta Digital disponible</li><li> Categoría: Promociones</li><li> Carrito funciona</li> </ul> | Visualizar el producto elegido correctamente en el carrito de compras | Visualización correcta del producto elegido en el carrito de compras |
| 3   | Correcta validación de formato correo electrónico en apartado “Contáctanos” | Alta | <ol><li>Ingresar a la web</li><li> Presionar apartado en navbar “Contáctanos”</li><li> Ingresar un email con formato incorrecto en el formulario de contacto</li></ol> |<ul><li> Ser usuario visitante del sitio</li><li> Acceder al formulario de contacto</li><li> Ingresar un correo electrónico con formato incorrecto</li></ul> | <ul><li>Página principal del sitio web Restobar App</li><li>Apartado: Contáctanos</li><li>Formulario de contacto</li><li> Campo email: ingreso inválido (se visualiza “cadcd” en la prueba)</li></ul> | Visualizar mensaje de validación que advierta sobre el formato de correo electrónico incorrecto| Visualización de mensaje de validación de formato de correo electrónico incorrecto: “Por favor, introduce un correo electrónico válido” |

### Detalles de evidencias:

ID 1

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/25adbe63-3564-4244-8b43-3e02ab768f6b)

ID 2

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/822d0103-6a61-4824-a665-117ddcce79a7)

ID 3

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/767d6096-8012-4f92-a2a9-f0a355777cbb)

## Casos de prueba de app mobile Restobar App

**Objetivo:** El objetivo de estas pruebas, es evaluar la app mobile de Restobar App para verificar su correcto funcionamiento, validar que satisfaga las expectativas del cliente y de los usuarios y reportar posibles errores, como así también posibles mejoras

**Alcance:** Se verificará la correcta funcionalidad de los campos de inicio de sesión.
Pruebas realizadas por: Equipo de desarrollo y pruebas de Restobar App

**Estrategia:** Las pruebas son realizadas de forma manual con la app funcional y estable


| ID  | Objetivo          | Prioridad | Trazabilidad | Precondiciones | Entradas       | Resultados esperados | Resultados reales |
|-----|-------------------|-----------|--------------|----------------|----------------|----------------------|-------------------|
| CP1 | Ingresar en la app RestoBar sin datos de entrada | 1 | Ingresar a la app RestoBar y presionar “Ingresar” | App RestoBar estable y funcional               | Correo y contraseña sin valor | Visualizar un  mensaje que detalle que los campos deben tener valor | Se visualiza el siguiente mensaje “Por favor ingrese un nombre de usuario y contraseña” |
| CP2   |  Ingresar en la app RestoBar solo con datos de correo | 2 | Ingresar en la app solo correo electrónico.| App RestoBar estable y funcional                 | Correo con valor y contraseña sin valor | Visualizar un mensaje que detalle que el campo de Contraseña debe tener un valor | Se visualiza el siguiente mensaje “Por favor ingrese un nombre de usuario y contraseña” |
| CP3   | Ingresar en la app RestoBar solo con contraseña | 3 | Ingresar en la app RestoBar solo contraseña | App RestoBar estable y funcional                | Correo sin valor y contraseña con valor | Visualizar un mensaje que detalle que el campo de Correo debe tener un valor | Se visualiza el siguiente mensaje “Por favor ingrese un nombre de usuario y contraseña”|
| CP4   | Ingresar en la app RestoBar con usuario y contraseña no válidos | 4 | Ingresar en la app RestoBar correo electrónico y contraseña aleatorios.              | App RestoBar estable y funcional | Correo con valor y contraseña con valor aleatorio | Visualizar un mensaje que detalle que las credenciales no corresponden a un usuario registrado | Se visualiza el siguiente mensaje “Error desconocido: An internal error has occurred. [ INVALID_LOGIN_CREDENTIALS ]” |


### Evidencia
| CP1           | CP2               | CP3       | CP4          | 
|---------------|-------------------|-----------|--------------|
| ![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/3fb4427e-f9ca-4d1f-8639-95991c2e1789) | ![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/93f0e35c-854d-463a-bffd-da37c2364046)  | ![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/e00e46df-0607-4d11-9dcf-437dea07a0f6)  | ![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/efe06296-06c1-4335-834a-f5de8d018824) | 

# Seguridad aplicada
En página web, pensamos en el diseño de un login con JWT, una tecnología segura y flexible para la autenticación en aplicaciones web. Ofrece una serie de ventajas sobre las soluciones tradicionales de autenticación basadas en cookies, como una mayor seguridad, comodidad y escalabilidad.
El usuario se siente seguro al iniciar sesión con su usuario y contraseña y sus datos quedan correctamente almacenados por cualquier transacción que sea necesaria

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/ff80a334-14e1-47ca-8d99-d280564b9b9d)

Otro método de seguridad aplicado, es que al cerrar el carrito y hacer el pago de sus productos elegidos, tenga que pasar por la autenticación de Paypal, donde deberá utilizar también su usuario y contraseña del servicio, como paso extra de seguridad y verificación de identidad, para poder acceder al pago de su compra
![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/dd0edb07-931a-46be-9e23-c944d553063b)


En cuanto a la app móvil, para acceder a la misma se necesita también loguearse con usuario y contraseña provisto por Firebase Auth, que posee la seguridad necesaria para almacenar datos de la mejor forma; y se establecieron las validaciones necesarias para guiar al usuario a la correcta implementación de su cuenta.
![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/507a3963-b788-40ec-ae19-ee62b21dfb4b)
![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/e4c84d7a-280f-48b1-850d-582a9fae090f)

# Accesibilidad

En cuanto a la página web, se utilizó una paleta de colores atractiva pero visualmente clara, con tamaño de fuente grande para que sea de fácil lectura.

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/484d4316-c314-4eb6-a85c-309434da153d)

A su vez, la carta presenta un diseño de tarjetas que permiten identificar los platos uno por uno con su información, además de incluirles una imagen a cada uno, para que el cliente no solo lea si es el caso, sino también experimente visualmente una idea previa de lo que va a encontrarse al momento de elegir.

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/891e0c25-854c-403e-814f-0b01d73aebee)

La web posee además MODO OSCURO, que reduce la fatiga visual, mejora la legibilidad y minimiza las distracciones, incluyendo una mejor experiencia de usuario, ahorro de energía y una estética más moderna.

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/37fd5c5e-4de4-454d-a361-f50a2f834a68)

En nuestra app móvil, pensamos que nuestros botones sean accesibles redirigiendo al usuario de manera eficaz y rápida a donde quiera navegar.
Se dispuso que la pantalla principal, no solo tenga un INICIO DE SESIÓN, sino que, si hubiera que REGISTRARSE, mediante un botón se acceda rápidamente al REGISTRO.
Y viceversa, en caso hayamos tocado el botón REGISTRARME, pero ya tengamos cuenta, podemos volver rápidamente a INICIAR SESIÓN, apretando un botón.

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/5ab0f27d-5246-402a-9501-19c30e126e20)


Ya dentro de la aplicación, utilizamos colores agradables a la vista, y un “footer” que agiliza la navegación dentro de la app, organizándose de una manera sencilla en tres ejes importantes, como son: Inicio, Mis reservas y Perfil. Se puede acceder a cada una de ellas presionando el apartado correspondiente

![image](https://github.com/pp2024-restoapp/aplicacionmovil/assets/107001574/a5d1c12c-5c98-4edf-848c-977a5c2aad31)

