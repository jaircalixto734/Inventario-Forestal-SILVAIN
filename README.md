# 🌳 SILVAIN: Sistema de Gestión Digital y Pedagogía Interactiva

**SILVAIN** es un sistema de gestión digital y pedagogía interactiva diseñado para valorar la biodiversidad arbórea de la Institución Educativa Jesús Bernal Pinzón (Maní, Casanare). Este proyecto transforma los árboles del campus en herramientas pedagógicas interactivas mediante el uso de Tecnologías de la Información y la Comunicación (TIC) e Inteligencia Artificial (IA).

Este proyecto fue desarrollado como parte de la **Técnica en Conservación de Recursos Naturales** del Servicio Nacional de Aprendizaje (SENA).

---

## 🎯 Propósito del Proyecto

El objetivo central es fortalecer la conciencia ambiental de la comunidad educativa. Para lograrlo, el proyecto combina la ciencia forestal con el desarrollo de software, permitiendo que los estudiantes interactúen con su entorno natural a través de la tecnología. 

Se superaron las barreras de la enseñanza pasiva mediante la creación de un **ecosistema digital impulsado por IA**, que traduce información técnica forestal a un lenguaje pedagógico, dinámico y accesible para estudiantes de todas las edades.

## ✨ Características Principales

*   **📱 Aplicación Web Progresiva (PWA):** Diseñada bajo un enfoque *mobile-first*, con modo día/noche y controles de accesibilidad. Gracias a los *service workers*, la aplicación funciona sin conexión a internet.
*   **🗺️ Inventario Forestal Digital:** Documentación taxonómica de 28 especies de árboles, con fichas técnicas, galería fotográfica, morfología, fauna asociada y usos etnobotánicos.
*   **🔗 Sistema de Códigos QR:** Placas físicas adheridas a los árboles que enlazan directamente a su ficha técnica digital, funcionando como una puerta de entrada física-digital al conocimiento.
*   **🧮 Calculadora de Carbono:** Herramienta que estima el almacenamiento de biomasa y carbono de los ejemplares mediante ecuaciones alométricas validadas por el IDEAM.
*   **🤖 Chatbot SILVAIN AI:** Asistente virtual conectado al modelo Gemini de Google. Utiliza procesamiento de lenguaje natural para responder dudas de los estudiantes basándose en los datos reales del inventario local.
*   **🗺️ Mapa Interactivo:** Ubicación geográfica de los ejemplares dentro del campus educativo.

## 🛠️ Tecnologías Utilizadas

*   **Frontend:** HTML5 (estructura semántica), CSS3 (11 hojas de estilo con diseño responsivo y *mobile-first*), JavaScript (lógica de calculadora y consumo de APIs).
*   **Inteligencia Artificial:** Integración con el modelo Gemini de Google a través de un *proxy serverless* seguro (mantiene la clave API oculta).
*   **Entorno de Desarrollo:** Visual Studio Code, Node.js (scripts de construcción de datos).
*   **Control de Versiones y Pruebas:** Git, GitHub, Puppeteer (pruebas automatizadas para verificar la caché y el funcionamiento offline).

## 🚀 Cómo Ejecutar el Proyecto Localmente

Para probar este proyecto en tu máquina local, sigue estos pasos:

1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
