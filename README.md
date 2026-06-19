# renta_autos_distribuida_APIS
Plataforma de Renta de Autos Distribuida

# 🚗 Plataforma de Renta de Autos Distribuida

## Aplicaciones Web Orientadas a Servicios - Proyecto Integral

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![REST API](https://img.shields.io/badge/REST-API-green.svg)](https://restapitutorial.com)
[![Microservicios](https://img.shields.io/badge/Microservicios-SOA-orange.svg)](https://microservices.io)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://docker.com)

---

## 📋 Descripción del Proyecto

Este proyecto es una **plataforma de renta de autos distribuida** donde cada alumno desarrolla **una API independiente** (microservicio) que se integra con las demás para formar una aplicación completa orientada a servicios (SOA).

### 🎯 Objetivo de Aprendizaje

- Desarrollar APIs RESTful con documentación OpenAPI
- Implementar comunicación entre microservicios
- Practicar arquitecturas orientadas a servicios
- Utilizar containerización con Docker/Podman
- Realizar tests de integración entre servicios

---

## 🏗️ Arquitectura del Sistema


┌─────────────────────────────────────────────────────────────┐
│ APLICACIÓN COMPLETA │
└─────────────────────────────────────────────────────────────┘
│
┌───────────────────┼───────────────────┐
│ │ │
┌───────▼───────┐ ┌────────▼────────┐ ┌──────▼───────┐
│ API Catálogo │ │ API Reservas │ │ API Usuarios│
│ (Alumno 1) │ │ (Alumno 2) │ │ (Alumno 3) │
└───────────────┘ └─────────────────┘ └──────────────┘
│ │ │
┌───────▼───────┐ ┌────────▼────────┐ ┌──────▼───────┐
│ API Pagos │ │ API Ubicaciones│ │ API Reviews│
│ (Alumno 4) │ │ (Alumno 5) │ │ (Alumno 6) │
└───────────────┘ └─────────────────┘ └──────────────┘
│

┌─────────▼─────────┐
│ API Notificaciones│
│ (Alumno 7) │
└───────────────────┘


---

## 📦 Servicios Disponibles para Desarrollar

| #  | Servicio | API Responsable | Alumno |
|----|----------|---------------|--------|
| 0  | **BD** | `GET /autos`, `GET /autos/{id}` | [orlando/Milan/Hugo] |
| 1  | **Catálogo de Autos** | `GET /autos`, `GET /autos/{id}` | [Firo/Tere/Karen] |
| 2  | **Reservas** | `POST /reservas`, `GET /reservas/{userId}` | [Rodrigo/Justin] |
| 3  | **Usuarios** | `GET /usuarios/{id}`, `POST /usuarios` | [Rodrigo/Justin] |
| 4  | **Pagos** | `POST /pagos`, `GET /pagos/{reservationId}` | jorge/bryan |
| 5  | **Ubicación/Flota** | `GET /ubicaciones`, `POST /ubicaciones/{autoId}` | [Firo/Tere/Karen] |
| 6  | **Reviews/Calificación** | `POST /reviews`, `GET /autos/{id}/reviews` | Itzel/Emma |
| 7  | **Notificaciones** | `POST /notificaciones`, `GET /notificaciones/{userId}` | jorge/bryan] |

👉 **Para saber qué servicio desarrollar, ve a [services_list.md](services_list.md)**

---

## 🔄 Flujo Completo de la Aplicación

### Escenario: Usuario renta un auto

1️⃣ Usuario busca autos
└─→ API Catálogo consulta API Ubicaciones (disponibilidad)

2️⃣ Usuario selecciona auto y crea reserva
└─→ API Reservas valida con API Usuarios

3️⃣ Reserva creada → Procesar pago
└─→ API Pagos procesa (usa datos de Reservas + Usuarios)

4️⃣ Pago confirmado → Enviar notificación
└─→ API Notificaciones envía confirmación (usa Usuarios + Reservas)

5️⃣ Usuario recibe auto y califica
└─→ API Reviews registra calificación (usa Usuarios + Catálogo)


**Diagrama de integración:**

[Usuario] → [Catálogo] ↔ [Ubicaciones]
↓
[Reservas] ↔ [Usuarios]
↓
[Pagos] → [Notificaciones]
↓
[Reviews]


---

## 🛠️ Requisitos Técnicos

### Para Cada API (Microservicio)

✅ **API Contracto**
- Documentación **OpenAPI/Swagger** (`/openapi.json`)
- REST con HTTP methods: `GET`, `POST`, `PUT`, `DELETE`
- JSON como formato de respuesta
- Autenticación con token (JWT) o básica

✅ **Tech Stack Recomendado** (elegir uno)
- **Python**: FastAPI (recomendado) o Flask
- **Node.js**: Express
- **Java**: Spring Boot
- **Go**: Gin o Echo

✅ **Database** (cada equipo elige)
- PostgreSQL, MongoDB, SQLite, MySQL

✅ **Containerización** (obligatorio)
- Docker o Podman
- `Dockerfile` en el repo del servicio

✅ **Testing**
- Tests unitarios
- Tests de integración con otras APIs

✅ **Documentación**
- README en el repo del servicio
- Ejemplos de uso
- Variables de ambiente

---

## 📂 Estructura del Repo de Cada Alumno

Cuando desarrolles tu API, tu repo debe tener esta estructura:

tu_api_servicio/
├── README.md
├── app.py (o main.py)
├── models.py
├── database.py
├── config.py
├── requirements.txt
├── Dockerfile
├── openapi.json
└── tests/
└── test_api.py


👉 **Ve a [services/template/README.md](services/template/README.md) para el template completo**

---

## 🚀 Instrucciones de Instalación

### 1. Clonar el proyecto principal

```bash
git clone https://github.com/renegahino06/renta_autos_distribuida.git
cd renta_autos_distribuida
```

### 2. Cada alumno crea su repo del servicio

```bash
# Alumno 1 - Catálogo de Autos
git clone https://github.com/renegahino06/renta_autos_distribuida.git
cd renta_autos_distribuida
mkdir -p services/catalogo_autos
# Copiar template y desarrollar
cp -r services/template/* services/catalogo_autos/
cd services/catalogo_autos
# Desarrollar tu API...
git init
git add .
git commit -m "API Catálogo de Autos - Primera versión"
git remote add origin https://github.com/renegahino06/catalogo_autos_api.git
git push -u origin main
```

### 3. Integrar todos los servicios (al final)

```bash
# En el repositorio principal
cd renta_autos_distribuida

# Agregar repos de cada alumno como submodules (opcional)
git submodule add https://github.com/renegahino06/catalogo_autos_api.git services/catalogo_autos
git submodule add https://github.com/renegahino06/reservas_api.git services/reservas
# ... agregar todos

# O simplemente clonar cada repo en services/
cd services
git clone https://github.com/renegahino06/catalogo_autos_api.git catalogo_autos
git clone https://github.com/renegahino06/reservas_api.git reservas
# ...

# Levantar todos con Docker Compose
cd ..
docker-compose up --build
```

### 4. Test de integración

```bash
# Testear flujo completo
python scripts/integration/test_flujo_completo.py

# Checkear servicios funcionando
python scripts/monitoring/check_services.py
```

---

## 📝 Evaluación del Proyecto

| Criterio | Peso | Descripción |
|----------|------|-------------|
| **Funcionalidad API** | 25% | Endpoints funcionan, documentados, con tests |
| **Integración** | 30% | Se conecta correctamente con otras APIs |
| **Arquitectura** | 20% | Seguimiento de SOA, containerización Docker |
| **Documentación** | 15% | OpenAPI, README, ejemplos de uso |
| **Flujo Completo** | 10% | Participación en test de integración end-to-end |

**Total: 100%**

---

## 🧪 Scripts de Ejemplo Incluidos

### Cliente de Integración

```bash
# Ejemplo: Cómo llamar a otras APIs desde tu servicio
python scripts/integration/cliente_integracion.py
```

### Test de Flujo Completo

```bash
# Testear el flujo completo de reserva
python scripts/integration/test_flujo_completo.py
```

### Check de Servicios

```bash
# Verificar que todos los servicios están corriendo
python scripts/monitoring/check_services.py
```

---

## 📚 Documentación

- **[Arquitectura del Sistema](docs/arquitectura.md)** - Diagramas y descripción técnica
- **[Flujo de la Aplicación](docs/flujo_aplicacion.md)** - Escenarios de uso detallados
- **[Guía de Integración](docs/guia_integracion.md)** - Cómo conectar APIs
- **[OpenAPI Specs](docs/openapi/)** - Especificaciones completas de cada API

---

## 🤝 Colaboración

Este proyecto es desarrollado por **7 alumnos** de la materia **Aplicaciones Web Orientadas a Servicios**:

| Alumno | Servicio | Repo |
|--------|---------|------|
| [Nombre 1] | Catálogo de Autos | [link](https://github.com/...) |
| [Nombre 2] | Reservas | [link](https://github.com/...) |
| [Nombre 3] | Usuarios | [link](https://github.com/...) |
| [Nombre 4] | Pagos | [link](https://github.com/...) |
| [Nombre 5] | Ubicaciones | [link](https://github.com/...) |
| [Nombre 6] | Reviews | [link](https://github.com/...) |
| [Nombre 7] | Notificaciones | [link](https://github.com/...) |

---

## 📞 Contacto

**Profesor:** Rene Garcia  
**Materia:** Aplicaciones Web Orientadas a Servicios  
**Institución:** stea mexico  
**Email:** [tu-email@institucion.edu](mailto:tu-email@institucion.edu)

---

## 📄 License

Proyecto educativo - Uso académico exclusivo

---

## 🙏 Acknowledgments

Desarrollado como proyecto integral para la materia de **Aplicaciones Web Orientadas a Servicios**


