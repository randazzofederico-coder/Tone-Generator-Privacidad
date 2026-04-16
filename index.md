Política de Privacidad de Tone Generator
Última actualización: 15 - 04 - 2026

Esta Política de Privacidad describe cómo se recopila, utiliza y protege tu información cuando utilizas la aplicación Tone Generator, desarrollada por Federico Randazzo. Al utilizar la aplicación, aceptas las prácticas descritas en este documento.

1. Información que recopilamos
Para garantizar el correcto funcionamiento de la aplicación y la gestión de las licencias, recopilamos y procesamos los siguientes tipos de datos:

A. Información de Autenticación y Cuenta
Para acceder a la aplicación, requerimos la creación de una cuenta. Recopilamos:

Dirección de correo electrónico y contraseña (si te registras por email).

Información de perfil básica provista por Google (si utilizas Google Sign-In para iniciar sesión).

B. Datos de Suscripción y Uso (Almacenados en la nube)
Utilizamos Firebase (Cloud Firestore) para gestionar los accesos y el período de prueba de 30 días. Los datos almacenados en nuestros servidores incluyen:

Estado de tu suscripción o acceso a la app (suscripciones_apps.tone_generator).

Fecha de inicio de tu período de prueba (trial_tone_generator_inicio).

Rol asignado a tu usuario (rol).

Consultas, mensajes de soporte o notificaciones enviadas al administrador a través de la app (consultas_web).

C. Datos Locales (Almacenados en tu dispositivo)
La aplicación guarda información localmente en tu dispositivo (mediante SharedPreferences) para mejorar tu experiencia y permitir el uso sin conexión:

Caché de permisos: Se guarda un registro de tu licencia para permitir el acceso offline por un máximo de 30 días.

Preferencias de interfaz: El tamaño configurado de la interfaz de usuario (UI scale).

Aceptación de términos: El registro de que has leído y aceptado la advertencia de seguridad auditiva.

Nota: Estos datos locales no se envían a nuestros servidores.

2. Permisos del Dispositivo
Audio: La aplicación utiliza el motor de audio nativo de tu dispositivo (Web Audio API, Oboe, o WASAPI) exclusivamente para la generación y reproducción de sonido a través de los altavoces o auriculares. La aplicación no solicita permisos de micrófono y no graba ni escucha ningún tipo de audio de tu entorno.

Conexión a Internet: Requerida para iniciar sesión, validar el período de prueba y sincronizar el estado de tu suscripción con Firebase.

3. Uso de la Información
La información recopilada se utiliza exclusivamente para los siguientes fines:

Autenticar tu identidad y asegurar el acceso a tu cuenta.

Verificar si cuentas con una licencia activa o si te encuentras dentro del período de prueba de 30 días.

Permitir el uso de la aplicación en modo sin conexión (validando la caché local).

Procesar y responder a las consultas o mensajes de soporte que envíes.

Mejorar la experiencia de usuario recordando tus ajustes de interfaz.

4. Servicios de Terceros
Tone Generator utiliza infraestructura de terceros que también puede procesar tus datos bajo sus propias políticas de privacidad:

Google Play Services / Google Sign-In: Para la autenticación rápida.

Firebase Authentication & Cloud Firestore (Google): Para el registro de usuarios, inicio de sesión seguro y almacenamiento de la base de datos de suscripciones en la nube.

5. Seguridad de los Datos
Nos tomamos muy en serio la seguridad de tu información. Todas las comunicaciones entre la aplicación y la base de datos (Firebase) están encriptadas en tránsito. El acceso a los documentos de Firestore está estrictamente regulado mediante reglas de seguridad integradas para garantizar que solo tú y el administrador puedan acceder a la información de tu cuenta.

6. Advertencia de Seguridad Auditiva
Como se indica en la aplicación, Tone Generator es capaz de emitir frecuencias extremas. La configuración de volumen y el uso seguro del audio son responsabilidad exclusiva del usuario. Los datos sobre la aceptación de este riesgo se guardan localmente en el dispositivo.

7. Retención y Eliminación de Datos
Tus datos de cuenta y suscripción se conservarán mientras tu cuenta esté activa. Si deseas eliminar tu cuenta y todos los datos asociados almacenados en Firestore (incluyendo historial de trial y rol de usuario), puedes solicitarlo contactando al desarrollador.

8. Contacto
Si tienes alguna pregunta, inquietud o deseas ejercer tus derechos sobre tus datos personales, puedes ponerte en contacto a través del portal profesional en https://www.google.com/search?q=federicorandazzo.com.ar o enviar una consulta directa desde la sección correspondiente dentro de la aplicación.
