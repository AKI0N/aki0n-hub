
# 🤖 Robot Esquivador de Obstáculos

Bienvenido a la guía de construcción del **Esquivador de Obstáculos**, un robot móvil autónomo diseñado como plataforma práctica para dominar la integración entre **sensores, electrónica de potencia y programación en Arduino**.

<div align="center" style="margin: 1.5rem 0;">
  <img src="../../../../assets/images/Robot_esq.jpeg" alt="Esquema de conexiones electrónicas" style="max-height: 480px; width: auto; border-radius: 12px; border: 1px solid rgba(0, 229, 255, 0.25); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.6); display: inline-block;">
</div>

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

<div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 1rem; margin: 1.5rem 0;">

  <div style="border: 1px solid rgba(0, 184, 212, 0.35); border-radius: 8px; padding: 1rem; background: rgba(0, 184, 212, 0.06);">
    <strong style="color: #0097a7;">📌 Materiales</strong>
    <p style="font-size: 0.85rem; margin: 0.4rem 0 0; opacity: 0.85;">Lista completa de electrónica, motores y tornillería necesaria.</p>
  </div>

  <div style="border: 1px solid rgba(0, 184, 212, 0.35); border-radius: 8px; padding: 1rem; background: rgba(0, 184, 212, 0.06);">
    <strong style="color: #0097a7;">🛠️ Ensamblaje</strong>
    <p style="font-size: 0.85rem; margin: 0.4rem 0 0; opacity: 0.85;">Montaje del chasis 3D, cableado del puente H y sensor frontal.</p>
  </div>

  <div style="border: 1px solid rgba(0, 184, 212, 0.35); border-radius: 8px; padding: 1rem; background: rgba(0, 184, 212, 0.06);">
    <strong style="color: #0097a7;">💻 Código Arduino</strong>
    <p style="font-size: 0.85rem; margin: 0.4rem 0 0; opacity: 0.85;">Sketch listo para cargar con lógica de evasión y ajuste de velocidad.</p>
  </div>

  <div style="border: 1px solid rgba(0, 184, 212, 0.35); border-radius: 8px; padding: 1rem; background: rgba(0, 184, 212, 0.06);">
    <strong style="color: #0097a7;">📥 Descarga STL</strong>
    <p style="font-size: 0.85rem; margin: 0.4rem 0 0; opacity: 0.85;">Archivos 3D del chasis listos para laminar e imprimir.</p>
  </div>

</div>

---

## 🛠️ Requisitos Previos

* Conocimientos básicos de conexión en protoboard.
* Tener instalado **Arduino IDE** en tu computadora.
* Acceso a una impresora 3D (o servicio de impresión) para las piezas del chasis.

<div style="margin-top: 2rem;">
  <a href="materiales/" style="display: inline-block; background: #00e5ff; color: #000; font-weight: bold; padding: 0.6rem 1.2rem; border-radius: 6px; text-decoration: none;">
    → Siguiente: Ver Materiales
  </a>
</div>