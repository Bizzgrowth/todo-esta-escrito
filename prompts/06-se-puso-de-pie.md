# 06 · Puso de pie un aeropuerto

¿Y si un lugar se cansara de estar acostado?

**Necesitas:** nada. **Sale:** una simulación 3D en el navegador.
**Lo vimos en:** [@lateascent](https://x.com/lateascent/status/2135110626682839278), con el aeropuerto de San Francisco.

```text
Elige el aeropuerto de [ciudad]. Quiero que se levante y camine.

LA IDEA
Visto desde arriba, un aeropuerto ya parece un cuerpo: brazos, articulaciones, un centro. Solo le falta decidirse. Todo debe tomarse en serio; la gracia está en que la física sea creíble.

INVESTIGA PRIMERO
Busca la planta real: terminales, pasarelas, torre de control, pistas, orientación. Dime qué parte del edificio será qué parte del cuerpo y por qué. Estima el peso total y explica la cuenta.

LA ESCENA, 45 SEGUNDOS
1. Vista aérea en calma, con aviones estacionados.
2. Las terminales se despegan de sus cimientos y se doblan por donde de verdad podrían doblarse.
3. Se arma, se apoya y casi se cae. Se pone de pie.
4. Camina cruzando las pistas.
5. Mira a cámara. Fin.

LA FÍSICA
- Muestra el centro de masa y el punto de apoyo. Si uno se sale del otro, tiene que tambalearse.
- A esa escala todo es lento: calcula cuánto tarda un paso según la altura de la pierna, y respétalo.
- Cada pisada levanta polvo y mueve lo que tenga cerca.

CÓMO SE CONSTRUYE
Three.js, geometría propia, estilo de maqueta impresa: colores planos, sombras suaves y letreros reales de cada terminal. El sonido de cada paso es grave, largo y llega un poco después de verse.

ANTES DE ENTREGAR
Grafica la distancia entre el centro de masa y el apoyo durante toda la caminata. Si pasa más de un segundo afuera, no está caminando: está flotando. Corrígelo.
```

## Llévalo a tu negocio
Todo negocio tiene un lugar, y ese lugar tiene carácter:

- **Hotel:** el edificio se despereza al amanecer y abre las cortinas de una en una.
- **Centro comercial:** los locales se acomodan solos la noche antes de abrir.
- **Ferretería:** las herramientas se arman entre ellas y salen a trabajar.

Al final del prompt, agrega: `El lugar es [el tuyo]; te adjunto el plano o una foto aérea. Su carácter es [cómo es].`
