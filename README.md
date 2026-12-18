# AgendaTurnos

Portal estático de información de horas médicas, creado para la evaluación DevOps de la semana 8. Los horarios son simulados y el formulario no envía datos. Se usa Nginx en Docker sin API ni base de datos.

## Ejecución local

Con Docker Desktop iniciado, abrir la terminal en esta carpeta:

```powershell
docker compose config
docker compose up -d --build
docker compose ps
```

Abrir http://localhost:8080 y http://localhost:8080/verificacion.html.

## Monitoreo y pruebas

En PowerShell, medir primero el servicio recién iniciado (sin abrir el navegador para esta medición).

```powershell
docker stats --no-stream agendaturnos
1..20 | ForEach-Object { (Invoke-WebRequest -Uri 'http://localhost:8080/verificacion.html' -UseBasicParsing).StatusCode }
docker stats --no-stream agendaturnos
Start-Sleep -Seconds 30
docker stats --no-stream agendaturnos
curl.exe -i http://localhost:8080/
curl.exe -i http://localhost:8080/verificacion.html
curl.exe -i http://localhost:8080/no-existe.html
docker logs --tail 60 agendaturnos
docker compose down
```

Guardar las tres mediciones y los resultados de las solicitudes. El 404 de la ruta inexistente es intencional. El healthcheck consulta periódicamente la ruta de verificación, por lo que también aparecerá en los registros durante el reposo.

## GitHub Actions

El archivo .github/workflows/ci-cd.yml construye la imagen, la conserva como artefacto y valida el contenido y las rutas. Un push a main permite el despliegue simulado si las pruebas pasan. En un pull request se ejecutan build y test, pero no deploy. Los contenedores se eliminan al finalizar el trabajo en el runner.

No se deben subir credenciales, archivos .env ni datos personales. El servicio está limitado a localhost y no se publica en internet.

## Resultados del monitoreo local

El servicio respondió correctamente durante las pruebas realizadas.
Se generaron 20 solicitudes HTTP y se evaluó el consumo de CPU y
memoria en tres condiciones diferentes.