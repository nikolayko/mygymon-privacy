---
layout: default
title: Política de privacidad de MyGymOn
permalink: /es/
---

# Política de privacidad de MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · **Español** · [Français]({{ '/fr/' | relative_url }}) · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Eliminar cuenta]({{ '/delete-account/' | relative_url }})

**Última actualización:** 3 de diciembre de 2026  
**Desarrollador:** {{ site.developer }}  
**Contacto para consultas sobre datos:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Esta política explica qué datos trata la aplicación MyGymOn para Android (paquete `com.gymflow.app`) y qué puedes hacer con ellos.

## 1. Resumen

- Tus entrenamientos, programas, peso y perfil se **guardan solo en tu teléfono**.
- Iniciar sesión con Google solo es necesario **para las funciones de amigos** (ranking, solicitudes, ánimos). La app funciona por completo sin ello.
- La app **no tiene anuncios** ni SDK de analítica o publicidad. Si esto cambia, actualizaremos esta política antes de publicar esa versión.
- No vendemos tus datos.

## 2. Datos que se quedan en el dispositivo

Entrenamientos, ejercicios, programas propios, perfil (nombre, edad, sexo, altura, peso, objetivo), ajustes, recordatorios y las copias de seguridad que crees tú. Estos datos no se envían a nosotros ni a terceros. Se eliminan al desinstalar la app o borrar sus datos. El Coach de la app funciona en tu dispositivo y tus preguntas no se envían a ningún sitio.

## 3. Datos de amigos (solo tras iniciar sesión con Google)

Si inicias sesión con Google, la app usa **Firebase Authentication** y **Cloud Firestore** (servicios de Google). Se tratan:

- el identificador de tu cuenta de Google, tu correo y tu nombre (los guarda Firebase Authentication) y un enlace a tu foto de perfil, si existe;
- tu alias único (`@handle`) y tu nombre visible;
- estadísticas del ranking: nivel, XP, racha de entrenamientos, racha más larga, total de entrenamientos, número de logros, XP y entrenamientos de la semana, fecha del último entrenamiento;
- solicitudes de amistad y tu lista de amigos;
- ánimos (uno por amigo y semana).

Tu peso corporal, altura, edad, historial de ejercicios y notas **no se suben**. Puedes desactivar en la app que se muestre tu racha.

Tus estadísticas las ven tú y tus **amigos aceptados**. Otros usuarios solo ven tu alias y nombre visible si conocen tu alias, código QR o enlace. La búsqueda por alias se puede desactivar en ajustes.

Los datos de amigos se almacenan en Cloud Firestore en Europa (multirregión `eur3`). Se cifran en tránsito (TLS) y el acceso está limitado por reglas de seguridad de la base de datos.

Base jurídica (RGPD): prestar la función que eliges usar al iniciar sesión (art. 6.1.b).

## 4. Permisos

- **Cámara**: solo para escanear el código QR de un amigo. Las imágenes no se guardan ni se suben.
- **Notificaciones**: solo recordatorios locales de entrenamiento.
- **Vibración**: respuesta durante entrenamientos y recordatorios.
- **Internet**: para las funciones de amigos y Google Play.

## 5. Compras

Las suscripciones a MyGymOn Pro las gestiona Google Play. Google procesa los datos de pago; nosotros no los vemos. Solo recibimos el estado de la suscripción.

## 6. Conservación

Los datos de amigos se conservan hasta que elimines tu cuenta. Después se borran tu perfil, alias, estadísticas y vínculos de amistad. Los ánimos que enviaste permanecen en los perfiles de los destinatarios sin tu nombre (solo queda un identificador técnico) y desaparecen cuando el destinatario elimina su cuenta.

## 7. Tus derechos

Puedes solicitar una copia de tus datos, corregirlos, eliminar tu cuenta, limitar u oponerte al tratamiento y presentar una reclamación ante la autoridad de protección de datos de tu país. Puedes eliminar la cuenta en la app o por correo (consulta [Eliminar cuenta]({{ '/delete-account/' | relative_url }})). Consultas: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 8. Menores

La app no está dirigida a menores de 16 años y no recogemos sus datos de forma consciente.

## 9. Terceros

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) trata los datos según sus propias condiciones y política de privacidad. Google puede tratar datos en la UE y en otros países, incluido EE. UU., con cláusulas contractuales tipo.

## 10. Cambios

Si esta política cambia, actualizaremos la fecha de arriba. Los cambios importantes se mostrarán en la app.
