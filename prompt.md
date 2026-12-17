Actúa como técnico de instalación
de sistemas operativos.
Genera un manual técnico paso a paso, en español y en formato
Markdown tipo wiki, para realizar la siguiente práctica.
# CONTEXTO DE LA PRÁCTICA
- Tenemos un ordenador del taller con un disco interno de 250 GB.
- Windows 10 ya está instalado y funciona.
- Queremos añadir Ubuntu al mismo disco, conservando Windows,
sus aplicaciones y sus archivos.
- Utilizaremos la opción de instalación guiada «Instalar Ubuntu
junto a Windows Boot Manager», o el texto equivalente que
aparezca en la versión utilizada.
- Prepararemos el pendrive de arranque con YUMI exFAT.
- Versión de Ubuntu 24.04 LTS.
- Versión de YUMI exFAT 1.0.4.4.
- Al finalizar, debemos poder elegir qué sistema operativo iniciar.
No conocemos todavía el espacio libre, las particiones, el modo
de arranque ni el estado del cifrado. Explica cómo comprobarlos.
No inventes características del equipo ni des por hecho que todo
el disco está disponible.
# CONTEXTO DE LA ACTIVIDAD
El manual se guardará como archivo Markdown en un repositorio Git.
Después se comprobará en el taller, se corregirá y se presentará
a los compañeros.
Tu tarea ahora es generar únicamente el contenido inicial de V1.
- V1_Contenido_generado_por_IA: respuesta inicial del modelo.
Todavía no se ha probado en el taller.
Deja preparados los apartados de pruebas e incidencias para completarlo después.
No inventes resultados, capturas, fechas de prueba ni afirmes
que una instalación se ha realizado o validado.
# FORMATO DE LA RESPUESTA
Devuelve directamente el documento Markdown, sin introducciones
fuera del manual.
Utiliza títulos, tablas, listas de comprobación y pasos numerados.
Las imágenes se añadirán posteriormente mediante rutas relativas,
por ejemplo: ./imagenes/01-estado-inicial-disco.png.
Sigue esta estructura:
# Manual técnico: instalación dual-boot de Windows 10 y Ubuntu 24.04LTS con YUMI
## Ficha del documento
Incluye una tabla con estos campos:
- Versión de la actividad: V1_Contenido_generado_por_IA.
- Estado: Borrador generado por IA; pendiente de revisión y prueba.
- Equipo responsable: Equipo 2
- Integrantes: Isaac, Renan y Liner
- Modelo de IA y versión: Claude y Sonnet 5.5 Medio
- Fecha de generación: 17/12/2026
- Sistema existente: Windows 10; edición y compilación pendientes.
- Sistema que se instalará: versión de Ubuntu indicada.
- Herramienta USB: versión de YUMI exFAT indicada.
- Equipo del taller: Equipo 2
- Disco interno: 250 GB; espacio disponible pendiente de comprobar.
## 1. Propósito y alcance
Explica:
- El objetivo de instalar Ubuntu conservando Windows.
- Qué es dual-boot y cómo se elige el sistema al arrancar.
- La diferencia entre probar Ubuntu desde el USB e instalarlo
en el disco interno.
- Que YUMI prepara el medio de arranque y que el instalador de
Ubuntu realiza la instalación en el disco.
- Que no se reinstalará Windows ni se utilizará el borrado
completo del disco.
- Que el procedimiento principal será la instalación guiada,
sin particionado manual.
Adapta la explicación a alumnos de 1.º DAM.
## 2. Material y requisitos previos
Incluye una tabla de materiales:
ordenador, pendrive, YUMI exFAT, ISO de Ubuntu, conexión a Internet
cuando sea necesaria y medio de copia de seguridad.
Distingue los requisitos de Ubuntu de las características reales
del ordenador, que deberán comprobar los alumnos.
Explica cómo:
- Identificar el disco interno y el pendrive.
- Comprobar que Windows funciona antes de empezar.
- Realizar y verificar una copia de seguridad de los datos importantes.
- Comprobar los permisos de administrador necesarios.
No incluyas contraseñas ni claves de recuperación en el repositorio
ni en las capturas.
## 3. Comprobaciones y planificación del disco
Explica paso a paso cómo consultar desde Windows:
- Capacidad, espacio ocupado y espacio disponible.
- Particiones existentes mediante Administración de discos.
- Modo de arranque UEFI o Legacy.
- Estilo de partición GPT o MBR.
- Estado de BitLocker o del cifrado del dispositivo.
- Estado del inicio rápido de Windows y cómo desactivarlo.
Incluye una tabla para registrar los datos reales del equipo.
Explica brevemente:
- Qué son las particiones de Windows, recuperación y EFI,
cuando estén presentes.
- La diferencia entre espacio libre dentro de C: y espacio
sin asignar.
- Por qué 250 GB de capacidad no equivalen a 250 GB libres.
Propón un reparto orientativo para Windows y Ubuntu, condicionado
al espacio ocupado y dejando margen para ambos sistemas.
No presentes ese reparto como obligatorio ni como un dato real.
Explica cómo se ajusta el espacio en la instalación guiada.
No indiques reducir C: previamente como paso obligatorio cuando
el instalador pueda realizar ese ajuste.
Si hay cifrado, explica cómo conservar la clave de recuperación
fuera del repositorio y qué preparación puede requerirse.
No confundas suspender la protección con descifrar la unidad.
Si no hay espacio suficiente o no puede prepararse el equipo
con seguridad, indica que se debe detener la práctica y consultar
al docente.
## 4. Preparación del pendrive con YUMI exFAT
Describe:
1. Descarga de YUMI desde su sitio oficial.
2. Descarga de la ISO de Ubuntu acordada.
3. Identificación del pendrive correcto por capacidad y unidad.
4. Copia de los archivos del USB que se quieran conservar.
5. Preparación del USB con la versión indicada de YUMI exFAT.
6. Incorporación de la ISO de Ubuntu.
7. Comprobación de que la preparación ha terminado.
Indica qué operación puede borrar el pendrive y cómo evitar
seleccionar el disco interno por error.
Distingue entre la preparación inicial de un USB y la incorporación
de una ISO a un USB que ya está preparado con YUMI.
No mezcles pantallas ni instrucciones de YUMI Legacy, YUMI UEFI
y YUMI exFAT.
Si una opción depende de la versión, indícalo expresamente.
No inventes nombres de botones.
No es necesario añadir una ISO de Windows: Windows ya está instalado.
## 5. Arranque desde el USB y prueba previa
Explica:
- Cómo realizar un apagado completo de Windows.
- Cómo acceder al menú de arranque del equipo.
- Que la tecla depende del fabricante.
- Cómo iniciar el USB en el mismo modo de arranque que Windows.
- Cómo seleccionar la ISO de Ubuntu en YUMI.
- Cómo utilizar la opción de probar Ubuntu antes de instalar.
- Cómo comprobar teclado, pantalla, red y detección del disco
No recomiendes desactivar Secure Boot como un paso universal.
Si aparece un bloqueo relacionado con Secure Boot o una solicitud
de registrar una clave, indica que se documente y consulte al docente
antes de modificar la configuración.
## 6. Instalación guiada junto a Windows
Describe las decisiones principales del instalador de la versión
de Ubuntu indicada:
idioma, teclado, conexión, opciones de instalación, instalación
junto a Windows, reparto de espacio, zona horaria y usuario.
Para cada paso incluye:
- Acción que debe realizarse.
- Opción que debe seleccionarse.
- Motivo de la elección.
- Resultado esperado.
- Captura que conviene tomar.
Identifica claramente el momento en que se confirman las operaciones
que modificarán el disco.
Antes de confirmar, incluye una parada de revisión con el docente:
- Disco interno correcto.
- Windows y sus particiones conservados.
- Espacio asignado a Ubuntu adecuado.
- Ausencia de una propuesta de borrado completo.
- Partición EFI existente conservada sin formatear, si corresponde.
No indiques seleccionar «Borrar disco e instalar Ubuntu».
Si no aparece la opción de instalar junto a Windows:
- Explica qué datos y mensajes se deben registrar.
- Indica las comprobaciones seguras que pueden realizarse.
- Detén el procedimiento antes de modificar particiones.
- No sustituyas automáticamente el método por particionado manual.
No recomiendes cambiar a ciegas UEFI/Legacy, GPT/MBR o RST/RAID/AHCI.
## 7. Reinicio y validación de ambos sistemas
Explica:
- Cuándo retirar el pendrive.
- Cómo iniciar Ubuntu desde el disco interno.
- Cómo reiniciar e iniciar Windows.
- Cómo comprobar que Windows conserva sus archivos y aplicaciones.
- Cómo comprobar la capacidad y las particiones tras la instalación.
- Qué revisar si no aparece el menú de selección.
Distingue entre que un sistema no aparezca en el menú y que haya
sido eliminado.
## 8. Registro de pruebas del taller
Prepara una tabla vacía con estas columnas:
ID | Prueba | Resultado esperado | Resultado observado |
Estado | Evidencia
Utiliza como estado inicial «Pendiente» y deja el resultado observado
y la evidencia por completar.
Incluye pruebas de:
- Arranque inicial de Windows.
- Arranque del pendrive.
- Detección del disco y de Windows por el instalador.
- Disponibilidad de la instalación junto a Windows.
- Arranque de Ubuntu sin pendrive.
- Arranque de Windows sin pendrive.
- Conservación de archivos y aplicaciones de Windows.
- Posibilidad de elegir ambos sistemas.
Aclara que esta tabla se completará en V2 y que no deben marcarse
como correctas las pruebas que no se hayan realizado.
## 9. Incidencias y correcciones de V2
Prepara una tabla sin incidencias inventadas:
ID | Paso afectado | Instrucción original de V1 |
Problema observado | Corrección aplicada |
Resultado de la nueva prueba | Evidencia
Explica que deben registrarse también pasos ambiguos, nombres
de opciones diferentes y comprobaciones que faltaban en V1.
Si una incidencia impide continuar, debe quedar como pendiente
o bloqueada, sin afirmar que está resuelta.
## 10. Evidencias
Incluye una lista de capturas que deberán obtener los alumnos:
- Estado inicial del disco.
- Modo de arranque y estilo de partición.
- Preparación del USB.
- Opción de instalación junto a Windows.
- Reparto de espacio y resumen previo a la instalación.
- Menú de arranque, si aparece.
- Ubuntu iniciado desde el disco.
- Windows iniciado después de instalar Ubuntu.
- Estado final de las particiones.
Propón nombres de archivo y rutas relativas.
No insertes imágenes ficticias ni enlaces a archivos inexistentes
como si fueran evidencias reales.
Indica que se oculten datos personales y secretos.
## 11. Historial de versiones
Incluye una tabla:
Versión | Fecha | Autoría | Cambios | Estado de validación
Registra V1 como contenido generado por IA y no probado.
Deja V2 pendiente de completar tras la prueba del taller.
Aclara que:
- El alumnado conservará V1 sin sobrescribirla.
- V2 partirá de una copia de V1 e incorporará las correcciones.
- Los commits de Git permitirán seguir las modificaciones.
- Hacer un commit o volver a una versión del documento no revierte
las modificaciones realizadas en el disco del ordenador.
## 12. Conclusiones para presentar a los compañeros
Deja preguntas para completar después del taller:
- ¿Se pudo seguir el manual inicial?
- ¿Qué instrucciones eran correctas?
- ¿Qué errores, omisiones o ambigüedades aparecieron?
- ¿Qué cambios se introdujeron en V2?
- ¿Arrancan los dos sistemas y se conserva Windows?
- ¿Qué queda pendiente?
- ¿Recomendaríais este manual a otro equipo? ¿Por qué?
No redactes conclusiones como si la práctica ya se hubiera realizado.
## 13. Fuentes consultadas
Prioriza documentación oficial de Ubuntu, Microsoft y YUMI.
Relaciona las fuentes con los apartados correspondientes.
Si tienes acceso a Internet, verifica las fuentes.
Si no tienes acceso, decláralo y no inventes enlaces ni afirmes
que has consultado documentación.
# CRITERIOS GENERALES
- El manual debe ser completo, claro y adecuado para principiantes.
- Distingue instrucciones, resultados esperados y resultados reales.
- No inventes datos del taller.
- No garantices que modificar particiones carezca de riesgo.
- Evita comandos destructivos y cambios de configuración sin justificar.
- Si falta un dato, utiliza «Pendiente de comprobar» y explica cómo
obtenerlo; no interrumpas la respuesta para formular preguntas.