# Automatización operativa en Python y Bash

Notas sobre [`ops-automation`](https://github.com/ygallardops/ops-automation), mi laboratorio de tareas de mantenimiento: limpiar snapshots viejos de EC2 y verificar que una lista de servicios HTTP responda. Lo interesante es cómo un script que puede borrar recursos se protege de sí mismo, y cómo se prueba sin tocar AWS.

## 1. Estructura

```text
config/rules.yaml        # Retención, regiones, cuentas permitidas y URL a verificar
scripts/
├── aws-clean.sh         # Wrapper de Bash: valida el entorno y llama a Python
├── run_aws_cleanup.py   # Punto de entrada: carga la config y ejecuta
├── monitor.sh
└── check_services.py
src/ops_core/
├── aws/snapshots.py     # Limpieza de snapshots
├── health/checker.py    # Verificaciones HTTP
└── common/              # Configuración YAML y logging
tests/                   # pytest con mocks: ningún test llama a AWS ni a la red
```

La lógica vive en un paquete (`ops_core`). Los scripts solo cargan la configuración, llaman a una función y convierten su resultado en un código de salida. Así la lógica se puede probar sin pasar por Bash.

## 2. Un script que borra, con tres frenos

```yaml
aws:
  snapshots:
    retention_days: 30
    dry_run: true
    regions: [us-east-1]
    allowed_account_ids: ["123456789012"]
```

1. **`dry_run: true` por defecto.** Solo lista lo que borraría. Para borrar hay que cambiarlo a propósito.
2. **Cuenta permitida.** Antes de nada, pregunta a STS en qué cuenta está y se detiene si no es una de la lista:

    ```python
    def verify_account(allowed_ids: list):
        if not allowed_ids:
            raise PermissionError("SAFETY STOP: No allowed_account_ids defined ...")

        current_account = boto3.client("sts").get_caller_identity()["Account"]
        if current_account not in allowed_ids:
            raise PermissionError(f"SAFETY STOP: ({current_account}) is NOT in ...")
    ```

    Protege del error más común con credenciales de AWS: ejecutar en la cuenta equivocada porque el perfil activo no es el que uno cree.

3. **Solo snapshots propios.** `describe_snapshots(OwnerIds=["self"])` deja fuera los snapshots públicos o compartidos por otras cuentas.

El corte por antigüedad usa fechas con zona horaria, porque `StartTime` viene de AWS en UTC:

```python
cutoff_date = datetime.now(timezone.utc) - timedelta(days=retention_days)
```

Si un snapshot está en uso (por ejemplo, porque lo respalda una AMI registrada), AWS responde `InvalidSnapshot.InUse`. El script lo registra como advertencia y sigue con los demás.

## 3. Verificación de salud HTTP

`check_endpoint` hace un `GET` con tiempo límite, mide la latencia y separa los casos: `200` es `[UP]`, otro código es `[UNSTABLE]`, y un timeout o una conexión rechazada es `[DOWN]`.

```text
2026-12-07 23:15:41 | INFO     | ops_core.health.checker | Health Checks Completed. Success Rate: 2/3
```

El formato de log es el mismo en todo el paquete (fecha, nivel, módulo y mensaje), porque todo pasa por un único `get_logger`.

## 4. Probar sin tocar AWS

Los tests reemplazan `boto3.client` con un mock y le dictan las respuestas:

```python
@patch("ops_core.aws.snapshots.verify_account")
@patch("ops_core.aws.snapshots.boto3.client")
def test_cleanup_deletes_old_snapshots(self, mock_verify, mock_boto_client):
    mock_ec2 = MagicMock()
    mock_boto_client.return_value = mock_ec2
    now = datetime.now(timezone.utc)
    mock_ec2.describe_snapshots.return_value = {
        "Snapshots": [
            {"SnapshotId": "snap-old", "StartTime": now - timedelta(days=20)},
            {"SnapshotId": "snap-new", "StartTime": now - timedelta(days=2)},
        ]
    }

    cleanup_snapshots(self.mock_config)  # retención: 10 días

    mock_ec2.delete_snapshot.assert_called_once_with(SnapshotId="snap-old")
```

Con eso se comprueba lo importante: que borra solo lo viejo, que `dry_run` no borra nada y que una lista de cuentas vacía detiene la ejecución antes de llamar a AWS. El CI ejecuta black, flake8 y pytest en cada push.

## 5. Lo que encontró la revisión

Al releer el repo para esta nota, los tests y el lint pasaban, pero había fallos que solo aparecían al ejecutar:

!!! failure "El monitor terminaba en 0 con servicios caídos"
    `run_checks` registraba `[DOWN]` pero no devolvía nada, y el script siempre salía con código 0. En cron o en un pipeline, una caída pasaba desapercibida. Ahora `run_checks` devuelve `True` solo si todo respondió, y el script sale con 1 si no.

!!! failure "`set -e` se comía el mensaje de error"
    El wrapper capturaba el código de salida en la línea siguiente a la sub-shell, pero con `set -e` el script ya había terminado ahí. El código de salida llegaba bien, pero el mensaje de error nunca se imprimía:

    ```bash
    EXIT_CODE=0
    ( ... python "$PYTHON_SCRIPT" ) || EXIT_CODE=$?
    ```

    Con `|| EXIT_CODE=$?`, `set -e` ya no corta el script, y el código queda guardado.

!!! warning "La configuración dependía de la carpeta actual"
    Los scripts buscaban `config/rules.yaml` a partir de la carpeta actual, así que solo funcionaban desde la raíz del repo. Ahora la ruta se calcula a partir de la ubicación del propio script.

!!! warning "Sin cuentas permitidas, la verificación se saltaba"
    Con `allowed_account_ids` vacío, el script avisaba y seguía. En algo que borra recursos, lo prudente es lo contrario: ahora se detiene.

También quité dos paquetes del SDK de Azure que se instalaban sin que ningún archivo los usara, y agregué tests para la verificación de cuenta y el monitor HTTP: pasaron de 4 a 13.
