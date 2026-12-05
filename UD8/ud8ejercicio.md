# Ejercicio: diagrama UML de despliegue de una infraestructura de red

**Módulo:** Proyecto Intermodular II (PI2)  
**Ciclo:** Administración de Sistemas Informáticos en Red (ASIR), 2.º curso  
**Actividad:** diseño y debate en el foro de la UD8

## 1. Objetivo

Diseñar un diagrama UML de despliegue que muestre dónde se ejecutan los componentes de un proyecto de infraestructura de red y cómo se comunican. El diagrama debe ayudar a entender la arquitectura antes de instalar o desplegar los servicios.

Puedes basarte en un proyecto propio o proponer un caso, por ejemplo, la red de un centro educativo, los servicios de una pequeña empresa o un laboratorio virtual. Si el caso no está definido por completo, indica las suposiciones que hayas hecho.

## 2. Actividad

1. **Describe el proyecto brevemente.** Indica qué necesidad resuelve, quién lo utilizará y cuál es su entorno (local, virtualizado, nube o combinación).
2. **Identifica los nodos de despliegue.** Incluye los dispositivos, servidores, máquinas virtuales, plataformas de contenedores u otros entornos que sean relevantes.
3. **Añade los artefactos y servicios.** Por ejemplo: sistema operativo, servidor web, DNS, DHCP, base de datos, contenedores, archivos Compose o playbooks de Ansible.
4. **Representa las comunicaciones y dependencias.** Etiqueta los enlaces con el protocolo y el puerto cuando se conozcan. Distingue las redes o zonas importantes, como una LAN, una DMZ o una red interna de contenedores.
5. **Muestra la persistencia y los límites de seguridad pertinentes.** Indica dónde se guardan los datos y qué componentes no deberían exponerse directamente.
6. **Añade una leyenda y anota las decisiones pendientes.** Diferencia claramente los elementos reales de las suposiciones o propuestas.

Elabora el diagrama con PlantUML, diagrams.net u otra herramienta. Debe ser un **diagrama UML de despliegue**: no basta con mostrar únicamente subredes, VLAN o cableado; representa también los nodos donde se ejecutan los servicios y los artefactos que se despliegan.

## 3. Publicación en el foro de la UD8

Publica un nuevo tema en el foro de la UD8 con:

- **Título:** `Diagrama de despliegue — [nombre breve del proyecto]`.
- Una descripción breve del proyecto y de su objetivo.
- El diagrama como imagen legible (PNG o SVG) y, si la herramienta lo permite, el archivo fuente editable (`.puml` o el formato correspondiente).
- Una explicación de dos decisiones de diseño y de las suposiciones realizadas.
- Una pregunta concreta para que tus compañeros puedan debatir o sugerir mejoras.

Después, participa en el debate comentando al menos dos publicaciones de compañeros. Formula observaciones respetuosas y justificadas: por ejemplo, señala una dependencia no representada, pregunta por un puerto o límite de red, o sugiere cómo reducir la exposición de un servicio.

## 4. Seguridad y privacidad

No publiques contraseñas, claves, nombres de usuario, direcciones IP reales ni datos que permitan identificar o acceder a una infraestructura. Usa nombres y valores ficticios o reservados para documentación, y elimina cualquier información sensible de las capturas y archivos fuente.

## 5. Lista de comprobación

- [ ] El diagrama muestra los nodos y los entornos donde se ejecuta cada servicio.
- [ ] Los artefactos, dependencias y comunicaciones principales están representados.
- [ ] Los protocolos y puertos indicados son coherentes con el caso.
- [ ] Se distinguen las redes o zonas relevantes y se muestra dónde persisten los datos.
- [ ] El diagrama incluye una leyenda y señala las suposiciones importantes.
- [ ] El tema del foro incluye la imagen, el contexto y una pregunta para debatir.
- [ ] He comentado de forma constructiva al menos dos publicaciones.
- [ ] No he incluido información sensible.

[Volver a la unidad 8](./ud8.html)
