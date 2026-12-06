# Registro de cambios

Los cambios de Torbyn que se ven o se usan, de la versión más nueva a la más antigua. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones, [Semantic Versioning](https://semver.org/lang/es/).

## [0.1.10] - 2026-12-06

### Añadido
- Crear una cuenta pide aceptar los Términos y la Política de privacidad con dos casillas.
- Cuando cambian los documentos legales, Torbyn pide aceptar la versión nueva o cerrar sesión. Si la cuenta aún no ha aceptado la versión vigente, lo pide al entrar con conexión.
- Enlaces a Términos, Privacidad y Cookies en la pantalla de acceso.

### Cambiado
- El plan aparece como «Acceso anticipado»: todavía no se cobra.
- La pantalla de bienvenida estrena lema.
- La 0.1.9 ya no puede crear cuentas: para crear una, usa la 0.1.10. Entrar con una cuenta que ya tienes funciona igual.
- Mejoras de seguridad.

## [0.1.9] - 2026-11-16

### Cambiado
- La pantalla de acceso, rediseñada: una bienvenida con «Iniciar sesión» y «Crear cuenta», y una tarjeta con la marca a un lado y el formulario al otro.
- La frase de Torbyn aparece en la tarjeta de acceso y en «Acerca de».
- El instalador es de un clic, sin pasos, con la marca de Torbyn y en el idioma de Windows (español o inglés).

### Corregido
- Una terminal abierta en una celda estrecha ya no se queda con un tamaño equivocado.

## [0.1.8] - 2026-11-06

### Añadido
- La ventana habla español e inglés. El idioma se elige en Ajustes (automático según Windows, español o inglés) y cambia al momento, sin cerrar las terminales.
- Contrato de trabajo por proyecto: rutas reservadas a un agente, rutas de solo lectura y, si se quiere, las únicas rutas en las que un agente puede escribir. En Claude Code se hace cumplir; en las demás herramientas se entrega como instrucción. Cada terminal muestra el estado del contrato.

### Cambiado
- Primera versión conectada al servicio en línea de Torbyn. Al llegar desde la 0.1.7 hay que volver a iniciar sesión.

### Corregido
- Torbyn reconoce un worktree roto también con git 2.56.

## [0.1.7] - 2026-10-21

### Añadido
- Panel de Ajustes, con búsqueda: avisos, cuenta y «Acerca de».
- Página «Terminal» en Ajustes: tamaño y tipo de letra, historial y cursor de las terminales.
- «Otro modelo…»: en Claude Code se puede escribir el nombre de cualquier modelo.
- Cada agente elige dónde trabaja: la carpeta del proyecto, un worktree propio, una carpeta nueva o una existente.
- «No volver a mostrar» en la nota de confianza.

### Cambiado
- En Claude Code, las rutas reservadas se cumplen en vivo: una ruta asignada después se respeta en la siguiente edición, sin reiniciar.
- Los textos de «Rutas reservadas» dicen exactamente qué cubren y qué no.
- «Abriendo…» se mantiene hasta que la terminal muestra algo, y si tarda pasa a «Sigue abriendo… tu equipo está lento».
- Las terminales se abren de una en una, sin congelar la ventana.

### Corregido
- La ventana aparece al arrancar aunque el sistema tarde en avisar de que está lista.
- En la barra lateral, el nombre de un proyecto lo abre y la flecha lo pliega.

## [0.1.6] - 2026-10-11

### Cambiado
- Torbyn lleva su propio icono y nombre en el ejecutable, el instalador, los accesos directos y la ventana.
- Lanzar agentes es más rápido: Torbyn consulta git una sola vez por carpeta.
- Una carpeta en la que git no puede trabajar ya no se trata como una carpeta sin git, y Torbyn avisa si uno de sus archivos queda sin excluir en un repositorio.

## [0.1.5] - 2026-10-09

### Añadido
- La sesión sobrevive a cerrar Torbyn y a las actualizaciones. Sin conexión se entra con la sesión guardada y se avisa.

## [0.1.4] - 2026-10-08

Sin cambios visibles para quien usa Torbyn.

## [0.1.3] - 2026-10-08

### Añadido
- «Reiniciar para actualizar»: cuando una versión nueva solo cambia el código, Torbyn se actualiza en unos segundos. Si no, se instala completa.

## [0.1.2] - 2026-10-04

Sin cambios visibles para quien usa Torbyn: se publicó para probar la actualización automática.

## [0.1.1] - 2026-10-04

Primera versión publicada.

### Añadido
- Inicio de sesión y registro con correo y contraseña.
- Sección Code: una grilla de terminales que llena la ventana, y un lanzador para abrir varios agentes a la vez (Claude Code, Codex, Gemini CLI, OpenCode, Droid o una terminal).
- Proyectos con carpeta; cada agente puede trabajar en su propio worktree de git.
- El contexto se escribe una vez y se entrega a cada herramienta con un archivo de reglas comprobado.
- Rutas reservadas por agente. En Claude Code se bloquean las ediciones sobre ellas; en las demás herramientas son una instrucción.
- La cuota de uso de Claude Code en la barra lateral, y un aviso del sistema cuando un agente termina.
- Actualización automática desde el repositorio de releases, con firma comprobada.
