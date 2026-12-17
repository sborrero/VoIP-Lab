# Laboratorio VoIP – STI

Repositorio de documentación, prácticas y recursos técnicos para el laboratorio de **Sistemas de Telefonía Fija y Móvil (STI)** del Ciclo Formativo de Grado Superior.

## 1. Objetivo

Este repositorio recoge la documentación técnica necesaria para instalar, configurar y administrar una infraestructura de telefonía IP (VoIP) basada en software libre.

El laboratorio utiliza **FreePBX 17 y Asterisk** como plataforma de centralita telefónica IP.

## 2. Infraestructura

El laboratorio contempla una arquitectura con dos centralitas FreePBX 17 interconectadas mediante un trunk SIP.

| Elemento | Tecnología |
|---|---|
| Sistema operativo | Debian 12 |
| Centralita IP | FreePBX 17 |
| Motor de telefonía | Asterisk |
| Protocolo de señalización | SIP / PJSIP |
| Terminales | Teléfonos IP Yealink |
| Interconexión | Trunk SIP |
| Virtualización | Máquinas virtuales |

## 3. Documentación disponible

### Instalación

- **Instalación de Debian 12 y FreePBX 17:** guía de instalación y configuración inicial de la centralita.

## 4. Contenidos previstos

El repositorio se ampliará progresivamente con documentación y prácticas sobre:

- Instalación y administración de FreePBX.
- Creación y configuración de extensiones SIP.
- Configuración de teléfonos IP.
- Troncales SIP entre centralitas.
- Rutas entrantes y salientes.
- Buzón de voz.
- Salas de conferencias.
- Grupos de llamadas y colas.
- Clases de servicio y permisos.
- Configuración y diagnóstico de Asterisk.
- Prácticas de laboratorio.

## 5. Organización del repositorio

```text
laboratorio-voip-sti/
│
├── README.md
│
├── instalacion/
│   └── debian12-freepbx17.pdf
│
├── configuracion/
│
├── practicas/
│
└── recursos/
```

Las carpetas se irán completando a medida que se incorporen nuevos materiales.

## 6. Entorno de trabajo

La documentación está orientada al aprendizaje práctico de los sistemas de telefonía IP, utilizando máquinas virtuales, centralitas FreePBX y terminales telefónicos SIP.

**Repositorio educativo – Ciclo Formativo de Grado Superior de Sistemas de Telecomunicaciones e Informáticos (STI).**
