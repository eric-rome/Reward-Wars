# 🧠 Reward Wars – Entorno de Aprendizaje por Refuerzo para un Juego de Estrategia por Turnos

<p align="center">
  <img src="img/game.png" width="600"/>
</p>

**Reward Wars** es un proyecto de TFG desarrollado en la **Universitat Autònoma de Barcelona**.  
Consiste en el diseño e implementación de un **entorno personalizado para Gymnasium** donde agentes de **aprendizaje por refuerzo (RL)** aprenden a combatir en un juego de **estrategia por turnos** inspirado en clásicos como *Advance Wars* y *Fire Emblem*.

Este proyecto combina **inteligencia artificial, diseño de videojuegos y desarrollo de software**, y demuestra mi capacidad para **crear entornos complejos desde cero, integrarlos con librerías de RL y analizar el rendimiento de múltiples algoritmos de IA**.

---

## 🎯 Objetivos del Proyecto

- Diseñar un entorno de estrategia por turnos con mecánicas tácticas claras.  
- Entrenar y comparar algoritmos de RL (**PPO, A2C, DQN, Maskable PPO**) usando **Stable-Baselines3**.  
- Aplicar técnicas avanzadas como *transfer learning*, *reward shaping* y redes convolucionales con atención.  
- Evaluar la evolución de los agentes en **7 fases de dificultad progresiva**.

---

## ⚔️ Mecánicas del Juego

- Tablero dividido en casillas, con **terrenos que afectan al combate** (bosques, colinas, campamentos, obstáculos).  
- Tres tipos de unidades con un **triángulo de debilidades**:  
  - 🛡️ **Soldado** (fuerte vs arquero, débil vs caballero)  
  - 🏹 **Arquero** (fuerte vs caballero, débil vs soldado)  
  - 🐎 **Caballero** (fuerte vs soldado, débil vs arquero)  
- Turnos alternos: cada unidad realiza primero una **fase de movimiento** y luego una **fase de ataque**.  
- Objetivo: **eliminar todas las unidades del equipo rival**.

---

## 🧩 Arquitectura del Entorno

- Compatible con la API estándar de **Gymnasium** (`reset()` / `step()`).  
- Observaciones espaciales multicanal (21 canales con información de unidades, salud, terreno, fase, etc.).  
- Espacio de acciones `Discrete(5)` (no hacer nada, mover/atacar en 4 direcciones).  
- Penalizaciones por acciones inválidas y recompensas por comportamiento estratégico.  
- Uso de un extractor convolucional personalizado (**EnhancedTacticalFeatureExtractor**) con mecanismos de **atención espacial y de canal**.

---

## 🤖 Entrenamiento de IA

Se entrenaron cuatro algoritmos en 7 fases crecientes de dificultad:

| Algoritmo        | Características principales                   |
|-----------------|-----------------------------------------------|
| **PPO**          | Políticas estables y eficientes                |
| **A2C**           | Actor-Crítico híbrido con baja varianza         |
| **DQN**           | Basado en valor Q, muy resolutivo               |
| **Maskable PPO**  | Evita acciones inválidas, gran adaptabilidad   |

Los agentes **aprendieron desde combates simples 2v2 hasta escenarios completos 6v6 con obstáculos y terreno especial**, utilizando *transfer learning* y monitorización con **TensorBoard**.

📊 Los resultados finales mostraron a **DQN y Maskable PPO como los agentes más eficaces**, alcanzando puntuaciones de hasta **985 puntos** en duelos entre modelos entrenados.

---

## 🎨 Recursos Gráficos

Durante el desarrollo se emplearon sprites del pack **Tiny RPG Character Asset Pack** de [Zerie](https://zerie.itch.io/tiny-rpg-character-asset-pack), exclusivamente con fines académicos.  
> ⚠️ Por motivos de licencia, los sprites se han eliminado del repositorio público.  
> Si no se encuentran, el entorno usa **formas geométricas básicas** como alternativa visual.

---

## 🧑‍💻 Autor

**Eric Rodríguez Merichal**  
📧 ericrmerichal@gmail.com  
📍 Universitat Autònoma de Barcelona (UAB)  
📅 Junio de 2025  

Este proyecto refleja mi pasión por el diseño de videojuegos y la inteligencia artificial, y muestra mi capacidad para combinar **programación, diseño de mecánicas, IA y análisis de resultados** en un proyecto completo de desarrollo.

---

## 📂 Repositorio

🔗 [GitHub – Reward Wars (TFG)](https://github.com/Ciireex/TFG_1496793)
