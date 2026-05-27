<div align="center">

# IBERMON

**Videojuego RPG 2D · API REST · Portal Web**

Un RPG 2D de captura y combate de criaturas ambientado en municipios de la Comunidad de Madrid.  
Trabajo de Fin de Grado — Ciclo Superior DAM · IES Luis Vives · 2025-26.

[![Unity](https://img.shields.io/badge/Unity-6.3_LTS-black?style=for-the-badge&logo=unity)](https://github.com/Daaviidzz/Ibermon)
[![Python](https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge&logo=fastapi)](https://github.com/SERGICBG17/ApiIbermon)
[![MongoDB](https://img.shields.io/badge/MongoDB-NoSQL-47A248?style=for-the-badge&logo=mongodb)](https://github.com/SERGICBG17/ApiIbermon)
[![Docker](https://img.shields.io/badge/Docker-Desplegado-2496ED?style=for-the-badge&logo=docker)](http://vms.iesluisvives.org:25013)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=for-the-badge&logo=javascript)](https://github.com/Daaviidzz/ParteFrontTFG)

</div>

---

<img width="1536" height="1024" alt="Portada_Menu_Torrente" src="https://github.com/user-attachments/assets/44c201df-be85-444f-b1da-32c56a5afc6a" />

## Descripción general

**Ibermon** es un videojuego RPG 2D de captura y combate de criaturas ambientado en localidades reales de la Comunidad de Madrid: Fuenlabrada, Leganés y Getafe. La estética pixel art rinde homenaje a las entregas clásicas de Pokémon en Game Boy Advance y Nintendo DS, adaptando el género a un contexto local con humor y referencias culturales propias.

El proyecto se compone de tres módulos independientes desarrollados de forma coordinada:

| Componente | Tecnología | Descripción |
|---|---|---|
| **Juego Unity** | Unity 6.3 LTS · C# | RPG 2D con combates por turnos, captura de Ibermons, diálogos con NPCs y soporte Android |
| **API REST** | Python · FastAPI · MongoDB | Backend con autenticación JWT, documentación Swagger y despliegue Docker |
| **Portal Web** | JavaScript ES6+ · HTML5 · CSS3 · Nginx | Portal público con catálogo, dashboard, chatbot IberBot y simulador de combate 6vs6 |

---

## Juego Unity

**Repositorio:** [github.com/Daaviidzz/Ibermon](https://github.com/Daaviidzz/Ibermon)

RPG 2D completo desarrollado en Unity 6.3 LTS con C#, diseñado para PC y Android.

### Funcionalidades implementadas

- Combate por turnos con tipos, movimientos y estadísticas propias
- Captura de Ibermons, criaturas originales inspiradas en la fauna y cultura madrileña
- Exploración del pueblo de Fuenlabrada con NPCs, casas visitables y zonas secretas
- Sistema de niveles, progresión y evolución de criaturas
- Gestión de inventario: objetos, pociones y equipo
- Persistencia de datos conectada con la API REST
- Control táctil adaptado para Android
- Soporte bilingüe español/inglés

### Escenas implementadas

```
Casa Personaje  ->  Fuenlabrada  ->  Casa del Profesor  ->  Gimnasio
      |                  |                   |                  |
 Inicio viaje    Exploración libre      Trama principal     Jefe final
                combates salvajes
```

### Aspectos técnicos

- 13 subsistemas desarrollados: movimiento, animaciones, combate, inventario, diálogos, interactuables, cambio de escenas, persistencia, control móvil, entre otros
- Scripts desacoplados con comunicación por eventos
- Sistema de spawn con posicionamiento entre escenas
- Pixel art original animado por fotograma

---

## API REST

**Repositorio:** [github.com/SERGICBG17/ApiIbermon](https://github.com/SERGICBG17/ApiIbermon)  
**Producción:** [vms.iesluisvives.org:25013](http://vms.iesluisvives.org:25013)

Backend desarrollado con FastAPI y MongoDB, documentado con Swagger UI y desplegado mediante Docker.

```
Python 3.x  +  FastAPI  +  MongoDB  +  Docker  +  Nginx
```

### Características

- Autenticación JWT: registro, login y protección de endpoints
- Documentación interactiva con Swagger UI
- Colecciones MongoDB para Ibermons, movimientos, ítems y partidas guardadas
- Contenedorizado y desplegado en servidor propio
- CORS resuelto vía Nginx como proxy inverso compartido con el portal web

FastAPI fue seleccionado por rendimiento y velocidad de desarrollo. MongoDB permite trabajar con documentos JSON de forma flexible, facilitando la consulta y gestión de los datos del juego.

---

## Portal Web

**Repositorio:** [github.com/Daaviidzz/ParteFrontTFG](https://github.com/Daaviidzz/ParteFrontTFG)  
**Producción:** [vms.iesluisvives.org:25014](http://vms.iesluisvives.org:25014)

Portal público desarrollado en JavaScript vanilla ES6+ sin frameworks, compuesto por 7 páginas independientes y respaldado por un plan de pruebas de 71 casos.

### Módulos

**Pokédex pública**  
Catálogo de Ibermons con tarjetas visuales y visor JSON de estadísticas completas.

**Dashboard de partidas**  
Gestión de partidas guardadas: estadísticas, alias local y eliminación de datos.

**IberBot — Chatbot con pipeline en cascada**  
Sistema de consulta en tres niveles:
```
1. Regex          ->  Intención estructurada (comandos directos)
2. Levenshtein    ->  Búsqueda fuzzy por nombre con corrección tipográfica
3. Gemini (LLM)   ->  Fallback a IA para consultas en lenguaje natural
```

**Simulador 6vs6**  
Combate PvP entre pestañas del navegador mediante `BroadcastChannel`, sin intervención de red.
```
HOST  = autoridad del combate (resuelve toda la lógica)
GUEST = cliente que envía acciones
Motor desacoplado, reutilizable para PvP y para IA
```

### Decisión tecnológica

React y Vue fueron descartados conscientemente. El sitio es mayoritariamente estático, el despliegue no requiere build step y el uso de JavaScript base demuestra dominio del lenguaje sin depender de abstracciones. Criterio técnico, no familiaridad con frameworks.

### Plan de pruebas

| Métrica | Valor |
|---|---|
| Casos totales | 71 |
| Casos automatizados | 47 |
| Líneas de tests | 574 |
| Tiempo de ejecución total | 446 ms |
| Framework | Vitest 4.1.6 |

Durante las pruebas se detectó un bug real en `battle.js`: condición `>` en lugar de `>=` con `precision=0` y `Math.random()=0`. El test automatizado lo encontró; la revisión manual del código no.

---

## Arquitectura del sistema

```
+---------------------------------------------------------------+
|                           CLIENTE                             |
|       Juego Unity (PC / Android)    Portal Web (Navegador)    |
+------------------------+------------------+-------------------+
                         |                  |
              +----------v------------------v----------+
              |          Nginx (Proxy inverso)          |
              |    Resuelve CORS · Gzip · Cache 7d      |
              +---------------------+-------------------+
                                    |
              +---------------------v-------------------+
              |            FastAPI  (Python)             |
              |         JWT Auth · Swagger UI            |
              +---------------------+-------------------+
                                    |
              +---------------------v-------------------+
              |                 MongoDB                  |
              |       Ibermons · Partidas · Items        |
              +-----------------------------------------+

              Todo desplegado con Docker Compose en servidor propio
```

---

## Repositorios y enlaces

| Recurso | Enlace |
|---|---|
| Juego Unity | [github.com/Daaviidzz/Ibermon](https://github.com/Daaviidzz/Ibermon) |
| API REST | [github.com/SERGICBG17/ApiIbermon](https://github.com/SERGICBG17/ApiIbermon) |
| Portal Web | [github.com/Daaviidzz/ParteFrontTFG](https://github.com/Daaviidzz/ParteFrontTFG) |
| Web en producción | [vms.iesluisvives.org:25014](http://vms.iesluisvives.org:25014) |
| API en producción | [vms.iesluisvives.org:25013](http://vms.iesluisvives.org:25013) |
| Documento TFG | [TFGDAM.pdf](./Contenido/TFGDAM.pdf) |
| Presentación | [Presentación_TFG.pdf](./Contenido/Presentación_TFG.pdf) |
| Kahoot del proyecto | [create.kahoot.it](https://create.kahoot.it/details/kahoottfgibermon/e0c5d3f8-5f0a-4b5b-b246-5c9e4699c90b) |

---

## Equipo

El equipo empleó **Notion** con metodología Kanban para gestionar las 35 tareas del proyecto, coordinando ramas Git, revisiones y fusiones de forma continua.

- Sergio Casín Hermoso
- David Ballestero Borrero
- Marcos Contreras Albalá

Tutora: Paloma Sánchez Gómez — IES Luis Vives, Leganés

---

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

---

<div align="center">

IES Luis Vives · Leganés, Madrid · Curso 2025-26  
Ciclo Formativo de Grado Superior — Desarrollo de Aplicaciones Multiplataforma (DAM)

</div>
