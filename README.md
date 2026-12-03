# 🏦 CIB AI Engineering Lab

Pruebas de Concepto (PoCs) de Ingeniería de IA, Ciencia de Datos y Automatización aplicadas a **Banca Corporativa y de Inversión (Corporate & Investment Banking - CIB)**.

Este repositorio recoge soluciones técnicas construidas bajo una metodología **Spec-First (Spec-Driven Development)** y flujos de **desarrollo asistido por IA**, demostrando cómo integrar modelos de lenguaje (LLMs) y procesamiento de datos en entornos bancarios regulados con control de riesgos, validación estricta y gobernanza *Human-in-the-loop*.

---

## 📂 Estructura del Portafolio (PoCs)

| Proyecto | Stack Tecnológico | Caso de Uso en CIB | Estado |
| :--- | :--- | :--- | :--- |
| **[`01-contract-risk-analyzer`](./01-contract-risk-analyzer)** | Python 3.11, FastAPI, Pydantic v2, Pytest, LLMs (Gemini/OpenAI/Anthropic) | Extracción estructurada de condiciones financieras, detección de cláusulas críticas y regla de gobernanza (*Human-in-the-loop* > 1M €). | 🟢 En desarrollo |
| **[`02-pyspark-credit-exposure`](./02-pyspark-credit-exposure)** | Python, PySpark, SQL | Pipeline distribuido para cálculo de exposición crediticia, agregación de garantías y detección de concentración de riesgo por contraparte. | 🟡 Planificado |
| **[`03-cib-ai-assistants`](./03-cib-ai-assistants)** | Gemini Gems, Custom GPTs, Prompt Engineering | Colección de asistentes especializados y *system prompts* para análisis de *term sheets*, resumen de comités de crédito y productividad técnica. | 🟡 Planificado |

---

## 🛠️ Metodología de Trabajo y Stack Técnico

Este laboratorio refleja un flujo de ingeniería moderno orientado a la calidad del código, la trazabilidad y la velocidad de entrega:

* **Spec-Driven Development (SDD):** Cada proyecto parte de un archivo `SPEC.md` donde se definen los contratos de datos, reglas de negocio bancarias y criterios de aceptación antes de escribir código.
* **Desarrollo Asistido por IA:** Integración diaria de herramientas como **Cursor, Claude Code y GitHub Copilot** guiadas por reglas de contexto (`CLAUDE.md` / `.cursorrules`) para acelerar la generación de código modular y baterías de tests.
* **Productividad con Asistentes:** Uso avanzado de **Gemini (Gems/Skills)** y **ChatGPT (Custom GPTs)** para diseño de arquitectura, revisión de documentación financiera y resolución de problemas técnicos.
* **Gobernanza y Calidad:** Validación estricta de esquemas mediante **Pydantic v2**, arquitectura desacoplada con modos deterministas (*mock*) para entornos sin red o CI/CD, y pruebas automatizadas con **Pytest**.

---

## 🚀 Cómo explorar los proyectos

Cada carpeta es autocontenida y cuenta con su propio archivo `SPEC.md`, `README.md` y gestión de dependencias:

```bash
# Clonar el repositorio
git clone https://github.com
cd cib-ai-engineering-lab

# Entrar en la primera PoC
cd 01-contract-risk-analyzer
```

---

## 👤 Perfil Técnico
* **Lenguajes y Datos:** Python, PySpark, SQL (con capacidad de adaptación a entornos R y Java).
* **Dominio:** Banca Corporativa y de Inversión (CIB), análisis de riesgo de crédito, cumplimiento normativo y transformación digital con IA Generativa.
