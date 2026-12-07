# 🏦 CIB AI Engineering Lab

Pruebas de Concepto (PoCs) de Ingeniería de IA, Ciencia de Datos y Automatización aplicadas a **Banca Corporativa y de Inversión (Corporate & Investment Banking - CIB)**.

Este laboratorio es el **índice** de un portafolio de soluciones técnicas construidas bajo una metodología **Spec-First (Spec-Driven Development)** y flujos de **desarrollo asistido por IA**, demostrando cómo integrar modelos de lenguaje (LLMs) y procesamiento de datos en entornos bancarios regulados con control de riesgos, validación estricta y gobernanza *Human-in-the-loop*.

Cada PoC vive en **su propio repositorio**, es autocontenida (con su `SPEC.md`, `README.md`, tests y `docker-compose.yml`) y expone su propia API.

> **Aviso:** proyecto personal con fines formativos y de portfolio. No está afiliado a ninguna entidad financiera ni usa información interna. Todos los datos y documentos de ejemplo son **sintéticos o ficticios**.

---

## 📂 Portafolio de PoCs

| # | Repositorio | Caso de Uso en CIB | Stack Tecnológico | API | Estado |
| :-: | :--- | :--- | :--- | :-: | :-: |
| 01 | **[contract-risk-analyzer](https://github.com/LucPinheiro/contract-risk-analyzer)** | Triaje de contratos de préstamo corporativo: extracción estructurada de condiciones financieras, detección de cláusulas críticas y revisión humana obligatoria (*Human-in-the-loop*). | Python 3.11 · FastAPI · Streamlit · Pydantic v2 · Ollama (LLM local) · Pytest | `:8000` (UI `:8501`) | 🟢 Completado |
| 02 | **[pyspark-credit-exposure](https://github.com/LucPinheiro/pyspark-credit-exposure)** | Batch distribuido de exposición crediticia: EAD, pérdida esperada (EL) y concentración de riesgo por grupo y sector con alertas de gobernanza. | PySpark 3.5 · Spark SQL (Window Functions) · Parquet · FastAPI · Pytest | `:8001` | 🟢 Completado |
| 03 | **[cib-ai-assistants](https://github.com/LucPinheiro/cib-ai-assistants)** | 4 asistentes de IA (term sheets, Comité de Crédito, RFPs y code review) como *System Prompts* versionados con guardrails bancarios, listos para Gemini Gems, Custom GPTs o consola local. | Prompt Engineering · FastAPI · Pydantic v2 · Ollama · Pytest | `:8002` | 🟢 Completado |

### 🔗 Acceso rápido a los repositorios

- 📄 **Contract Risk Analyzer** → https://github.com/LucPinheiro/contract-risk-analyzer
- 📊 **PySpark Credit Exposure** → https://github.com/LucPinheiro/pyspark-credit-exposure
- 🤖 **CIB AI Assistants** → https://github.com/LucPinheiro/cib-ai-assistants

---

## 🛠️ Metodología de Trabajo y Stack Técnico

Este laboratorio refleja un flujo de ingeniería moderno orientado a la calidad del código, la trazabilidad y la velocidad de entrega:

* **Spec-Driven Development (SDD):** Cada proyecto parte de un archivo `SPEC.md` donde se definen los contratos de datos, reglas de negocio bancarias y criterios de aceptación antes de escribir código.
* **Desarrollo Asistido por IA:** Integración diaria de herramientas como **Cursor, Claude Code y GitHub Copilot** guiadas por reglas de contexto (`CLAUDE.md` / `.cursorrules`) para acelerar la generación de código modular y baterías de tests.
* **Productividad con Asistentes:** Uso avanzado de **Gemini (Gems/Skills)** y **ChatGPT (Custom GPTs)** para diseño de arquitectura, revisión de documentación financiera y resolución de problemas técnicos.
* **Gobernanza y Calidad:** Validación estricta de esquemas mediante **Pydantic v2**, arquitectura desacoplada con modos deterministas (*mock*) para entornos sin red o CI/CD, y pruebas automatizadas con **Pytest**.
* **Despliegue reproducible:** Cada PoC se levanta con **Docker Compose** en su propio puerto, de modo que las tres APIs pueden ejecutarse en paralelo.

---

## 🚀 Cómo explorar los proyectos

Clona el repositorio de la PoC que quieras probar y levántala con Docker Compose:

```bash
# 01 · Contract Risk Analyzer  → API http://localhost:8000/docs · UI http://localhost:8501
git clone https://github.com/LucPinheiro/contract-risk-analyzer.git
cd contract-risk-analyzer && docker compose up -d --build

# 02 · PySpark Credit Exposure → API http://localhost:8001/docs
git clone https://github.com/LucPinheiro/pyspark-credit-exposure.git
cd pyspark-credit-exposure && docker compose up -d --build

# 03 · CIB AI Assistants       → API http://localhost:8002/docs
git clone https://github.com/LucPinheiro/cib-ai-assistants.git
cd cib-ai-assistants && docker compose up -d --build
```

Cada repositorio documenta en su `README.md` el uso detallado, los endpoints y cómo ejecutar los tests.

---

## 👤 Perfil Técnico
* **Lenguajes y Datos:** Python, PySpark, SQL (con capacidad de adaptación a entornos R y Java).
* **Dominio:** Banca Corporativa y de Inversión (CIB), análisis de riesgo de crédito, cumplimiento normativo y transformación digital con IA Generativa.
