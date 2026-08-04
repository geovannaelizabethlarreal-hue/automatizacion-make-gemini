AURA Activewear - Sistema Automático de Atención al Cliente y Contingencia con IA

Este repositorio contiene la arquitectura técnica, configuración y respaldo del flujo automatizado de atención al cliente desarrollado para AURA Activewear. El sistema integra Gmail, Airtable y Google Gemini A* mediante Make (Integromat) para procesar, auditar y responder consultas de forma inteligente, incluyendo mecanismos automáticos de gestión de errores.

---

Identidad Visual

---

Arquitectura del Sistema

El flujo consta de una arquitectura resiliente compuesta por las siguientes fases:
1. Disparador (Trigger): Captura de emails entrantes en Gmail.
2. Persistencia Inicial: Registro del mensaje entrante en Airtable (`Interacciones`).
3. Procesamiento IA: Análisis y generación de respuesta mediante el modelo Google Gemini AI.
4. Enrutamiento y Evaluación: Validación del procesamiento exitoso de la IA.
5. Manejo de Errores y Alerta: En caso de fallo o respuesta vacía, se activa un flujo de contingencia que envía una notificación de alerta para revisión humana.
6. Actualización de Registro: Guardado final de la respuesta generada en Airtable.

Diagrama del Flujo Lógico
![Mapa de Arquitectura Lógica](./assets/arquitectura.png)

---
Enlaces Públicos a Entregables

* Link Público a la Base de Datos (Airtable - Modo Lectura): https://airtable.com/invite/l?inviteId=invrR8RaXgAXRvXe6&inviteToken=9fe2fa5106e23ebea4351364c53fd06116515ed471b185f93c92ecfc3fcfb30a&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts

---
Gobernanza de Datos y Cumplimiento Normativo (GDPR / IA Act)

Para garantizar la protección de datos y el cumplimiento de los marcos normativos vigentes (GDPR e IA Act), el sistema aplica un principio de minimización de datos, recolectando únicamente los campos de contacto y consulta estrictamente necesarios para procesar la atención al cliente. Adicionalmente, implementa un esquema Human-in-the-Loop (HITL) como punto de revisión humana obligatoria antes de emitir respuestas en escenarios de alta incertidumbre o fallo, protegiendo la reputación y la privacidad del usuario. Finalmente, se establece una política de retención limitada, donde las interacciones almacenadas en Airtable son auditadas periódicamente para su depuración.

Archivos del Repositorio

* README.md: Documentación principal del proyecto.
* blueprint.json: Archivo de respaldo (blueprint) exportado directamente desde Make.
* arquitectura.png`: Diagrama de flujo de la arquitectura técnica.
* pdf: con resumen de todo el trabajo que se realizó.
(NO REALICE VIDEO, YA QUE LA PROFE INDICO QUE NO ERA NECESARIO)
---

Información del Proyecto

* Proyecto: Sistema de Automatización de Atención al Cliente con IA
* Marca: AURA Activewear
* Desarrollado por: Geovanna Larreal
* Fecha: Agosto 2026
