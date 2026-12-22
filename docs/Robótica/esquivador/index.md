# 🤖 Robot Esquivador de Obstáculos

Bienvenido a la guía de construcción del **Esquivador de Obstáculos**, un robot móvil autónomo diseñado como plataforma práctica para dominar la integración entre **sensores, electrónica de potencia y programación en Arduino**.

---

## 🎯 Objetivo del Proyecto

El objetivo principal es construir desde cero un vehículo diferencial capaz de **desplazarse de forma autónoma**, detectar objetos en su trayectoria mediante ultrasonido y tomar decisiones de giro o retroceso en tiempo real sin intervención humana.

---

## ⚙️ ¿Cómo Funciona?

La lógica del robot se basa en un ciclo continuo de tres etapas:

1. **Percepción (Sensor Ultrasónico HC-SR04):** Emite un pulso acústico frontal y mide el tiempo que tarda en rebotar para calcular la distancia exacta al obstáculo más cercano.
2. **Procesamiento (Arduino):** Evalúa si la distancia medida está por debajo del umbral de seguridad configurado (por ejemplo, **15 cm – 20 cm**).
3. **Acción (Driver TB6612FNG + Motores):** Si el camino está despejado, avanza; si detecta un obstáculo, detiene las ruedas, retrocede brevemente y gira para buscar una ruta libre.

---

## 🧩 Resumen de la Guía

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem; margin: 1.5rem 0;">

  <div style="border: 1px solid rgba(0, 229, 255, 0.2); border-radius: 8px; padding: 1rem; background: rgba(0, 229, 255, 0.03);">
    <strong style="color: #00e5ff;">📌 Materiales</strong>
    <p style="font-size: 0.85rem; color: #cbd5e1; margin: 0.4rem 0 0;">Lista completa de electrónica, motores y tornillería necesaria.</p>
  </div>

  <div style="border: 1px solid rgba(0, 229, 255, 0.2); border-radius: 8px; padding: 1rem; background: rgba(0, 229, 255, 0.03);">
    <strong style="color: #00e5ff;">🛠️ Ensamblaje</strong>
    <p style="font-size: 0.85rem; color: #cbd5e1; margin: 0.4rem 0 0;">Montaje del chasis 3D, cableado del puente H y sensor frontal.</p>
  </div>

  <div style="border: 1px solid rgba(0, 229, 255, 0.2); border-radius: 8px; padding: 1rem; background: rgba(0, 229, 255, 0.03);">
    <strong style="color: #00e5ff;">💻 Código Arduino</strong>
    <p style="font-size: 0.85rem; color: #cbd5e1; margin: 0.4rem 0 0;">Sketch listo para cargar con lógica de evasión y ajuste de velocidad.</p>
  </div>

  <div style="border: 1px solid rgba(0, 229, 255, 0.2); border-radius: 8px; padding: 1rem; background: rgba(0, 229, 255, 0.03);">
    <strong style="color: #00e5ff;">📥 Descarga STL</strong>
    <p style="font-size: 0.85rem; color: #cbd5e1; margin: 0.4rem 0 0;">Archivos 3D del chasis listos para laminar e imprimir.</p>
  </div>

</div>

---

## 🛠️ Requisitos Previos

* Conocimientos básicos de conexión en protoboard o soldadura de cables.
* Tener instalado **Arduino IDE** en tu computadora.
* Acceso a una impresora 3D (o servicio de impresión) para las piezas del chasis.

<div style="margin-top: 2rem;">
  <a href="materiales/" style="display: inline-block; background: #00e5ff; color: #000; font-weight: bold; padding: 0.6rem 1.2rem; border-radius: 6px; text-decoration: none;">
    → Siguiente: Ver Materiales
  </a>
</div>