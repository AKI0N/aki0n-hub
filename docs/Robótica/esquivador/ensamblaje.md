# 🛠️ Ensamblaje y Conexiones Eléctricas

Esta guía detalla paso a paso el montaje mecánico del **Robot Esquivador de Obstáculos** sobre su chasis impreso en 3D y el cableado en protoboard para que el sistema funcione desde la primera prueba.

---

## 🔩 Paso 1: Montaje Mecánico del Chasis

1. **Motores Amarillos TT:**
   - Ubica ambos motorreductores amarillos (1 eje) dentro de los soportes laterales traseros del chasis 3D, cuidando que los ejes salgan alineados hacia los costados y los terminales eléctricos queden orientados hacia el interior (hacia arriba/adelante).
   - Pasa los **2 tornillos M3 × 5 cm (50 mm)** a través de los orificios del chasis y de los motores, y ajústalos con sus tuercas por el lado opuesto sin apretar en exceso para evitar fisurar el plástico impreso.
2. **Rines y Gomas:**
   - Inserta los rines a presión sobre el eje tipo D de cada motorreductor amarillo.
   - Coloca las gomas sobre los rines asegurándote de que asienten de manera uniforme en toda la circunferencia para evitar vibraciones al avanzar.
3. **Sensor Ultrasónico HC-SR04:**
   - Introduce los dos transductores cilíndricos del sensor **HC-SR04** desde el interior hacia los dos orificios frontales del chasis 3D.
   - Verifica que los pines del sensor queden orientados hacia el interior del habitáculo (como se muestra en el diseño) para facilitar la conexión con cables jumper Hembra–Macho.
4. **Soportes Inferiores (Patines de Apoyo):**
   - En la parte inferior delantera del chasis se encuentran los alojamientos para los dos **soportes / topes de apoyo**.
   - Aplica una gota pequeña de pegamento instantáneo (tipo *brujita* / cianoacrilato) y presiona cada soporte en su esquina durante unos segundos hasta que quede firme. Estos apoyos permiten que el robot se deslice suavemente por el suelo sin raspar la base.

---

## ⚡ Paso 2: Conexiones Electrónicas en Protoboard

El circuito integra el **Arduino Nano**, el puente H **TB6612FNG**, el sensor **HC-SR04** y los dos motores TT directamente sobre la **protoboard de 400 puntos**:

<div align="center" style="margin: 1.5rem 0;">
  <img src="../../assets/images/Electronica_esq.PNG" alt="Esquema de conexiones en protoboard del Esquivador de Obstáculos" style="max-height: 460px; width: auto; border-radius: 12px; border: 1px solid rgba(0, 184, 212, 0.35); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45); display: inline-block;">
</div>

!!! warning "Nota sobre la Alimentación (LiPo 2S vs. Pila de 9V)"
    En el diagrama ilustrativo aparece una **pila cuadrada de 9V** únicamente como referencia visual del punto donde se conecta la energía positiva y negativa en el riel inferior de la protoboard. **En el armado real debes utilizar una batería LiPo 2S (7.4 V)**, ya que las pilas de 9V comunes no entregan la corriente suficiente para mover ambos motores y provocan que el Arduino se reinicie constantemente.

### Guía rápida de conexión:
* **Alimentación (Rieles de la protoboard):** Conecta el positivo (`+`) de la **LiPo 2S** al pin `VIN` del Arduino Nano y al pin `VM` del driver **TB6612FNG**. Conecta el negativo (`-`) a la línea común de `GND` del Arduino, del driver y del sensor.
* **Lógica del TB6612FNG:** El pin `VCC` del driver se alimenta desde los **5V** del Arduino Nano (mismo riel que alimenta al HC-SR04).
* **Control de Motores (Arduino Nano → TB6612FNG):** Las señales digitales y PWM salen desde los pines superiores del Arduino (`D3` a `D9`) hacia las entradas de control del driver (`PWMA`, `AIN1`, `AIN2`, `STBY`, `BIN1`, `BIN2`, `PWMB`).
* **Salidas de Motores:** Conecta cada motorreductor amarillo a los pares de salida correspondientes del TB6612FNG (`AO1`/`AO2` y `BO1`/`BO2`).
* **Sensor Ultrasónico HC-SR04:**
  - `VCC` → **5V** del Arduino Nano.
  - `GND` → **GND** común.
  - `Trig` / `Echo` → Pines digitales **D10 / D11** del Arduino mediante cables jumper Hembra–Macho.

  <div align="center" style="margin: 1.5rem 0;">
  <img src="../../assets/images/Conexiones.jpeg" alt="Robot Esquivador de Obstáculos" style="max-height: 420px; width: auto; border-radius: 12px; border: 1px solid rgba(0, 184, 212, 0.35); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45); display: inline-block;">
</div>


---

## 📦 Paso 3: Fijación Interna de Componentes

Una vez verificadas las conexiones y probado el giro de las ruedas:

1. **Protoboard de 400 puntos:** Coloca cinta doble cara en la base de la protoboard y fíjala firmemente en la zona central del chasis, justo detrás del sensor ultrasónico HC-SR04.
2. **Batería LiPo 2S:** Asegura la batería con cinta doble cara en el espacio posterior entre la protoboard y los motores TT (tal como indica el diseño CAD) para mantener el centro de gravedad bajo y evitar que se mueva durante los giros.
3. **Orden del cableado:** Acomoda los cables jumper sobrantes hacia los laterales para que no rocen las ruedas ni interfieran con los ejes de los motores.

<div style="margin-top: 2rem;">
  <a href="../codigo/" style="display: inline-block; background: #0097a7; color: #fff; font-weight: bold; padding: 0.6rem 1.2rem; border-radius: 6px; text-decoration: none;">
    → Siguiente: Código Arduino
  </a>
</div>