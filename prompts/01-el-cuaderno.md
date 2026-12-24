# 01 · Todo lo que vas a ver está escrito

Una página escrita a mano se dobla, se traga sus propias palabras y termina siendo aquello que describía.

**Necesitas:** una foto de una hoja escrita a mano. **Sale:** un archivo HTML que corre en el navegador.
**Lo vimos en:** [@dev_mep](https://x.com/dev_mep/status/2135132940770456020)

```text
Te adjunto la foto de una hoja de cuaderno escrita a mano. Quiero que la hoja se convierta en lo que describe.

LA IDEA
Durante el primer segundo parece una foto quieta. Luego la tinta empieza a moverse sola, como si la frase se diera cuenta de lo que dice. La página termina devorada por su propio dibujo. Quien lo mire no debe poder señalar el instante en que dejó de ser papel.

CÓMO SE CONSTRUYE
- Un solo archivo HTML con Three.js y shaders GLSL. La única imagen permitida es mi foto.
- La hoja es una malla densa que se puede doblar. Los trazos se separan del papel por luminancia, para moverlos aparte.
- El centro es un agujero negro: calcula la curvatura de la luz por píxel, con un disco de acreción más brillante del lado que se acerca a cámara.
- Los trazos de tinta alimentan el disco: cada línea se estira, gira y se enciende al acercarse.
- El papel se quema por los bordes mientras cae. Detrás hay estrellas, y también se deforman.

RITMO, 12 SEGUNDOS
0-1 quietud total · 1-4 las palabras se tuercen · 4-8 la tinta se vuelve luz · 8-11 la hoja cae · 11-12 solo queda el agujero, y el video puede volver a empezar.

CÁMARA
Un solo acercamiento, lento, que acelera al final. Sin cortes.

ANTES DE ENTREGAR
Captura un fotograma por segundo y míralos todos. Si en alguno se nota la malla, un borde recto o un salto de brillo, corrígelo y vuelve a mirar. Debe ir fluido en un portátil normal. Entrégame el archivo y dime qué corregiste.
```

## Llévalo a tu negocio
Cambia el cuaderno por algo que tu cliente ya tenga en la mano, y el agujero negro por lo que tú haces con eso:

- **Restaurante:** la receta de la abuela, manchada de salsa, se levanta de la hoja y se sirve.
- **Constructora:** el plano dibujado en una servilleta crece hasta ser la casa.
- **Estudio jurídico:** las cláusulas de un contrato enredado se desatan hasta que queda una sola línea.

Al final del prompt, agrega: `En lugar del agujero negro, la hoja se convierte en: [lo tuyo]. Mantén el mismo ritmo.`
