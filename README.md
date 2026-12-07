# Evaluación Final Transversal (EFT) — ISY0101
## Agente Inteligente con RAG, Memoria y Observabilidad — Aseguradora del Pacífico

**Asignatura:** Ingeniería de Soluciones con Inteligencia Artificial (`ISY0101`)  
**Integrantes:** Iván Santander Sardá y Luciano Godoy  

---

## 1. Descripción del Proyecto
Solución integral basada en agentes de IA para **Aseguradora del Pacífico**, desarrollada con **LangGraph**, **Groq (`openai/gpt-oss-20b`)**, **FAISS** y **Streamlit**. El sistema automatiza consultas normativas sobre pólizas (combinando documentos internos y normativa externa CMF), consulta de estado de clientes, registro de solicitudes de modificación con memoria multi-turno (`MemorySaver`) y trazabilidad con métricas de observabilidad y protección de datos personales.

---

## 2. Estructura de Entregables
```text
EFT_ISY0101/
├── README.md                                          # Guía rápida de instalación y ejecución
├── Informe_Tecnico_EFT_ISY0101_Aseguradora_Pacifico.pdf # Informe técnico académico
├── EFT_ISY0101_Agente_Aseguradora_Pacifico.ipynb      # Notebook ejecutable (Colab / Jupyter)
└── logs/
    └── observability_traces.jsonl                     # Trazas anonimizadas de ejecución
```

---

## 3. Cómo Ejecutar el Código

### Opción A: En Google Colab (Recomendada para la entrega)
1. Abre [Google Colab](https://colab.research.google.com/) y selecciona **Archivo $\rightarrow$ Subir cuaderno**.
2. Sube el archivo `EFT_ISY0101_Agente_Aseguradora_Pacifico.ipynb`.
3. En el panel izquierdo (ícono de llave **Secrets**), agrega una variable llamada `GROQ_API_KEY` con tu clave de Groq y activa el acceso al cuaderno.
4. Ejecuta todas las celdas en orden (**Entorno de ejecución $\rightarrow$ Ejecutar todas**).

### Opción B: Ejecución Local (Jupyter / VS Code)
1. **Crear y activar entorno virtual:**
   ```bash
   python -m venv .venv
   # En Windows:
   .\.venv\Scripts\Activate.ps1
   # En macOS/Linux:
   source .venv/bin/activate
   ```
2. **Instalar dependencias:**
   ```bash
   pip install langchain langchain-groq langchain-community langchain-huggingface sentence-transformers faiss-cpu python-dotenv langgraph pandas matplotlib
   ```
3. **Configurar credencial:** Crea un archivo `.env` en la raíz con:
   ```env
   GROQ_API_KEY=gsk_tu_clave_aqui
   ```
4. **Abrir y ejecutar el notebook** `EFT_ISY0101_Agente_Aseguradora_Pacifico.ipynb`.

---

## 4. Seguridad y Privacidad
* Las credenciales se gestionan mediante variables de entorno (`.env` o Colab *Secrets*), sin exponerse en el código fuente.
* Antes de guardar registros en `logs/observability_traces.jsonl`, los datos sensibles de clientes y pólizas se enmascaran automáticamente bajo la etiqueta `[DATO_OCULTO]`.
