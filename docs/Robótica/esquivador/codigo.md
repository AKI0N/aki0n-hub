# 💻 Código Arduino

Este sketch controla la lógica autónoma del **Robot Esquivador de Obstáculos** utilizando el sensor ultrasónico **HC-SR04** y el puente H **TB6612FNG**. El código incluye monitoreo por **Puerto Serial (9600 baudios)** para verificar las lecturas de distancia y el estado de cada maniobra durante las pruebas.

---

## ⚙️ ¿Cómo Funciona la Lógica?

1. **Lectura de distancia (`medirDistanciaCm()`):** Envía un pulso de 10 µs por `TRIG_PIN` y mide el rebote en `ECHO_PIN` con un límite de espera (*timeout*) de 25 ms (~4 m máx.). Si no recibe eco, devuelve `999` para indicar que el camino está despejado.

2. **Secuencia de evasión:** Cuando detecta un obstáculo a una distancia igual o menor a `DISTANCIA_UMBRAL`:

    - Se detiene brevemente (`500 ms`) para evitar latigazos en los motores.
    - Retrocede durante `TIEMPO_RETROCESO`.
    - Hace una pausa corta (`300 ms`), **gira a la derecha** durante `TIEMPO_GIRO` y se detiene (`200 ms`) antes de retomar la marcha.
    - *Nota:* En esta versión el robot está configurado para girar a la **derecha**, pero puedes cambiar el sentido de giro a la **izquierda** modificando los pines en la función `girarDerecha()`.

3. **Motor B invertido:** En `avanzar()` y `retroceder()`, la polaridad del Motor B está invertida por software para compensar el montaje enfrentado de ambos motores TT en el chasis 3D.

!!! tip "¿Quieres que gire a la izquierda?"
    En este código el robot gira por defecto hacia la **derecha**, pero si prefieres que evada hacia la **izquierda**, simplemente invierte los estados `HIGH` y `LOW` dentro de la función `girarDerecha(int vel)`:

    ```cpp
    void girarIzquierda(int vel) {
      // Motor A atrás, Motor B adelante
      digitalWrite(AI1, LOW);
      digitalWrite(AI2, HIGH);
      analogWrite(PWMA, vel);

      digitalWrite(BI1, LOW);
      digitalWrite(BI2, HIGH);
      analogWrite(PWMB, vel);
    }
    ``` 
    Luego, en el `loop()`, solo cambia la llamada `girarDerecha(VELOCIDAD);` por `girarIzquierda(VELOCIDAD);`.

---

## 🎛️ Parámetros Ajustables

Puedes calibrar el comportamiento del robot modificando únicamente estas constantes al inicio del código:

| Parámetro | Valor Actual | Descripción |
| :--- | :---: | :--- |
| **`VELOCIDAD`** | `100` | Potencia PWM de los motores (`0` a `255`). Sube este valor si necesitas más fuerza o bájalo para pruebas en mesa. |
| **`DISTANCIA_UMBRAL`** | `4` | Distancia mínima en **cm** para activar la evasión. Puedes subirlo a `15` o `20` si el robot va a mayor velocidad. |
| **`TIEMPO_RETROCESO`** | `2000` | Tiempo en milisegundos que el robot retrocede (`2000 ms` = 2 segundos). |
| **`TIEMPO_GIRO`** | `600` | Tiempo en milisegundos que gira a la derecha para buscar una ruta libre. |

---
## 📄 Sketch Completo

Copia el siguiente código en **Arduino IDE**, selecciona la placa **Arduino Nano** (procesador *ATmega328P* o *Old Bootloader*) y súbelo por USB:

```cpp title="esquivador.ino" linenums="1"
// ==========================================
// DEFINICIÓN DE PINES
// ==========================================

// Driver TB6612FNG
const int AI1  = 3;   // Dirección Motor A (1)
const int AI2  = 4;   // Dirección Motor A (2)
const int PWMA = 5;   // Velocidad Motor A (PWM)
const int STBY = 6;   // Standby (HIGH = activo)
const int BI1  = 7;   // Dirección Motor B (1)
const int BI2  = 8;   // Dirección Motor B (2)
const int PWMB = 9;   // Velocidad Motor B (PWM)

// Sensor Ultrasónico HC-SR04
const int TRIG_PIN = 10;
const int ECHO_PIN = 11;

// ==========================================
// PARÁMETROS DE CONTROL Y TIEMPOS
// ==========================================
const int VELOCIDAD = 100;          // Velocidad (0 a 255)
const int DISTANCIA_UMBRAL = 4;     // Umbral de detección en cm

const int TIEMPO_RETROCESO = 2000;  // 2 segundos retrocediendo
const int TIEMPO_GIRO = 600;        // Tiempo de giro hacia la derecha

void setup() {
  Serial.begin(9600);
  Serial.println("--- Secuencia de Evasión Iniciada ---");

  // Configuración de pines del driver
  pinMode(AI1, OUTPUT);
  pinMode(AI2, OUTPUT);
  pinMode(PWMA, OUTPUT);
  pinMode(STBY, OUTPUT);
  pinMode(BI1, OUTPUT);
  pinMode(BI2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  // Configuración de pines del ultrasónico
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // Habilitar puente H
  digitalWrite(STBY, HIGH);
}

void loop() {
  long distancia = medirDistanciaCm();

  Serial.print("Distancia: ");
  Serial.print(distancia);
  Serial.println(" cm");

  // Detección de obstáculo
  if (distancia > 0 && distancia <= DISTANCIA_UMBRAL) {
    Serial.println(">> Obstáculo detectado <<");

    // 1. Se detiene
    Serial.println("1. Detenido");
    detener();
    delay(500);

    // 2. Retrocede
    Serial.println("2. Retrocediendo...");
    retroceder(VELOCIDAD);
    delay(TIEMPO_RETROCESO);

    // 3. Se detiene
    Serial.println("3. Detenido");
    detener();
    delay(300);

    // 4. Gira a la derecha
    Serial.println("4. Girando a la derecha...");
    girarDerecha(VELOCIDAD);
    delay(TIEMPO_GIRO);

    // Parada suave antes de reanudar
    detener();
    delay(200);

    Serial.println("5. Reanudando marcha hacia adelante...");
  } else {
    // Si no hay obstáculo, avanza continuamente
    avanzar(VELOCIDAD);
  }

  // Pequeño intervalo para no saturar lecturas ultrasónicas
  delay(40);
}

// ==========================================
// LECTURA DE DISTANCIA (HC-SR04)
// ==========================================
long medirDistanciaCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duracion = pulseIn(ECHO_PIN, HIGH, 25000); // 25ms timeout (~4m máx)

  if (duracion == 0) {
    return 999; // Sin eco en el rango, camino despejado
  }

  return duracion / 58.2;
}

// ==========================================
// MOVIMIENTOS (CON MOTOR B INVERTIDO)
// ==========================================

void avanzar(int vel) {
  // Motor A: normal
  digitalWrite(AI1, HIGH);
  digitalWrite(AI2, LOW);
  analogWrite(PWMA, vel);

  // Motor B: polaridad corregida
  digitalWrite(BI1, LOW);
  digitalWrite(BI2, HIGH);
  analogWrite(PWMB, vel);
}

void retroceder(int vel) {
  // Motor A: reversa
  digitalWrite(AI1, LOW);
  digitalWrite(AI2, HIGH);
  analogWrite(PWMA, vel);

  // Motor B: reversa
  digitalWrite(BI1, HIGH);
  digitalWrite(BI2, LOW);
  analogWrite(PWMB, vel);
}

void girarDerecha(int vel) {
  // Motor A adelante, Motor B atrás
  digitalWrite(AI1, HIGH);
  digitalWrite(AI2, LOW);
  analogWrite(PWMA, vel);

  digitalWrite(BI1, HIGH);
  digitalWrite(BI2, LOW);
  analogWrite(PWMB, vel);
}

void detener() {
  analogWrite(PWMA, 0);
  analogWrite(PWMB, 0);

  digitalWrite(AI1, LOW);
  digitalWrite(AI2, LOW);
  digitalWrite(BI1, LOW);
  digitalWrite(BI2, LOW);
}
```
<div style="margin-top: 2rem;">
  <a href="../descarga/" style="display: inline-block; background: #0097a7; color: #fff; font-weight: bold; padding: 0.6rem 1.2rem; border-radius: 6px; text-decoration: none;">
    → Siguiente: Descarga STL
  </a>
</div>
