# AgendaTurnos
Portal web estático de disponibilidad de horas médicas, desarrollado para la asignatura de DevOps.

## 📋 Descripción
Este proyecto consiste en un sitio web estático que muestra las especialidades médicas disponibles, sus horarios y una ruta de verificación para comprobar que el servicio se encuentra en funcionamiento.

## 🛠️ Tecnologías utilizadas
- Nginx como servidor web
- Docker y Docker Compose para el despliegue local
- GitHub Actions para el pipeline de CI/CD

## 🚀 Ejecución local
1. Clonar el repositorio
2. Abrir la terminal dentro de la carpeta del proyecto
3. Levantar el servicio:
```bash
docker compose up -d

# Para acceder al servicio
Abre en tu navegador:
http://localhost:8080

# Para verificar el estado del servicio
http://localhost:8080/verificacion.html

# Para detener el servicio
docker compose down
