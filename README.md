# PROYECTO1-G3
Primer trabajo de proyecto del Grupo 3 (David, Koldo y Dani)

## 🗄️ Base de Datos: `marketplace`

Este proyecto utiliza una base de datos MySQL llamada `marketplace`. El script de creación de la base de datos se encuentra en:


### 📦 ¿Qué contiene?

- Estructura de tablas: `usuarios_registrados`, `anuncios`, `favoritos`, `conversaciones`, `mensajes`
- Claves primarias y foráneas
- Índices recomendados
- Configuración de codificación y zona horaria

### 🚀 Cómo importar la base de datos

#### Opción 1: Usando HeidiSQL (recomendado en Laragon)

1. Abre HeidiSQL y conéctate al servidor MySQL (`127.0.0.1`).
2. Crea una base de datos llamada `marketplace` o deja que el script la cree.
3. Haz clic derecho sobre la base de datos → **"Importar archivo SQL"**.
4. Selecciona el archivo `schema.sql` y ejecuta.

#### Opción 2: Usando terminal de Laragon

```bash
mysql -u root -p < ruta/al/archivo/schema.sql
```

## Links de Interes / Herramientas utilizadas:

### MERMAID
https://www.mermaidchart.com/app/projects/5aedd69a-4986-4523-95a8-e3f5066d01ba/diagrams/8b2966d2-0c0b-4161-a50c-78bd65cfb651/version/v0.1/edit

### CLICKUP
https://app.clickup.com/90151739314/v/b/2kyqcqxj-115
