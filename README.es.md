# Torbyn: versiones publicadas

**La capa de confianza para tu espacio de trabajo de IA.**

![Última versión](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=versi%C3%B3n)

[English](README.md) · [Web](https://torbyn.com) · [Pide acceso anticipado](https://torbyn.com/acceso-anticipado) · [Registro de cambios](CHANGELOG.es.md)

## Qué es y para quién

Torbyn es una app de escritorio para Windows que abre tus agentes de código
en terminales reales, en una sola ventana y con el mismo contexto de
proyecto. Es para quien trabaja con varios agentes a la vez y ya usa esas
herramientas con su propia cuenta. Este repositorio solo publica los
instaladores y las actualizaciones de Torbyn; no contiene su código fuente.
La presentación completa está en
[`diegoai-dev/torbyn-app`](https://github.com/diegoai-dev/torbyn-app/blob/main/README.es.md).

## Qué hace

- **El contexto, una sola vez:** lo escribes tú y Torbyn lo entrega en el
  archivo de reglas de cada herramienta (Claude Code, Codex, Gemini CLI,
  OpenCode y Droid).
- **Una carpeta por agente:** la del proyecto, un worktree propio, una
  carpeta nueva o una existente.
- **Rutas reservadas y contrato de trabajo:** **en Claude Code se hacen
  cumplir** (las ediciones sobre la ruta de otro agente se bloquean); **en las
  demás herramientas son una instrucción**, y Torbyn te avisa si un agente se
  sale. Lo que un agente cambia con comandos de terminal (Bash) no se impide.
- **Los cambios de cada agente**, archivo por archivo, y la cuota de Claude
  Code.

Torbyn no incluye IA: cada herramienta usa tu propia cuenta.

## Instalación

**Requisitos:** Windows 11 de 64 bits (Windows 10 aún sin comprobar); las
herramientas que quieras usar, instaladas y con tu cuenta; y Git para
Windows, para los worktrees y para que las rutas reservadas se cumplan en
Claude Code.

1. **Pide acceso anticipado** en <https://torbyn.com/acceso-anticipado>. La
   descarga no es pública: te enviamos el instalador,
   `Torbyn-Setup-X.Y.Z.exe`, junto con su `SHA256SUMS.txt`.
2. **Comprueba su SHA-256** antes de abrirlo. En PowerShell, desde la carpeta
   donde lo guardaste:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   El resultado tiene que coincidir con la línea de ese archivo en el
   `SHA256SUMS.txt` que recibiste con el instalador. Si no coincide, no lo
   abras y escríbenos.
3. **Ábrelo.** El instalador todavía no lleva firma de código, así que
   Windows SmartScreen puede mostrar «Windows protegió su PC». Si el SHA-256
   coincide, pulsa «Más información» y después «Ejecutar de todas formas».
4. **La instalación es de un clic** y solo para tu usuario. Al terminar se
   abre Torbyn: entra o crea tu cuenta con tu correo y una contraseña.

## Actualizaciones

Torbyn se actualiza solo desde este repositorio. Antes de instalar una
actualización, comprueba su integridad y su firma; si alguna de las dos
falla, no la instala.

Qué cambia en cada versión: [registro de cambios](CHANGELOG.es.md).

## Acceso anticipado y contacto

Torbyn está incorporando a sus primeros usuarios. Pide acceso anticipado en
<https://torbyn.com/acceso-anticipado> y te enviamos el instalador.

Contacto: <hello@torbyn.com> · <https://torbyn.com>

## Seguridad

Si encuentras una vulnerabilidad, no la publiques en un issue: sigue
[SECURITY.md](SECURITY.md).

## Marcas y avisos legales

Torbyn y los archivos de este repositorio: todos los derechos reservados.

Claude Code, Codex, Gemini CLI, OpenCode y Droid son marcas de sus
respectivos propietarios. Torbyn es un producto independiente: no está
afiliado, respaldado ni patrocinado por ellos. Los nombres se usan solo para
identificar las herramientas con las que funciona.
