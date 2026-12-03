# Little Peoples · Edificio Mirador

Juego de simulación de vida *cozy* en 3D: un edificio de departamentos donde conviven las **Little Peoples**.
Cada personita tiene necesidades, trabajo (o no), amistades, peleas y una barra de felicidad.

Hecho a partir de una copia de [torre-mirador-3d](https://github.com/jedbweb-ai/torre-mirador-3d) (commit `1a275bb`),
de donde se reutilizan los muebles y las paredes. Es una sola página (`index.html`) con Three.js r128 desde CDN;
no requiere instalación ni compilación: se abre el archivo en el navegador.

## Cómo se juega

- **Elegí una personita** tocándola en el edificio o desde la lista de vecinos.
- **Tocá un mueble** para darle una orden: heladera (cocinar y comer), inodoro, ducha, cama, sillón y tele,
  compu (buscar trabajo o navegar), café de la planta baja, tablón de empleos, buzones, ajedrez…
- **Tocá el piso** para que camine hasta ahí, o **a otra personita** para charlar, contar un chiste, abrazar o discutir.
- Las órdenes se encolan (hasta 4) y se pueden cancelar desde la ficha.
- Arrastrá para girar, rueda o pellizco para acercar, clic derecho o Shift + arrastrar para mover la cámara.
- Barra espaciadora pausa; 1, 2 y 3 cambian la velocidad.

## Qué simula

- **El edificio**: planta baja con el Café La Esquina y el hall de entrada, 3 pisos con 2 deptos cada uno,
  ascensor, terraza y la calle. Vista en corte tipo casa de muñecas, con paredes interiores bajas o altas.
- **Necesidades**: comida, energía, baño, higiene, social y diversión. Si se descuidan hay consecuencias
  (accidentes en el baño, quedarse dormido en el piso…).
- **Felicidad**: sale de las necesidades, de lo que les pasa (estados de ánimo con duración), de tener trabajo y de la plata del depto.
- **Libre albedrío**: cuando nadie les da órdenes, eligen qué hacer con una "utility AI" según sus necesidades,
  su personalidad (sociable, ordenada, cascarrabias, noctámbula, músico) y la hora.
- **Trabajo y plata**: horarios de lunes a viernes, sueldo diario, faltas (3 faltas = despido), ascensos,
  expensas diarias, facturas y reintegros que llegan por correo.
- **Vínculos**: cada par de personitas tiene una relación de −100 a 100 (pareja, amigos, conocidos, enemigos…)
  que cambia con cada charla, chiste, abrazo o pelea, según su compatibilidad.
- **Problemas entre vecinos**: el ruido de noche (tele, música, guitarra) despierta a los de al lado o de arriba/abajo,
  que van a quejarse; a veces terminan en pelea.
- **Visitas de afuera**: amigos y familiares que vienen a ver a los vecinos, y el cartero que reparte el correo.
- **Ciclo de día y noche** con el sol moviéndose, luces que se prenden y la ciudad iluminada.
- **Guardado automático** en el navegador (cada hora de juego). "Nuevo juego" empieza de cero.
