# Windows Update atascado en "Trabajando en actualizaciones"

Lo que me pasó con mi propia PC con Windows 11 Pro 25H2 entre noviembre y diciembre de 2026: Windows Update encontraba las actualizaciones pero nunca las descargaba. Arreglar los servicios ayudó a medias. La causa de fondo era una política que había dejado un programa de "debloat" que usé tiempo atrás.

## 1. Síntoma

- Configuración → Windows Update se quedaba en **"Trabajando en actualizaciones…"** sin porcentaje.
- Todas las actualizaciones decían **"Descarga pendiente"**.
- El botón **"Descargar e instalar todo"** estaba desactivado.
- Semanas después, el ícono de Windows Update en la barra de tareas se puso rojo.

## 2. Flujo de diagnóstico

```mermaid
graph TD
    A[Se queda en Trabajando en actualizaciones] --> B{¿BITS y DoSvc corriendo?}
    B -->|No| C[Reiniciar servicios y caché + DISM/SFC]
    C --> D{¿Descarga sola?}
    B -->|Sí| D
    D -->|No| E{¿Hay políticas en WindowsUpdate\AU?}
    E -->|NoAutoUpdate=1| F[Quitar la política o instalar a mano]
    E -->|No| G[Revisar errores en el historial y el registro de eventos]
    F --> H{¿Configuración sigue mostrando la lista vieja?}
    H -->|Sí| I[Limpiar UpdateStore como SYSTEM]
```

## 3. Comandos de inspección

Todos son de solo lectura y no necesitan permisos de administrador.

```powershell
# Servicios que intervienen en la descarga
Get-Service wuauserv, bits, UsoSvc, DoSvc, TrustedInstaller | Select Name, Status, StartType

# Qué hay pendiente y si ya se descargó
$s = New-Object -ComObject Microsoft.Update.Session
$s.CreateUpdateSearcher().Search("IsInstalled=0 and IsHidden=0").Updates |
  % { "{0} | descargada={1}" -f $_.Title, $_.IsDownloaded }

# Historial con código de resultado (2 = correcto)
$s.CreateUpdateSearcher().QueryHistory(0, 20) | Select Date, ResultCode, Title

# Eventos del cliente de Windows Update
Get-WinEvent -LogName 'Microsoft-Windows-WindowsUpdateClient/Operational' -MaxEvents 15 |
  Select TimeCreated, Id, Message

# Políticas: aquí estaba la causa
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue
```

Lo que mostraban en mi caso:

| Comprobación | Resultado |
|---|---|
| `bits` y `DoSvc` | Detenidos; solo `MoUsoCoreWorker` estaba activo |
| Actualizaciones pendientes | 9, todas con `descargada=False` |
| Historial y eventos | Sin errores; solo búsquedas que encontraban actualizaciones |
| Espacio en disco y reinicio pendiente | Sin problemas |
| `WindowsUpdate\AU` | `NoAutoUpdate = 1`, `AUOptions = 2` |

!!! note "El tamaño que reporta la API no es lo que se descarga"
    La acumulativa de octubre (KB5127648) aparecía con `MaxDownloadSize` de unos 92 GB. Ese valor es el máximo de todas las variantes del paquete. La descarga real fue mucho menor.

## 4. Primer intento: servicios, caché, DISM y SFC

En una terminal de administrador:

```powershell
net stop wuauserv; net stop bits; net stop cryptsvc
Rename-Item C:\Windows\SoftwareDistribution SoftwareDistribution.old
net start cryptsvc; net start bits; net start wuauserv

DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

SFC encontró archivos dañados y los reparó, pero después de reiniciar las actualizaciones seguían en "Descarga pendiente". Ese no era el problema de fondo.

!!! tip "Si el `Rename-Item` falla"
    "No se puede crear un archivo que ya existe" significa que `SoftwareDistribution.old` ya está de un intento anterior. El resto de la línea se ejecuta igual. Cuando todo funcione, esa carpeta se puede borrar.

## 5. Causa real: la política del debloat

| Valor | Significado |
|---|---|
| `NoAutoUpdate = 1` | Actualizaciones automáticas desactivadas |
| `AUOptions = 2` | Solo avisar; no descargar ni instalar |

La PC no estaba en un dominio ni inscrita en un MDM, así que la política era local. La había puesto un programa de optimización que ya no recordaba. Con ella, Windows Update busca pero nunca inicia la descarga, y la pantalla de Configuración se queda esperando.

Hay dos salidas.

=== "Quitar la política"

    Windows vuelve a descargar e instalar solo:

    ```powershell
    Remove-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -Name NoAutoUpdate, AUOptions -ErrorAction SilentlyContinue
    gpupdate /force
    Restart-Service UsoSvc -Force
    UsoClient StartScan
    ```

    `NoAutoRebootWithLoggedOnUsers` se puede dejar: solo evita reinicios automáticos mientras hay una sesión abierta.

=== "Mantenerla e instalar a mano"

    Fue lo que elegí, porque el equipo me funciona bien con el debloat. Una vez al mes, unos días después del segundo martes (cuando Microsoft publica los parches de seguridad), ejecuto esto como administrador:

    ```powershell
    $s = New-Object -ComObject Microsoft.Update.Session
    $u = New-Object -ComObject Microsoft.Update.UpdateColl
    $s.CreateUpdateSearcher().Search("IsInstalled=0 and IsHidden=0 and Type='Software' and AutoSelectOnWebSites=1").Updates |
      ? { -not ($_.Categories | ? CategoryID -eq '3689bdc8-b205-4af4-8d4a-a63924c5e9d5') } |
      % { [void]$u.Add($_) }

    if ($u.Count -eq 0) { "Nada importante pendiente" } else {
      $u | % { "{0,6:N0} MB  {1}" -f ($_.MaxDownloadSize / 1MB), $_.Title }
      Start-Service DoSvc
      $d = $s.CreateUpdateDownloader(); $d.Updates = $u
      "Descarga: $($d.Download().ResultCode) (2=OK)"
      $i = $s.CreateUpdateInstaller(); $i.Updates = $u
      $r = $i.Install()
      "Instalación: $($r.ResultCode) (2=OK)  Reiniciar: $($r.RebootRequired)"
    }
    ```

    Los filtros:

    - `Type='Software'` deja fuera los drivers.
    - `AutoSelectOnWebSites=1` toma solo lo que Microsoft marca como importante: acumulativa de seguridad, .NET, la herramienta antimalware y Defender.
    - La categoría `3689bdc8-…` es **Upgrades**. Excluirla evita instalar una versión nueva de Windows sin querer.

!!! warning "La primera versión del filtro no excluía las versiones nuevas"
    En diciembre apareció "Windows 11, version 26H2" entre las importantes. Sin el filtro de categoría, el script la habría instalado, y una versión nueva puede deshacer parte del debloat. Si se quiere sacar de la lista, se puede ocultar:

    ```powershell
    $q = (New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher()
    $q.Search("IsInstalled=0 and IsHidden=0").Updates |
      ? { $_.Categories | ? CategoryID -eq '3689bdc8-b205-4af4-8d4a-a63924c5e9d5' } |
      % { $_.IsHidden = $true; "Oculta: $($_.Title)" }
    ```

    Con `$_.IsHidden = $false` vuelve a mostrarse.

## 6. Configuración seguía mostrando la lista vieja

Aunque todo estaba instalado, Configuración seguía en "Actualizaciones en curso" con la lista de un mes antes y "Última comprobación: 6/11/2026". Con la política activa, la app no hace sus propias búsquedas, así que nunca se entera de lo que se instala por la API.

Ese estado está en `C:\ProgramData\USOPrivate\UpdateStore\` (`store.db` y `store.bak`). Esa carpeta solo la puede modificar `SYSTEM`, así que `Remove-Item` falla con "Acceso denegado" incluso como administrador. En vez de cambiar los permisos, lo hice con una tarea temporal que corre como `SYSTEM`:

```powershell
schtasks /create /tn LimpiarUSO /ru SYSTEM /sc once /st 00:00 /f /tr "powershell -NoProfile -Command Stop-Service UsoSvc -Force; Get-Process MoUso* -EA 0 | Stop-Process -Force; Remove-Item C:\ProgramData\USOPrivate\UpdateStore\* -Force; Start-Service UsoSvc"
schtasks /run /tn LimpiarUSO
Start-Sleep 15
schtasks /delete /tn LimpiarUSO /f
```

La advertencia "/ST es anterior a la hora actual" no importa: `/run` la ejecuta igual. Después, `store.bak` ya no estaba y `store.db` se había vuelto a crear vacío. Al abrir Configuración otra vez, la lista vieja desapareció.

!!! info "Es solo visual"
    Esa pantalla congelada no afecta la instalación. Si no molesta, se puede ignorar: lo que cuenta es la compilación instalada y lo que devuelve la API.

## 7. Verificación

```powershell
# Compilación instalada
$v = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
"$($v.CurrentBuild).$($v.UBR) ($($v.DisplayVersion))"

# ¿Reinicio pendiente?
Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'

# Últimos parches instalados
Get-HotFix | Sort InstalledOn -Descending | Select -First 3 HotFixID, InstalledOn
```

En mi caso la compilación pasó de 26200.9278 a 26200.9711 (octubre, KB5127648) y luego a 26200.9974 (noviembre, KB5132061), sin reinicio pendiente. `winver` muestra lo mismo sin abrir una terminal.
