# UD8 Despliegue de infraestructuras de red

* **Módulo:** Proyecto Intermodular II · ASIR2
* **Curso:** 2026-27
* **Autor:** Paco Aldarias
* **Unidad:** UD8

## Objetivos

Al terminar esta unidad podrás:

* Explicar las etapas de un despliegue de infraestructura y por qué conviene automatizarlas.
* Describir cómo colaborar con Git y desplegar servicios con Docker Compose.
* Automatizar la configuración de servidores con Ansible.
* Interpretar y elaborar diagramas UML de despliegue.
* Relacionar despliegue con documentación de red, pruebas, seguridad y operación.

## 1. ¿Qué significa desplegar una infraestructura?

Un **despliegue** es el proceso de preparar y poner en funcionamiento una solución en un entorno concreto. Puede incluir servidores, redes, sistemas operativos, contenedores, servicios, reglas de acceso, datos y monitorización.

No consiste únicamente en copiar archivos a un servidor. Un despliegue fiable debe ser:

* **Repetible:** se puede ejecutar de nuevo y obtener el estado esperado.
* **Trazable:** se puede identificar qué versión y cambios están instalados.
* **Verificable:** se comprueba que los servicios funcionan.
* **Recuperable:** existe un procedimiento para volver a un estado conocido.
* **Seguro:** limita accesos y evita exponer secretos o servicios innecesarios.

### Entornos habituales

* **Desarrollo:** permite cambiar y probar la solución.
* **Pruebas o preproducción:** reproduce, en lo posible, las condiciones de producción.
* **Producción:** ofrece el servicio a sus usuarios.

Separar entornos reduce el riesgo de probar cambios directamente sobre los usuarios. Las direcciones, credenciales y datos deben ser distintos para cada entorno.

### Ciclo de despliegue

1. **Planificar:** identificar requisitos, responsables, dependencias, riesgos y ventana de intervención.
2. **Versionar:** guardar código, configuraciones y documentación en Git.
3. **Preparar:** comprobar los servidores, la conectividad, los permisos y las dependencias.
4. **Desplegar:** aplicar la configuración y poner en marcha los servicios.
5. **Validar:** ejecutar pruebas técnicas y funcionales.
6. **Observar:** revisar métricas, registros y alertas.
7. **Documentar y mejorar:** anotar la versión desplegada, incidencias y cambios pendientes.

## 2. Modelos y arquitecturas de despliegue

Antes de implementar una solución, es necesario definir dónde y cómo se desplegará. Existen modelos de infraestructura, patrones de arquitectura y herramientas que facilitan automatizar ese despliegue. Esta sección introduce los conceptos principales.

### 2.1 Modelos de infraestructura

Los despliegues pueden ubicarse en diferentes contextos según requisitos de control, escalabilidad, latencia y coste:

#### On-Premise (Local)

* **Ubicación:** datacenters internos de la organización.
* **Ventajas:**
  * Control total sobre hardware, software y datos.
  * Latencia mínima para usuarios internos.
  * Cumplimiento de normativas estrictas (ej. datos sensibles).
* **Desventajas:**
  * Inversión inicial y mantenimiento alto.
  * Escalabilidad limitada sin inversión en hardware.
  * Responsabilidad de seguridad y operación completa.
* **Casos de uso:** Instituciones educativas, bancos, administraciones públicas, grandes empresas con infraestructura propia.

#### Cloud Pública

* **Ubicación:** servidores de proveedores como AWS, Azure, Google Cloud.
* **Ventajas:**
  * Escalabilidad elástica bajo demanda.
  * Pago por uso; sin inversión inicial.
  * Servicios gestionados (bases de datos, DNS, etc.) incluidos.
  * Disponibilidad global con múltiples regiones.
* **Desventajas:**
  * Menor control sobre infraestructura física.
  * Dependencia de conectividad y proveedor.
  * Responsabilidad compartida sobre seguridad.
  * Posibles costes sorpresa si no se gestiona bien.
* **Casos de uso:** Startups, picos de demanda variables, aplicaciones globales.

#### Cloud Privada

* **Ubicación:** datacenters propios pero con software de virtualización de nube (OpenStack, vCloud).
* **Ventajas:**
  * Control como On-Premise con flexibilidad como Cloud.
  * Elasticidad dentro del datacenter.
  * Interfaz similar a nubes públicas.
* **Desventajas:**
  * Inversión en software y hardware.
  * Requiere equipo especializado en administración.
* **Casos de uso:** Grandes organizaciones que necesitan control e elasticidad.

#### Cloud Híbrida

* **Ubicación:** combinación de On-Premise y Cloud Pública.
* **Ventajas:**
  * Flexibilidad: cargas críticas locales, picos en nube.
  * Diversificación de riesgos.
  * Migración gradual a nube posible.
* **Desventajas:**
  * Complejidad de integración y gobernanza.
  * Múltiples contratos y responsabilidades.
* **Casos de uso:** Transformación digital gradual, fluctuaciones predecibles en demanda.

#### Edge Computing

* **Ubicación:** servidores locales en sucursales, CDN, IoT gateways, próximos al usuario.
* **Ventajas:**
  * Latencia mínima para aplicaciones críticas.
  * Funciona con conectividad intermitente.
  * Reduce ancho de banda hacia datacenter central.
* **Desventajas:**
  * Mayor complejidad operativa y distribuida.
  * Capacidad limitada en cada nodo.
* **Casos de uso:** Retail (caja), aplicaciones médicas en tiempo real, IoT, transmisión de vídeo.

**Diagrama comparativo de modelos:**

![Comparación de modelos de despliegue: On-Premise con datacenter interno, Cloud Pública con proveedores como AWS/Azure/GCP, Cloud Privada con OpenStack, Nube Híbrida con integración, y Edge Computing con servidores distribuidos.](./plantuml/modelos_despliegue.png)

Fuente editable: [modelos_despliegue.puml](./plantuml/modelos_despliegue.puml).

### 2.2 Virtualización tradicional vs Contenedores

Ambos permiten ejecutar múltiples cargas de trabajo en un servidor físico, pero con arquitecturas y trade-offs distintos:

#### Máquinas Virtuales (VM)

Una máquina virtual es un emulador de hardware completo que ejecuta su propio sistema operativo.

* **Componentes:**
  * Hipervisor (KVM, ESXi, Hyper-V): software que gestiona VMs en el servidor físico.
  * Sistema operativo huésped completo en cada VM.
  * Aplicaciones encima del SO.
* **Ventajas:**
  * Aislamiento completo: un problema en una VM no afecta otras.
  * Diferentes SO en el mismo host (Linux, Windows).
  * Compatible con cualquier software legacy.
* **Desventajas:**
  * Sobrecarga de recursos: cada VM duplica SO, librerías, etc.
  * Tamaño: imágenes de VMs suelen ocupar varios GB.
  * Arranque lento: minutos para iniciar.
* **Casos de uso:** Hosting compartido, aplicaciones legacy, múltiples SO.

#### Contenedores (Docker, Podman)

Un contenedor comparte el kernel del SO host pero aísla procesos, sistema de archivos y red a nivel de aplicación.

* **Componentes:**
  * Runtime de contenedores (Docker Engine, containerd).
  * Sistema operativo host único.
  * Cada contenedor solo incluye dependencias de su aplicación.
* **Ventajas:**
  * Eficiencia: comparten SO, ocupan MB.
  * Rapidez: arrancan en segundos.
  * Portabilidad: misma imagen en desarrollo, pruebas, producción.
  * Densidad: muchos más contenedores que VMs en un host.
* **Desventajas:**
  * Aislamiento menos completo que VMs (todos comparten kernel).
  * Requiere que las aplicaciones sean diseñadas para contenedores.
  * Gestión más compleja en escala.
* **Casos de uso:** Microservicios, CI/CD, aplicaciones nativas de nube.

#### Orquestación de Contenedores (Kubernetes)

Cuando hay decenas de contenedores en múltiples hosts, es necesario orquestarlos:

* **Kubernetes** es la plataforma estándar para orquestación.
* **Responsabilidades:**
  * Distribución de contenedores entre nodos.
  * Escalado automático según demanda.
  * Tolerancia a fallos: si un nodo cae, sus contenedores se reinician en otro.
  * Actualización sin paradas.
  * Gestión de red, almacenamiento y secretos.
* **Desafíos:**
  * Curva de aprendizaje pronunciada.
  * Overhead operativo en clusters pequeños.

**Diagrama comparativo:**

![Comparación arquitectural: VMs con hipervisor ejecutando SOs huéspedes completos vs Contenedores compartiendo kernel con solo dependencias de aplicaciones vs Kubernetes orquestando múltiples contenedores en un cluster.](./plantuml/virtualizacion_vs_contenedores.png)

Fuente editable: [virtualizacion_vs_contenedores.puml](./plantuml/virtualizacion_vs_contenedores.puml).

### 2.3 Microservicios y arquitectura distribuida

La arquitectura de **microservicios** divide una aplicación grande en servicios pequeños, independientes y desplegables por separado.

**Características:**

* **Descomposición:** cada microservicio es responsable de un área de negocio (ej. usuarios, pagos, inventario).
* **Comunicación:** se comunican por APIs (HTTP/REST, gRPC) o colas de mensajes (RabbitMQ, Kafka).
* **Despliegue independiente:** cada servicio se despliega, escala y actualiza sin afectar otros.
* **Equipo autónomo:** cada equipo puede elegir tecnologías y ciclos de vida.

**Ventajas:**

* Escalabilidad selectiva: solo se escala el servicio sobrecargado.
* Tolerancia a fallos: un servicio caído no tumba toda la aplicación.
* Facilita DevOps: equipos pueden actuar de forma independiente.
* Facilita innovación: nuevas tecnologías en nuevos servicios.

**Desventajas:**

* Complejidad operativa: más componentes que monitorizar y actualizar.
* Debugging distribuido: errores pueden cruzar múltiples servicios.
* Consistencia de datos: transacciones distribuidas son difíciles.
* Requerimientos de red: latencia entre servicios.

**Relación con contenedores:**

Los contenedores son la tecnología ideal para desplegar microservicios. Cada contenedor empaqueta un microservicio con sus dependencias, facilitando:

* Portabilidad entre entornos.
* Consistencia entre desarrollo y producción.
* Escalado granular con orquestadores como Kubernetes.

### 2.4 Integración y Despliegue Continuo (CI/CD)

**Integración Continua (CI)** es la práctica de integrar código frecuentemente (varias veces al día) y validarlo automáticamente.

**Despliegue Continuo (CD)** automatiza el movimiento del código a través de entornos hasta producción.

#### Flujo típico CI/CD

1. **Commit a repositorio:** un desarrollador hace push a Git.
2. **Webhook dispara pipeline:** el sistema CI/CD detecta el cambio.
3. **Build:** compila código, construye imágenes de contenedor.
4. **Test:** ejecuta pruebas unitarias, integración, end-to-end.
5. **Análisis:** revisa calidad de código (SonarQube), dependencias vulnerables.
6. **Artefacto:** genera imagen de contenedor, paquete o ejecutable.
7. **Deploy a preproducción:** despliega automáticamente a un entorno de pruebas.
8. **Validación:** ejecuta pruebas de humo y comportamiento.
9. **Aprobación:** requiere revisión manual (Continuous Delivery) o se despliega automáticamente (Continuous Deployment).
10. **Deploy a producción:** despliega a usuarios reales.
11. **Monitorización:** captura logs, métricas y alertas en producción.

#### Herramientas CI/CD comunes

* **Jenkins:** plataforma de automatización flexible y extensible.
* **GitHub Actions:** integrado en GitHub, flujos definidos en YAML.
* **GitLab CI/CD:** integrado en GitLab.
* **Azure DevOps:** plataforma completa de Microsoft.
* **CircleCI, TravisCI:** soluciones SaaS simplificadas.

**Diagrama de pipeline CI/CD:**

![Pipeline CI/CD: desde commit en Git, pasando por build, test, análisis, almacenamiento de artefactos, despliegue en preproducción, validación, aprobación, despliegue en producción y monitorización.](./plantuml/cicd_pipeline.png)

Fuente editable: [cicd_pipeline.puml](./plantuml/cicd_pipeline.puml).

#### Beneficios de CI/CD

* **Velocidad:** código llega a usuarios rápidamente.
* **Calidad:** cambios se validan automáticamente antes de producción.
* **Confiabilidad:** procesos repetibles reducen errores humanos.
* **Feedback rápido:** desarrolladores saben en minutos si algo está mal.

### 2.5 Infraestructura como Código (IaC)

**Infraestructura como Código** significa describir servidores, redes y configuraciones mediante archivos versionables, en lugar de hacer cambios manuales.

#### Enfoques

**Declarativo (describe el estado deseado):**

* Especificas **qué** quieres, no **cómo** conseguirlo.
* Idempotente: ejecutar múltiples veces da el mismo resultado.
* Más fácil de auditar y versionar.
* Ejemplos: **Terraform**, **CloudFormation** (AWS), **Ansible** (parcial).

**Imperativo (describe los pasos):**

* Especificas **cómo** hacer las cosas, paso a paso.
* Similar a un script tradicional.
* Menos idempotente por defecto; requiere cuidado.
* Ejemplos: scripts de shell, **Ansible** (tareas), procedimientos manuales.

#### Herramientas principales

**Terraform (Declarativa):**

* Lenguaje: HCL (HashiCorp Configuration Language).
* Provider-agnóstico: funciona con AWS, Azure, GCP, On-Premise.
* Estado centralizado: rastrea lo que existe y lo que cambió.
* Uso: `terraform apply` crea/actualiza infraestructura.

Ejemplo:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  tags = {
    Name = "web-server"
  }
}
```

**Ansible (Flexible, declarativo + imperativo):**

* Lenguaje: YAML simple.
* Agentless: se conecta por SSH, sin software adicional en nodos.
* Idempotencia: módulos diseñados para ser idempotentes.
* Uso: `ansible-playbook` aplica configuración.

Ejemplo (Declarativo):

```yaml
- hosts: servers
  tasks:
    - name: Instalar nginx
      apt:
        name: nginx
        state: present
```

**Puppet (Declarativa, con agente):**

* Lenguaje: DSL (Domain-Specific Language).
* Agente: requiere software Puppet en cada nodo.
* Desired State Catalog: compila configuración a catálogo.
* Auditoria: registra cambios realizados.

**Chef (Imperativa, con agente):**

* Lenguaje: Ruby (recetas y cookbooks).
* Agente + Server: arquitectura cliente-servidor.
* Flexibilidad: permite lógica compleja en recetas.
* Curva de aprendizaje: requiere conocer Ruby.

#### Comparación de herramientas

| Característica | Terraform | Ansible | Puppet | Chef |
|---|---|---|---|---|
| Enfoque | Declarativo | Mixto | Declarativo | Imperativo |
| Lenguaje | HCL | YAML | DSL | Ruby |
| Agente | No | No | Sí | Sí |
| Provider | Multi | Multi | Multi | Multi |
| Curva aprendizaje | Media | Baja | Media | Alta |
| Caso ideal | Infraestructura | Config + Deploy | Config estable | Config compleja |

**Diagrama de enfoques y herramientas:**

![Comparación de enfoques IaC: Declarativos (Terraform, CloudFormation, Ansible), Imperativos (Scripts, Ansible tareas) y Gestión de Configuración (Puppet, Chef, Ansible).](./plantuml/iac_herramientas.png)

Fuente editable: [iac_herramientas.puml](./plantuml/iac_herramientas.puml).

#### Buenas prácticas en IaC

* **Versioná código y configuración:** usa Git para todo.
* **Modulariza:** crea componentes reutilizables (módulos Terraform, roles Ansible).
* **Separa secretos:** nunca hardcodees credenciales; usa gestores de secretos.
* **Valida antes de desplegar:** `terraform plan`, `ansible-playbook --check`.
* **Documenta:** incluye comentarios y READMEs para cada componente.
* **Automatiza test:** prueba configuración en entornos de desarrollo antes de producción.

## 3. Docker Compose

**Docker Compose** permite definir una aplicación formada por varios contenedores en un archivo YAML, normalmente `compose.yaml`. Por ejemplo, una aplicación web puede depender de un servidor web y una base de datos. Compose describe los servicios, las redes y los volúmenes necesarios para ejecutarlos juntos.

Compose es apropiado para entornos de desarrollo, laboratorios, servidores pequeños y despliegues de una sola máquina. No sustituye a una plataforma de orquestación de clústeres cuando hacen falta alta disponibilidad y gestión distribuida.

### Ejemplo: aplicación web y base de datos

El siguiente ejemplo muestra la estructura. Las imágenes y contraseñas son valores de demostración: antes de usarlo, deben adaptarse a la aplicación y gestionarse de forma segura.

Para seguir una práctica completa de despliegue LAMP con Docker Compose, consulta la [guía de Docker LAMP](./dockerlamp/ud8-DockerLamp.md).

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    depends_on:
      - db
    networks:
      - frontend
      - backend
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - datos_db:/var/lib/postgresql/data
    networks:
      - backend
    restart: unless-stopped

networks:
  frontend:
  backend:
    internal: true

volumes:
  datos_db:
```

En una aplicación real, el servicio `web` se sustituiría o configuraría para servir la aplicación y conectarse a `db`. La red `backend` es interna para que la base de datos no se publique directamente en la red del anfitrión. `depends_on` establece el orden de inicio, pero por sí solo no garantiza que la base de datos esté lista para aceptar conexiones; la aplicación debe gestionar los reintentos o configurarse una comprobación de salud adecuada.

![Diagrama UML de despliegue con Docker Composer](./plantuml/dockercompose.png)

Fuente editable: [dockercompose.puml](./plantuml/dockercompose.puml).

### Operaciones frecuentes

Ejecuta estos comandos desde el directorio que contiene `compose.yaml`:

```bash
docker compose config                 # Validar y mostrar la configuración resultante
docker compose up -d                  # Crear e iniciar los servicios
docker compose ps                     # Consultar su estado
docker compose logs -f                # Seguir los registros
docker compose pull                   # Descargar las imágenes declaradas
docker compose up -d                  # Aplicar cambios y recrear lo necesario
docker compose down                   # Detener y retirar contenedores y redes
```

`docker compose down` no elimina normalmente los volúmenes nombrados; para retirarlos se requiere una opción adicional. No se deben borrar volúmenes con datos sin verificar primero la copia de seguridad y el alcance de la operación.

### Persistencia y actualización

* Los datos que deban sobrevivir a la sustitución de un contenedor se guardan en **volúmenes** o en un almacenamiento externo.
* Los contenedores deben poder recrearse desde una imagen y una configuración versionadas; no se deben tratar como almacenamiento permanente.
* En producción, fija versiones de imágenes y planifica su actualización. Una etiqueta mutable como `latest` dificulta reproducir exactamente un despliegue.
* Antes de actualizar una base de datos, revisa la compatibilidad, realiza una copia de seguridad y define cómo recuperar el servicio.

### Ficheros y secretos

El repositorio puede guardar `compose.yaml`, archivos de configuración de ejemplo y un `.env.example` sin valores confidenciales. El `.env` con valores locales reales debe excluirse de Git mediante `.gitignore`.

No publiques contraseñas, tokens, claves privadas ni certificados privados en el repositorio ni en imágenes. En producción, usa un gestor de secretos o el mecanismo de secretos disponible en la plataforma. Los ficheros de entorno son prácticos para desarrollo, pero no equivalen por sí solos a un almacén seguro de secretos.

## 4. Git para desplegar de forma controlada

Git permite versionar los archivos que describen la infraestructura, revisar cambios y saber qué versión se ha desplegado. En un proyecto ASIR pueden mantenerse juntos:

* `compose.yaml` y configuraciones de servicios.
* Playbooks, roles e inventarios de Ansible, sin datos confidenciales.
* Diagramas de red y UML, instrucciones de despliegue y procedimientos de recuperación.
* Scripts de comprobación y pruebas.

### Flujo de trabajo sugerido

1. Mantén `main` como rama estable.
2. Crea una rama corta para un cambio concreto, por ejemplo `feat/despliegue-web`.
3. Modifica y valida los archivos en desarrollo.
4. Registra el cambio en uno o varios commits comprensibles.
5. Abre una *pull request* (PR) para revisar configuración, seguridad y documentación.
6. Ejecuta las pruebas acordadas y fusiona el cambio aprobado.
7. Despliega una versión identificable y registra el resultado.

```bash
git switch main
git pull --ff-only
git switch -c feat/despliegue-web

docker compose config
git status
git add compose.yaml .env.example
git commit -m "feat: definir servicios de la aplicación"
git push -u origin feat/despliegue-web
```

Antes de ejecutar `git add`, comprueba que los cambios no incluyen credenciales, datos personales, copias de seguridad o ficheros generados que no deban publicarse. Si un secreto llega al historial remoto, quitarlo del último commit no basta: hay que revocarlo o rotarlo y seguir el procedimiento de limpieza del repositorio.

### Git, CI/CD y GitOps

* **Integración continua (CI):** cada cambio puede activar validaciones automáticas, como análisis de YAML, pruebas y revisión de dependencias.
* **Entrega o despliegue continuo (CD):** automatiza la preparación y, según la política, la publicación de versiones en los entornos.
* **GitOps:** utiliza Git como fuente declarativa del estado deseado. Un sistema autorizado detecta cambios aprobados y los reconcilia con el entorno.

Guardar configuraciones en Git no convierte automáticamente un proceso en GitOps. Hace falta definir quién puede aprobar y aplicar cambios, cómo se protegen las credenciales, qué entornos están autorizados y cómo se detectan desviaciones.

## 5. Ansible para automatizar servidores

**Ansible** es una herramienta de automatización que administra equipos, normalmente conectándose por SSH a servidores Linux. Describe tareas en *playbooks* YAML y no requiere instalar un agente permanente en cada anfitrión. Para Windows existen conexiones y requisitos específicos.

### Conceptos principales

* **Inventario:** lista de equipos, grupos y variables asociadas.
* **Playbook:** secuencia declarativa de tareas que se aplican a uno o más grupos.
* **Módulo:** unidad de trabajo, por ejemplo instalar paquetes, gestionar servicios o copiar archivos.
* **Rol:** estructura reutilizable para organizar tareas, variables, plantillas y archivos.
* **Idempotencia:** ejecutar varias veces una tarea deja el sistema en el estado descrito, sin repetir cambios innecesarios.

### Ejemplo: desplegar una configuración de Compose

Este ejemplo usa la colección `community.docker`, que debe estar instalada en el entorno de Ansible. El inventario debe apuntar a un servidor Linux de laboratorio al que se tenga acceso autorizado.

`inventario.ini`:

```ini
[servidores_web]
servidor1 ansible_host=192.0.2.20 ansible_user=admin
```

`desplegar.yml`:

```yaml
---
- name: Actualizar la aplicación en el servidor
  hosts: servidores_web
  become: true
  vars:
    directorio_app: /opt/mi-aplicacion

  tasks:
    - name: Crear el directorio de la aplicación
      ansible.builtin.file:
        path: "{{ directorio_app }}"
        state: directory
        owner: root
        group: root
        mode: "0750"

    - name: Copiar la definición de Compose
      ansible.builtin.copy:
        src: ./compose.yaml
        dest: "{{ directorio_app }}/compose.yaml"
        owner: root
        group: root
        mode: "0640"

    - name: Aplicar la definición de Compose
      community.docker.docker_compose_v2:
        project_src: "{{ directorio_app }}"
        state: present
```

Comprobaciones y ejecución:

```bash
ansible-inventory -i inventario.ini --list
ansible-playbook -i inventario.ini desplegar.yml --syntax-check
ansible-playbook -i inventario.ini desplegar.yml --check
ansible-playbook -i inventario.ini desplegar.yml
```

El modo `--check` ayuda a anticipar cambios, pero no todos los módulos pueden predecir completamente el resultado. Revisa la salida y el inventario antes de ejecutar el despliegue real. El usuario remoto necesita permisos adecuados y el anfitrión debe tener Docker y el complemento Compose instalados.

### Diagrama UML del despliegue con Ansible

Ansible ejecuta el playbook desde el equipo de control y se conecta por SSH al servidor Linux. Copia allí `compose.yaml` y aplica los servicios con Docker Compose. En este ejemplo, el servicio web publica el puerto `8080` del servidor hacia el puerto `80` del contenedor; la base de datos solo es accesible por la red interna de Docker y persiste sus datos en un volumen.

![Diagrama UML de despliegue con Ansible: un equipo de control ejecuta Ansible con inventario.ini y desplegar.yml, copia compose.yaml por SSH al servidor Linux y configura Docker Engine con Compose. El servidor ejecuta contenedores web y PostgreSQL conectados por una red interna, con los datos de PostgreSQL en un volumen; un cliente accede al servicio web por el puerto 8080.](./plantuml/ansible.svg)

Fuente editable: [ansible.puml](./plantuml/ansible.puml).

### Buenas prácticas con Ansible

* Prueba primero en un grupo de laboratorio, no sobre todos los servidores.
* Usa variables para diferencias entre entornos y evita duplicar playbooks.
* Separa secretos de los archivos ordinarios; Ansible Vault puede cifrar variables, pero la contraseña o clave de Vault también debe custodiarse.
* Limita `become` y los permisos a las tareas que los necesiten.
* Revisa los cambios con `--check` cuando sea compatible y conserva la salida de ejecución.
* Usa roles para tareas comunes y versiona las colecciones necesarias en la documentación del proyecto.

## 6. Diagramas UML de despliegue

Un **diagrama UML de despliegue** representa la distribución física o virtual de los componentes de software: qué artefactos se ejecutan en qué nodos y cómo se comunican. Complementa los diagramas físicos y lógicos de red; no los sustituye.

### Elementos habituales

* **Nodo:** recurso donde se ejecuta software, como un servidor, una máquina virtual, un dispositivo o un entorno de contenedores.
* **Artefacto:** elemento desplegable, como una imagen de contenedor, un paquete o una aplicación.
* **Entorno de ejecución:** plataforma que ejecuta los artefactos, por ejemplo Docker Engine.
* **Camino de comunicación:** conexión entre nodos, que puede indicar protocolo o puerto.
* **Dependencia:** relación entre componentes o servicios.

### Ejemplo con PlantUML

Este diagrama describe una instalación sencilla en un único servidor. Los nombres de nodos, puertos y componentes deben coincidir con la solución que se documenta.

![Diagrama UML titulado Despliegue de aplicación web con Docker Compose. En un Servidor Linux, Docker Engine aloja un Contenedor web conectado por red interna a un Contenedor PostgreSQL, cuyos datos se guardan en Volumen datos_db. El archivo compose.yaml define servicios. Un Cliente se conecta al servidor por HTTPS y este accede a Red externa mediante salida controlada. Diagrama técnico, sin tono emocional.](./plantuml/dockercompose.png)

```plantuml
@startuml
title Despliegue de aplicación web con Docker Compose

node "Cliente" as cliente

node "Servidor Linux" as servidor {
  node "Docker Engine" as docker {
    artifact "Contenedor web" as web
    database "Contenedor PostgreSQL" as db
  }
  artifact "compose.yaml" as compose
  artifact "Volumen datos_db" as datos
}

cloud "Red externa" as red

cliente --> servidor : HTTPS
servidor --> red : salida controlada
web --> db : red interna
db --> datos : persistencia
compose ..> docker : define servicios
@enduml
```

Para que el diagrama sea útil, indica:

* El nombre y función de cada nodo, y si es físico, virtual o un contenedor.
* Los artefactos desplegados y sus relaciones.
* Los protocolos y puertos realmente permitidos entre componentes.
* Los límites de red relevantes, como VLAN, cortafuegos o zona desmilitarizada (DMZ).
* Las conexiones a servicios externos y los puntos de persistencia.

No incluyas contraseñas, claves privadas ni otros secretos en un diagrama. Si una dirección IP o un nombre de servidor es sensible, usa valores de ejemplo o limita la distribución del documento.

## 7. OpenGnsys: despliegue masivo de imágenes

**OpenGnsys** es una herramienta de código abierto especializada en el despliegue masivo de imágenes de sistemas operativos en infraestructuras educativas y empresariales. A diferencia de Docker Compose que gestiona contenedores en un único host, OpenGnsys se centra en la distribución física de sistemas operativos completos a múltiples máquinas clientes mediante arranque PXE.

### Introducción y características

OpenGnsys permite a los administradores:

* **Crear y gestionar imágenes:** capturar imágenes de disco completas, parciales o por partición desde máquinas de referencia.
* **Distribuir masivamente:** desplegar la misma imagen en decenas o cientos de equipos de forma automática y coordinada.
* **Administrar inventario:** mantener un registro actualizado de máquinas clientes, sus características, estado y ubicación.
* **Orquestar operaciones:** programar despliegues, actualizaciones y tareas administrativas en grupos de máquinas.
* **Monitorizar:** seguir el progreso de operaciones y registrar eventos de cada cliente.
* **Integrar con infraestructura existente:** funciona con DHCP, PXE, repositorios NFS y servidores web estándar.

Originalmente desarrollada por la Universidad de Córdoba (España), OpenGnsys es especialmente útil en:

* **Aulas informáticas:** revertir equipos a un estado conocido al final de cada sesión.
* **Laboratorios de red:** mantener múltiples versiones de sistemas operativos sincronizadas.
* **Entornos de producción con volumen:** administrar flotas de servidores o puestos de trabajo.

### Arquitectura básica

OpenGnsys funciona sobre un servidor centralizado y clientes que arranca por PXE:

#### Componentes principales

1. **Servidor OpenGnsys:**
   * **Interfaz web:** panel de control basado en navegador para gestionar imágenes, máquinas y operaciones. Autentica usuarios y controla permisos.
   * **Base de datos:** almacena configuración, inventario de máquinas, imágenes, registros de operaciones y resultados.
   * **Servidor PXE/DHCP:** ofrece opciones de arranque a clientes que solicitan configuración de red. Puede ser un servicio integrado o delegado a un servidor DHCP independiente.
   * **Repositorio de imágenes:** almacenamiento de las imágenes de sistemas operativos, normalmente en un volumen grande de NFS, FTP o HTTP.
   * **Servidor de transferencia:** gestiona la descarga simultánea de imágenes a múltiples clientes, distribuyendo ancho de banda e evitando cuellos de botella.

2. **Clientes:**
   * Máquinas configuradas para arrancar por PXE (antes que desde disco duro).
   * Reciben parámetros de red del servidor DHCP.
   * Se conectan al servidor OpenGnsys para recibir instrucciones.
   * Descargan y escriben la imagen en su disco o partición.

3. **Administrador:**
   * Accede a la interfaz web desde un navegador.
   * Define grupos de máquinas, imágenes y operaciones.
   * Monitoriza el progreso en tiempo real.

#### Flujo básico de un despliegue

1. Se conectan máquinas clientes a la red y se encienden.
2. Realizan peticiones DHCP y reciben opciones PXE que señalan al servidor OpenGnsys.
3. El cliente arranca un pequeño kernel Linux que se conecta al servidor.
4. El servidor OpenGnsys asigna la máquina a un grupo y una operación (despliegue, restauración, etc.).
5. El cliente descarga la imagen del repositorio y la escribe en su disco.
6. Una vez completada, la máquina reinicia desde su disco duro y arranca el sistema operativo desplegado.
7. El servidor registra el resultado de la operación.

### Diagrama UML de despliegue con OpenGnsys

El siguiente diagrama muestra la arquitectura de un despliegue típico con OpenGnsys:

![Diagrama UML de arquitectura OpenGnsys. Un Servidor OpenGnsys contiene interfaz web, base de datos MySQL/MariaDB, repositorio de imágenes, servicios DHCP y PXE. Los administradores acceden por HTTPS. Los clientes arrancan por PXE, reciben imágenes del repositorio y actualizan su estado en la base de datos. Refleja despliegue masivo y centralizado.](./plantuml/opengnsys.png)

Fuente editable: [opengnsys.puml](./plantuml/opengnsys.puml).

### Integración con despliegue y control de versiones

OpenGnsys complementa las herramientas de contenedores y automatización:

* **Respecto a Docker Compose:** Compose gestiona servicios en contenedores dentro de un mismo host. OpenGnsys proporciona la capa de despliegue del sistema operativo base en múltiples máquinas físicas o virtuales donde posteriormente podrían ejecutarse contenedores.

* **Respecto a Ansible:** Ansible puede automatizar la configuración de equipos tras el despliegue de OpenGnsys. Por ejemplo, después de desplegar una imagen base con OpenGnsys, Ansible puede instalar servicios adicionales y aplicar políticas en toda la flota.

* **Control de versiones:** Las imágenes de OpenGnsys deben registrarse en Git o en un registro similar (con enlace simbólico o referencia), no almacenarse directamente en el repositorio de código. Versiona la configuración de OpenGnsys, los scripts de captura y los procedimientos de operación en Git. Los ficheros voluminosos (imágenes de disco) pertenecen a un sistema separado de gestión de artefactos.

### Desafíos y consideraciones

* **Almacenamiento:** las imágenes de sistemas operativos ocupan múltiples gigabytes; garantiza suficiente capacidad, redundancia y velocidad en el repositorio.
* **Seguridad de red:** asegura que PXE solo está disponible en redes administrativas autorizadas; un arranque PXE accidental puede exponer máquinas a despliegues no autorizados.
* **Consistencia:** tras desplegar una imagen, los clientes pueden cambiar su configuración; define procedimientos para volver a un estado conocido.
* **Tiempo de operación:** despliegues masivos pueden durar horas; planifica ventanas de mantenimiento y comunica a usuarios.

## 8. Otros aspectos importantes del despliegue

### Pruebas y validación

Una estrategia básica de validación puede comprobar:

* **Sintaxis:** que los archivos YAML y playbooks se pueden analizar.
* **Estado:** que todos los contenedores están activos y no reinician continuamente.
* **Conectividad:** que los puertos publicados y las rutas están limitados a lo previsto.
* **Servicio:** que una petición HTTP obtiene la respuesta esperada y que los registros no muestran errores.
* **Persistencia:** que los datos siguen disponibles tras recrear el contenedor, en un entorno de pruebas.
* **Recuperación:** que se ha probado restaurar una copia de seguridad.

No expongas servicios a Internet para probarlos sin autorización y sin controles adecuados. Realiza las pruebas en un entorno aislado siempre que sea posible.

### Seguridad

* Aplica el principio de **mínimo privilegio** a usuarios, contenedores y reglas de red.
* Publica solo los puertos que necesiten los clientes; evita exponer directamente bases de datos.
* Mantén imágenes, sistema operativo y dependencias actualizados, y revisa su procedencia.
* No ejecutes contenedores privilegiados ni montes rutas del anfitrión sin una necesidad justificada.
* Guarda los secretos fuera del repositorio y restringe el acceso al inventario y a los servidores.
* Registra cambios y ejecuciones sin almacenar credenciales en los logs.

### Monitorización, copias y vuelta atrás

Tras el despliegue, revisa disponibilidad, uso de CPU y memoria, espacio de disco, registros y alertas. Define quién recibe las alertas y qué acción debe realizar.

Una copia de seguridad solo es útil si puede restaurarse. Documenta qué se copia, con qué frecuencia, durante cuánto tiempo se conserva y cómo se comprueba la restauración. Para volver atrás, conserva una versión anterior de la configuración e imagen compatible; las migraciones de bases de datos pueden impedir una vuelta atrás simple.

### Infraestructura como código y documentación

**Infraestructura como Código (IaC)** consiste en describir infraestructura y configuración mediante archivos versionables y automatizables. Compose describe servicios de contenedores; Ansible automatiza la configuración de máquinas y el despliegue de servicios. No reemplazan el diseño de red: deben reflejar decisiones documentadas sobre direccionamiento, segmentación, DNS, rutas, firewall y dependencias.

Mantén la documentación junto al proyecto y actualízala cuando cambie la infraestructura. Como mínimo, registra:

* Arquitectura y diagramas físicos, lógicos y de despliegue.
* Requisitos, versiones, puertos, nombres DNS y dependencias.
* Procedimiento de instalación, actualización, comprobación y recuperación.
* Responsables, riesgos conocidos y cambios realizados.

## 9. Flujo completo de ejemplo para un proyecto ASIR

1. Diseñar la red y los servicios; documentar subredes, VLAN, DNS y reglas necesarias.
2. Crear en Git la estructura del proyecto, los diagramas y los archivos Compose sin secretos.
3. Probar localmente la configuración con `docker compose config` y levantar los servicios en un entorno de desarrollo.
4. Ejecutar pruebas de servicio y revisar registros, puertos y persistencia.
5. Revisar los cambios mediante una PR y comprobar que la documentación coincide con la configuración.
6. Preparar el servidor de laboratorio con acceso SSH autorizado y ejecutar el playbook de Ansible primero con comprobaciones.
7. Desplegar la versión aprobada, verificar el servicio y guardar el resultado de la operación.
8. Documentar incidencias, monitorización, copia de seguridad y procedimiento de recuperación.

Este flujo conecta el diseño de red de la [UD7](../UD7/ud7.md) con el control de versiones de la [UD5](../UD5/ud05-git.md), y lo amplía con automatización, despliegue y operación.

## 10. Ideas clave

* Docker Compose declara y ejecuta servicios relacionados en un anfitrión; Ansible automatiza tareas de configuración y despliegue en equipos.
* Git aporta historial y revisión, pero las credenciales nunca deben formar parte del repositorio.
* Un despliegue no termina al iniciar los servicios: hay que probarlos, observarlos y documentar cómo recuperarlos.
* El diagrama UML de despliegue muestra nodos, artefactos y comunicaciones; debe concordar con los diagramas y configuraciones de red.
* La automatización reduce errores repetitivos, pero requiere permisos mínimos, pruebas y revisión humana.

[Volver al índice principal](../index.html)
