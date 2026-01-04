<h1 align="center">🍅 TomateRitmo</h1>

<p align="center">
  <strong>Sistema IoT inteligente para la automatización y optimización del cuidado de cultivos de tomate</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
  <img src="https://img.shields.io/badge/IoT-010101?style=for-the-badge&logo=arduino&logoColor=white" alt="IoT"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
</p>

<p align="center">
  <img src="https://i.postimg.cc/SRMsPnHh/Whats-App-Image-2026-01-03-at-19-13-46.jpg" alt="TomateRitmo Banner" width="100%"/>
</p>

---

## 📋 Tabla de Contenidos

- [Descripción del Proyecto](#-descripción-del-proyecto)
- [Problema que Resuelve](#-problema-que-resuelve)
- [Objetivo](#-objetivo)
- [Características Principales](#-características-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Capturas de Pantalla](#-capturas-de-pantalla)
  - [Aplicación Web](#aplicación-web)
  - [Sistema IoT](#sistema-iot)
  - [Visión Artificial](#visión-artificial)
  - [API REST Documentation](#api-rest-documentation)

---

## 📖 Descripción del Proyecto

**TomateRitmo** es una solución innovadora desarrollada por la startup **AgroTech**, diseñada para pequeños y medianos agricultores que desean automatizar y optimizar el cuidado de sus cultivos sin necesidad de conocimientos técnicos avanzados.

En esta primera etapa, el enfoque está en el **cultivo de tomates**, con el objetivo de automatizar tareas clave como el riego y la detección de anomalías (hojas secas, mordidas, marchitas o infestadas) a través de **sensores IoT** e **inteligencia artificial**.

El proyecto fue desarrollado como parte del curso de **Arquitecturas de Software en Tecnologías Emergentes** en la **Universidad Peruana de Ciencias Aplicadas (UPC)**, aplicando metodologías ágiles y tecnologías de vanguardia.

---

## ❓ Problema que Resuelve

Actualmente, muchos agricultores enfrentan dificultades para monitorear el estado de sus cultivos de forma continua, lo que puede derivar en:

- 🥀 **Pérdidas por plagas y enfermedades** no detectadas a tiempo
- 💧 **Estrés hídrico** por falta de riego oportuno
- ⏰ **Falta de tiempo y recursos** para actuar de manera preventiva
- 📉 **Reducción del rendimiento** del cultivo

Si bien existen herramientas para monitoreo agrícola, muchas son **costosas**, **difíciles de configurar** o **no permiten una automatización efectiva**.

> **El reto:** ¿Cómo podemos brindar una solución automatizada, precisa y accesible para el monitoreo y cuidado de cultivos, que permita al agricultor intervenir solo cuando sea estrictamente necesario?

---

## 🎯 Objetivo

Crear una solución tecnológica que:

- **Automatice el monitoreo** de variables críticas como temperatura y humedad del suelo en tiempo real.
- **Detecte anomalías visuales** en las hojas mediante visión artificial con IA (hojas secas, mordidas, marchitas, infestadas).
- **Active el riego automáticamente** cuando el sistema detecte condiciones de sequedad.
- **Envíe alertas inteligentes** al agricultor para prevenir daños antes de que ocurran.
- **Sea accesible e intuitivo** para agricultores sin conocimientos técnicos avanzados.

---

## ✨ Características Principales

### Monitoreo IoT en Tiempo Real
- 🌡️ Sensores de temperatura ambiental y del suelo
- 💧 Sensores de humedad del suelo
- 📊 Dashboard con métricas en tiempo real
- 📈 Historial de datos ambientales del cultivo

### Sistema de Riego Inteligente
- 🚿 Activación automática de riego por sequedad detectada
- ⚙️ Modo manual o automático configurable
- 💦 Optimización del consumo de agua
- 📅 Programación de riegos

### Visión Artificial con IA
- 🔍 Detección de enfermedades en hojas de tomate
- 🍂 Identificación de hojas secas o marchitas
- 🐛 Detección de hojas mordidas o infestadas
- 📸 Análisis de imágenes en tiempo real
- 🧠 Modelo entrenado con TensorFlow

### Alertas y Notificaciones
- 🔔 Notificaciones inteligentes en tiempo real
- ⚠️ Alertas preventivas ante amenazas detectadas
- 📱 Acceso desde aplicación web
- 📧 Reportes automáticos del estado del cultivo

### Sección Educativa
- 📚 Buenas prácticas agrícolas
- 🌱 Consejos de manejo del cultivo de tomate
- 🎓 Contenido para agricultura sostenible

---

## 🛠 Tecnologías Utilizadas

### Frontend Web
| Tecnología | Descripción |
|------------|-------------|
| Angular | Framework principal para SPA |
| PrimeNG | Biblioteca de componentes UI |
| TypeScript | Lenguaje de programación tipado |
| Tailwind CSS | Framework de estilos utilitario |
| Chart.js | Visualización de datos y gráficos |

### Backend
| Tecnología | Descripción |
|------------|-------------|
| Spring Boot | Framework Java para APIs REST |
| Spring Security | Autenticación y autorización |
| Spring Data JPA | Persistencia de datos |
| MySQL | Base de datos relacional |
| Swagger/OpenAPI | Documentación de API |
| JWT | Tokens de autenticación |

### IoT & Hardware
| Tecnología | Descripción |
|------------|-------------|
| ESP32/Arduino | Microcontroladores para sensores |
| Sensores DHT | Temperatura y humedad |
| Sensores de Humedad del Suelo | Monitoreo de riego |
| Relés | Control de sistema de riego |
| MQTT | Protocolo de comunicación IoT |

### Inteligencia Artificial
| Tecnología | Descripción |
|------------|-------------|
| Python | Lenguaje para modelos de IA |
| TensorFlow | Framework de machine learning |
| OpenCV | Procesamiento de imágenes |

### DevOps & Tools
| Tecnología | Descripción |
|------------|-------------|
| Git | Control de versiones |
| GitHub | Repositorio y colaboración |
| Postman | Testing de APIs |
| Figma | Diseño UI/UX |

---

## 🏗 Arquitectura del Sistema

### Software Architecture Context Diagram

[![Context Diagram](https://i.postimg.cc/cCh1KPgL/image.png)](https://postimg.cc/H8J1RZ9q)

### Software Architecture Container Diagrams

[![Container Diagram](https://i.postimg.cc/MZmprfPx/image.png)](https://postimg.cc/bddPZrfF)

---

## 📸 Capturas de Pantalla

### Aplicación Web

La aplicación web permite a los agricultores monitorear sus cultivos, visualizar datos de sensores, recibir alertas y controlar el sistema de riego.

[![App 1](https://i.postimg.cc/SRMsPnHh/Whats-App-Image-2026-01-03-at-19-13-46.jpg)](https://postimg.cc/SRMsPnHh)
[![App 2](https://i.postimg.cc/yxZdGD2C/Whats-App-Image-2026-01-03-at-19-13-46-(1).jpg)](https://postimg.cc/yxZdGD2C)
[![App 3](https://i.postimg.cc/kGb4H2L3/Whats-App-Image-2026-01-03-at-19-13-46-(2).jpg)](https://postimg.cc/kGb4H2L3)
[![App 4](https://i.postimg.cc/3NvRqkVq/Whats-App-Image-2026-01-03-at-19-13-46-(3).jpg)](https://postimg.cc/3NvRqkVq)
[![App 5](https://i.postimg.cc/Gty2f463/Whats-App-Image-2026-01-03-at-19-13-46-(4).jpg)](https://postimg.cc/Gty2f463)
[![App 6](https://i.postimg.cc/D0XZNSRv/Whats-App-Image-2026-01-03-at-19-13-46-(5).jpg)](https://postimg.cc/D0XZNSRv)
[![App 7](https://i.postimg.cc/cCnHzvPs/Whats-App-Image-2026-01-03-at-19-13-46-(6).jpg)](https://postimg.cc/cCnHzvPs)
[![App 8](https://i.postimg.cc/907MkDsj/Whats-App-Image-2026-01-03-at-19-13-46-(7).jpg)](https://postimg.cc/907MkDsj)

---

### Sistema IoT

Integración de sensores y actuadores para el monitoreo y control automatizado del cultivo.

[![IoT System](https://i.postimg.cc/rpHrsR6C/image.png)](https://postimg.cc/sBpX0Xgv)

---

### Visión Artificial

Sistema de detección de anomalías en hojas de tomate utilizando inteligencia artificial y procesamiento de imágenes.

[![AI Vision 1](https://i.postimg.cc/HkxnMWtY/image.png)](https://postimg.cc/w7C98pPZ)
[![AI Vision 2](https://i.postimg.cc/2yD3L40v/image.png)](https://postimg.cc/vg0Gp6FH)

---

### API REST Documentation

Documentación interactiva de la API implementada con Swagger/OpenAPI.

[![API Documentation](https://i.postimg.cc/CxFDQVsp/image.png)](https://postimg.cc/PPRPC97S)

---


## 📄 Licencia

Este proyecto fue desarrollado con fines académicos para la **Universidad Peruana de Ciencias Aplicadas (UPC)**.

---

<p align="center">
  <strong>Desarrollado con ❤️ por AgroTech para una agricultura más inteligente y sostenible</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/UPC-Universidad%20Peruana%20de%20Ciencias%20Aplicadas-red?style=for-the-badge" alt="UPC"/>
</p>