# Requisitos de la aplicación móvil comunitaria de Cordobita

Fuente: `documentos/documento_trabajo_de_gradocorreccion_v1.pdf`, `documentos/Presentacion_Trabajo_Grado_CTG.pdf`, `documentos/correcciones_consolidadas.md` y `documentos/capitulo_III_mejorado_v2.md`.

Los identificadores siguen la convención que el Capítulo III define para la matriz de requisitos: `REQ-F-NN` para funcionales y `REQ-NF-NN` para no funcionales, con prioridad, origen y criterio de aceptación.

Esta es una **versión inicial derivada del documento**. El Capítulo III establece que la matriz definitiva sale del diagnóstico participativo del Sprint 1, así que estos requisitos deben validarse con la comunidad antes de darse por cerrados.

## Roles

| Rol | Quién es | Qué puede hacer |
|---|---|---|
| Visitante / aliado externo | Turista, aliado o comprador sin cuenta | Consultar el directorio y las iniciativas; registrarse |
| Actor comunitario | Usuario registrado del territorio. Agrupa los perfiles priorizados: pescador artesanal, mujer productora, guía de ecoturismo y reciclador de base | Gestionar su perfil, publicar iniciativas y registrar observaciones socioambientales |
| Líder comunitario | Actor comunitario con permisos adicionales | Todo lo anterior, más revisar registros y moderar contenidos |
| Supabase Auth | Sistema externo | Autenticación y emisión de tokens |
| Supabase BD y Storage | Sistema externo (PostgreSQL + PostGIS y almacenamiento de archivos) | Persistencia de datos, fotografías y datos geoespaciales |
| Dispositivo (GPS / cámara) | Servicios nativos del teléfono | Coordenadas y fotografías |

El documento nombra los cinco perfiles comunitarios, pero no define permisos por rol ni quién administrará la aplicación ("este trabajo no asume por defecto quién administrará la aplicación"). La separación entre *actor comunitario* y *líder comunitario*, y el rol de *visitante*, son una propuesta de diseño que debe confirmarse con la comunidad y el director.

## Requisitos funcionales

| ID | Requisito | Descripción | Prioridad | Origen en el documento | Criterio de aceptación |
|---|---|---|---|---|---|
| REQ-F-01 | Registro de cuenta con consentimiento informado | El sistema permite crear una cuenta con nombre, correo, contraseña y tipo de actor, y exige aceptar el tratamiento de datos personales antes de completar el registro. | Alta | Sprint 3 (registro de usuarios); consideraciones éticas (Ley 1581 de 2012) | No se puede crear la cuenta sin aceptar el consentimiento; queda guardada la fecha de aceptación. |
| REQ-F-02 | Autenticación | El sistema permite iniciar sesión, cerrar sesión y recuperar la contraseña mediante el módulo de autenticación de Supabase. | Alta | Sprint 3 (inicio de sesión y recuperación de contraseña) | Un usuario registrado inicia sesión con credenciales válidas, es rechazado con credenciales inválidas y puede restablecer su contraseña. |
| REQ-F-03 | Gestión del perfil de actor | El actor comunitario crea y edita su perfil en el directorio: actividad, descripción, contacto, fotografía y ubicación, y decide si sus datos de contacto son visibles. | Alta | Sprint 3 (tablas de actores y perfiles; directorio con registro y consulta) | Los cambios del perfil se reflejan en el directorio; el contacto solo se muestra si el actor lo autorizó. |
| REQ-F-04 | Consulta del directorio solidario | El sistema lista los actores productivos, permite buscarlos por nombre, filtrarlos por tipo de actividad, ver el detalle de cada perfil y contactarlos. | Alta | Sprint 3 (listado, búsqueda por nombre y tipo de actividad, visualización detallada) | La búsqueda por nombre y el filtro por actividad devuelven solo los actores que coinciden; el detalle muestra las iniciativas del actor. |
| REQ-F-05 | Publicación y gestión de iniciativas | El actor comunitario crea, edita y despublica iniciativas de turismo de naturaleza o reciclaje inclusivo, con categoría, descripción, fotografías y ubicación. Cada iniciativa queda asociada al perfil de su responsable. | Alta | Sprint 4 (registro y publicación; integración con el directorio) | Una iniciativa publicada aparece en el listado y en el perfil de su responsable; solo su autor puede editarla. |
| REQ-F-06 | Consulta de iniciativas | El sistema muestra el listado de iniciativas, permite filtrarlas por categoría y ver el detalle con fotografías y ubicación. | Alta | Sprint 4 (pantallas de listado, detalle, fotografía y ubicación) | El filtro por categoría devuelve solo las iniciativas de esa categoría; el detalle muestra fotos, ubicación y responsable. |
| REQ-F-07 | Registro de observación socioambiental | El actor comunitario documenta prácticas, problemáticas y observaciones sobre las zonas hídricas mediante un formulario con categoría, descripción, coordenadas GPS del dispositivo y fotografías desde la cámara o la galería. | Alta | Sprint 5 (formulario de registro con GPS, fotografías y categorías) | El registro guarda categoría, descripción, coordenadas y al menos una fotografía cuando se adjunta; no se guarda sin categoría ni ubicación. |
| REQ-F-08 | Almacenamiento local y sincronización diferida | El sistema guarda los registros en el dispositivo cuando no hay conexión y los sincroniza con el servidor cuando la conexión vuelve, detectando duplicados y resolviendo conflictos. Muestra el estado de cada registro (pendiente o sincronizado). | Alta | Sprint 5 (pruebas en conectividad intermitente; resolución de conflictos y duplicados) | Un registro creado sin conexión se conserva, se envía al recuperar la conexión y aparece una sola vez en el servidor. |
| REQ-F-09 | Consulta de registros socioambientales | El sistema muestra los registros georreferenciados en un mapa y en un listado, con filtros por categoría, fecha y zona hídrica. | Media | Sprint 5 (almacenar y consultar datos georreferenciados con PostGIS) | Cada registro sincronizado aparece en el mapa en sus coordenadas; los filtros reducen el resultado correctamente. |
| REQ-F-10 | Revisión y moderación de contenidos | El líder comunitario revisa los registros socioambientales (los marca como revisados o los descarta) y puede despublicar contenidos que incumplan los acuerdos comunitarios. | Media | Observaciones del evaluador ("calidad de registros: completitud, ubicación, clasificación y revisión"; "pruebas de permisos para cada perfil") | Solo un usuario con rol de líder puede cambiar el estado de revisión; queda guardado quién revisó y cuándo. |

REQ-F-10 no aparece como tarea en ningún sprint del documento: se deriva de las observaciones del evaluador sobre calidad de registros y control de acceso por perfil. Es el requisito que más necesita confirmación.

## Requisitos no funcionales

| ID | Requisito | Descripción | Origen en el documento | Criterio de aceptación |
|---|---|---|---|---|
| REQ-NF-01 | Operación con conectividad intermitente | Las funciones principales deben poder usarse sin conexión: consulta de la información ya descargada y creación de registros, sin pérdida de datos. | Objetivo específico 2; arquitectura (sincronización offline–online); Sprint 5 | En los escenarios de prueba sin conexión, el 100 % de los registros creados se conserva y se sincroniza después. |
| REQ-NF-02 | Seguridad y protección de datos personales | Tratamiento de datos conforme a la Ley 1581 de 2012 y el Decreto 1377 de 2013: consentimiento, finalidad y derechos del titular. Autenticación con Supabase Auth, control de acceso por rol con Row Level Security y comunicación cifrada. Las fotografías y registros georreferenciados requieren autorización específica. | Marco legal; consideraciones éticas; Sprint 3 (Row Level Security) | Las pruebas de permisos confirman que cada rol solo accede a lo que le corresponde; ningún dato de contacto se expone sin autorización. |
| REQ-NF-03 | Usabilidad y accesibilidad | Interfaz en español, con lenguaje sencillo y flujos cortos, comprensible para usuarios con distintos niveles de alfabetización digital. Se evalúa con la escala SUS, observación directa y grupos focales. | Objetivo específico 4; ISO/IEC 25010:2023; Sprint 7 | Puntuación SUS igual o superior al umbral que se fije antes de las pruebas, y tasa de éxito por tarea definida en el protocolo. |
| REQ-NF-04 | Rendimiento y compatibilidad con dispositivos de gama baja | La aplicación debe funcionar en los teléfonos que la comunidad ya tiene, con tiempos de carga, consumo de memoria y tamaño de instalación reducidos. Multiplataforma (Android e iOS) con una sola base de código. | Sprint 1 (selección de tecnologías); Sprint 6 (optimización del rendimiento) | La aplicación se instala y ejecuta los flujos principales en los dispositivos de los participantes dentro de los tiempos que fije el protocolo de pruebas. |
| REQ-NF-05 | Mantenibilidad y arquitectura | Arquitectura MVC con responsabilidades separadas por capa: Vista en React Native con Expo, Controlador con reglas de negocio, validaciones y sincronización, y Modelo sobre Supabase/PostgreSQL con PostGIS. Código versionado en GitHub y requisitos trazables hasta sus casos de prueba. | Objetivo específico 2; arquitectura del sistema; Sprint 3 | Cada requisito funcional tiene al menos un caso de prueba asociado; los módulos se integran sin duplicar lógica entre capas. |

Los umbrales numéricos (puntuación SUS mínima, tiempos de carga, tamaño de instalación) no están en el documento. El evaluador pide fijarlos antes de ejecutar las pruebas y justificarlos según el contexto, por eso aquí quedan sin valor.

## Trazabilidad requisito → diagrama

| Requisito | Caso de uso | Entidades | Secuencia |
|---|---|---|---|
| REQ-F-01 | Registrarse con consentimiento informado | `usuario`, `rol` | |
| REQ-F-02 | Iniciar y cerrar sesión; Recuperar contraseña | `usuario` | |
| REQ-F-03 | Gestionar perfil de actor | `actor`, `tipo_actor` | |
| REQ-F-04 | Consultar directorio solidario; Contactar actor | `actor`, `tipo_actor` | |
| REQ-F-05 | Publicar y gestionar iniciativa; Adjuntar fotografía | `iniciativa`, `categoria_iniciativa`, `foto_iniciativa` | |
| REQ-F-06 | Consultar iniciativas | `iniciativa`, `categoria_iniciativa`, `foto_iniciativa` | |
| REQ-F-07 | Registrar observación socioambiental; Capturar ubicación GPS; Adjuntar fotografía | `registro_socioambiental`, `categoria_observacion`, `zona_hidrica`, `foto_registro` | Mensajes 1 a 15 |
| REQ-F-08 | Guardar en almacenamiento local; Sincronizar registros pendientes | `registro_socioambiental` (`creado_en_dispositivo`, `sincronizado_en`) | Fragmento `alt`, mensajes 16 a 25 |
| REQ-F-09 | Consultar registros en el mapa | `registro_socioambiental`, `zona_hidrica` | |
| REQ-F-10 | Revisar y moderar contenidos | `registro_socioambiental` (`estado_revision`, `revisado_por`) | |
