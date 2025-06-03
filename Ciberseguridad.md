# **Plan de Seguridad / Política de Autenticación y Control de Acceso**

## 1. Plan de Seguridad

### **1.1 Objetivo:**
Establecer medidas y procedimientos de seguridad para proteger los datos de los usuarios y prevenir vulnerabilidades, en cumplimiento con la Ley de Protección de Datos Personales nro. 25.326.

### **1.2 Políticas de Seguridad**

- **Cifrado de Datos (HTTPS):**  
  Todo tráfico entre la aplicación y el servidor debe realizarse a través de HTTPS para prevenir ataques de **Man-in-the-Middle (MITM)**. Esto asegura que los datos sensibles, como credenciales de usuario, se transmitan de manera segura.

- **Almacenamiento Seguro de Contraseñas (Hashing):**  
  Las contraseñas se almacenarán en la base de datos utilizando un algoritmo de hash seguro proporcionado por **Django Rest Framework** a través del método `create` de su serializer, lo que dificulta el robo de credenciales incluso si se compromete la base de datos.

- **Política de Contraseñas Fuertes:**  
  Se requerirá una contraseña con un mínimo de 8 caracteres, incluyendo mayúsculas, minúsculas, números y símbolos. Esto previene ataques de **fuerza bruta** y **diccionario**.

- **Protección contra Ataques de Inyección (SQLi/XSS):**  
  Validar y sanear todas las entradas de usuario, especialmente en campos que puedan ser utilizados en consultas SQL o renderizados en el frontend, para evitar vulnerabilidades de **inyección SQL** o **cross-site scripting (XSS)**.

- **Gestión de Sesiones Segura:**  
  Implementar sesiones con tiempos de expiración definidos y regeneración de tokens al autenticarse. Esto previene el **hijacking** de sesiones y reduce la ventana de oportunidad de un atacante.

- **Botón de Arrepentimiento:**  
  En Tienda Full, estamos comprometidos con brindar la mejor experiencia de compra a nuestros clientes. Es por ello que hemos implementado el botón de arrepentimiento en nuestra aplicación. Este mecanismo no solo cumple con la normativa vigente, sino que también: Fortalece la confianza del cliente, al otorgar un plazo para reconsiderar la compra, demostramos transparencia y respeto por las decisiones de nuestros usuarios. Consideramos que un cliente satisfecho es más propenso a realizar futuras compras. Al facilitar el proceso de devolución, evitamos situaciones de insatisfacción que podrían llevar a la pérdida de clientes. Evitamos además, las compras fraudulentas (Generadas por estafas virtuales). Estamos convencidos de que el botón de arrepentimiento es una herramienta valiosa que beneficia tanto a nuestros clientes como a nuestro negocio.

### **1.3 Acceso a Datos Personales y Medidas de Seguridad**

- **Acceso:**  
  Los usuarios podrán acceder a sus datos personales y solicitar su rectificación o eliminación enviando un correo electrónico a nuestra empresa, solicitando la baja de la app.

- **Seguridad:**  
  Se implementará la **Autenticación Multifactor (MFA)** para reforzar la seguridad de los usuarios.  
  - Al iniciar sesión desde un nuevo dispositivo o tras un período de inactividad, se requerirá un código de verificación enviado por correo electrónico o generado por una app de autenticación como **Google Authenticator**.  
  - Esta medida proporciona una capa adicional de seguridad y dificulta los ataques de **fuerza bruta**.

### **1.4 Prevención de Vulnerabilidades y Ataques**

Cada política mencionada está orientada a prevenir vulnerabilidades específicas:

- **HTTPS:** Previene ataques de MITM y protege la confidencialidad e integridad de los datos en tránsito.
- **Hashing de Contraseñas:** Protege contra brechas de datos, ya que incluso si las credenciales son comprometidas, las contraseñas no serán legibles.
- **Contraseñas Fuertes:** Dificulta los intentos de fuerza bruta.
- **Protección SQLi/XSS:** Minimiza el riesgo de inyecciones que comprometan la base de datos o el frontend.

### **1.5 Encargados del Tratamiento de Datos**

En **Tienda Full**, no se contratarán terceros para el tratamiento de los datos personales. Todo el proceso de gestión y protección de datos será llevado a cabo internamente para garantizar la máxima confianza y seguridad a nuestros clientes.

### **1.6 Auditorías y Revisión de Políticas**

El plan de seguridad será revisado periódicamente para adaptarse a nuevas amenazas y cumplir con cambios regulatorios, garantizando así que siempre esté en línea con las normativas vigentes.

---

## 2. Diseño de Autenticación

### **2.1 Elección de Autenticación: JWT vs. Auth0**

**Autenticación con JWT (JSON Web Token):**  
Se ha optado por **JWT** debido a su capacidad para proporcionar autenticación ligera y escalable, especialmente en aplicaciones móviles y distribuidas. Los tokens contienen toda la información necesaria (payload) para verificar la identidad del usuario, eliminando la necesidad de mantener el estado del servidor.

  **Ventajas de JWT:**
  - Escalabilidad en aplicaciones distribuidas (API, microservicios).
  - Almacena el estado en el cliente, lo que reduce la carga en el servidor.
  - Fácil implementación en entornos modernos de desarrollo (compatibilidad con frameworks).

  **Vulnerabilidades prevenidas:**
  - Los **JWT firmados digitalmente** previenen la manipulación de tokens por parte de atacantes.
  - Configurado con un tiempo de expiración adecuado, reduce la exposición al **hijacking** de tokens.

### **2.2 Fundamentación de la Elección**

Se selecciona **JWT** debido a la flexibilidad y control que ofrece en aplicaciones móviles como Tienda Full. La capacidad de integrarlo fácilmente con la **API de Django** y manejar la autenticación del lado del cliente permite mantener el proyecto bajo control interno. 

En el futuro, si se requiere una solución más robusta de gestión de usuarios sin inversión en infraestructura interna, **Auth0** se considerará una alternativa viable, especialmente por su facilidad de integración con **MFA** y otros servicios de autenticación.

---

Este documento será revisado y actualizado periódicamente para garantizar su adecuación a la normativa vigente en cuanto a la protección de datos y la seguridad de la información.

## 3. Sistema de Gestión de Riesgos - Aplicación Móvil Tienda Full

### 3.1. Cifrado de Datos (HTTPS)
* Descripción: Asegurar que todo tráfico entre la aplicación y el servidor se realice a través de HTTPS para prevenir ataques de Man-in-the-Middle (MITM).
* Frecuencia de Revisión: Revisión trimestral y monitoreo continuo.
* Responsables: Barletta Fernando, Gillini Emiliano

### 3.2. Almacenamiento Seguro de Contraseñas (Hashing)
Descripción: Las contraseñas se almacenarán utilizando un algoritmo de hash seguro para prevenir el robo de credenciales.
* Frecuencia de Revisión: Cada vez que se actualiza el sistema de autenticación o la API. Auditoría semestral.
* Responsables: Krenn Federico, Beltramone Mateo

### 3.3. Política de Contraseñas Fuertes
Descripción: Exigir contraseñas con un mínimo de 8 caracteres, mayúsculas, minúsculas, números y símbolos.
* Frecuencia de Revisión: Revisión de políticas de seguridad semestral.
* Responsables:Liendo Germán, Cabrera Veronica Soledad

### 3.4. Protección contra Ataques de Inyección (SQLi/XSS)
Descripción: Validar y sanear todas las entradas de usuario para evitar vulnerabilidades de inyección SQL o cross-site scripting (XSS).
* Frecuencia de Revisión: Cada vez que se añaden nuevas funcionalidades o cambios a la lógica de entrada de datos. Auditoría trimestral.
* Responsables: Blasiche Andrés, Castillo Fernanda

### 3.5. Gestión de Sesiones Segura
Descripción: Implementar sesiones con tiempos de expiración definidos y regeneración de tokens al autenticarse.
* Frecuencia de Revisión: Auditoría semestral. Cada vez que se actualiza la autenticación.
* Responsables: Barletta Fernando, Gillini Emiliano

### 3.6. Botón de Arrepentimiento
Descripción: Implementar un mecanismo de devolución de compras para cumplir con normativas y prevenir insatisfacción o fraude.
* Frecuencia de Revisión: Revisión trimestral de las políticas de devolución y auditoría de las transacciones fraudulentas anualmente.
* Responsables: Castillo Fernanda, Cabrera Veronica Soledad

## 4. Interrelación Ciberseguridad y Proyecto Tienda Full

A continación presentamos la relación entre los Requerimientos Funcionales y las Políticas de Seguridad sugeridas, incluyendo las que los usuarios no solicitan directamente, pero que deben implementarse como buenas prácticas de ciberseguridad:

### 4.1. Registro de Usuario
Política de Contraseñas Fuertes: Aunque los usuarios solo solicitarán registrarse, se debe implementar una política de contraseñas fuertes (mínimo de 8 caracteres, con mezcla de letras, números y símbolos). Esto reduce la posibilidad de ataques de fuerza bruta.
Almacenamiento Seguro de Contraseñas: Implementar hashing seguro para contraseñas en la base de datos utilizando algoritmos como bcrypt o Argon2. Esto no es solicitado explícitamente por el usuario, pero es fundamental como buena práctica de ciberseguridad.

### 4.2. Inicio de Sesión
Gestión de Sesiones Segura: El sistema debería implementar sesiones seguras con expiración automática. Esto no es solicitado por los usuarios, pero previene el secuestro de sesiones y el acceso no autorizado.

Autenticación de Dos Factores (2FA): Los usuarios solicitan esta funcionalidad, lo cual eleva el nivel de seguridad en el inicio de sesión.

Bloqueo de Usuario tras 3 Intentos Fallidos: Se debe acompañar esta medida con un sistema de alertas para que el usuario sea notificado del bloqueo. Aunque solicitado por el usuario, es crucial reforzarlo con monitoreo adicional.

### 4.3. Navegación por el Catálogo
Cifrado de Datos (HTTPS): Todas las interacciones con el servidor deben estar protegidas mediante HTTPS, incluso cuando no se transmiten datos sensibles. Esto asegura que no se puedan interceptar datos entre cliente y servidor, aunque los usuarios no lo soliciten explícitamente.

### 4.4. Visualización de Detalles del Producto
Protección contra Ataques de Inyección (SQLi/XSS): Es necesario sanitizar todas las entradas de usuario para evitar ataques de inyección de código (SQLi, XSS) que comprometan los detalles de productos. Los usuarios no solicitan esta protección directamente, pero es esencial para evitar manipulaciones maliciosas.

### 4.5. Gestión del Carrito de Compras
Protección contra Ataques de Manipulación de Precios: Asegurarse de que los precios y cantidades no se puedan modificar de manera maliciosa en el lado del cliente (por ejemplo, mediante interceptación de datos). Aunque no se pide explícitamente, se debe implementar para prevenir fraudes.

### 4.6. Generación de Pedidos
Botón de Arrepentimiento: Ofrecer un botón que permita cancelar la compra antes de que esta se finalice. Aunque se considere una política de atención al cliente, también es una buena práctica en ciberseguridad, al prevenir posibles transacciones fraudulentas.

### 4.7. Seguridad
Cifrado de Datos (HTTPS): Solicitado para la transmisión segura de datos sensibles, como contraseñas y detalles de pago.
Almacenamiento Seguro de Datos: Además de contraseñas, los detalles sensibles como los datos personales deben estar protegidos en la base de datos. Esto no es solicitado por el usuario, pero es necesario como una buena práctica.

### 4.8. Interfaz de Usuario
Verificación de Formatos de Entrada: Además de ofrecer una interfaz intuitiva, se deben validar correctamente los formatos de datos introducidos por el usuario (como números de teléfono o correos electrónicos) para evitar el ingreso de datos maliciosos. Aunque esto es parte del registro y el inicio de sesión, la validación robusta es una práctica de seguridad clave.
Estas prácticas deben implementarse independientemente de si el usuario las solicita o no, ya que protegen tanto la aplicación como los datos sensibles de los usuarios frente a posibles amenazas y vulnerabilidades.


## 5. Video Demostracion Autenticacion y Autorizacion
En el siguiente link se muestra un breve video de nuestra politica de Autenticacion, Autorizacion y Ciberseguridad

https://youtu.be/exmNKSVsaRw