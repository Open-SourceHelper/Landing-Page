# Kinemo — Landing Page

Landing de NeuroSync para la versión con cuentas IAM de Kinemo.

- Publicada: https://open-sourcehelper.github.io/Landing-Page/
- Iniciar sesión: https://frontend-application-1.onrender.com/login
- Crear cuenta: https://frontend-application-1.onrender.com/register

La familia registra al niño e invita a cuidadores o autoriza a psicólogos. Las cuentas nuevas no reciben datos de ejemplo. La landing representa el flujo de autorizaciones mediante HTML/CSS; no presenta la captura de la antigua demo como aplicación vigente.

## Alcance actual

Cinco bounded contexts: IAM, perfil infantil y red de cuidado, alertas, orientaciones y rutinas, e historial de episodios. Los planes y pagos pertenecen al prototipo anterior y no están habilitados. La pulsera es simulada; las notificaciones son internas.

## Desarrollo y publicación

HTML/CSS/JavaScript sin dependencias de compilación. `translations.js` mantiene español e inglés y `i18n.js` aplica la selección. `main` publica GitHub Pages y `develop` integra los cambios. Los botones llevan al registro o a rutas disponibles después de iniciar sesión; no hay accesos a planes.

## Equipo creador

La sección «Nuestro equipo» presenta a los cinco integrantes de NeuroSync, con retratos circulares, nombres y su rol en el proyecto. Se ubica después de las preguntas frecuentes y antes de la llamada final a la acción. El pie de página incluye un enlace directo y el contenido está disponible en español e inglés.

Las cinco fotografías originales proceden de los perfiles de integrantes del repositorio Report y se guardan en assets/team/. El encuadre se realiza mediante CSS. Las tarjetas se adaptan a escritorio, tableta y móvil.
