# UltimaEntrega-Proyecto_Final

Videojuego de entrega de paquetes con tintes de terror, desarrollado en **Unity** como proyecto de la materia **Desarrollo de Entornos de Realidad Virtual y Aumentada**.

##  Equipo

| Integrante | Rol |
|---|---|
| Simón Alejandro Martínez Morato | [Programación / Diseño de niveles] |
| Dariana Lizbeth Pérez Peña | [Programación / Diseño de niveles]  |
| Ezequiel Abraham Banda Limón | [Sonido y efectos] |

## ¿De qué trata?

Eres un repartidor que llega a un edificio que parece abandonado. En la recepción, el recepcionista te da indicaciones y te advierte que tengas cuidado. Después subes en el ascensor y debes **entregar todos los paquetes del edificio**, puerta por puerta.

Dentro del edificio hay un **enemigo que patrulla** los pasillos. Si te detecta, te persigue y puede atacarte. Si mueres, la partida se reinicia.

**Objetivo:** entregar todos los paquetes y sobrevivir.

## Cómo se juega

1. Habla con el recepcionista para recibir la misión.
2. Sube en el ascensor.
3. Acércate a un paquete y presiona **E** para tomarlo.
4. Busca la puerta iluminada y presiona **E** para entregarlo.
5. Repite hasta entregar todos los paquetes.
6. Evita al enemigo. Si te alcanza, mueres y la partida se reinicia.

### Controles

| Acción | Tecla |
|---|---|
| Moverse | W A S D |
| Mirar | Ratón |
| Interactuar / tomar / entregar | E |
| Pausa | [Esc] |

##  Características implementadas

- Control de jugador en primera persona.
- Sistema de recolección y entrega de paquetes (`SistemaPaquetes`, `InventarioJugador`).
- Puertas de entrega iluminadas que guían al jugador.
- Interfaz con contador de paquetes entregados y mensajes de interacción.
- Interacción con el recepcionista y con el ascensor.
- Enemigo con IA: patrulla, persecución y ataque, usando `NavMeshAgent`.
- Escena cinemática al entregar el último paquete: cámara fija, diálogo y fundido a negro de 2 segundos. Después el enemigo aparece y comienza a perseguirte.
- Menú de pausa y pantalla de victoria.
- Sonido de pasos.
- Reinicio de la partida al morir.
- Modelos 3D de personajes y escenario.

## Cómo funciona (resumen técnico)

- **Paquetes:** el jugador detecta los paquetes con un *raycast* desde la cámara. Al presionar E, el paquete se coloca como hijo de un punto de anclaje frente al jugador. Al entregarlo, se destruye y aparece el siguiente.
- **Puertas:** cada entrega activa el brillo de la puerta correspondiente.
- **Enemigo:** una máquina de estados sencilla (patrulla → persecución → ataque) con navegación por NavMesh.
- **Cinemática final:** una corrutina desactiva el control del jugador y fija la cámara. Luego muestra el diálogo, hace el fundido a negro, recoloca al enemigo con `Warp()` y devuelve el control al jugador con el enemigo en persecución.

## 🛠️ Herramientas y tecnologías

- **Motor:** Unity [6000.3.22f1]
- **Lenguaje:** C#
- **Input System** de Unity
- **NavMesh / AI Navigation** para la IA del enemigo
- **TextMeshPro** y Canvas para la interfaz
- **Modelado 3D:** [Blender / MESHY.AI]


##  Instalación y ejecución

1. Descarga el zip del Drive:
   ```bash
https://drive.google.com/drive/folders/1nud2AlwO5Obq3PGz7hlmwcXfvleeL-fO?usp=drive_link
   ```
2. Abre el archivo ejecutable 


## Mejoras futuras

- Aumentar la cantidad de paquetes (de 3 o 5 hasta 50) con generación procedural de rutas y puertas.
- Más enemigos y distintos tipos de comportamiento.
- Sistema de vida, escondites y objetos de apoyo, como linterna o llaves.
- Más pisos y variedad de escenarios.
- Diálogos completos con voces y subtítulos.
- Guardado de progreso y puntos de control.
- Soporte completo para realidad virtual con controladores y locomoción cómoda.
- Elementos de realidad aumentada, por ejemplo una versión móvil.
- Música y diseño de audio espacial más ambiental.
- Optimización de iluminación y rendimiento.

## Referencias

- Unity Technologies. *Unity Manual*. https://docs.unity3d.com/Manual/
- Unity Technologies. *Navigation and Pathfinding (NavMesh)*. https://docs.unity3d.com/Manual/nav-NavigationSystem.html
- Unity Technologies. *Input System*. https://docs.unity3d.com/Packages/com.unity.inputsystem@latest
- Unity Technologies. *Coroutines*. https://docs.unity3d.com/Manual/Coroutines.html
  

## Licencia

Proyecto académico. [Todos los derechos reservados]

---
Desarrollado por Simón Alejandro Martínez Morato, Dariana Lizbeth Pérez Peña y Ezequiel Abraham Banda Limón.
