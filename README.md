<div align="center">

# 🎮 Arcadeishon

**Juego de plataformas 2D con scroll en todas las direcciones. Esquiva enemigos y minas, salta entre plataformas y llega a la meta.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green)
![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange)

<!-- ![Captura del juego](docs/screenshot.png) -->

</div>

---

## 📖 Descripción

**Arcadeishon** es un videojuego de plataformas en 2D hecho con **Python y Pygame**. Controlas a un soldado que debe recorrer un nivel lleno de plataformas de colores, esquivar esqueletos patrulleros y evitar minas para llegar hasta el objetivo final.

La cámara sigue al jugador con **scroll horizontal y vertical**, así que el nivel es mucho más grande que la ventana de 800 × 600.

## 🎯 Objetivo del juego

1. Mueve a tu personaje por las plataformas y sube o baja por el nivel.
2. Evita a los **esqueletos**: si los tocas, pierdes.
3. Evita las **minas de fuego**: destruyen todo lo que las toca, incluido tú.
4. No te caigas fuera del mapa.
5. Llega hasta el **objetivo final** (el hongo) para ver el mensaje **"¡GANASTE!"**.

## ✨ Características

- 🏃 Movimiento lateral y salto con gravedad
- 🧱 Colisiones con paredes y plataformas
- 🎥 Scroll horizontal y vertical que sigue al jugador
- 💀 Enemigos que patrullan de un lado a otro
- 💣 Minas estáticas que destruyen lo que las toca
- 🏁 Meta de victoria y pantallas de "¡GANASTE!" y "JUEGO TERMINADO"
- 🖼️ Fondo y sprites con imágenes personalizadas

## 🛠️ Tecnologías

- **Python 3.10+**
- **[Pygame](https://www.pygame.org/)**

## 📦 Instalación

1. Clona el repositorio:

   ```bash
   git clone https://github.com/TU-USUARIO/Arcadeishon.git
   cd Arcadeishon
   ```

2. (Opcional) Crea un entorno virtual:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Linux / macOS
   ```

3. Instala Pygame:

   ```bash
   pip install pygame
   ```

## ▶️ Cómo ejecutar

```bash
python arcade.py
```

> Las imágenes del juego deben estar en la **misma carpeta** que `arcade.py` y con estos nombres exactos, o el juego no iniciará:
>
> | Archivo | Uso |
> |---------|-----|
> | `idea fondo.jpg` | Fondo del nivel |
> | `militar.png` | Personaje principal |
> | `esqueleto3.png` | Enemigos |
> | `f1re.png` | Minas |
> | `hongo.png` | Objetivo final |

## 🎮 Controles

| Acción               | Tecla |
|----------------------|-------|
| Moverse a la izquierda | `←`  |
| Moverse a la derecha   | `→`  |
| Saltar                 | `↑`  |
| Cerrar el juego        | Cerrar la ventana |

> Solo puedes saltar cuando estás parado sobre una plataforma.

## ⚖️ Reglas del juego

| Situación | Resultado |
|-----------|-----------|
| Tocar el objetivo (hongo) | 🏆 **¡GANASTE!** |
| Tocar un esqueleto | 💀 **JUEGO TERMINADO** |
| Tocar una mina | 💀 **JUEGO TERMINADO** |
| Caer fuera de la pantalla | 💀 **JUEGO TERMINADO** |

## 📁 Estructura del proyecto

```
Arcadeishon/
├── arcade.py          # Código completo del juego
├── idea fondo.jpg     # Fondo
├── militar.png        # Sprite del jugador
├── esqueleto3.png     # Sprite de los enemigos
├── f1re.png           # Sprite de las minas
├── hongo.png          # Sprite del objetivo
└── README.md
```

## ⚙️ Ajustes rápidos

Al inicio de `arcade.py` puedes cambiar valores para personalizar el juego:

| Variable | Qué controla | Valor actual |
|----------|--------------|--------------|
| `gravedad` | Fuerza de la gravedad | `0.35` |
| `salto` | Fuerza del salto (negativo = hacia arriba) | `-9` |
| `win_width` / `win_height` | Tamaño de la ventana | `800 × 600` |
| `h_width` / `h_heigth` | Tamaño del personaje | `65 × 90` |

La velocidad de movimiento del jugador se define en el bucle principal (`robin.x_speed = ±5`).

## 🚧 Próximas mejoras

- [ ] Reiniciar la partida sin cerrar la ventana
- [ ] Sistema de vidas
- [ ] Más niveles y enemigos
- [ ] Música y efectos de sonido
- [ ] Menú de inicio
- [ ] Contador de tiempo y puntuación

## 🤝 Contribuir

1. Haz un fork del proyecto
2. Crea una rama: `git checkout -b mi-mejora`
3. Haz commit: `git commit -m "Agrega mi mejora"`
4. Sube la rama: `git push origin mi-mejora`
5. Abre un Pull Request

## 👤 Autor

**Axel** — [GitHub](https://github.com/axprbo-source)
