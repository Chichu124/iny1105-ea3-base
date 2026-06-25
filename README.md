# Evaluación Parcial N°3 - Infraestructura de Aplicaciones I
**Estudiante:** Abraham Mauricio Ravelo Manzul  
**Institución:** Duoc UC  
**Caso de Estudio:** Orquestación de Contenedores con Kubernetes (AWS EKS) - Caso PMOTrack

---

## 1. Descripción de la Arquitectura Desplegada
Se ha diseñado e implementado una infraestructura tolerante a fallos y escalable de dos capas en un clúster administrado de AWS EKS para la consultora PMOTrack:
* **Capa de Datos (Backend):** Una base de datos PostgreSQL 16 desacoplada y securizada mediante objetos de configuración nativos, respaldada por almacenamiento persistente que trasciende al ciclo de vida de los Pods.
* **Capa de Aplicación (Frontend):** La plataforma Redmine 5 conectada internamente hacia la base de datos y expuesta hacia redes externas a través de un mapeo de puertos estáticos.
* **Control y Escalabilidad:** Un controlador automatizado HPA que gestiona dinámicamente las réplicas del frontend en base al uso de recursos de CPU.

## 2. Decisiones Técnicas Adoptadas
* **Imágenes Utilizadas:** `postgres:16` para consistencia estructural en almacenamiento, y `redmine:5` como stack estable del frontend.
* **Seguridad:** Uso de un objeto `Secret` nativo en Kubernetes para encapsular variables críticas de conexión de base de datos (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`).
* **Persistencia (PV / PVC):** Creación de un volumen persistente de tipo `hostPath` con política de retención para salvaguardar la integridad relacional frente a caídas imprevistas del Pod del motor de datos.
* **Estrategia de Servicios:** Un servicio tipo `ClusterIP` para aislar perimetralmente a PostgreSQL de accesos externos, y un servicio tipo `NodePort` (puerto 30080) para dar salida web pública controlada a Redmine.
* **Autoscaling (HPA):** Configurado con límites estrictos de CPU para monitoreo ágil y escalado dinámico desde 1 hasta 5 réplicas ante incrementos que superen el 50% de uso.

---

## 3. Guía de Despliegue Paso a Paso

### Paso 1: Inicialización y Namespace
Creación del espacio de trabajo aislado en Kubernetes:
```bash
kubectl create namespace pmotrack
```

### Paso 2: Despliegue del Almacenamiento y Secretos
Aplicación de credenciales cifradas e infraestructura lógica de disco:
```bash
kubectl apply -f manifests/postgres-secret.yaml
kubectl apply -f manifests/postgres-storage.yaml
```

### Paso 3: Despliegue de Base de Datos (PostgreSQL)
Lanzamiento de la persistencia de datos interna:
```bash
kubectl apply -f manifests/postgres-deployment.yaml
```

### Paso 4: Despliegue de la Aplicación (Redmine)
Lanzamiento de las interfaces webs del frontend conectadas a la base de datos:
```bash
kubectl apply -f manifests/redmine-deployment.yaml
```

### Paso 5: Configuración de Métricas y Autoscaling
Inyección del clúster de métricas y balanceo elástico:
```bash
kubectl apply -f manifests/hpa.yaml
```

---

## 4. Evidencias de Funcionamiento
Todas las capturas que validan el cumplimiento riguroso de la rúbrica se encuentran adjuntas y debidamente indexadas en la carpeta `evidencias/`:
1.  **01-Nodes.jpg** - Clúster de AWS EKS completamente activo y nodos en Ready.
2.  **02-get-all.jpg** - Listado integral de Pods, Servicios y Deployments operando con éxito.
3.  **03-pvc-bound.jpg** - Confirmación Bound del almacenamiento persistente de PostgreSQL.
4.  **04-redmine-browser.jpg** - Interfaz de Redmine cargada exitosamente mediante IP pública en navegador web.
5.  **05-hpa.jpg** - HorizontalPodAutoscaler levantado con umbrales del 50%.
6.  **06-persistencia.jpg** y **06-persistencia2.jpg** - Comprobación de retención de proyectos tras recrear el Pod de la base de datos.
