# 📌 Materiales y Componentes

Esta lista reúne todos los componentes electrónicos, mecánicos y de conexión necesarios para construir el **Robot Esquivador de Obstáculos**. El diseño está pensado para un montaje rápido y sin soldaduras obligatorias utilizando protoboard.

---

## ⚡ Electrónica y Control

## ⚡ Electrónica y Control

| Imagen | Componente | Cantidad | Descripción / Función |
| :---: | :--- | :---: | :--- |
| <img src="../../assets/images/arduinonano.jpeg" width="65" style="border-radius: 6px;"> | **Arduino Nano** | 1 | Microcontrolador principal encargado de leer el sensor y controlar la lógica de evasión. |
| <img src="../../assets/images/tb6612fng.jpeg" width="65" style="border-radius: 6px;"> | **Driver TB6612FNG** | 1 | Puente H dual de alta eficiencia para controlar el sentido de giro y velocidad (PWM) de ambos motores. |
| <img src="../../assets/images/hcsr04.jpeg" width="65" style="border-radius: 6px;"> | **Sensor Ultrasónico HC-SR04** | 1 | Sensor frontal encargado de medir la distancia hacia los obstáculos mediante ultrasonido. |
| <img src="../../assets/images/protobard.jpeg" width="65" style="border-radius: 6px;"> | **Protoboard de 400 puntos** | 1 | Base de prototipado donde se montan el Arduino Nano y el driver TB6612FNG sin necesidad de soldar. |
| <img src="../../assets/images/lipo2s.jpeg" width="65" style="border-radius: 6px;"> | **Batería LiPo 2S (7.4 V)** | 1 | Fuente de alimentación principal para los motores y la lógica del sistema. |

---

## ⚙️ Tracción y Estructura

| Componente | Cantidad | Descripción / Función |
| :--- | :---: | :--- |
| **Motorreductores amarillos TT (1 eje)** | 2 | Actuadores de tracción diferencial montados en los laterales del chasis. |
| **Chasis impreso en 3D** | 1 | Estructura principal diseñada para alojar los motores, la protoboard, la batería y el sensor frontal. |
| **Rines y gomas** | 2 | Conjunto de ruedas con banda de goma para asegurar buena tracción en piso liso. |
| **Tornillos M3 × 5 cm (50 mm)** | 2 | Fijación pasante para asegurar firmemente los motorreductores amarillos al chasis (con sus respectivas tuercas). |

---

## 🔌 Cableado y Conexiones

| Componente | Uso Recomendado |
| :--- | :--- |
| **Cables jumper Macho–Macho** | Conexiones internas entre el Arduino Nano y el driver TB6612FNG en la protoboard. |
| **Cables jumper Hembra–Macho** | Conexión directa desde los pines del sensor ultrasónico HC-SR04 hacia la protoboard. |
| **Cable de timbre / protoboard** | Puentes fijos, planos y ordenados sobre la protoboard para evitar falsos contactos o cables levantados. |

<div style="margin-top: 2rem;">
  <a href="../ensamblaje/" style="display: inline-block; background: #0097a7; color: #fff; font-weight: bold; padding: 0.6rem 1.2rem; border-radius: 6px; text-decoration: none;">
    → Siguiente: Ensamblaje y Conexiones
  </a>
</div>