# Checklist de pruebas alpha 01

Esta checklist se ejecutara cuando exista una implementacion jugable. En esta fase solo queda preparada como guia de validacion.

## Secuencia obligatoria

- [ ] A. El launcher detecta el mod.
- [ ] B. El juego llega al menu principal.
- [ ] C. El escenario de 1936 carga.
- [ ] D. Borgona aparece como pais.
- [ ] E. Borgona posee los estados previstos.
- [ ] F. Borgona tiene capital.
- [ ] G. El lider provisional aparece.
- [ ] H. La popularidad politica es 45 % democratica, 45 % neutral y 10 % fascista.
- [ ] I. Las banderas provisionales cargan.
- [ ] J. La localizacion inglesa funciona.
- [ ] K. La localizacion espanola funciona.
- [ ] L. La partida comienza sin crash.
- [ ] M. El `error.log` no contiene errores propios graves.
- [ ] N. El arbol de focos provisional aparece.
- [ ] O. El evento inicial se activa.
- [ ] P. Las dos rutas son mutuamente excluyentes.

## Registro recomendado por prueba

Para cada punto, anotar:

- resultado: aprobado / fallido;
- fecha de prueba;
- version de HOI4;
- DLC activados o desactivados;
- errores relevantes de `error.log`;
- captura o descripcion breve si hay fallo visual.

## Criterios de bloqueo

La alpha no debe considerarse valida si ocurre cualquiera de estos fallos:

- el juego no llega al menu principal;
- el escenario de 1936 no carga;
- `BRG` no aparece o aparece sin nombre localizado;
- Borgona no tiene capital;
- las banderas faltan;
- el lider provisional falta o usa una clave visible rota;
- el arbol de focos no aparece;
- el evento inicial bloquea la partida;
- las rutas no son mutuamente excluyentes;
- `error.log` contiene errores propios graves del mod.

