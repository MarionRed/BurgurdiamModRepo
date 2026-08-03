# Verificación visual de provincias de Borgoña y Ródano

## Alcance

Este documento prepara una verificación visual antes de dividir estados. No autoriza cambios de mapa ni reasignación de provincias.

No modificar todavía:

- `provinces.bmp`
- `definition.csv`
- `adjacencies.csv`
- `strategic_regions`
- archivos jugables de estados

Objetivo: comprobar visualmente las provincias de `STATE_27` Bourgogne / Borgoña y `STATE_20` Rhone / Ródano antes de decidir qué provincias formarán Auxerre, Dijon, Upper Rhône y Rhône francés.

## Fuentes revisadas

Archivos vanilla consultados:

- `history/states/27-Champagne2.txt`
- `history/states/20-Franche-comte.txt`
- `map/definition.csv`
- `map/railways.txt`
- `map/supply_nodes.txt`
- `map/buildings.txt`
- `map/unitstacks.txt`
- `localisation/english/victory_points_l_english.yml`
- `localisation/spanish/victory_points_l_spanish.yml`

## Advertencia técnica

Los puntos de victoria, nodos de suministro y ferrocarriles sí están ligados a IDs concretos de provincia.

Las fábricas, infraestructura y aeropuertos definidos en `history/states` son edificios de estado. `map/buildings.txt` contiene posiciones gráficas o de spawn para esos edificios, pero no debe tratarse automáticamente como una asignación política definitiva de provincia sin comprobación visual.

Por tanto, en las tablas siguientes:

- "Aeropuerto" indica si existe un `air_base` del estado y si su posición gráfica parece caer cerca de una provincia.
- "Edificios provinciales presentes" solo marca edificios anidados por provincia en la historia del estado. En estos dos estados no hay edificios anidados por provincia.
- Las posiciones relativas son aproximadas y deben confirmarse en modo debug.

## STATE_27 Bourgogne / Borgoña

Estado vanilla:

- ID de estado: `27`
- Nombre inglés: Bourgogne
- Nombre español: Borgoña
- Propietario vanilla: `FRA`
- Victory point: `3652` Dijon
- Supply hub: `3652`
- Edificios de estado 1936: infraestructura 4, 2 fábricas civiles, air base 2
- Recursos: 11 aluminio

| Provincia | Tipo | Terreno | Victory point | Supply hub | Naval base | Aeropuerto | Ferrocarril | Edificios provinciales presentes | Posición relativa aproximada | Nota |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 648 | terrestre | forest | No | No | No | No confirmado | Sí, línea Lyon-Dijon | Ninguno | sur/sureste de Dijon | Pendiente de confirmar visualmente. |
| 667 | terrestre | plains | No | No | No | No confirmado | Sí, línea Vichy-Orleans | Ninguno | oeste/suroeste | Pendiente de confirmar visualmente. |
| 680 | terrestre | plains | No | No | No | No confirmado | No detectado | Ninguno | noreste/este | Pendiente de confirmar visualmente. |
| 817 | terrestre | plains | No | No | No | No confirmado | No detectado | Ninguno | este/noreste | Pendiente de confirmar visualmente. |
| 3506 | terrestre | plains | No | No | No | No confirmado | Sí, línea Dijon-Paris | Ninguno | norte/noroeste | Pendiente de confirmar visualmente. |
| 3652 | terrestre | plains | Dijon | Sí | No | No confirmado | Sí, líneas a Lyon, Paris y Besançon | Ninguno | centro-este | Debe quedar en Dijon. |
| 3669 | terrestre | plains | No | No | No | No confirmado | Sí, línea Dijon-Paris | Ninguno | norte/centro | Pendiente de confirmar visualmente. |
| 3681 | terrestre | forest | No | No | No | No confirmado | No detectado | Ninguno | centro-oeste | Pendiente de confirmar visualmente. |
| 9609 | terrestre | plains | No | No | No | No confirmado | Sí, línea Vichy-Orleans | Ninguno | suroeste | Pendiente de confirmar visualmente. |
| 9625 | terrestre | plains | No | No | No | No confirmado | No detectado | Ninguno | suroeste/centro | Pendiente de confirmar visualmente. |
| 9644 | terrestre | plains | No | No | No | No confirmado | Sí, línea Vichy-Orleans | Ninguno | oeste/noroeste | Pendiente de confirmar visualmente. |
| 11628 | terrestre | forest | No | No | No | Posición gráfica del air base estatal parece cercana | No detectado | Ninguno | centro/sur de Dijon | Especialmente dudosa por posible posición del air base estatal. |

## STATE_20 Rhone / Ródano

Estado vanilla:

- ID de estado: `20`
- Nombre inglés: Rhone
- Nombre español: Ródano
- Propietario vanilla: `FRA`
- Victory point: `6613` Lyon
- Supply hub: `6613`
- Edificios de estado 1936: infraestructura 4, 1 fábrica militar, 2 fábricas civiles, air base 4
- Recursos: 32 acero, 35 aluminio

| Provincia | Tipo | Terreno | Victory point | Supply hub | Naval base | Aeropuerto | Ferrocarril | Edificios provinciales presentes | Posición relativa aproximada | Nota |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 641 | terrestre | plains | No | No | No | Posición gráfica del air base estatal parece cercana | No detectado | Ninguno | norte/centro del Ródano | Pendiente de confirmar visualmente. |
| 3650 | terrestre | plains | No | No | No | No confirmado | No detectado | Ninguno | norte/centro | Pendiente de confirmar visualmente. |
| 3770 | terrestre | mountain | No | No | No | No confirmado | No detectado | Ninguno | sur/sureste montañoso | Candidato dudoso para Rhône francés. |
| 6613 | terrestre | urban | Lyon | Sí | No | No confirmado | Sí, líneas a Marseille, Vichy, Dijon y Alpes | Ninguno | centro urbano/sur | Debe permanecer francés. |
| 6639 | terrestre | forest | No | No | No | No confirmado | No detectado | Ninguno | noreste | Dudosa; verificar si conecta con Upper Rhône o Lyon. |
| 6668 | terrestre | forest | No | No | No | No confirmado | No detectado | Ninguno | este/noreste | Dudosa; verificar visualmente. |
| 6786 | terrestre | mountain | No | No | No | No confirmado | No detectado | Ninguno | sureste montañoso | Candidato a Rhône francés, pero verificar continuidad. |
| 9590 | terrestre | plains | No | No | No | No confirmado | No detectado | Ninguno | norte/centro | Dudosa; verificar cercanía a Lyon. |
| 9728 | terrestre | hills | No | No | No | No confirmado | No detectado | Ninguno | extremo sur | Probable Rhône francés, pero no confirmado. |
| 9732 | terrestre | mountain | No | No | No | No confirmado | No detectado | Ninguno | sur/sureste | Probable Rhône francés, pero no confirmado. |
| 11593 | terrestre | hills | No | No | No | No confirmado | Sí, línea Vichy-Lyon | Ninguno | oeste/noroeste de Lyon | Candidato a Upper Rhône, pero verificar. |
| 11716 | terrestre | mountain | No | No | No | No confirmado | No detectado | Ninguno | sur/sureste | Candidato a Rhône francés, pero verificar. |
| 11794 | terrestre | hills | No | No | No | No confirmado | Sí, línea Lyon-Dijon | Ninguno | norte de Lyon / corredor a Dijon | Candidato clave para Upper Rhône, pero verificar. |

## Listas provisionales para comprobación visual

Estas listas son solo hipótesis de trabajo. Ninguna provincia dudosa queda aprobada.

### AUXERRE

Provincias a revisar:

- `667`
- `3506`
- `3669`
- `3681`
- `9609`
- `9625`
- `9644`

Especialmente dudosas:

- `667`
- `9609`
- `9625`
- `9644`

Motivo de duda: no contienen victory point localizado y la identificación como Auxerre depende de continuidad visual, no de nombre vanilla.

### DIJON

Provincias a revisar:

- `3652`
- `648`
- `680`
- `817`
- `11628`

Especialmente dudosas:

- `648`
- `680`
- `817`
- `11628`

Motivo de duda: solo `3652` está confirmado como Dijon por victory point y supply hub.

### UPPER RHÔNE

Provincias a revisar:

- `641`
- `3650`
- `6639`
- `6668`
- `9590`
- `11593`
- `11794`

Especialmente dudosas:

- `641`
- `6639`
- `6668`
- `9590`
- `11593`

Motivo de duda: pueden pertenecer visualmente al corredor de Lyon o a un Alto Ródano borgoñón según la frontera elegida.

### RHÔNE FRANCÉS

Provincias a revisar:

- `6613`
- `3770`
- `6786`
- `9728`
- `9732`
- `11716`

Especialmente dudosas:

- `3770`
- `6786`
- `9728`
- `9732`
- `11716`

Motivo de duda: son provincias montañosas o meridionales sin nombre localizado; deben confirmarse visualmente para evitar provincias aisladas o fronteras extrañas.

## Provincias confirmadas por elemento estratégico

Confirmadas por archivos vanilla:

- `3652`: Dijon, victory point, supply hub, ferrocarril.
- `6613`: Lyon, victory point, supply hub, ferrocarril.

Con ferrocarril confirmado:

- `667`
- `9609`
- `9644`
- `648`
- `3652`
- `3669`
- `3506`
- `11593`
- `6613`
- `11794`

Sin ferrocarril detectado en las líneas revisadas:

- `680`
- `817`
- `3681`
- `9625`
- `11628`
- `641`
- `3650`
- `3770`
- `6639`
- `6668`
- `6786`
- `9590`
- `9728`
- `9732`
- `11716`

Sin naval base:

- Todas las provincias de `STATE_27` y `STATE_20` revisadas.

## Cómo verificar visualmente en HOI4

### Activar modo debug

Opciones:

1. Desde el launcher de Paradox, abrir Hearts of Iron IV en modo de depuración si aparece la opción "Open game in Debug Mode" / "Abrir juego en modo de depuración".
2. En Steam, abrir propiedades del juego y añadir `-debug` o `-debug_mode` en opciones de lanzamiento. La instalación local muestra `-debug_mode` como alternativa configurada por el launcher.

### Comprobar IDs con tooltip

Con el juego en modo debug:

1. Activar el mod.
2. Cargar el escenario de 1936.
3. Abrir el mapa político o de estados.
4. Pasar el cursor sobre cada provincia.
5. Leer el tooltip de debug, que debe mostrar el ID de provincia y datos de estado.
6. Hacer captura cuando el tooltip muestre claramente el ID.

### Usar Nudge

Con debug activado:

1. Abrir la consola con la tecla habitual de consola.
2. Ejecutar `nudge`.
3. Usar la herramienta de provincias/estados para inspeccionar límites y posiciones.
4. No guardar cambios desde Nudge durante esta fase.

## Checklist manual

- [ ] Abrir HOI4 con `-debug` o `-debug_mode`.
- [ ] Activar el mod.
- [ ] Cargar 1936.
- [ ] Abrir el mapa.
- [ ] Pasar el cursor sobre cada provincia.
- [ ] Hacer capturas donde aparezca el ID.
- [ ] Confirmar la continuidad territorial.
- [ ] Confirmar que Dijon queda en el estado Dijon.
- [ ] Confirmar que Lyon permanece en Francia.
- [ ] Confirmar que Franco Condado permanece completamente en Francia.
- [ ] Confirmar que Auxerre no llega hasta París ni crea fronteras extrañas.
- [ ] Confirmar que Upper Rhône conecta territorialmente con Dijon.
- [ ] Confirmar que ninguna provincia quede aislada.

## Decisión pendiente

No dividir estados hasta revisar capturas o verificación visual de cada ID.

