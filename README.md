# 🚀 Infraestructura dvegab.com

Este repositorio centraliza la documentación y orquestación del ecosistema profesional de **dvegab.com**. El despliegue se basa en una arquitectura de microservicios contenerizados, priorizando la seguridad y el aislamiento de red.

## 🚀 Solución de Dashboard: Homer

Se ha seleccionado **Homer** como el orquestador visual de la infraestructura por las siguientes razones técnicas:

* **Ligereza:** Basado en una imagen estática, consume recursos mínimos de CPU y RAM.
* **Aislamiento:** Permite desplegar un portal de servicios completo sin necesidad de bases de datos ni backend complejo.
* **Portabilidad:** Al ser una solución contenerizada, el dashboard es agnóstico al servidor y fácil de migrar.

## ⚙️ Gestión mediante `config.yml`

Toda la lógica y los enlaces del sitio se gestionan a través de un archivo centralizado **`config.yml`**. Se optó por este enfoque debido a:

1.  **Separación de Intereses:** El contenido del sitio (enlaces, iconos, títulos) está separado del motor de renderizado.
2.  **Mantenibilidad (YAML):** El formato YAML permite realizar cambios rápidos en la infraestructura de enlaces sin necesidad de editar código HTML o CSS.
3.  **Integración Continua:** Facilita la actualización del sitio simplemente modificando un archivo de texto, lo que permite un flujo de trabajo estilo GitOps.

## 🏗️ Arquitectura del Sistema

La infraestructura utiliza un modelo de **Seguridad en Profundidad**:

* **Gateway:** [Cloudflare](https://www.cloudflare.com/) gestiona el DNS y proporciona protección mediante Proxy (WAF).
* **Reverse Proxy:** [Nginx Proxy Manager (NPM)](https://nginxproxymanager.com/) centraliza el tráfico y gestiona certificados SSL de Let's Encrypt.
* **Networking:** Red privada `dvegab_network` que aísla los contenedores, eliminando la exposición de puertos innecesarios al internet público.
* **External Config:** El archivo de configuración de servicios (`config.yml`) se gestiona en un repositorio independiente para mejorar la mantenibilidad y seguridad.

## 🛠️ Stack Tecnológico

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## 📂 Servicios Desplegados

| Servicio | URL | Estado | Descripción |
| :--- | :--- | :--- | :--- |
| **Homer Dashboard** | `dvegab.com` | ✅ Online | Punto de entrada principal y enlaces profesionales. |
| **Sophielandia** | `sophielandia.com` | ✅ Online | Ecosistema personal de proyectos y hobbies. |
| **Maestría (Tesis)** | `tesis.dvegab.com` | 🚧 Mantenimiento | Entorno de desarrollo para proyecto de grado. |
| **Infra Manager** | `edge01.dvegab.com` | 🔐 Privado | Panel de administración de Nginx Proxy Manager. |

## 🚀 Guía de Despliegue

Para levantar el Dashboard principal vinculando la configuración externa:

```bash
# 1. Asegurar la existencia de la red interna
docker network create dvegab_network

# 2. Desplegar el contenedor (Invisible externamente, accesible vía NPM)
docker run -d \
  --name homer-dvegab \
  --network dvegab_network \
  -v /ruta/al/repositorio-config/config.yml:/www/assets/config.yml \
  b4bz/homer


---
**Daniel Vega** *Master en Software / Especialista en DevOps*
