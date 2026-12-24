# 09 · Hizo que una máquina tocara Chopin

Lo emocionante no es que toque bien. Es haberla oído tocar mal.

**Necesitas:** Python. **Sale:** una simulación y un video.
**Lo vimos en:** [@michellelsun](https://x.com/michellelsun/status/2135385369529253900), que la hizo practicar 2.400 veces.

```text
Construye una mano robótica simulada y enséñale a tocar el piano. Quiero ver el proceso, no solo el resultado.

LA IDEA
Es la historia de alguien aprendiendo. Primero da pena, luego da risa y al final uno se queda callado.

LA MANO
- Diséñala con articulaciones y tendones creíbles, a partir de documentos públicos de manos robóticas. Cita cuáles usaste.
- Respeta límites de fuerza, velocidad y ángulo. Si un ser humano no podría, ella tampoco.

EL APRENDIZAJE
- Simulación física en MuJoCo. La pieza es la Fantasía-Impromptu de Chopin, que es de dominio público: empieza con ocho compases de la mano derecha.
- Premia tocar la nota correcta a tiempo y con suavidad. Castiga las teclas de más y los movimientos bruscos.
- Guarda el intento 1, el 10, el 100 y el último.

EL VIDEO, 25 SEGUNDOS, VERTICAL
1. El plano técnico, en líneas.
2. Las líneas toman cuerpo y la mano se cierra por primera vez.
3. Primer intento. Que se oiga el desastre completo.
4. Avance rápido entre intentos.
5. El último, sin cortes. En un momento el metal se vuelve transparente y se ven los tendones trabajando.

EL SONIDO
Sale solo de las teclas que la simulación de verdad presionó. Si falla una nota, se oye el fallo.

ANTES DE ENTREGAR
Dame la gráfica de notas correctas por intento, con los números reales. Si no llegó a tocar bien, dímelo y muéstrame hasta dónde llegó: no lo maquilles.
```

## Llévalo a tu negocio
La gente confía en quien muestra el intento número uno:

- **Academia:** el primer día de tu alumno y el día cien, con su permiso.
- **Taller o cocina:** las versiones que botaste antes de llegar a la buena.
- **Software:** cómo respondía tu asistente la primera semana y cómo responde hoy.

Al final del prompt, agrega: `En vez de una mano, el que aprende es [quién]. Lo que aprende es [qué]. Estos son mis datos reales: [datos].`
