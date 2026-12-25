<img src="icon.png" width="96" alt="">

# LED Deband

Plugin gratuito de Photoshop que quita las franjas que dejan las luces LED en fotos hechas con obturador electrónico. Por **Rodrigo Viveros**, [windshaped.com](https://www.windshaped.com).

[English](README.md) | **Español**

### [Descargar LED Deband](https://github.com/rodrigoviverosa/led-deband-photoshop/raw/main/LED-Deband.ccx)

> **Versión inicial (0.3.2).** Probada con un solo evento y una cámara (Sony A7 V), en Photoshop 2027 para Mac, en 8 y 16 bits. No tiene nada exclusivo de Mac y debería funcionar también en Windows, pero todavía no se ha probado ahí.

<img src="ejemplo.jpg" width="560" alt="Tres detalles de una foto antes y después: desaparecen las franjas del piso del escenario, una mano y un bombo">

*Detalles de una foto real, corregida con la opción Intensa y sin otros retoques.*

## Instalación

1. Necesitas Photoshop 24.4 o más nuevo y la app Creative Cloud.
2. Descarga el archivo de arriba y haz doble clic en él.
3. Creative Cloud avisa que el plugin no viene de la tienda de Adobe. Acepta para instalarlo.
4. En Photoshop, abre **Plugins > LED Deband**.

Para actualizarlo, descarga el archivo otra vez e instálalo igual.

## Qué hace

Las luces LED parpadean más rápido de lo que vemos. El obturador electrónico lee el sensor línea por línea, así que cada línea recibe distinta cantidad de luz y la foto queda con franjas.

LED Deband mide cada cuánto se repiten las franjas y las quita, conservando el detalle, el grano y la luz natural. El resultado queda en una **capa nueva con máscara**, así que tu foto nunca se modifica.

- Todo corre en tu computador. Sin internet y sin cuenta.
- Corrige franjas que cambian dentro de la misma foto, como pasa cuando se mezclan varias luces.
- RGB de 8 y 16 bits.
- Panel en español e inglés, con instrucciones incluidas.

## Sin inteligencia artificial

LED Deband **no usa inteligencia artificial**. No incluye modelos entrenados, no entrena ninguno y no genera píxeles. Corrige las franjas con análisis de Fourier, y todo el proceso ocurre en tu computador.

## Cómo se usa

1. Abre la foto y el panel (**Plugins > LED Deband**).
2. Pulsa **Quitar franjas**.
3. Muestra y oculta la capa nueva para comparar. Si algo se ve raro, pinta con negro en su máscara.

**Cómo se usa**, arriba en el panel, muestra estas instrucciones dentro de Photoshop. El botón de al lado cambia entre español e inglés.

| Opción | Cuándo cambiarla |
|---|---|
| Ancho de franja | Si no detecta las franjas o elige mal. Mide de una franja a la siguiente, en píxeles. |
| Dirección | Las franjas suelen seguir el lado largo de la foto. Cámbiala si recortaste o giraste la foto. |
| Corrección | *Cuidada* evita dibujar líneas falsas en las caras. *Intensa* quita más. |

Corrige las franjas **antes** de enderezar la foto: se detectan mejor cuando están alineadas con el borde.

El plugin lee la foto como se ve en pantalla. Para probar otras opciones, primero oculta o borra la capa anterior.

## Límites conocidos

- Un brillo ancho en la frente se puede confundir con una franja. *Cuidada* lo reduce, pero no siempre lo evita; para eso está la máscara.
- Las rayas reales (persianas, paneles, ropa a rayas) pueden parecer franjas. Compara antes y después.
- No detecta franjas muy anchas, de las que caben solo una o dos en la foto.
- No recupera zonas quemadas ni completamente negras.

## Cuéntame cómo te fue

Si lo pruebas con otra cámara, otras luces o Windows, [abre un aviso](https://github.com/rodrigoviverosa/led-deband-photoshop/issues) y dime tu cámara, la velocidad de obturación y tu versión de Photoshop. No subas fotos de clientes: los avisos son públicos.

## Licencia

© 2026 Rodrigo Viveros. Todos los derechos reservados. Gratis para trabajos personales y profesionales, también los pagados. No se puede vender, modificar ni publicar como propio. Lee la [licencia completa](LICENSE).
