## SUMA
* Un toque a un barco suma 10 puntos.
* Más de un toque al agua seguido genera una racha, los puntos que se suman son iguales a la cantidad de racha multiplicado por los 10 iniciales.
  * La racha se resetea al tocar un agua.
* Al tocar un barco se reciben puntos extra si se ha producido dentro de los 5 primeros minutos:
  * Si ha sido dentro del primer minuto, se suman 100 puntos extra.
  * Si ha sido dentro del segundo minuto, se suman 75 puntos extra.
  * Si ha sido dentro del tercer minuto, se suman 50 puntos extra.
  * Si ha sido dentro del cuarto minuto, se suman 25 puntos extra.
  * Si ha sido dentro del quinto minuto, se suman 5 puntos extra.

## RESTA
* Un toque al agua resta 1 punto.
* Más de un toque al agua seguido genera una racha, los puntos que se restan son iguales a la cantidad de racha.
  * La racha se resetea al tocar un barco.


## EJEMPLO
* Inicio de partida = 0p
* Agua -1p = -1p
* Agua -2p (racha de 2) = -3p
* Agua -3p (racha de 3) = -6p
* Agua -4p (racha de 4) = -10p
* Agua -5p (racha de 5) = -15p
* Tocado +10p +100p (bonus menos de 1min) = 95p
* Tocado +20p (racha de 2) +100p (bonus menos de 1min) = 215p
* Agua -1p = 214p
* Agua -2p (racha de 2) = 212p
* Agua -3p (racha de 3) = 209p
* Tocado +10p +75p (bonus menos de 2min) = 294p
* Agua -1p = 293p
* Tocado +10p +75p (bonus menos de 2min) = 378p
* Tocado +20p (racha de 2) +75p (bonus menos de 2min) = 473p
* Agua -1p = 472p
* Agua -2p (racha de 2) = 470p
* Agua -3p (racha de 3) = 467p
* Agua -4p (racha de 4) = 463p
* Agua -5p (racha de 5) = 458p



