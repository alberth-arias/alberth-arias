# MiTurno — caso de estudio

[English](miturno.md) · **[Disponible en Google Play](https://play.google.com/store/apps/details?id=pe.centrodesalud.rolturnos)** · El código es privado; las capturas usan datos de ejemplo.

<img src="media/miturno-portada.png" alt="MiTurno">

## Contexto

Un establecimiento de salud del primer nivel arma los roles del personal mes a mes en hojas de cálculo. Los cambios de turno, permisos, compensaciones y comisiones se tramitan con papeletas que necesitan firmas, y el personal depende de copias compartidas para revisar su propio horario. MiTurno reúne el rol y esos trámites en una aplicación que cada trabajador puede abrir en su celular.

## Video

[<img src="media/miturno-presentacion.jpg" width="640" alt="Video de presentación de MiTurno (1:51)">](https://cdn.jsdelivr.net/gh/alberth-arias/alberth-arias@27bbbb80e5e7f2017686dcbcf93e3bcfc1d67465/case-studies/media/miturno-presentacion.mp4)

Video de presentación, 1 min 51 s.

## Qué hace

- **Rol mensual** por servicio y persona, con los códigos de turno del establecimiento, horas por mes y un horario aparte para el personal administrativo según su régimen.
- **Solicitudes y aprobaciones** de cambios de turno, compensaciones, permisos y comisiones, con papeletas en PDF generadas a partir de la solicitud y un flujo de aprobación por rol.
- **Contadores por persona** de lo usado en el mes, incluidos los trámites que aún falta regularizar en papel.
- **Importación y exportación a Excel**, para seguir preparando el rol en la hoja que el equipo ya usa.
- **Asistente de voz** que responde preguntas sobre el horario («¿cuándo es mi próxima guardia nocturna?»). Nunca envía ni aprueba nada.
- **Historial de condición laboral**, para que una reasignación entre regímenes rija desde un mes sin reescribir los anteriores.

## Pantallas

<p><img src="media/miturno-mi-rol.png" width="190" alt="Mi rol">&nbsp;<img src="media/miturno-rol-del-area.png" width="190" alt="Rol del área">&nbsp;<img src="media/miturno-papeletas.png" width="190" alt="Nueva papeleta">&nbsp;<img src="media/miturno-asistente.png" width="190" alt="Asistente de voz">&nbsp;</p>

Mi rol · rol del área · papeleta · asistente de voz

## Arquitectura

```mermaid
flowchart LR
  W["PWA<br/>(navegador, instalable)"] --> FB["Firebase<br/>Authentication · Firestore · Hosting"]
  A["App Android<br/>(Capacitor)"] --> FB
  FB --- R["Reglas de seguridad por rol<br/>personal · jefatura · administrador"]
```

- Aplicación de una sola página en JavaScript, instalable como PWA y con caché sin conexión.
- Firebase Authentication con inicio de sesión de Google; Firestore como base de datos; Firebase Hosting.
- La app Android empaqueta la misma versión web con Capacitor y se distribuye por Google Play.
- Las librerías de Excel y PDF se cargan solo al exportar; eso bajó el tiempo de apertura de 4,7 s a 2,7 s en una prueba con red y procesador lentos.

## Decisiones de privacidad

- Solo se guarda lo que el rol necesita. No se registran celulares, enfermedades ni fechas de nacimiento.
- El DNI y la colegiatura están solo en fichas que ve la jefatura.
- No se envían datos personales a servicios de IA externos; el asistente de voz trabaja con el rol ya cargado en la app.
- Solo el administrador puede suspender o reactivar la aplicación.

## Estado

Publicada en [Google Play](https://play.google.com/store/apps/details?id=pe.centrodesalud.rolturnos) en diciembre de 2026, después de una prueba cerrada con usuarios reales. La versión web funciona en cualquier navegador, también en iPhone.

## Mi rol

Desarrollador único: requisitos con el personal y la jefatura, diseño, desarrollo, pruebas, despliegue y soporte.
