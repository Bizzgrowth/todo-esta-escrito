# 02 · Cada rayo, cada gajo, cada surco

Una sola forma, muchas vidas. El círculo no se mueve: cambia el mundo a su alrededor.

**Necesitas:** nada. **Sale:** un archivo HTML y un video.
**Lo vimos en:** [@MinLiBuilds](https://x.com/MinLiBuilds/status/2135213298199196023)

```text
Haz una animación de 15 segundos en la que un círculo cambia de identidad sin moverse del centro.

LA IDEA
El ojo cree que está viendo la misma cosa todo el tiempo. Un iris es un vinilo, el vinilo es la luna, la luna es una taza de café vista desde arriba. Cada cambio debe sentirse inevitable, no ingenioso.

LAS ESCENAS
Iris · vinilo girando · luna · taza de café · estación espacial · agujero negro · reloj · lente de cámara · eclipse · naranja cortada.
Cada una con su material y su luz: el vinilo refleja, la naranja deja pasar la luz, el café tiene espuma.

LA REGLA
En cada corte, el centro y el radio del círculo coinciden al píxel. Dentro de cada escena la cámara avanza un poco, y ese avance es el que entrega el tamaño exacto a la siguiente.

RITMO
Empieza respirando y termina sin aire: las primeras escenas duran más de un segundo; las últimas, un cuarto. En el momento más rápido, parte el círculo en dos y luego en tres escenas a la vez. Después, silencio y un solo plano quieto.

SONIDO
Prográmalo tú con Web Audio: un golpe grave por corte, cada vez más juntos, y una nota que sube sin que uno la note.

CÓMO SE CONSTRUYE
Canvas o WebGL, todo dibujado por código, sin imágenes. La animación depende solo del tiempo, para poder exportarla fotograma a fotograma a 1080x1920 y 30 fps.

ANTES DE ENTREGAR
Pon el último fotograma de cada escena junto al primero de la siguiente y mide el centro y el radio. Si se corren más de 2 píxeles, ajústalo.
```

## Llévalo a tu negocio
Busca la forma que se repite en lo que vendes, y deja que ella cuente la historia:

- **Cafetería:** el círculo va del grano a la taza, pasando por el sol, el tambor del tostador y el molino.
- **Óptica:** todo lo que alguien se pierde por no ver bien, dentro del mismo lente.
- **Inmobiliaria:** en lugar de un círculo, una puerta. Siempre la misma, siempre otra vida detrás.

Al final del prompt, agrega: `La forma que se repite es [forma] y las escenas son [tus 8 escenas]. La última es [tu producto].`
