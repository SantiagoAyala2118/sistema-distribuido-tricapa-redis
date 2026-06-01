# Sistema Distribuido Tricapa con IA y Caché

## 1. Descripción del Proyecto

Este proyecto consiste en el diseño y despliegue de una arquitectura de software distribuida en tres niveles (Frontend, Backend y Caché), montada sobre un entorno virtualizado con máquinas virtuales (VMs) independientes. El objetivo principal del sistema es resolver la ecuación cuadrática $y = 2x^2 + 5x + 3$ basándose en las peticiones del cliente.

Para optimizar el rendimiento y minimizar la latencia y el coste computacional, el sistema implementa un modelo de Machine Learning entrenado dinámicamente y un mecanismo de memoria en caché. El flujo de ejecución evalúa si la respuesta puede ser servida instantáneamente desde la memoria volátil (**Cache Hit**) o si requiere ser procesada por la red neuronal (**Cache Miss**).

---

## 2. Tecnologías y Herramientas Utilizadas

- **Infraestructura:** Oracle VirtualBox (enrutamiento por Red NAT)
- **Sistemas Operativos:** Ubuntu Server 24.04 LTS
- **Caché (VM1):** Redis Server
- **Backend (VM2):** Node.js, Express, CORS, TensorFlow.js (`@tensorflow/tfjs`)
- **Frontend (VM3):** Apache2, HTML5, JavaScript (Vanilla), Tailwind CSS

---

## 3. Arquitectura de Red

El sistema opera bajo una Red NAT unificada (`10.0.2.0/24`), asignando direccionamiento estático mediante Netplan para garantizar la estabilidad de los nodos:

| VM | Rol | IP |
|----|-----|----|
| VM1 | Caché | `10.0.2.15` |
| VM2 | Backend | `10.0.2.16` |
| VM3 | Frontend | `10.0.2.17` |

Para permitir la administración remota por SSH y la interacción HTTP desde el host físico, se configuró una tabla de reenvío de puertos (Port Forwarding) vinculando la interfaz local (`127.0.0.1`) con las direcciones internas de las máquinas virtuales.

---

## 4. Desarrollo de la Infraestructura y Resolución de Incidentes

### Fase 1: Despliegue de Redes y Configuración Base

Se provisionaron los tres servidores y se configuraron sus interfaces de red.

**Incidente:** Errores del tipo `Temporary failure resolving` al intentar actualizar los repositorios de paquetes con APT.

**Resolución:** Se diagnosticó una configuración errónea en la puerta de enlace predeterminada. Al operar en una "Red NAT" de VirtualBox, el gateway reside en `10.0.2.1`, a diferencia del modo NAT simple (`10.0.2.2`). Se corrigió el archivo `50-cloud-init.yaml` y se aplicaron los cambios, restaurando el tráfico exterior. Adicionalmente, se instaló y configuró `openssh-server` gestionando los accesos a través del firewall UFW.

---

### Fase 2: Capa de Almacenamiento (Caché)

Se instaló Redis en la VM1. Como medida de seguridad predeterminada, el servicio restringía el acceso exclusivamente a la interfaz loopback.

**Resolución:** Se editó el archivo `redis.conf`, modificando la directiva de enlace a `bind 0.0.0.0` y deshabilitando el modo protegido (`protected-mode no`). Esto abrió el puerto `6379`, permitiendo conexiones entrantes desde la IP asignada al servidor de Backend.

---

### Fase 3: Capa Lógica y Modelo Neuronal (Backend)

Se construyó una API REST con Node.js y Express. Para resolver la ecuación matemática, se implementó una red neuronal secuencial con múltiples capas densas ocultas utilizando funciones de activación ReLU, necesarias para procesar la no linealidad del problema cuadrático.

**Incidente:** Al ejecutar el servidor en Node, el proceso colapsó inmediatamente arrojando el error crítico `Illegal instruction (core dumped)`.

**Resolución:** Se determinó que la librería nativa de C++ (`@tensorflow/tfjs-node`) intentaba ejecutar instrucciones de procesamiento vectorial (AVX) que el hipervisor VirtualBox oculta por motivos de compatibilidad. El problema se solucionó migrando la dependencia a la versión basada íntegramente en JavaScript (`@tensorflow/tfjs`), estabilizando el entorno de ejecución.

---

### Fase 4: Capa de Presentación (Frontend)

Se desplegó una interfaz web estática alojada en el servidor web Apache dentro de la VM3, encargada de realizar peticiones asíncronas mediante `fetch`.

**Incidente:** Las peticiones del cliente arrojaban el error `ERR_CONNECTION_TIMED_OUT` en la consola del navegador.

**Resolución:** Se analizó el contexto de ejecución, confirmando que el JavaScript se ejecutaba en la máquina anfitriona (el equipo físico), la cual no poseía rutas hacia la red interna `10.0.2.x`. Se implementó una nueva regla de reenvío de puertos exponiendo el puerto `3454` de la API hacia el anfitrión, y se reescribió el endpoint a `http://localhost:3454`, consolidando la comunicación.

---

## 5. Flujo Operativo del Sistema

1. El cliente ingresa un escalar numérico ($x$) en la interfaz de usuario.
2. La API de Express intercepta la petición y consulta al cliente de Redis mediante la clave generada.
3. **Cache Hit:** Si el valor y su correspondiente resultado ($y$) residen en la memoria RAM, el Backend devuelve la respuesta inmediata con latencia mínima, omitiendo cualquier procesamiento matemático.
4. **Cache Miss:** De no existir un registro previo, el tensor es ingresado al modelo de Machine Learning, el cual infiere la predicción. El resultado computado se almacena en Redis para optimizar futuras solicitudes y se envía la respuesta al cliente.
