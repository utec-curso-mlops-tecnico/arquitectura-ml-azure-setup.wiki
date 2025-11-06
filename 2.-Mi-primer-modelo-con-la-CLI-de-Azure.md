## Proyecto de Machine Learning - Clasificación Iris

### 1 Crear Directorio del Proyecto

```bash
# Crear estructura de directorios
mkdir -p azure-ml-project/src
cd azure-ml-project
```

---

### 2 Crear Script de Entrenamiento

```bash
# Crear archivo train.py
cat > src/train.py << 'EOF'
"""
Script de entrenamiento - Clasificación de Iris
Demuestra: MLflow tracking, logging de métricas, registro de modelos
"""
import argparse
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, f1_score, confusion_matrix
import mlflow
import mlflow.sklearn
import json

# Argumentos
parser = argparse.ArgumentParser()
parser.add_argument("--n_estimators", type=int, default=100)
parser.add_argument("--max_depth", type=int, default=5)
args = parser.parse_args()

print("="*80)
print("INICIANDO ENTRENAMIENTO - IRIS CLASSIFICATION")
print("="*80)

# 1. CARGAR DATOS
print("\n[1/5] Cargando datos...")
iris = load_iris()
X = pd.DataFrame(iris.data, columns=iris.feature_names)
y = pd.Series(iris.target, name='target')
print(f"   ✓ Dataset: {X.shape[0]} muestras, {X.shape[1]} características")

# 2. SPLIT DATOS
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
print(f"   ✓ Train: {len(X_train)} | Test: {len(X_test)}")

# 3. INICIAR MLFLOW
mlflow.start_run()
print("\n[2/5] Logging de parámetros...")
mlflow.log_param("n_estimators", args.n_estimators)
mlflow.log_param("max_depth", args.max_depth)
mlflow.log_param("train_size", len(X_train))
mlflow.log_param("test_size", len(X_test))
print(f"   ✓ Parámetros: n_estimators={args.n_estimators}, max_depth={args.max_depth}")

# 4. ENTRENAR MODELO
print("\n[3/5] Entrenando modelo...")
model = RandomForestClassifier(
    n_estimators=args.n_estimators,
    max_depth=args.max_depth,
    random_state=42
)
model.fit(X_train, y_train)
print("   ✓ Modelo entrenado")

# 5. EVALUAR
print("\n[4/5] Evaluando modelo...")
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred, average='weighted')
conf_matrix = confusion_matrix(y_test, y_pred)

mlflow.log_metric("accuracy", accuracy)
mlflow.log_metric("f1_score", f1)
print(f"   ✓ Accuracy: {accuracy:.4f}")
print(f"   ✓ F1 Score: {f1:.4f}")

# Guardar confusion matrix
conf_matrix_dict = {
    "confusion_matrix": conf_matrix.tolist(),
    "labels": iris.target_names.tolist()
}
with open("confusion_matrix.json", "w") as f:
    json.dump(conf_matrix_dict, f)
mlflow.log_artifact("confusion_matrix.json")

# 6. REGISTRAR MODELO
print("\n[5/5] Registrando modelo...")
mlflow.sklearn.log_model(
    model,
    "model",
    registered_model_name="iris_classifier"
)
print("   ✓ Modelo registrado en Model Registry")

mlflow.end_run()
print("\n" + "="*80)
print("ENTRENAMIENTO COMPLETADO ✓")
print("="*80)
EOF
```

**Explicación del script**:
- **MLflow tracking**: Registra parámetros, métricas y artefactos
- **Reproducibilidad**: Todos los experimentos quedan documentados
- **Model Registry**: Versionado automático de modelos

---

### 3 Crear Archivo de Entorno

```bash
# Crear conda_env.yml
cat > conda_env.yml << 'EOF'
name: sklearn-env
channels:
  - conda-forge
dependencies:
  - python=3.9
  - pip
  - pip:
    - scikit-learn==1.3.0
    - pandas==2.0.3
    - mlflow==2.8.0
    - azureml-mlflow==1.53.0
EOF
```

**Explicación**: Define el entorno de Python con todas las dependencias necesarias.

---

### 4 Crear Job Configuration

```bash
# Crear job.yml
cat > job.yml << EOF
\$schema: https://azuremlschemas.azureedge.net/latest/commandJob.schema.json
code: ./src
command: >-
  python train.py
  --n_estimators \${{inputs.n_estimators}}
  --max_depth \${{inputs.max_depth}}
environment:
  image: mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04
  conda_file: conda_env.yml
compute: azureml:cpu-cluster
experiment_name: iris_classification
display_name: iris-training-run
inputs:
  n_estimators:
    type: integer
    default: 100
  max_estimators:
    type: integer
    default: 5
EOF
```

**Explicación**:
- **code**: Directorio con el código fuente
- **command**: Comando a ejecutar en el cómputo remoto
- **environment**: Imagen base + dependencias
- **compute**: Dónde ejecutar (cpu-cluster)
- **inputs**: Parámetros configurables

---

### 5 Ejecutar Job de Entrenamiento

```bash
# Enviar job a Azure ML
az ml job create --file job.yml
```

**Qué sucede**:
1. Azure ML empaqueta el código y entorno
2. Escala el compute cluster (0 → 1 nodo)
3. Ejecuta el entrenamiento
4. Registra métricas en MLflow
5. Guarda artefactos en Storage
6. Escala el cluster de vuelta (1 → 0)

---

### 6 Monitorear el Job

```bash
# Listar jobs recientes
az ml job list --output table

# Ver detalles de un job específico (reemplaza JOB_NAME)
az ml job show --name <JOB_NAME>

# Ver logs en tiempo real
az ml job stream --name <JOB_NAME>
```

**También puedes monitorear en Azure ML Studio**:
```
https://ml.azure.com
```

---

### 7 Experimentar con Hiperparámetros

```bash
# Ejecutar con diferentes parámetros
az ml job create --file job.yml \
  --set inputs.n_estimators=200 \
  --set inputs.max_depth=10

# Otro experimento
az ml job create --file job.yml \
  --set inputs.n_estimators=50 \
  --set inputs.max_depth=3
```

**Explicación**: Compara múltiples configuraciones para encontrar la mejor.

---

## Parte 2: Model Registry y Despliegue

### 2.1 Listar Modelos Registrados

```bash
# Ver modelos en el registry
az ml model list --output table

# Ver versiones de un modelo específico
az ml model list --name iris_classifier --output table
```

**Servicio**: Azure ML Model Registry  
**Rol**: Versionado y gestión del ciclo de vida de modelos  
**Beneficios**:
- Versionado automático
- Lineage (qué datos/código generó el modelo)
- Tags y descripciones
- Promoción entre ambientes (dev → staging → prod)

---

### 2.2 Descargar Modelo Localmente

```bash
# Descargar la última versión del modelo
az ml model download \
  --name iris_classifier \
  --version 1 \
  --download-path ./models
```

---

### 2.3 Crear Endpoint para Despliegue (Opcional)

```bash
# Crear endpoint.yml
cat > endpoint.yml << 'EOF'
$schema: https://azuremlschemas.azureedge.net/latest/managedOnlineEndpoint.schema.json
name: iris-endpoint
auth_mode: key
EOF

# Crear el endpoint
az ml online-endpoint create --file endpoint.yml
```

**Servicio**: Azure ML Online Endpoint  
**Rol**: Servir modelos como API REST  
**Características**:
- Auto-scaling
- Autenticación integrada
- Monitoreo con Application Insights
- Blue/green deployments

---

## Parte 3: Monitoreo y Análisis

### 3.1 Ver Métricas en Application Insights

```bash
# Obtener ID de Application Insights
APP_INSIGHTS_ID=$(az monitor app-insights component show \
  --app $APP_INSIGHTS_NAME \
  --resource-group $RESOURCE_GROUP \
  --query id -o tsv)

# Ver métricas recientes
az monitor metrics list \
  --resource $APP_INSIGHTS_ID \
  --metric requests/count \
  --output table
```

**Métricas disponibles**:
- Requests/second
- Response time
- Failure rate
- Custom metrics (las que logees)

---

### 3.2 Ver Logs

```bash
# Ver logs de Application Insights (requiere query)
az monitor app-insights query \
  --app $APP_INSIGHTS_NAME \
  --resource-group $RESOURCE_GROUP \
  --analytics-query "traces | take 50" \
  --output table
```

---