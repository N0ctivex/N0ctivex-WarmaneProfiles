# N0ctivex-WarmaneProfiles

[English](#english) · [Español](#español) · [WarmanePerfiles.rar](./WarmanePerfiles.rar)

## English

WarmanePerfiles is a Windows launcher for World of Warcraft on Warmane. Choose a saved profile, open the game and fill in each login field with a shortcut. You confirm the login yourself. The interface is in Spanish.

### First launch

1. On Windows with .NET Framework 4.x, download and extract the entire [RAR archive](./WarmanePerfiles.rar).
2. Open the extracted folder and run **Iniciar.cmd**. It starts the included **WarmanePerfiles.exe**. If the executable is missing, the script tries to build it from the included C# files using the .NET Framework compiler.
3. Under **Acceso y perfiles**, select **+ Nuevo perfil**, enter a unique profile name, account name and password, then click **Guardar y abrir WoW**.
4. When prompted, select your Warmane client's **Wow.exe**. To change the path later, use **Panel general → Elegir Wow.exe**.

### Sign in

Keep the launcher open and the game window active. You have three minutes after launch.

| Action | Key |
| --- | --- |
| Click the empty account field | **F8** |
| Click the empty password field | **F9** |
| Confirm the login in WoW | **Enter** |

The launcher checks the game window but cannot tell which field is selected. **Check the password field before pressing F9** to avoid displaying your password. Autofill stops after F9, when the game closes or when time runs out. For the next session, select a saved profile and click **Abrir WoW**.

### Local data

Profiles and the game path are stored in `%LOCALAPPDATA%\WarmanePerfiles\perfiles.xml`. Profile and account names are readable. Windows DPAPI protects passwords for the current Windows user. Keep this file private. When editing a profile, leave the password blank to keep the existing one.

## Español

WarmanePerfiles es una aplicación para Windows que permite abrir World of Warcraft en Warmane con distintos perfiles. Eliges un perfil, completas cada campo con un atajo y confirmas el inicio de sesión desde el juego.

### Primer inicio

1. En Windows con .NET Framework 4.x, descarga y extrae todo el [archivo RAR](./WarmanePerfiles.rar).
2. Abre la carpeta extraída y ejecuta **Iniciar.cmd**. El script abre **WarmanePerfiles.exe**. Si falta el ejecutable, intenta compilarlo a partir de los archivos C# incluidos con el compilador de .NET Framework.
3. En **Acceso y perfiles**, selecciona **+ Nuevo perfil**, escribe un nombre único para el perfil, tu cuenta y tu contraseña. Pulsa **Guardar y abrir WoW**.
4. Cuando se solicite, selecciona el archivo **Wow.exe** de tu cliente de Warmane. Para cambiar la ruta más adelante, usa **Panel general → Elegir Wow.exe**.

### Iniciar sesión

Mantén la aplicación abierta y la ventana del juego activa. Tienes tres minutos desde que se abre el juego.

| Acción | Tecla |
| --- | --- |
| Haz clic en el campo de cuenta vacío | **F8** |
| Haz clic en el campo de contraseña vacío | **F9** |
| Confirma el acceso en WoW | **Entrar** |

La aplicación comprueba la ventana del juego, pero no identifica el campo seleccionado. **Verifica que el cursor esté en el campo de contraseña antes de pulsar F9** para evitar que quede visible. El autocompletado termina al usar F9, cerrar el juego o agotarse el tiempo. Para volver a entrar, selecciona un perfil guardado y pulsa **Abrir WoW**.

### Datos locales

Los perfiles y la ruta del juego se guardan en `%LOCALAPPDATA%\WarmanePerfiles\perfiles.xml`. Los nombres de perfil y de cuenta quedan visibles. Windows protege las contraseñas con DPAPI para el usuario actual. Mantén este archivo en privado. Al editar un perfil, deja la contraseña en blanco para conservar la anterior.
