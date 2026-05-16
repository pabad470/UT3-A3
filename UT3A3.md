# Ciclo de Vida del Desarrollo de Software (SDLC)


## 1. Análisis de Requisitos

El análisis de requisitos es el proceso de investigar, definir y documentar las necesidades exactas de los usuarios y las restricciones del sistema que se va a desarrollar. Su objetivo es evitar malentendidos y asegurar que el producto final aporte valor real.


### Requisitos Funcionales
Definen los servicios, funciones o tareas específicas que el software debe ejecutar en respuesta a entradas particulares. Describen el comportamiento directo del sistema.


### Requisitos No Funcionales
Especifican los criterios de operación, propiedades emergentes y restricciones de calidad del sistema en su conjunto. No se refieren a funciones directas, sino a atributos de comportamiento.


![Imagen descriptiva de Requisitos No Funcionales](https://www.cybermedian.com/wp-content/uploads/2022/03/functional-and-non-functional-requirements-illustration.png)

---

## 2. Diseño
La fase de diseño traduce los requisitos abstractos en un plano arquitectónico técnico. Aquí se define la estructura global del software, los diagramas de entidad-relación de las bases de datos, los patrones de arquitectura (como MVC o Microservicios), las interfaces de usuario (UI/UX) y la comunicación entre componentes.

![Imagen descriptiva de Diseño de Software](https://www.ender.es/wp-content/uploads/2010/04/modelo-grupos1.png)

---

## 3. Codificación y Compilación
Es la fase puramente técnica de implementación donde los programadores escriben el código fuente del sistema en los lenguajes de programación elegidos (Python, Java, TypeScript, etc.). Posteriormente, el código se compila (o interpreta) para transformarlo en archivos binarios o código ejecutable por la máquina receptora.

![Imagen descriptiva de Codificación](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

---

## 4. Pruebas (Testing)
El control de calidad asegura que el software esté libre de defectos graves y cumpla rigurosamente los requisitos iniciales establecidos en la primera fase.

### Pruebas Unitarias
Consisten en la verificación aislada de las unidades de código más pequeñas posibles (como funciones, métodos o clases independientes) para comprobar que su lógica interna funciona de manera exacta a la esperada.
* **Herramientas comunes:** JUnit, PyTest, Jest.

![Imagen descriptiva de Pruebas Unitarias](https://img-c.udemycdn.com/course/200_H/5265200_e292.jpg)

### Pruebas de Integración
Verifican que los diferentes módulos o componentes individuales del software interactúen correctamente entre sí una vez que han sido acoplados. Evalúan interfaces, flujos de datos conjuntos y dependencias.

![Imagen descriptiva de Pruebas de Integración](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

---

## 5. Explotación (Despliegue y Operaciones)
La explotación consiste en la puesta en producción del software. Incluye la instalación en servidores, configuración de entornos de nube (AWS, Azure, GCP), contenedores (Docker, Kubernetes) y el aprovisionamiento para que los usuarios finales puedan acceder al sistema de forma estable bajo un entorno operativo real.

![Imagen descriptiva de Explotación y Despliegue](https://federicocinalli.com/images/M_images/2020/CloudMigrationPort01.png)

---

## 6. Mantenimiento
Una vez lanzado el producto, este entra en un ciclo continuo de revisión y mejora. El mantenimiento se clasifica en varias tipologías esenciales:
* **Correctivo:** Corrección de errores (*bugs*) descubiertos por los usuarios.
* **Evolutivo/Adaptativo:** Añadir nuevas funcionalidades o adaptar el sistema a cambios tecnológicos y de mercado (ej. nuevas leyes de privacidad).
* **Perfectivo:** Optimización de código existente para mejorar la velocidad o la escalabilidad sin alterar la función base.

![Imagen descriptiva de Mantenimiento de Software](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQhsGOikSG_mJHbkbi3VFYvdNHBil08LyNB5Q&s)

---

## 7. Documentación y Tipos de Documentos
La documentación es el soporte escrito transversal a todo el ciclo de vida, asegurando la mantenibilidad, transferencia de conocimiento y legibilidad del proyecto a futuro.

### Principales Tipos de Documentos:
1.  **Documento de Especificación de Requisitos de Software (SRS):** Contrato técnico donde se detallan todas las necesidades del cliente.
2.  **Documentación Arquitectónica / Técnica:** Esquema de infraestructura, diagramas UML, API endpoints y estructura de bases de datos para desarrolladores.
3.  **Manual de Usuario:** Guía instructiva para que el cliente final aprenda a operar la aplicación.
4.  **Guía de Despliegue / Operaciones:** Instrucciones para administradores de sistemas sobre cómo instalar y configurar la infraestructura.

![Imagen descriptiva de Documentación de Software](https://images.unsplash.com/photo-1457369804613-52c61a468e7d?auto=format&fit=crop&w=800&q=80)

---

## 📺 Video Explicativo: Fases de Desarrollo de Software


[![Ver Video Explicativo](https://img.shields.io/badge/YouTube-Video_Explicativo-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=48SAtZ7wZgI)


