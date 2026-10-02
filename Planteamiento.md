# Planteamiento del Proyecto

En esta sección se detalla la fundamentación formal del proyecto KegyllenArt, abarcando el título oficial, la justificación del problema, el objetivo general, los objetivos específicos y el alcance del sistema.

---

## 1.1. Título del Proyecto

Desarrollo de una plataforma web basada en tecnología Blockchain para la gestión, contratación y protección de propiedad intelectual en comisiones artísticas digitales.

---

## 1.2. Descripción del Problema e Interés

El crecimiento del mercado de arte digital a través de plataformas como VGen, Ko-fi y el uso de redes sociales ha impulsado la economía de los creadores independientes. Sin embargo, la descentralización del mercado por medio de redes sociales como X (anteriormente Twitter) y la irrupción de la Inteligencia Artificial, han generado una serie de dinámicas que afectan directamente a los artistas digitales y deterioran la confianza de los compradores.

### Vulnerabilidad de la propiedad intelectual y entrenamiento de IA
La publicación de bocetos y avances en plataformas tradicionales expone el trabajo a scraping masivo sin autorización para alimentar modelos de Inteligencia Artificial generativa. Además, la facilidad para duplicar archivos digitales impide que el cliente o el artista puedan demostrar la autenticidad y propiedad real de la obra original.

### Falta de trazabilidad y derechos de autor
En los canales actuales no existe un registro inmutable que certifique quién creó la obra, en qué fecha y bajo qué tipo de licencia (uso comercial o personal). Esto deja desprotegido al artista ante la reventa no autorizada y el plagio.

Esta situación evidencia la necesidad de una plataforma que no solo optimice el flujo de gestión de los encargos, sino que integre la tecnología blockchain (a través de contratos inteligentes y/o certificados de autenticidad) para garantizar la protección y la propiedad de las piezas artísticas.

![Flujograma](https://github.com/KegyllenArt-PPI/KegyllenArt/blob/main/docs/binarios/flujograma.png?raw=true)
---
## 1.3. Objetivo General

Desarrollar una plataforma web integral para la gestión, contratación y protección de comisiones artísticas digitales que utilice la tecnología blockchain a través de librerías Web3 (como ethers.js) y proveedores de nodos RPC para garantizar la autenticidad, trazabilidad y protección de la propiedad intelectual de las obras.

---

## 1.4. Objetivos Específicos

* **Analizar y definir** los requerimientos funcionales, técnicos y de arquitectura de información para la gestión de comisiones artísticas, determinando los estados del flujo de trabajo (solicitud, aceptación, entrega y confirmación) y protección de la propiedad intelectual.
* **Diseñar los Contratos Inteligentes (Smart Contracts)** para gestionar los cambios de estado de las comisiones y ejecutar el sellado de tiempo (timestamping) mediante el registro de la huella criptográfica (hash SHA-256) de las obras finales.
* **Desarrollar el frontend y backend** de la plataforma web utilizando tecnologías modernas que integren una interfaz intuitiva para clientes y artistas, desvinculada del procesamiento directo de pagos.
* **Integrar la plataforma web** con la infraestructura blockchain mediante librerías Web3 (como ethers.js) y proveedores de nodos RPC (como Alchemy) para permitir la comunicación bidireccional, lectura y firma de transacciones.
* **Implementar un módulo de gestión de identidades** y autenticación simplificado (mediante herramientas como Privy o Web3Auth) que permita a los usuarios firmar acuerdos y validar la propiedad de sus obras sin requerir conocimientos técnicos sobre criptomonedas.
* **Realizar pruebas de integración** y validación criptográfica en una red de pruebas (Testnet) para verificar el correcto funcionamiento del sellado de tiempo, la inmutabilidad de los datos y la usabilidad del sistema.

---

## 1.5. Alcance

Desarrollar una plataforma web integral basada en una arquitectura Web3 para gestionar, contratar y proteger comisiones artísticas digitales de creadores independientes, integrando la tecnología blockchain para la certificación inmutable de propiedad intelectual. 

El sistema abarcará los siguientes módulos funcionales:

* **Módulo de Gestión de Usuarios y Autenticación:** Registro y acceso simplificado con abstracción de monedero Web3.
* **Módulo de Protección de Propiedad Intelectual e Identidad Digital:** Generación y registro del hash SHA-256 en blockchain.
* **Módulo de Gestión de Comisiones:** Seguimiento completo de solicitudes, estados de entrega y confirmaciones entre artista y cliente.

## 1.6. Diseño de la Solución

### Arquitectura del Sistema
A continuación se presenta la arquitectura general que soporta la solución propuesta:

![Arquitectura del Sistema](https://github.com/KegyllenArt-PPI/KegyllenArt/blob/main/docs/binarios/arquitectura_kegyllen.png?raw=true)