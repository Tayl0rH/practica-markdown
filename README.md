# Del Núcleo a la Periferia: El Paisaje Computacional Moderno

Este documento recoge la teoría sobre los ecosistemas de *Cloud, Edge, Fog y Mist Computing*, analizando cómo la computación se ha desplazado desde centros de datos centralizados hasta el origen mismo de los datos.

---

## 1. La Migración a la Nube: Una necesidad Estratégica

Actualmente, la transformación digital ha dejado de ser opcional para convertirse en un paso esencial para la competencia entre empresas. Los objetivos principales incluyen:

- **Visión 360º del Cliente**: Unificando datos para obtener un conocimiento profundo. 
- **Optimización de Operaciones**: Reducir el exceso de stock y mejorar la logística. 
- **Agilidad del Mercado**: Capacidad de respuesta rápida ante nuevas tendencias.

### Beneficios del Cloud Computing
El *Cloud Computing* ofrece una alternativa rentable y escalable frente a la infraestructura local (*on-premise*). Sus ventajas son:

1. **Menos Costes**: No contribuyen inicialmente al hardware y reduce el gasto energético.
2. **Mayor Escalabilidad**: Ajusta recursos según la demanda del mercado.
3. **Fiabilidad y Productividad**: Facilita el teletrabajo y garantiza la disponibilidad del servicio.
4. **Seguridad Mejorada**: Los proveedores tienen equipos especializados en siberseguridad.

>**Dato Curioso**: Más del 80% de las empresas tienen una visión positiva de esta tecnología tras los primeros seis meses de implantación.

---

## 2. Modelos de Servicio y Responsabilidad

La elección de un modelo de servicio depende de las necesidades técnicas y de gestión de cada empresa.

### Tipos de modelos

* **IaaS (Infraestructura as a Service)**: El cliente controla la infraestructura virtual (redes, servidores) sin gestionar el hardware físico.
```
python
//Definición de una red virtual en la nube
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "Red-Corporativa"
  }
}
```

* **PaaS (Software as a Servise)**: Etorno para desarrolladores donde el proveedor gestiona el SO y el Hardware.
* **SaaS (Software as Service)**: Solución lista para usar; el cliente solo utiliza el software.
* **CaaS (Container as a Servise)**: Modelo intermedio enfocado en la gestión de aplicaciones mediante contenedores.

### Espectro de Responsabilidad
[AWS Shared Model](https://aws.amazon.com/es/compliance/shared-responsibility-model/)

A continuación se detalla qué parte es manejada por el cliente según el modelo, donde el control disminuye a favor de la comodidad a medida que avanza hacia el **SaaS**.

| Capa                  | IaaS    | CaaS    | PaaS    | SaaS    |
|-----------------------|---------|---------|---------|---------|
| Datos y Configuración | Cliente | Cliente | Cliente | Cliente |
| Aplicación            | Cliente | Cliente | Cliente | Proveedor|
| Runtime               | Cliente | Cliente | Proveedor| Proveedor|
| Sistema Operativo     | Cliente | Proveedor| Proveedor| Proveedor|
| Hardware              | Proveedor| Proveedor| Proveedor| Proveedor|

---

## 3. El Desafío del IoT y la "Tiranía de la Latencia".
El éxito de la nube ha impulsado un mundo hiperconectado donde el _Internet de las Cosas_ **(IoT)** genera volúmenes masivos de datos. Esto presenta límites críticos:

* **Saturación de Redes**: El tráfico masivo hacia centros remotos puede colapsar la infraestructura.[Azure ioT Edge](https://learn.microsoft.com/es-es/azure/iot-edge/)
* **Necesidad de Respuesta Inmediata**: Aplicaciones críticas requieren decisiones en milisegundos.

**La latencia** se define como el tiempo que tardan los datos en viajar desde el dispositivo al servidor y volver. Para un vehículo autónomo que debe frenar instantaneamente, esperar el proceso en la nube lejana es inviable dado que es una decisión que llegaría demasiado tarde.

---

## 4. La Solución en la Periferia: Edge Computing

El _Edge Computing_ procesa os datos cerca del lugar donde se generan, en lugar de enviarlos a un centro remoto.
[Cloudflare Workers](https://workers.cloudflare.com/)

### Ventajas del Procesamiento Local
* **Reducción de Latencia**: Decisiones casi instantáneas.
Ejemplo: Un vehículo Autónomo.
* **Ahorro de Ancho de Banda**: Solo se envía a la nube la información relevante ya procesada.
Ejemplo: Semáforos que optimizan el tráfico real.
* **Privacidad**: Los datos sensibles no abandonan el perímetro local.
Ejemplo: Reconocimiento facial en teléfonos sin enviar fotos a servidores.

Un ejemplo de dispositivo edge:
*Ejemplo: Script simple en un sensor Edge para filtrar ruido*
```
//Ejemplo: Script simple en un sensor Edge para filtrar ruido
python
def process_sensor_data(temp):
    # Solo enviamos a la nube si la temperatura es crítica (> 70ºC)
    if temp > 70:
        send_to_cloud({"alert": "Overheating", "value": temp})
    else:
        # Si es normal, solo lo registramos localmente (Mist/Edge)
        save_local_log(temp)
```

---

## 5. Fog y Mist Computing: Profundizando en la Proximidad

La "proximidad" no es un punto único, sino un espectro de capas intermedias:
1. **Mist(Rocío)**: Procesamiento inmediato directamente en microcontroladores o sensores. Es la capa más cercana a los datos.
2. **Fog(Niebla))**: Procesamiento de ámbito local o regional (ej. un campus o fábrica) que da servicio a múltiples nodos _edge_.
3. **Cloud(Nube))**: Procesamiento más lejano y centralizado para análisis a gran escala.

---

## 6. El Continuo Computacional

El paradigma moderno no trata de elegir una única ubicación, sino de entender el *continuo computacional* que va desde el sensor hasta la nube.

### ¿Cuándo usar cada herramienta?

| Característica | **Mist / Edge** | **Fog** | **Cloud** |
| :--- | :--- | :--- | :--- |
| **Escenario** | Procesamiento en el origen | Red local / Nodos regionales | Centros de datos centralizados |
| **Tiempo de respuesta** | **Instantáneo (ms)** | Rápido (no instantáneo) | No sensible al tiempo |
| **Conexión a Internet** | Inestable o inexistente | Local / Regional | Estable necesaria |
| **Volumen de datos** | Datos locales sensibles | Agregación de varios nodos | Big Data histórico |

### La Síntesis: Sistemas Híbridos

La arquitectura del futuro combina el poder de la nube con la agilidad del borde en un ciclo continuo:

* **Captura y Respuesta** en tiempo real.
* **Agregación y Análisis** local.
* **Análisis profundo** y re-entrenamiento de modelos de IA.
* **Despliegue** de nuevos modelos de vuelta al _Edge_.

