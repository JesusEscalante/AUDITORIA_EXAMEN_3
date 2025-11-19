# INFORME FINAL DE AUDITORÍA DE SISTEMAS

## CARÁTULA

**Entidad Auditada:** Corporate EPIS Pilot<br>
**Ubicación:** Tacna, Tacna, Tacna, Perú<br>
**Período auditado:** Desde: 19/11/2025 - Hasta 19/11/2025<br>
**Equipo Auditor:** Jesus H. Escalante Alanoca (Auditor)<br>
**Repositorio GitHub:** https://github.com/JesusEscalante/AUDITORIA_EXAMEN_3.git<br>
**Fecha del informe:** 19/11/2025<br>


## ÍNDICE

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)  
2. [Antecedentes](#2-antecedentes)  
3. [Objetivos de la Auditoría](#3-objetivos-de-la-auditoría)  
4. [Alcance de la Auditoría](#4-alcance-de-la-auditoría)  
5. [Normativa y Criterios de Evaluación](#5-normativa-y-criterios-de-evaluación)  
6. [Metodología y Enfoque](#6-metodología-y-enfoque)  
7. [Hallazgos y Observaciones](#7-hallazgos-y-observaciones)  
8. [Análisis de Riesgos](#8-análisis-de-riesgos)  
9. [Recomendaciones](#9-recomendaciones)  
10. [Conclusiones](#10-conclusiones)  
11. [Plan de Acción y Seguimiento](#11-plan-de-acción-y-seguimiento)  
12. [Anexos](#12-anexos)  



## 1. RESUMEN EJECUTIVO

La auditoría del sistema "Corporate EPIS Pilot" tuvo como objetivo evaluar la seguridad, eficiencia y cumplimiento normativo del asistente de IA conversacional para entornos empresariales. Se identificaron aspectos positivos en la arquitectura RAG y el enfoque local, pero se detectaron riesgos significativos en la gestión de datos personales, documentación de seguridad y configuración del modelo de IA. Se recomienda implementar medidas inmediatas para garantizar el cumplimiento de protección de datos y mejorar los controles de seguridad.



## 2. ANTECEDENTES

Corporate EPIS Pilot es un asistente de IA conversacional diseñado para entornos empresariales, que utiliza arquitectura RAG (Retrieval-Augmented Generation) para responder consultas de usuarios basándose en documentos internos. El sistema implementa un router de intenciones y flujos de conversación guiados para la resolución de problemas antes de crear tickets de soporte técnico. Opera 100% localmente usando Ollama y está preparado para despliegue en Docker y Kubernetes.

Auditoria Previa Examen U2.



## 3. OBJETIVOS DE LA AUDITORÍA

### Objetivo General:

Evaluar la efectividad de los controles de seguridad, la integridad de los datos y el cumplimiento normativo del sistema Corporate EPIS Pilot.

### Objetivos Específicos:
- Evaluar la seguridad de la información en el procesamiento de consultas de usuarios
- Verificar la integridad y disponibilidad de los datos en ChromaDB y SQLite
- Analizar el cumplimiento de normativas de protección de datos personales
- Revisar la gestión de accesos y autenticación
- Evaluar la continuidad del negocio mediante los mecanismos de creación de tickets
- Verificar la eficacia del flujo de solución de problemas


## 4. ALCANCE DE LA AUDITORÍA

### Ámbitos evaluados:

- Arquitectura tecnológica y componentes del sistema
- Procesamiento de datos y almacenamiento vectorial
- Flujos de conversación y gestión de tickets
- Seguridad de la información y datos personales
- Infraestructura de despliegue (Docker, Kubernetes)

### Sistemas incluidos:

- Backend FastAPI con LangChain
- Frontend React con Material-UI
- Bases de datos: ChromaDB y SQLite
- Modelo de IA: smollm:360m (en lugar de Llama 3.1)

### Periodo auditado: Desde: 19/11/2025 - Hasta 19/11/2025

## 5. NORMATIVA Y CRITERIOS DE EVALUACIÓN

- SO/IEC 27001:2022 - Seguridad de la información
- Ley de Protección de Datos Personales [local aplicable]
- COBIT 2019 - Gobierno de TI
- NIST Cybersecurity Framework
- Políticas internas de gestión de datos empresariales


## 6. METODOLOGÍA Y ENFOQUE

### Enfoque: Basado en riesgos y cumplimiento normativo

### Métodos aplicados:

- Revisión de documentación técnica y arquitectura
- Análisis de código fuente y configuración
- Pruebas de funcionalidad del flujo de conversación
- Evaluación de seguridad en el almacenamiento de datos
- Verificación de mecanismos de creación de tickets
- Análisis de la implementación RAG y gestión de documentos


## 7. HALLAZGOS Y OBSERVACIONES

### Hallazgo 1: Falta de documentación sobre protección de datos personales

Descripción: No se identificó documentación específica sobre el tratamiento de datos personales dentro de las conversaciones de usuarios.
Evidencia: Revisión de la documentación del proyecto y código fuente
Criticidad: Alto
Criterio vulnerado: Ley de Protección de Datos Personales
Causa y efecto: Falta de políticas claras puede generar incumplimiento normativo y sanciones

### Hallazgo 2: Configuración del modelo de IA no optimizada para producción

Descripción: Uso del modelo smollm:360m sin documentación de evaluación de rendimiento y precisión en entorno empresarial.
Evidencia: Configuración técnica y documentación del proyecto
Criticidad: Medio
Criterio vulnerado: COBIT 2019 - APO08 Gestión de servicios
Causa y efecto: Posible degradación en la calidad de respuestas y experiencia de usuario

### Hallazgo 3: Mecanismos de autenticación no especificados

Descripción: La documentación no especifica mecanismos de autenticación para el acceso al sistema.
Evidencia: Revisión de arquitectura y documentación técnica
Criticidad: Alto
Criterio vulnerado: ISO/IEC 27001:2022 - Control A.9.2.1
Causa y efecto: Riesgo de acceso no autorizado a información empresarial sensible

### Hallazgo 4: Falta de políticas de retención y eliminación de datos

Descripción: No se identificaron políticas definidas para la retención y eliminación de conversaciones y tickets.
Evidencia: Análisis de la gestión de datos en SQLite y ChromaDB
Criticidad: Medio
Criterio vulnerado: ISO/IEC 27001:2022 - Control A.8.3.1
Causa y efecto: Acumulación innecesaria de datos y posibles incumplimientos de GDPR/LGPD


## 8. ANÁLISIS DE RIESGOS

Evaluación del impacto y probabilidad de los riesgos identificados, asociados a los hallazgos encontrados.

| Hallazgo | Riesgo asociado | Impacto | Probabilidad | Nivel de Riesgo |
|----------|-----------------|---------|--------------|-----------------|
| 1     | Incumplimiento normativo en protección de datos   | Alto | Alto | Alto |
| 2     | Baja calidad en respuestas del asistente   | Medio | Media | Medio |
| 3     | Acceso no autorizado a información sensible   | Alto | Media | Alto |
| 4     | Acceso no autorizado a información sensible   | Medio | Alta | Medio |

## 9. RECOMENDACIONES

Recomendación 1: Desarrollar e implementar política de protección de datos personales que especifique el tratamiento de información en conversaciones.
Hallazgo vinculado: 1

Recomendación 2: Realizar evaluación de rendimiento del modelo smollm:360m y establecer métricas de calidad para respuestas.
Hallazgo vinculado: 2

Recomendación 3: Implementar sistema de autenticación robusto (OAuth2/SAML) integrado con directorio empresarial existente.
Hallazgo vinculado: 3

Recomendación 4: Establecer políticas de retención y procedimientos de eliminación segura de datos según clasificación de información.
Hallazgo vinculado: 4

Recomendación 5: Implementar logging y monitoreo de actividades de seguridad para detección de incidentes.
Hallazgo vinculado: 3


## 10. CONCLUSIONES

El sistema Corporate EPIS Pilot presenta una arquitectura técnica sólida con enfoque innovador en la resolución automatizada de problemas. Sin embargo, se identificaron deficiencias significativas en aspectos de seguridad y cumplimiento normativo que requieren atención inmediata. Los controles existentes son adecuados para la funcionalidad básica pero insuficientes para un entorno productivo empresarial. Se recomienda priorizar la implementación de controles de seguridad y protección de datos antes del despliegue en producción.


## 11. PLAN DE ACCIÓN Y SEGUIMIENTO

Propuesta de plan de acción acordado con la entidad auditada:

| Hallazgo | Recomendación | Responsable | Fecha Comprometida |
|----------|---------------|-------------|--------------------|
| 1 | Desarrollar política de protección de datos | Legal/TI | 19/11/2025 |
| 3 | Implementar sistema de autenticación | Seguridad TI | 19/11/2025 |
| 4 | Establecer políticas de retención | Gobierno de Datos | 19/11/2025 |
| 2 | Evaluar rendimiento del modelo | Data Science | 19/11/2025 |
| 3 | Implementar logging de seguridad | Seguridad TI | 19/11/2025 |

## 12. ANEXOS

### Anexo 1: Diagrama de Arquitectura Técnica Revisado
<img src="evidencias/diagrama.png" alt="Diagrama de Arquitectura Técnica" />

### Anexo 2: Matriz de Clasificación de Datos Propuesta
| Categoría de Datos | Nivel de Sensibilidad | Período de Retención | Acceso Autorizado | Medidas de Protección |
|--------------------|-----------------------|----------------------|-------------------|-----------------------|
| Conversaciones de usuarios | Medio | 6 meses | Usuario, Soporte TI | Encriptación en reposo, Acceso por roles |
| Tickets de soporte | Alto | 12 meses | Usuario, Administradores | Encriptación, Auditoría de acceso |
| Documentos corporativos | Alto | Permanente | Personal autorizado | Control de versiones, Backup |
| Logs de sistema | Bajo | 3 meses | Administradores | Rotación automática |
| Datos personales | Alto | 2 años (legal) | Usuario, Compliance | Anonimización, Derecho al olvido |

### Anexo 3: Especificaciones Técnicas del Modelo smollm:360m

#### Características del Modelo:

Arquitectura: Transformer-based
Parámetros: 360 millones
Contexto: 2048 tokens
Idiomas: Multilingüe (español/inglés priorizados)
Licencia: Open-source
Requisitos de Hardware:
 - RAM mínima: 8GB
 - RAM recomendada: 16GB
 - GPU: Opcional (acelera inferencia)

### Anexo 4: Codigo modificado para guardado SQLite


| Rol | Permisos | Acceso a Datos | Restricciones |
|-----|----------|----------------|---------------|
| Usuario Final | Consultas, Crear tickets | Propios datos | Sin acceso administrativo |
| Agente Soporte | Resolver tickets, Ver conversaciones | Datos asignados | Sin modificación de sistema |
| Administrador | Gestión usuarios, Configuración | Todos los datos | Acceso completo |
| Auditor | Solo lectura logs | Datos anonimizados | Sin modificación |

### Anexo 5: Codigo modificado para guardado SQLite

#### Codigo modificado
<img src="evidencias/anexo5_1.png" alt="Codigo modificado" />

#### Archivo creado
<img src="evidencias/anexo5_2.png" alt="Archivo creado" />

#### Contenido tickets.db
<img src="evidencias/anexo5_3.png" alt="Contenido tickets.db" />

### Anexo 6: Ticket guardado en base de datos Docker

<img src="evidencias/anexo6.png" alt="Base de datos Docker" />

### Anexo 7: Codigo modificado para cambio de modelo para OllamaLLM

<img src="evidencias/anexo7.png" alt="Base de datos Docker" />