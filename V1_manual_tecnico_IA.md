# Manual técnico: instalación dual-boot de Windows 10 y Ubuntu 24.04 LTS con YUMI

## Ficha del documento

| Campo | Valor |
|---|---|
| Versión de la actividad | V1_Contenido_generado_por_IA |
| Estado | Borrador generado por IA; pendiente de revisión y prueba |
| Equipo responsable | Equipo 2 |
| Integrantes | Isaac, Renan y Liner |
| Modelo de IA y versión | Claude y Sonnet 5.5 Medio |
| Fecha de generación | 17/12/2026 |
| Sistema existente | Windows 10; edición y compilación pendientes de comprobar |
| Sistema que se instalará | Ubuntu 24.04 LTS |
| Herramienta USB | YUMI exFAT 1.0.4.4 |
| Equipo del taller | Equipo 2 |
| Disco interno | 250 GB; espacio disponible pendiente de comprobar |

> **Aviso:** este documento es la V1 generada por IA. **No se ha probado en el taller.** Nada de lo que aquí aparece como «resultado esperado» es un resultado real. Las pantallas, textos de botones y opciones pueden variar según la versión; cuando una opción dependa de la versión se indica expresamente y debe verificarse.

---

## 1. Propósito y alcance

### 1.1 Objetivo

Añadir Ubuntu 24.04 LTS al mismo disco interno donde ya funciona Windows 10, **conservando Windows, sus aplicaciones y sus archivos**. Al terminar, al encender el ordenador deberemos poder **elegir qué sistema operativo iniciar**.

### 1.2 ¿Qué es dual-boot?

*Dual-boot* (arranque dual) significa tener **dos sistemas operativos instalados en el mismo equipo**, cada uno en su propio espacio del disco. Al encender, un **gestor de arranque** (normalmente GRUB, instalado por Ubuntu) muestra un menú donde se elige cuál iniciar. Solo se ejecuta uno a la vez.

### 1.3 Probar Ubuntu desde el USB frente a instalarlo

| | Probar Ubuntu desde el USB | Instalar Ubuntu en el disco |
|---|---|---|
| Qué hace | Ejecuta Ubuntu desde el pendrive | Copia Ubuntu al disco interno |
| Modifica el disco interno | No debería (no se debe confirmar ninguna instalación) | **Sí**: cambia particiones y el arranque |
| Se conservan los cambios | No (se pierden al apagar, salvo configuración específica) | Sí |
| Para qué sirve aquí | Comprobar teclado, pantalla, red y detección del disco | Dejar Ubuntu instalado de forma permanente |

### 1.4 Papel de cada herramienta

- **YUMI exFAT** prepara el **medio de arranque** (pendrive) y permite añadirle la ISO de Ubuntu.
- **El instalador de Ubuntu** es quien realiza la instalación en el disco interno.

### 1.5 Alcance y límites

- **No se reinstalará Windows.**
- **No se utilizará el borrado completo del disco.**
- El procedimiento principal es la **instalación guiada «junto a Windows Boot Manager»** (o el texto equivalente que muestre la versión usada), **sin particionado manual**.
- No es necesario añadir ninguna ISO de Windows al pendrive.

> ⚠️ **Riesgo:** modificar particiones puede provocar pérdida de datos o que un sistema deje de arrancar. Ningún procedimiento garantiza que sea completamente seguro. Por eso este manual exige copia de seguridad verificada y una parada de revisión con el docente antes de confirmar.

---

## 2. Material y requisitos previos

### 2.1 Materiales

| Material | Descripción / uso | Estado en el taller |
|---|---|---|
| Ordenador del taller (Equipo 2) | Equipo con Windows 10 y disco interno de 250 GB | Pendiente de comprobar (marca, modelo, RAM, firmware) |
| Pendrive | Para el arranque. **Se borrará al prepararlo** (ver sección 4). Capacidad mínima recomendada: la necesaria para la ISO de Ubuntu más margen | Pendiente de comprobar capacidad y estado |
| YUMI exFAT 1.0.4.4 | Crea el USB de arranque | Pendiente de descargar |
| ISO de Ubuntu 24.04 LTS | Imagen de instalación (Ubuntu Desktop, arquitectura acorde al equipo, normalmente amd64) | Pendiente de descargar |
| Conexión a Internet | Para descargar YUMI y la ISO; durante la instalación puede usarse para actualizaciones y controladores (opcional) | Pendiente de comprobar |
| Medio de copia de seguridad | Disco externo, otro USB distinto del de arranque, o recurso de red autorizado por el docente | Pendiente de decidir |
| Papel/cuaderno o documento aparte | Para anotar datos del equipo (sin contraseñas ni claves en el repositorio) | — |

### 2.2 Requisitos de Ubuntu frente a características reales del equipo

Los **requisitos de Ubuntu** son las condiciones mínimas o recomendadas que publica el proyecto (memoria, espacio en disco, procesador, etc.). Las **características reales del equipo** (cuánta RAM tiene, cuánto espacio libre hay, si usa UEFI o Legacy, si hay cifrado…) **no se conocen todavía** y deben comprobarse. No debe darse por hecho que un requisito se cumple solo porque el equipo sea «del taller».

| Dato | Requisito de Ubuntu | Dato real del equipo |
|---|---|---|
| Memoria RAM | Consultar requisitos oficiales de Ubuntu 24.04 (ver sección 13) | Pendiente de comprobar |
| Espacio libre para Ubuntu | Consultar requisitos oficiales; se recomienda margen amplio | Pendiente de comprobar |
| Arquitectura | Debe coincidir con la ISO descargada | Pendiente de comprobar |

**Cómo comprobar RAM y arquitectura en Windows:** `Configuración` → `Sistema` → `Acerca de`, apartado «Especificaciones del dispositivo» (los nombres exactos pueden variar según la compilación).

### 2.3 Identificar el disco interno y el pendrive

1. Con el pendrive **desconectado**, abre **Administración de discos** (clic derecho en el botón Inicio → «Administración de discos», o `Win + R` → `diskmgmt.msc`).
2. Anota los discos que aparecen (Disco 0, Disco 1…), su **capacidad** y las particiones.
3. Conecta el pendrive y pulsa `Acción` → `Volver a examinar discos` si no aparece.
4. El disco **nuevo** que ha aparecido es el pendrive. Anota su **número de disco, letra de unidad y capacidad**.
5. El disco interno es el de unos 250 GB que contiene la partición de Windows (C:).

| Dispositivo | Número de disco | Letra(s) | Capacidad | Observaciones |
|---|---|---|---|---|
| Disco interno | Pendiente de comprobar | C: y otras | Pendiente de comprobar | |
| Pendrive | Pendiente de comprobar | Pendiente | Pendiente de comprobar | |

> Un pendrive de 8 GB o 32 GB no puede confundirse con un disco de 250 GB si se comprueba la capacidad. **Verifica siempre la capacidad antes de cualquier operación de borrado.**

### 2.4 Comprobar que Windows funciona antes de empezar

- [ ] Windows 10 inicia sin errores.
- [ ] Se puede iniciar sesión con el usuario de trabajo.
- [ ] Las aplicaciones y archivos importantes se abren correctamente.
- [ ] Windows Update no está en mitad de una actualización pendiente (reiniciar si lo pide).
- [ ] No hay avisos de disco dañado. (Opcional, con autorización del docente: revisar estado del disco desde `Propiedades` → `Herramientas` → «Comprobar».)

Anota la edición y compilación: `Configuración` → `Sistema` → `Acerca de` → «Especificaciones de Windows» (Edición y Versión/Compilación del SO). **Pendiente de comprobar.**

### 2.5 Copia de seguridad y su verificación

1. Identifica los datos importantes (documentos, escritorio, descargas, proyectos, datos de aplicaciones).
2. Cópialos a un medio **distinto del pendrive de arranque** y distinto del disco interno.
3. **Verifica la copia:** abre varios archivos desde el medio de copia; compara número de archivos y tamaño aproximado de las carpetas (`Propiedades`); comprueba que no hay errores de copia.
4. Anota qué se copió y dónde (sin incluir contenido sensible en el repositorio).

| Elemento | Origen | Destino de la copia | Verificada (sí/no) |
|---|---|---|---|
| Pendiente | Pendiente | Pendiente | Pendiente |

### 2.6 Permisos de administrador

La preparación del USB y algunas comprobaciones requieren una cuenta con permisos de administrador. Comprueba: `Configuración` → `Cuentas` → `Tu información` (debe indicar «Administrador») o ejecuta herramientas con «Ejecutar como administrador». Si no dispones de permisos, **consulta al docente** antes de continuar.

### 2.7 Seguridad de la información

> 🔒 **No incluyas contraseñas ni claves de recuperación (BitLocker u otras) en el repositorio Git ni en las capturas de pantalla.** Recorta u oculta cualquier dato sensible antes de guardar una imagen.

---

## 3. Comprobaciones y planificación del disco

Realiza todas estas comprobaciones **desde Windows** y anota los resultados en la tabla de la sección 3.8. No des por hecho ningún dato.

### 3.1 Capacidad, espacio ocupado y espacio disponible

1. Abre el **Explorador de archivos** → `Este equipo`.
2. Clic derecho en la unidad **C:** → `Propiedades`.
3. Anota **espacio usado**, **espacio libre** y **capacidad**.

Captura recomendada: `./imagenes/01-estado-inicial-disco.png`.

### 3.2 Particiones existentes (Administración de discos)

1. Abre **Administración de discos** (`Win + R` → `diskmgmt.msc`).
2. Observa el disco interno y anota cada partición: nombre/etiqueta, tamaño, sistema de archivos y estado (por ejemplo «Sistema», «Arranque», «Partición de recuperación», «Partición del sistema EFI»; los textos pueden variar).
3. Fíjate si existe **espacio sin asignar** (aparece en negro).

### 3.3 Modo de arranque: UEFI o Legacy

1. Pulsa `Win + R`, escribe `msinfo32` y pulsa Intro.
2. En «Resumen del sistema», busca **«Modo BIOS»**.
3. Anota el valor: **UEFI** o **Heredado (Legacy)**.

Mientras estés en esta pantalla, comprueba también **«Estado de arranque seguro»** (Secure Boot): activado, desactivado o no compatible. Solo se anota; no se modifica.

### 3.4 Estilo de partición: GPT o MBR

1. En Administración de discos, clic derecho sobre el **Disco 0** (el cuadro de la izquierda, donde pone «Disco N») → `Propiedades`.
2. Pestaña `Volúmenes` → campo **«Estilo de partición»**: *Tabla de particiones GUID (GPT)* o *Registro de arranque maestro (MBR)*.

> Lo habitual es que UEFI vaya con GPT y Legacy con MBR, pero **debe comprobarse**; no se asume.

### 3.5 BitLocker o cifrado del dispositivo

1. Abre `Panel de control` → `Sistema y seguridad` → `Cifrado de unidad BitLocker`, o `Configuración` → `Actualización y seguridad` → `Cifrado del dispositivo` (solo aparece en algunas ediciones/equipos).
2. Anota el estado de C: (activado, desactivado, suspendido, no disponible).
3. Opcionalmente, en una consola de administrador, `manage-bde -status` muestra el estado (es un comando de solo consulta).

**Si hay cifrado activado:**

- Localiza y **conserva la clave de recuperación fuera del repositorio** (cuenta Microsoft, medio autorizado por el docente, etc.). Verifica que **puedes acceder a ella**.
- Consulta al docente qué preparación requiere el equipo antes de continuar. Puede ser necesario suspender la protección temporalmente, pero:

> **Suspender la protección de BitLocker no es lo mismo que descifrar la unidad.** Suspender mantiene los datos cifrados y deja de exigir clave solo durante un tiempo/reinicios. Descifrar elimina el cifrado y puede tardar mucho. **No descifres ni suspendas sin indicación del docente.**

### 3.6 Inicio rápido de Windows

El inicio rápido guarda parte del estado de Windows al apagar y puede dejar el sistema de archivos NTFS en estado «sucio» o bloqueado, lo que **puede impedir que Ubuntu pueda reducir o montar correctamente la partición de Windows**.

**Comprobar y desactivar:**

1. `Panel de control` → `Opciones de energía` → `Elegir el comportamiento de los botones de inicio/apagado`.
2. Pulsa `Cambiar la configuración actualmente no disponible` (requiere administrador).
3. Desmarca **«Activar inicio rápido (recomendado)»** (el texto puede variar) y pulsa `Guardar cambios`.
4. Anota el estado antes y después.

### 3.7 Conceptos clave

**Particiones habituales de un disco con Windows 10 en UEFI** (cuando estén presentes):

| Partición | Función |
|---|---|
| **EFI (ESP)** | Contiene los gestores de arranque. Ubuntu reutiliza la existente y añade su propio gestor. **No debe formatearse.** |
| **Windows (C:)** | Sistema, aplicaciones y archivos del usuario. |
| **Recuperación** | Herramientas de reparación y restauración de Windows. |

**Espacio libre dentro de C: frente a espacio sin asignar:**

- *Espacio libre dentro de C:* hueco dentro de la partición de Windows; Windows lo ve como suyo.
- *Espacio sin asignar:* parte del disco que **no pertenece a ninguna partición**; es el que puede recibir una partición nueva.
- Para dar espacio a Ubuntu hay que convertir parte del espacio libre de C: en espacio sin asignar (reduciendo C:), operación que puede hacer el instalador guiado.

**250 GB de capacidad no equivalen a 250 GB libres:** el fabricante expresa la capacidad en GB decimales (el sistema los muestra en unidades distintas, por lo que se ve menos); además hay particiones de recuperación y EFI, y Windows, aplicaciones y archivos ya ocupan espacio. Hay que trabajar con el **espacio libre real**.

### 3.8 Tabla de registro de datos reales del equipo

| Dato | Cómo se obtiene | Valor real |
|---|---|---|
| Capacidad del disco | Administración de discos | Pendiente de comprobar |
| Espacio usado en C: | Propiedades de C: | Pendiente de comprobar |
| Espacio libre en C: | Propiedades de C: | Pendiente de comprobar |
| Espacio sin asignar | Administración de discos | Pendiente de comprobar |
| Particiones existentes | Administración de discos | Pendiente de comprobar |
| Edición y compilación de Windows | `Configuración` → `Sistema` → `Acerca de` | Pendiente de comprobar |
| Modo de arranque (UEFI/Legacy) | `msinfo32` | Pendiente de comprobar |
| Estilo de partición (GPT/MBR) | Propiedades del disco → Volúmenes | Pendiente de comprobar |
| Secure Boot | `msinfo32` | Pendiente de comprobar |
| BitLocker / cifrado | Panel de control / `manage-bde -status` | Pendiente de comprobar |
| Inicio rápido | Opciones de energía | Pendiente de comprobar |
| Controlador de almacenamiento (RST/RAID/AHCI) | Administrador de dispositivos o BIOS/UEFI (solo consultar) | Pendiente de comprobar |

### 3.9 Reparto orientativo del espacio

> **Esto es una orientación, no un dato real ni una obligación.** Depende del espacio ocupado en C: y de lo que decida el docente.

Método para plantear el reparto:

1. Toma el **espacio ocupado actual** de Windows (3.1).
2. Añade un **margen amplio** para que Windows siga funcionando (actualizaciones, archivos nuevos). Orientativamente, que Windows conserve **bastante más** de lo que ocupa hoy.
3. Lo que quede **libre** puede repartirse como espacio para Ubuntu, comprobando que cumple los requisitos oficiales (sección 13) y deja margen para uso real.

| Concepto | Valor orientativo | Valor real |
|---|---|---|
| Espacio ocupado por Windows | Se toma de la comprobación | Pendiente de comprobar |
| Margen libre deseado para Windows | A decidir con el docente | Pendiente |
| Espacio para Ubuntu | El resultante, si cumple requisitos y deja margen | Pendiente |

**Ejemplo ilustrativo (no real):** si Windows ocupara 80 GB de 250 GB, podría plantearse dejar a Windows en torno a 120–130 GB y destinar el resto a Ubuntu. Estos números son un ejemplo de cálculo, **no** los datos del equipo.

### 3.10 Cómo se ajusta el espacio en la instalación guiada

En la instalación guiada «junto a Windows», el instalador suele ofrecer una **barra o control deslizante** para repartir el espacio entre Windows y Ubuntu (la apariencia y el texto exacto **dependen de la versión del instalador**). Se ajusta en ese paso (sección 6). **No es obligatorio reducir C: previamente** desde Windows cuando el instalador puede hacerlo. Reducir C: antes solo se hará si el docente lo indica o si el instalador no lo permite.

### 3.11 Criterio de parada

> 🛑 **Detén la práctica y consulta al docente si:** no hay espacio suficiente, hay cifrado sin clave de recuperación accesible, no hay copia de seguridad verificada, Windows no funciona correctamente, o no puede prepararse el equipo con seguridad.

---

## 4. Preparación del pendrive con YUMI exFAT

> ⚠️ **Esta sección usa YUMI exFAT 1.0.4.4.** No mezcles pantallas ni instrucciones de **YUMI Legacy**, **YUMI UEFI** y **YUMI exFAT**: son herramientas distintas y sus ventanas y opciones difieren. **No se indican aquí nombres exactos de botones;** cuando haya que pulsar algo, se describe su función y debe localizarse en la ventana de la versión instalada. Cualquier opción que dependa de la versión debe verificarse en el equipo.

### 4.1 Pasos

1. **Descargar YUMI** únicamente desde su **sitio oficial** (ver sección 13). Comprueba que descargas la edición **exFAT** y la versión **1.0.4.4**. *Pendiente de comprobar: enlace de descarga y nombre exacto del archivo.*
2. **Descargar la ISO de Ubuntu 24.04 LTS** desde el sitio oficial de Ubuntu. Se recomienda verificar la integridad de la descarga con la suma de comprobación publicada (SHA256), por ejemplo con `Get-FileHash` en PowerShell. *Pendiente de comprobar.*
3. **Identificar el pendrive correcto** por **capacidad y letra de unidad** (ver 2.3). Debe coincidir con el dato anotado.
4. **Copiar los archivos del USB que se quieran conservar** a otro medio. Dar por hecho que todo el contenido del pendrive podría perderse.
5. **Preparar el USB con YUMI exFAT 1.0.4.4:** ejecutar la herramienta (con permisos de administrador si se solicitan), seleccionar la unidad del pendrive y elegir la opción de crear/preparar el medio y la distribución Ubuntu. *Los nombres exactos de las opciones dependen de la versión; documentarlos con captura.*
6. **Incorporar la ISO de Ubuntu:** indicar la ruta del archivo ISO descargado cuando la herramienta lo pida.
7. **Comprobar que la preparación ha terminado:** esperar a que la herramienta indique finalización, cerrar correctamente y expulsar el pendrive de forma segura. Al abrirlo en el Explorador debe poder verse su contenido (los nombres de carpetas/archivos pueden variar según la versión).

Captura recomendada: `./imagenes/03-preparacion-usb.png`.

### 4.2 Qué operación puede borrar el pendrive y cómo evitar el disco interno

- **La preparación inicial del USB puede borrar o formatear el pendrive** (o bien conservarlo, según las opciones de la versión; **debe leerse el mensaje de la herramienta antes de aceptar**).
- Para evitar seleccionar el disco interno por error:
  - [ ] Verificar la **capacidad** de la unidad seleccionada (el pendrive, no los ~250 GB).
  - [ ] Verificar la **letra de unidad** (el disco interno es C:).
  - [ ] Si la herramienta muestra varios dispositivos, comparar con las notas de 2.3.
  - [ ] Si hay cualquier duda, **no continuar** y consultar al docente.

### 4.3 Preparación inicial frente a añadir una ISO

| Situación | Qué ocurre | Riesgo |
|---|---|---|
| **Preparación inicial** de un USB que no está preparado con YUMI | Se configura el USB como medio de arranque; puede implicar formateo | Pérdida del contenido del pendrive |
| **Añadir una ISO** a un USB **ya preparado** con YUMI | Se copia la ISO y se actualiza el menú de arranque | Normalmente no requiere borrar, pero **debe confirmarse en la versión usada** |

*Pendiente de comprobar en el taller qué ocurre exactamente en la versión 1.0.4.4.*

### 4.4 ISO de Windows

No es necesario añadir una ISO de Windows: Windows ya está instalado y se conserva.

---

## 5. Arranque desde el USB y prueba previa

### 5.1 Apagado completo de Windows

Para evitar los efectos del inicio rápido, realiza un apagado completo:

- Con el inicio rápido desactivado (3.6), `Inicio` → `Apagar` ya hace un apagado completo; **o**
- Mantén pulsada la tecla `Mayús` mientras pulsas `Apagar`; **o**
- Ejecuta en una consola: `shutdown /s /f /t 0` (**apaga inmediatamente: guarda antes tu trabajo**).

### 5.2 Acceder al menú de arranque

1. Con el pendrive conectado, enciende el equipo.
2. Pulsa repetidamente la tecla del **menú de arranque** (*boot menu*). **La tecla depende del fabricante** (suelen usarse `F12`, `F10`, `F9`, `Esc`, entre otras). *Pendiente de comprobar la tecla del equipo del taller; consultar el manual del fabricante o al docente.*
3. Si el equipo entra directamente en Windows, repite desde el apagado completo.

### 5.3 Arrancar el USB en el mismo modo que Windows

- En el menú de arranque pueden aparecer **dos entradas para el mismo pendrive** (una con prefijo «UEFI» y otra sin él).
- Elige la entrada que corresponda al **mismo modo de arranque que Windows** (3.3). Si Windows usa UEFI, elige la entrada UEFI del pendrive.
- Arrancar el instalador en un modo distinto al de Windows puede impedir que el instalador detecte Windows correctamente.

### 5.4 Seleccionar Ubuntu en YUMI y probar Ubuntu

1. En el menú de YUMI, selecciona la **ISO de Ubuntu** (los nombres de opciones dependen de la versión).
2. En el menú de Ubuntu, elige la opción de **probar Ubuntu sin instalar** (el texto exacto puede variar; suele ser «Try or Install Ubuntu» o similar, **verificar**).
3. En el asistente inicial, selecciona **probar Ubuntu** (no instalar todavía), si se ofrece esa elección.

### 5.5 Comprobaciones en el entorno de prueba

| Comprobación | Cómo | Resultado |
|---|---|---|
| Teclado | Escribir en un editor de texto; probar caracteres especiales (ñ, @, etc.) | Pendiente |
| Pantalla | Resolución y escalado correctos | Pendiente |
| Red | Conectar a la red y abrir una página | Pendiente |
| Detección del disco | Abrir el gestor de discos/archivos de Ubuntu y comprobar que se ve el disco de ~250 GB y las particiones de Windows (sin modificar nada) | Pendiente |

### 5.6 Secure Boot

> **No se recomienda desactivar Secure Boot como paso universal.** Si aparece un bloqueo relacionado con Secure Boot, o una solicitud de **registrar una clave** (*enroll MOK*), **detente, documenta el mensaje** (captura y texto) y **consulta al docente antes de modificar cualquier configuración**.

---

## 6. Instalación guiada junto a Windows

> Las pantallas y textos de Ubuntu 24.04 LTS pueden variar según la ISO/compilación del instalador. Los nombres entre comillas son **aproximados** y deben verificarse. No se debe seleccionar nada que implique borrar el disco.

### 6.1 Pasos del instalador

| Paso | Acción | Opción a seleccionar | Motivo | Resultado esperado | Captura |
|---|---|---|---|---|---|
| 1. Idioma | Elegir el idioma del instalador | Español (u otro acordado) | Que el instalador y el sistema estén en el idioma deseado | Instalador en el idioma elegido | `./imagenes/04-instalador-idioma.png` |
| 2. Teclado | Seleccionar la distribución | La del teclado físico (probar escribiendo) | Evitar errores al escribir usuario y contraseña | Caracteres correctos | `./imagenes/05-instalador-teclado.png` |
| 3. Conexión | Conectar a red cableada o Wi-Fi si se desea | Según disponibilidad | Permite actualizaciones durante la instalación | Red conectada (opcional) | `./imagenes/06-instalador-red.png` |
| 4. Opciones de instalación | Elegir el tipo de instalación y componentes adicionales | Instalación **normal/predeterminada** u opción acordada con el docente. Si se ofrece instalar software de terceros/códecs, decidir y anotar | Ajustar el software inicial | Opciones elegidas anotadas | `./imagenes/07-instalador-opciones.png` |
| 5. Tipo de instalación | Elegir cómo instalar | **«Instalar Ubuntu junto a Windows Boot Manager»** (o texto equivalente) | Conserva Windows y añade Ubuntu | Opción disponible y seleccionada | `./imagenes/08-opcion-junto-a-windows.png` |
| 6. Reparto de espacio | Ajustar el tamaño para Ubuntu según el plan de 3.9 | Usar el control de reparto ofrecido (si existe) | Dar espacio a Ubuntu sin dejar sin margen a Windows | Tamaños de Windows y Ubuntu adecuados | `./imagenes/09-reparto-espacio.png` |
| 7. Zona horaria | Seleccionar la ubicación | La correspondiente (por ejemplo, Madrid) | Hora correcta en Ubuntu | Zona horaria configurada | `./imagenes/10-zona-horaria.png` |
| 8. Usuario | Crear usuario, nombre del equipo y contraseña | Datos acordados; **no registrar la contraseña en el repositorio** | Acceder a Ubuntu | Usuario definido | `./imagenes/11-usuario.png` (ocultar datos sensibles) |
| 9. Resumen | Revisar el resumen de operaciones | — | Ver exactamente qué se modificará | Resumen coherente con el plan | `./imagenes/12-resumen-previo.png` |

### 6.2 Momento de confirmación de cambios en el disco

> ⚠️ **Las operaciones que modifican el disco se confirman en la pantalla de resumen, al pulsar el botón de instalar** (el nombre exacto del botón depende de la versión; suele ser «Instalar» o equivalente). **Antes de pulsarlo, realiza la parada de revisión.** Hasta ese momento, no deberían haberse escrito cambios en las particiones (*verificar con el docente según la versión*).

### 6.3 🛑 Parada de revisión con el docente

**No continúes hasta que el docente revise y confirme:**

- [ ] Se ha seleccionado el **disco interno correcto** (el de ~250 GB, no el pendrive).
- [ ] **Windows y sus particiones se conservan** (no aparecen marcadas para borrar ni formatear).
- [ ] El **espacio asignado a Ubuntu** es adecuado y deja margen a Windows.
- [ ] **No hay propuesta de borrado completo** del disco.
- [ ] La **partición EFI existente se conserva sin formatear**, si corresponde.
- [ ] Existe copia de seguridad verificada y la clave de recuperación (si hay cifrado) está accesible.

> **No selecciones «Borrar disco e instalar Ubuntu».**

### 6.4 Si no aparece la opción de instalar junto a Windows

1. **No continúes** y **no modifiques particiones.**
2. **Registra:** el mensaje o textos exactos que muestre el instalador, las opciones disponibles en la pantalla de tipo de instalación, captura de pantalla, y los datos de 3.8 (modo de arranque, GPT/MBR, cifrado, espacio sin asignar).
3. **Comprobaciones seguras posibles:**
   - Revisar en Windows el espacio libre, el cifrado y el inicio rápido (3.1–3.6).
   - Confirmar que el USB se arrancó en el mismo modo que Windows (5.3).
   - Cerrar el instalador y volver a probar tras un apagado completo de Windows.
   - Comprobar que se está usando la ISO correcta (24.04 LTS).
4. **Detén el procedimiento** antes de modificar particiones y **consulta al docente.**
5. **No sustituyas automáticamente el método por particionado manual.** Esa decisión corresponde al docente y a una versión posterior del manual.
6. **No cambies a ciegas** UEFI/Legacy, GPT/MBR ni el modo del controlador (RST/RAID/AHCI): estos cambios pueden impedir que Windows arranque.

---

## 7. Reinicio y validación de ambos sistemas

### 7.1 Finalizar y retirar el pendrive

1. Espera a que el instalador indique que ha terminado.
2. Cuando solicite reiniciar, **retira el pendrive en el momento en que se indique** (o justo antes de que el equipo vuelva a arrancar) y pulsa Intro si se pide.

### 7.2 Iniciar Ubuntu desde el disco interno

1. Al reiniciar debería aparecer un **menú de selección** (normalmente GRUB) con entradas para Ubuntu y Windows (el nombre puede variar, por ejemplo «Windows Boot Manager»).
2. Selecciona **Ubuntu** y comprueba que inicia sesión con el usuario creado.
3. Captura: `./imagenes/14-ubuntu-iniciado.png`.

### 7.3 Reiniciar e iniciar Windows

1. Reinicia desde Ubuntu y elige **Windows** en el menú.
2. Comprueba que inicia sesión normalmente.
3. Captura: `./imagenes/15-windows-despues-de-ubuntu.png`.

### 7.4 Comprobar que Windows conserva archivos y aplicaciones

- [ ] Los archivos de la copia de seguridad y las carpetas del usuario siguen presentes.
- [ ] Las aplicaciones importantes se abren.
- [ ] No hay mensajes de error de disco.

### 7.5 Capacidad y particiones tras la instalación

- En **Windows:** Administración de discos → anotar particiones nuevas (las particiones de Ubuntu pueden aparecer como «sin formato/desconocidas»; **no las toques ni las formatees desde Windows**).
- En **Ubuntu:** aplicación de discos o `lsblk` (comando de solo consulta) para ver las particiones.
- Captura: `./imagenes/16-particiones-finales.png`.

### 7.6 Si no aparece el menú de selección

1. Apaga completamente y vuelve a encender; observa si el menú aparece brevemente (puede estar configurado con tiempo corto o oculto: puede ser necesario mantener pulsada una tecla, según el equipo).
2. Entra al **menú de arranque del equipo** (5.2) y comprueba qué entradas hay (por ejemplo, «ubuntu» y «Windows Boot Manager»). Puede que el equipo arranque directamente uno de ellos por su prioridad.
3. **Documenta** lo observado y consulta al docente antes de cambiar nada en el firmware.

### 7.7 Que no aparezca un sistema no significa que se haya eliminado

| Situación | Significado probable | Qué hacer |
|---|---|---|
| Un sistema **no aparece en el menú** | Puede ser un problema de **entrada de arranque o prioridad**; los datos pueden seguir en el disco | Comprobar con Administración de discos/aplicación de discos que las particiones existen; consultar al docente |
| Un sistema **ha sido eliminado** | Su partición ya no existe o fue formateada | Detener todo, no escribir en el disco y consultar al docente (restaurar desde copia de seguridad, si procede) |

---

## 8. Registro de pruebas del taller

> Esta tabla **se completará en V2**. **No deben marcarse como correctas las pruebas que no se hayan realizado.** Estado inicial: «Pendiente».

| ID | Prueba | Resultado esperado | Resultado observado | Estado | Evidencia |
|---|---|---|---|---|---|
| P01 | Arranque inicial de Windows | Windows 10 inicia y funciona correctamente | | Pendiente | |
| P02 | Arranque del pendrive | El equipo inicia el pendrive y muestra el menú de YUMI | | Pendiente | |
| P03 | Detección del disco y de Windows por el instalador | El instalador/entorno de prueba ve el disco interno y las particiones de Windows | | Pendiente | |
| P04 | Disponibilidad de la instalación junto a Windows | El instalador ofrece la opción «junto a Windows Boot Manager» (o equivalente) | | Pendiente | |
| P05 | Arranque de Ubuntu sin pendrive | Ubuntu inicia desde el disco interno | | Pendiente | |
| P06 | Arranque de Windows sin pendrive | Windows inicia desde el disco interno | | Pendiente | |
| P07 | Conservación de archivos y aplicaciones de Windows | Archivos y aplicaciones siguen disponibles | | Pendiente | |
| P08 | Posibilidad de elegir ambos sistemas | Aparece un menú para elegir entre Ubuntu y Windows | | Pendiente | |

---

## 9. Incidencias y correcciones de V2

> Sin incidencias registradas todavía. Esta tabla se rellenará tras la prueba en el taller.

| ID | Paso afectado | Instrucción original de V1 | Problema observado | Corrección aplicada | Resultado de la nueva prueba | Evidencia |
|---|---|---|---|---|---|---|
| | | | | | | |

**Qué debe registrarse:**

- Pasos **ambiguos** o difíciles de seguir.
- **Nombres de opciones o botones** distintos a los indicados en V1.
- **Comprobaciones que faltaban** en V1.
- Errores de datos, comandos o rutas.

**Si una incidencia impide continuar**, debe quedar como **«Pendiente»** o **«Bloqueada»**, **sin afirmar que está resuelta** hasta que se haya repetido la prueba con éxito.

---

## 10. Evidencias

> Las imágenes **no están incluidas todavía**. La siguiente lista indica las capturas que deberán obtener los alumnos y la ruta relativa donde se guardarán. **No insertes imágenes ficticias ni enlaces a archivos inexistentes como si fueran evidencias reales.**

| Nº | Captura | Nombre de archivo y ruta | Estado |
|---|---|---|---|
| 1 | Estado inicial del disco | `./imagenes/01-estado-inicial-disco.png` | Pendiente |
| 2 | Modo de arranque y estilo de partición | `./imagenes/02-modo-arranque-y-particion.png` | Pendiente |
| 3 | Preparación del USB | `./imagenes/03-preparacion-usb.png` | Pendiente |
| 4 | Opción de instalación junto a Windows | `./imagenes/08-opcion-junto-a-windows.png` | Pendiente |
| 5 | Reparto de espacio y resumen previo a la instalación | `./imagenes/09-reparto-espacio.png` y `./imagenes/12-resumen-previo.png` | Pendiente |
| 6 | Menú de arranque, si aparece | `./imagenes/13-menu-arranque.png` | Pendiente |
| 7 | Ubuntu iniciado desde el disco | `./imagenes/14-ubuntu-iniciado.png` | Pendiente |
| 8 | Windows iniciado después de instalar Ubuntu | `./imagenes/15-windows-despues-de-ubuntu.png` | Pendiente |
| 9 | Estado final de las particiones | `./imagenes/16-particiones-finales.png` | Pendiente |

> 🔒 **Antes de guardar o subir una captura, oculta datos personales y secretos** (contraseñas, claves de recuperación, nombres de usuario reales, números de serie, cuentas de correo, etc.).

---

## 11. Historial de versiones

| Versión | Fecha | Autoría | Cambios | Estado de validación |
|---|---|---|---|---|
| V1_Contenido_generado_por_IA | 17/12/2026 | Claude (Sonnet 5.5 Medio), para el Equipo 2 (Isaac, Renan y Liner) | Contenido inicial generado por IA | **No probado** |
| V2 | Pendiente | Pendiente | Pendiente de completar tras la prueba del taller | Pendiente |

**Reglas de versionado:**

- El alumnado **conservará V1 sin sobrescribirla**.
- **V2 partirá de una copia de V1** e incorporará las correcciones.
- Los **commits de Git** permitirán seguir las modificaciones del documento.
- **Hacer un commit o volver a una versión del documento no revierte las modificaciones realizadas en el disco del ordenador.** Git solo controla el archivo Markdown; los cambios en particiones y sistemas instalados no se deshacen con Git.

---

## 12. Conclusiones para presentar a los compañeros

> Apartado **a completar después del taller**. No redactar conclusiones como si la práctica ya se hubiera realizado.

| Pregunta | Respuesta (pendiente) |
|---|---|
| ¿Se pudo seguir el manual inicial? | |
| ¿Qué instrucciones eran correctas? | |
| ¿Qué errores, omisiones o ambigüedades aparecieron? | |
| ¿Qué cambios se introdujeron en V2? | |
| ¿Arrancan los dos sistemas y se conserva Windows? | |
| ¿Qué queda pendiente? | |
| ¿Recomendaríais este manual a otro equipo? ¿Por qué? | |

---

## 13. Fuentes consultadas

> **Declaración:** en la generación de esta V1 **no se ha accedido a Internet ni se ha consultado documentación en línea**. Por ello **no se incluyen enlaces concretos** ni se afirma que se haya verificado ninguna fuente. El contenido se basa en conocimiento general del modelo, que **puede estar desactualizado o diferir de la versión real** de los programas. Los alumnos deben localizar y verificar las fuentes oficiales indicadas y completar esta tabla en V2.

| Apartado | Tema | Fuente oficial a consultar | URL verificada | Estado |
|---|---|---|---|---|
| 2 | Requisitos del sistema de Ubuntu 24.04 LTS | Documentación oficial de Ubuntu (ubuntu.com) | Pendiente | Pendiente de verificar |
| 3 | Administración de discos, BitLocker, inicio rápido, `msinfo32` | Documentación oficial de Microsoft (support.microsoft.com / learn.microsoft.com) | Pendiente | Pendiente de verificar |
| 4 | Descarga y uso de YUMI exFAT 1.0.4.4 | Sitio oficial de YUMI (Pendrive Linux) | Pendiente | Pendiente de verificar |
| 4 | Descarga de ISO y verificación SHA256 | Sitio oficial de Ubuntu | Pendiente | Pendiente de verificar |
| 5 | Menú de arranque y Secure Boot | Manual del fabricante del equipo; documentación de Ubuntu y Microsoft | Pendiente | Pendiente de verificar |
| 6 | Instalador de Ubuntu 24.04 LTS (instalar junto a Windows) | Documentación oficial de Ubuntu | Pendiente | Pendiente de verificar |
| 7 | Menú de arranque (GRUB) y comprobación de particiones | Documentación oficial de Ubuntu | Pendiente | Pendiente de verificar |

###Nos faltan los links para descargar los programas de software