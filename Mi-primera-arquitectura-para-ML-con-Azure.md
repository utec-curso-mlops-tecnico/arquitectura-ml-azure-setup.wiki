# Arquitectura de Machine Learning en Azure - Guía Práctica

## Objetivo
Crear una arquitectura completa end-to-end para Machine Learning en Azure utilizando la CLI de Azure, cumpliendo con requisitos de:
- ✅ Almacenamiento
- ✅ Modelamiento
- ✅ Monitoreo
- ✅ Seguridad

---

## Requisitos Previos

1. **Cuenta de Azure gratuita**: https://azure.microsoft.com/free/
2. **Azure CLI instalada**: https://docs.microsoft.com/cli/azure/install-azure-cli
3. **Verificar instalación**:
   ```bash
   az --version
   ```

---

## Parte 1: Configuración Inicial

### 1.1 Autenticación en Azure

```bash
# Iniciar sesión en Azure (abrirá el navegador)
az login

# Si tienes múltiples tenants, usa device code:
az login --use-device-code
```

**Explicación**: Autentica tu identidad en Azure para poder ejecutar comandos y crear recursos.

---

### 1.2 Configurar Variables de Entorno

```bash
# Define las variables para tu proyecto (MODIFICA ESTOS VALORES)
SUBSCRIPTION_ID="tu-subscription-id-aqui"
RESOURCE_GROUP="rg-mlops-demo"
LOCATION="eastus"
WORKSPACE_NAME="mlw-demo"
STORAGE_ACCOUNT="stmlopsdemo$(date +%s)"  # Añade timestamp para unicidad
KEYVAULT_NAME="kv-mlops-$(date +%s)"
APP_INSIGHTS_NAME="appi-mlops-demo"
CONTAINER_REGISTRY="crmlops$(date +%s)"
```

**Explicación**: Establece variables reutilizables para mantener consistencia en los comandos.

---

### 1.3 Configurar Suscripción Activa

```bash
# Establecer la suscripción que usarás
az account set --subscription $SUBSCRIPTION_ID

# Verificar la configuración
az account show --output table
```

**Explicación**: Define qué suscripción de Azure se usará para facturación y gestión de recursos.

---

## Parte 2: Crear Infraestructura Base

### 2.1 Crear Resource Group

```bash
# Crear grupo de recursos
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION
```

**Servicio**: Azure Resource Group  
**Rol**: Contenedor lógico que agrupa todos los recursos del proyecto  
**Beneficio**: Facilita la gestión, facturación y eliminación de recursos como unidad

---

### 2.2 Crear Storage Account (Almacenamiento)

```bash
# Crear cuenta de almacenamiento
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2
```

**Servicio**: Azure Storage Account  
**Rol**: Almacenamiento de datos, datasets, modelos y artefactos  
**SKU**: Standard_LRS (Locally Redundant Storage) - Económico para cuenta gratuita  
**Componentes**:
- Blobs: Datos no estructurados (datasets, modelos)
- Files: Compartir archivos entre cómputos
- Tables/Queues: Metadatos y coordinación

---

### 2.3 Crear Contenedores de Almacenamiento

```bash
# Crear contenedor para datasets
az storage container create \
  --name datasets \
  --account-name $STORAGE_ACCOUNT

# Crear contenedor para modelos
az storage container create \
  --name models \
  --account-name $STORAGE_ACCOUNT

# Crear contenedor para experimentos
az storage container create \
  --name experiments \
  --account-name $STORAGE_ACCOUNT
```

**Explicación**: 
- `datasets`: Almacena datos de entrenamiento y validación
- `models`: Guarda modelos entrenados y artefactos
- `experiments`: Logs y resultados de experimentos

---

## Parte 3: Seguridad

### 3.1 Crear Key Vault

```bash
# Crear Azure Key Vault
az keyvault create \
  --name $KEYVAULT_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION
```

**Servicio**: Azure Key Vault  
**Rol**: Gestión centralizada y segura de secretos, claves y certificados  
**Casos de uso**:
- Credenciales de bases de datos
- API keys de servicios externos
- Connection strings
- Certificados SSL/TLS

---

### 3.2 Guardar Secretos en Key Vault

```bash
# Obtener la clave de la Storage Account
STORAGE_KEY=$(az storage account keys list \
  --account-name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --query [0].value -o tsv)

# Guardar la clave como secreto
az keyvault secret set \
  --vault-name $KEYVAULT_NAME \
  --name storage-key \
  --value $STORAGE_KEY

# Recordemos que Azure gestiona acceso por ROLES

# Configurar permisos (IMPORTANTE)
USER_ID=$(az ad signed-in-user show --query id -o tsv)

az keyvault set-policy \
  --name $KEYVAULT_NAME \
  --object-id $USER_ID \
  --secret-permissions get list set delete

# Obtener la clave
STORAGE_KEY=$(az storage account keys list \
  --account-name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --query [0].value -o tsv)

# Guardar Secreto
az keyvault secret set \
  --vault-name $KEYVAULT_NAME \
  --name storage-key \
  --value $STORAGE_KEY

# Verificar que se guardó
az keyvault secret list --vault-name $KEYVAULT_NAME --output table


## Parte 4: Monitoreo

### 4.1 Registrar Proveedor de Insights

```bash
# Registrar el proveedor de Microsoft Insights
az provider register --namespace Microsoft.Insights

# Verificar registro (puede tomar 1-2 minutos)
az provider show --namespace Microsoft.Insights --query "registrationState"
```

**Explicación**: Habilita el servicio de monitoreo en tu suscripción.

---

### 4.2 Crear Application Insights

```bash
# Crear Application Insights
az monitor app-insights component create \
  --app $APP_INSIGHTS_NAME \
  --location $LOCATION \
  --resource-group $RESOURCE_GROUP \
  --kind web
```

**Servicio**: Azure Application Insights  
**Rol**: Monitoreo de rendimiento, logs y telemetría de aplicaciones  
**Métricas capturadas**:
- Tiempos de respuesta de modelos
- Volumen de predicciones
- Errores y excepciones
- Uso de recursos
- Dependencias externas

---

## Parte 5: Container Registry (Opcional)

### 5.1 Crear Azure Container Registry

```bash
# Crear ACR para imágenes Docker personalizadas
az acr create \
  --name $CONTAINER_REGISTRY \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Basic
```

**Servicio**: Azure Container Registry  
**Rol**: Almacenar imágenes Docker para entornos de ML personalizados  
**Casos de uso**:
- Dependencias Python específicas
- Librerías compiladas (C++, CUDA)
- Herramientas de preprocessing personalizadas
- SKU Basic: Suficiente para desarrollo y pruebas

---

## Parte 6: Azure Machine Learning Workspace

### 6.1 Instalar Extensión de Azure ML

```bash
# Instalar/actualizar la extensión de Azure ML CLI v2
az extension add --name ml --yes
az extension update --name ml
```

**Explicación**: Añade comandos específicos de Azure Machine Learning a la CLI.

---

### 6.2 Crear ML Workspace

```bash
# Crear Azure ML Workspace
az ml workspace create \
  --name $WORKSPACE_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION
```

**Servicio**: Azure Machine Learning Workspace  
**Rol**: Hub central que orquesta todo el ciclo de vida de ML  
**Integra automáticamente**:
- Storage Account (creado automáticamente o usa el existente)
- Key Vault
- Application Insights
- Container Registry

**Componentes**:
- Experiments: Tracking de entrenamientos
- Datasets: Versionado de datos
- Models: Registro y versionado de modelos
- Endpoints: Despliegue de modelos
- Pipelines: Orquestación de workflows

---

### 6.3 Configurar Workspace por Defecto

```bash
# Establecer workspace y resource group por defecto
az configure --defaults \
  group=$RESOURCE_GROUP \
  workspace=$WORKSPACE_NAME \
  location=$LOCATION
```

**Explicación**: Evita tener que especificar `--resource-group` y `--workspace` en cada comando.

---

## Parte 7: Recursos de Cómputo

### 7.1 Crear Compute Instance (Desarrollo)

```bash
# Crear instancia de cómputo para desarrollo
az ml compute create \
  --name ci-mlops-demo \
  --type ComputeInstance \
  --size Standard_DS3_v2
```

**Servicio**: Azure ML Compute Instance  
**Rol**: Máquina virtual administrada para desarrollo interactivo  
**Características**:
- Pre-configurada con herramientas de ML (Jupyter, VS Code)
- Acceso a terminal y notebooks
- Auto-shutdown para ahorrar costos
- **Size**: Standard_DS3_v2 (4 cores, 14GB RAM) - Adecuado para cuenta gratuita
- **Costo**: ~$0.27/hora (IMPORTANTE: Apagar cuando no uses)

---

### 7.2 Crear Compute Cluster (Entrenamiento)

```bash
# Crear cluster de cómputo escalable
az ml compute create \
  --name cpu-cluster \
  --type AmlCompute \
  --size Standard_DS3_v2 \
  --min-instances 0 \
  --max-instances 4
```

**Servicio**: Azure ML Compute Cluster  
**Rol**: Cluster escalable para entrenamientos batch y distribuidos  
**Configuración**:
- **min-instances**: 0 (no cuesta cuando está idle)
- **max-instances**: 4 (límite para cuenta gratuita)
- **Escala automática**: Crece/decrece según demanda
- **Casos de uso**:
  - Entrenamientos largos
  - Hyperparameter tuning
  - Procesamiento paralelo de datos
  - Entrenamiento distribuido

---

### 7.3 Listar Recursos de Cómputo

```bash
# Ver todos los recursos de cómputo
az ml compute list --output table

# Ver detalles de un cómputo específico
az ml compute show --name cpu-cluster
```

---

## Parte 8: Crear Datastore Personalizado

### 8.1 Crear Archivo de Configuración

```bash
# Crear archivo datastore.yml
cat > datastore.yml << EOF
\$schema: https://azuremlschemas.azureedge.net/latest/azureBlob.schema.json
name: project_datastore
type: azure_blob
account_name: $STORAGE_ACCOUNT
container_name: datasets
credentials:
  account_key: $STORAGE_KEY
description: Datastore para datasets del proyecto
EOF
```

**Explicación**: Define la conexión entre Azure ML y Storage Account.

---

### 8.2 Crear Datastore

```bash
# Registrar el datastore
az ml datastore create --file datastore.yml
```

**Servicio**: Azure ML Datastore  
**Rol**: Abstracción que conecta Azure ML con fuentes de datos  
**Beneficios**:
- Acceso transparente a datos desde código de entrenamiento
- Credenciales manejadas por Azure ML (no en código)
- Soporte para múltiples fuentes (Blob, ADLS, SQL, etc.)

---

## Parte 9: Verificación de la Arquitectura

### 9.1 Listar Todos los Recursos

```bash
# Ver todos los recursos creados en el Resource Group
az resource list \
  --resource-group $RESOURCE_GROUP \
  --output table
```

---

### 9.2 Ver Detalles del Workspace

```bash
# Información del workspace
az ml workspace show \
  --name $WORKSPACE_NAME \
  --output yaml
```

## Parte 10: Gestión de Costos

### 10.1 Apagar Compute Instance

```bash
# Detener compute instance para ahorrar costos
az ml compute stop --name compute-dev

# Iniciar cuando lo necesites
az ml compute start --name compute-dev
```

**IMPORTANTE**: El Compute Instance cuesta ~$0.27/hora. ¡Apágalo cuando no lo uses!

---

### 10.2 Ver Estado de Cómputos

```bash
# Ver estado de todos los cómputos
az ml compute list --output table
```

---

### 10.3 Configurar Auto-Shutdown

```bash
# El Compute Instance puede configurarse para apagarse automáticamente
az ml compute update \
  --name compute-dev \
  --idle-time-before-shutdown 30
```

**Explicación**: Se apaga automáticamente tras 30 minutos de inactividad.

---

## Parte 11: Limpieza de Recursos

### 11.1 Eliminar Recursos Específicos

```bash
# Eliminar compute instance
az ml compute delete --name compute-dev --yes

# Eliminar compute cluster
az ml compute delete --name cpu-cluster --yes

# Eliminar endpoint (si lo creaste)
az ml online-endpoint delete --name iris-endpoint --yes
```

---

### 11.2 Eliminar Todo el Resource Group

```bash
# ⚠️ CUIDADO: Esto elimina TODOS los recursos
az group delete \
  --name $RESOURCE_GROUP \
  --yes \
  --no-wait
```

**Explicación**: Elimina todo lo creado en esta guía. Úsalo solo cuando termines.

---

## Resumen de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                  AZURE MACHINE LEARNING WORKSPACE               │
│                                                                  │
│  ┌────────────────┐   ┌────────────────┐   ┌────────────────┐ │
│  │    Compute     │──▶│   Training     │──▶│     Model      │ │
│  │    Cluster     │   │   Pipeline     │   │   Registry     │ │
│  │  (cpu-cluster) │   │  (MLflow)      │   │ (Versioning)   │ │
│  └────────────────┘   └────────────────┘   └────────────────┘ │
│           │                    │                    │           │
└───────────┼────────────────────┼────────────────────┼───────────┘
            │                    │                    │
            ▼                    ▼                    ▼
   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
   │    Storage     │   │  Application   │   │   Key Vault    │
   │    Account     │   │    Insights    │   │   (Secrets)    │
   │  (Datasets,    │   │  (Monitoring)  │   │ (Credentials)  │
   │   Models)      │   │                 │   │                │
   └────────────────┘   └────────────────┘   └────────────────┘
```

---

## Servicios Creados y sus Roles

| Servicio | Rol en ML | Costo (Cuenta Gratuita) |
|----------|-----------|-------------------------|
| **Resource Group** | Contenedor de recursos | Gratis |
| **Storage Account** | Almacenamiento de datos/modelos | Primeros 5GB gratis |
| **Key Vault** | Gestión de secretos | 10K ops/mes gratis |
| **Application Insights** | Monitoreo y telemetría | 5GB/mes gratis |
| **Container Registry** | Imágenes Docker | Basic: incluido |
| **ML Workspace** | Hub central de ML | Gratis (pagas por cómputo) |
| **Compute Instance** | Desarrollo interactivo | ~$0.27/hora (APAGAR) |
| **Compute Cluster** | Entrenamiento escalable | $0 cuando idle |

---

## Mejores Prácticas

### ✅ Seguridad
- Usa Key Vault para credenciales
- Habilita RBAC (Role-Based Access Control)
- No expongas claves en código

### ✅ Costos
- Apaga Compute Instances cuando no uses
- Usa min_instances=0 en Compute Clusters
- Monitorea costos regularmente

### ✅ MLOps
- Versiona datos y modelos
- Usa MLflow para tracking
- Automatiza con pipelines

### ✅ Reproducibilidad
- Define entornos con conda/docker
- Parametriza experimentos
- Documenta configuraciones

---

## Recursos Adicionales

- **Azure ML Documentation**: https://docs.microsoft.com/azure/machine-learning
- **Azure ML CLI Reference**: https://docs.microsoft.com/cli/azure/ml
- **MLflow Documentation**: https://mlflow.org/docs/latest/index.html
- **Azure Free Account**: https://azure.microsoft.com/free

---

## Troubleshooting

### Error: "Subscription not found"
```bash
az account list --output table
az account set --subscription <SUBSCRIPTION_ID>
```

### Error: "Resource already exists"
```bash
# Añade timestamp a nombres únicos
STORAGE_ACCOUNT="stmlops$(date +%s)"
```

### Error: "Quota exceeded"
```bash
# Verifica cuotas de tu región
az vm list-usage --location $LOCATION --output table
```

### Compute cluster no escala
```bash
# Verifica estado del cluster
az ml compute show --name cpu-cluster
# Verifica cuotas
az ml quota list --location $LOCATION
```

---

## Comandos de Verificación Rápida

```bash
# Ver todos los recursos
az resource list --resource-group $RESOURCE_GROUP --output table

# Ver workspace
az ml workspace show --name $WORKSPACE_NAME

# Ver cómputos
az ml compute list --output table

# Ver jobs
az ml job list --output table

# Ver modelos
az ml model list --output table

# Ver datastores
az ml datastore list --output table
```

---

**Fin de la Guía** 🎉

Esta arquitectura te permite desarrollar proyectos de Machine Learning end-to-end con:
- ✅ Escalabilidad
- ✅ Reproducibilidad
- ✅ Monitoreo
- ✅ Seguridad
- ✅ Control de costos