# Plan tecnico alpha 01

## Alcance de esta fase

Esta fase es una auditoria tecnica y un plan ejecutable para la primera alpha de Pax Per Burgundiam. No se crean todavia paises, estados reasignados, eventos jugables, focos, efectos, banderas, lideres ni cambios de mapa.

Todo el trabajo se limita a la carpeta actual del mod. Los archivos del juego base se han consultado solo como referencia.

## Estado actual del proyecto

`descriptor.mod` existe y se conserva sin cambios.

Contenido declarado:

- `name="Pax Per Burgundiam"`
- `version="0.0.1"`
- `supported_version="1.19.2.0"`
- tags del launcher: Alternative History, National Focuses, Events, Ideologies, Gameplay, Military.

Carpetas existentes del mod:

- `common`
- `events`
- `gfx`
- `history`
- `interface`
- `localisation`
- `map`
- `music`
- `sound`
- `docs`

Actualmente existen README de estructura y documentacion de diseno, pero no existen archivos jugables de HOI4 para Borgona.

## Instalacion de referencia consultada

Instalacion local encontrada:

`C:\Program Files (x86)\Steam\steamapps\common\Hearts of Iron IV`

Archivos y carpetas del juego base localizados para consulta:

| Sistema | Ruta de referencia |
| --- | --- |
| country tags | `common/country_tags/00_countries.txt` |
| country tag aliases | `common/country_tag_aliases/` |
| colores de paises | `common/countries/colors.txt` y `common/countries/*.txt` |
| historia de paises | `history/countries/` |
| personajes | `common/characters/` |
| estados franceses | `history/states/` |
| localizacion inglesa | `localisation/english/` |
| localizacion espanola | `localisation/spanish/` |
| arboles de focos | `common/national_focus/` |
| eventos | `events/` |
| bookmarks de 1936 | `common/bookmarks/the_gathering_storm.txt` |

Patrones confirmados:

- Los paises se declaran en `common/country_tags/*.txt` con formato `TAG = "countries/File.txt"`.
- Los colores globales pueden declararse en `common/countries/colors.txt`.
- La historia de pais esta en `history/countries/TAG - Name.txt`.
- La historia usa `set_politics`, `set_popularities`, `add_ideas` y `recruit_character`.
- Los personajes actuales usan `common/characters/TAG.txt` con bloques `characters={ ... }`.
- Los focos usan `focus_tree = { id = ... country = { ... } focus = { id = ... } }`.
- Los eventos usan `add_namespace = ...` y `country_event = { id = namespace.number ... }`.
- El bookmark de 1936 esta en `the_gathering_storm.txt` y lista paises dentro de `bookmark = { ... }`.

## Comprobacion del TAG BRG

Resultado de auditoria:

- `BRG` no aparece declarado en `common/country_tags/`.
- `BRG` no aparece declarado en `common/country_tag_aliases/`.
- `BRG` no aparece como TAG en texto de `dlc/` ni `integrated_dlc/` consultado.

TAG recomendado: `BRG`.

Advertencia: el contenido oficial si incluye una etiqueta cosmetica belga llamada `BEL_burgundy`, con localizacion visible como Burgundy / Borgona. Esto no ocupa el TAG `BRG`, pero puede crear confusion tematica si en una partida Belgica llega a usar su Borgona cosmetica.

No se han propuesto alternativas porque `BRG` parece libre en la instalacion consultada. Antes de implementar, conviene repetir esta comprobacion tras cualquier actualizacion del juego o DLC.

## Estados candidatos para la Borgona inicial

No se han reasignado estados. Los datos proceden de los archivos de `history/states/` y localizacion base.

| ID | Nombre ingles | Nombre espanol | Propietario actual | Capital o VP principal | Poblacion | Fabricas 1936 | Recursos | Relevancia |
| --- | --- | --- | --- | --- | ---: | --- | --- | --- |
| 27 | Bourgogne | Borgona | FRA | Dijon | 1.370.800 | 2 civiles, 0 militares, 0 astilleros | 11 aluminio | Nucleo conceptual de Borgona; permite capital en Dijon. |
| 17 | Franche-Comte | Franco Condado | FRA | Besancon / Nancy | 1.517.500 | 1 civil, 0 militares, 0 astilleros | 28 acero | Cubre Franco Condado, pero el estado base incluye tambien Nancy; riesgo de frontera demasiado oriental. |
| 20 | Rhone | Rodano | FRA | Lyon | 2.973.200 | 2 civiles, 1 militar, 0 astilleros | 32 acero, 35 aluminio | Aporta industria y recursos para jugabilidad; no es Borgona estricta, pero puede hacer viable la alpha. |
| 18 | Champagne | Champana | FRA | Troyes / Reims / Sedan | 1.370.800 | 1 civil, 0 militares, 0 astilleros | Ninguno declarado | Candidato secundario si se busca frontera norte amplia; menos relevante para Borgona inicial. |
| 24 | Centre | Centro | FRA | Orleans / Tours | 1.546.300 | 2 civiles, 0 militares, 0 astilleros | Ninguno declarado | Candidato secundario occidental; puede deformar la identidad borgonona. |
| 32 | Alpes | Alpes | FRA | Grenoble | 1.007.500 | 0 civiles, 0 militares, 0 astilleros | 16 acero, 30 aluminio | Candidato alpino secundario; util para conexion futura, no recomendado para alpha inicial. |
| 33 | Centre-Sud | Centro-Sur | FRA | Chateauroux | 636.400 | 0 civiles, 0 militares, 0 astilleros | Ninguno declarado | Poco relevante para la Borgona propuesta. |
| 735 | Savoy | Saboya | FRA | Annecy / Nice | 907.500 | 0 civiles, 0 militares, 0 astilleros | Ninguno declarado | No recomendado para la alpha; incluye costa y Saboya/Niza, demasiado expansivo. |

Nota tecnica: el archivo base `17-Alcase Lorraine.txt` esta localizado como `STATE_17: Franche-Comte / Franco Condado`, aunque contiene Besancon y Nancy como puntos de victoria. Esta mezcla debe revisarse visualmente en el mapa antes de fijar fronteras.

## Propuesta territorial

Propuesta recomendada para una alpha jugable minima:

- `STATE_27` Bourgogne / Borgona.
- `STATE_17` Franche-Comte / Franco Condado.
- `STATE_20` Rhone / Rodano.

Justificacion:

- Permite capital en Dijon mediante `STATE_27`.
- Incluye Borgona historica y Franco Condado segun los estados existentes del mapa base.
- Usa estados ya existentes, sin tocar provincias ni dibujar mapa.
- Anade Lyon/Rodano para que el pais tenga una base industrial y de recursos minima.
- Mantiene una frontera compacta en el este de Francia.

Alternativa estrictamente historica pero debil:

- `STATE_27` Bourgogne.
- `STATE_17` Franche-Comte.

Riesgo de esta alternativa: solo tendria 3 fabricas civiles, 0 militares y una base industrial demasiado fragil para probar rutas politicas con efectos economicos.

## Esqueleto tecnico de focos futuros

Los nombres son provisionales. No se implementan en esta fase.

### Tronco comun

- `PPB_the_constitutional_crisis`
- `PPB_the_presidents_concessions`
- `PPB_obedience_to_the_provisional_government`

### Ruta historica

- `PPB_seek_french_protection`
- `PPB_request_french_industrial_aid`
- `PPB_invite_the_french_military_mission`
- `PPB_accept_french_supervision`
- `PPB_the_1939_union_proposal`
- `PPB_reject_total_integration`
- `PPB_burgundy_reborn`

### Ruta federal

- `PPB_outmaneuver_paris`
- `PPB_court_the_french_parliament`
- `PPB_expose_the_republics_weakness`
- `PPB_call_a_constitutional_convention`
- `PPB_the_federal_compromise`
- `PPB_proclaim_the_french_federation`

Las dos rutas deben ser mutuamente excluyentes desde el punto de eleccion posterior a la obediencia al gobierno provisional.

## Eventos minimos futuros

No se implementan en esta fase.

### Evento inicial

Titulo ingles: The President's Concessions

Titulo espanol: Las concesiones del presidente

Opciones:

- The Republic must endure.
- France has gone too far.
- The Assembly must intervene.

Para esta alpha, solo la primera opcion debe conducir a las dos rutas implementadas. Las otras opciones pueden aparecer como contenido futuro o quedar deshabilitadas de forma segura, sin apuntar a focos, eventos o archivos inexistentes.

### Evento de eleccion de ruta

Tras apoyar al gobierno:

- Continue the French policy.
- France must be transformed instead.

Este evento debe fijar banderas o desbloqueos internos que separen la ruta historica de la ruta federal.

### Evento de 1939

Francia propone la unificacion.

Opciones:

- Accept: Francia anexa Borgona y termina la campana.
- Reject: Borgona continua como titere, pierde ayuda industrial y desbloquea `PPB_burgundy_reborn`.

Los comandos exactos para terminar campana, anexionar y retirar ayuda quedan **PENDIENTE DE DECIDIR** hasta validar sintaxis en una implementacion de prueba.

## Lider provisional

Identificador provisional:

- `PPB_provisional_president`

Nombre visible definitivo:

- **PENDIENTE DE DECIDIR**

Rasgo inicial:

- `PPB_pragmatic_statesman`

Efectos conceptuales provisionales:

- mejores relaciones con Francia;
- ganancia moderada de poder politico;
- penalizacion ligera de estabilidad;
- mayor influencia francesa.

No se debe implementar un retrato definitivo todavia. Para la alpha puede usarse un retrato generico seguro, pero el identificador grafico exacto queda **PENDIENTE DE DECIDIR** hasta confirmar un `GFX_portrait_*` vanilla apto o crear un placeholder propio.

## Archivos exactos que habra que crear en la implementacion real

No crear en esta fase. Lista para la siguiente fase:

- `common/country_tags/PPB_country_tags.txt`
- `common/countries/PPB_Burgundy.txt`
- `common/countries/colors.txt` o archivo equivalente si se decide sobrescribir colores por TAG.
- `common/characters/PPB_BRG.txt`
- `common/ideas/PPB_ideas.txt`
- `common/national_focus/PPB_burgundy.txt`
- `events/PPB_burgundy_events.txt`
- `history/countries/BRG - Burgundy.txt`
- `history/states/17-Alcase Lorraine.txt`
- `history/states/20-Franche-comte.txt`
- `history/states/27-Champagne2.txt`
- `common/bookmarks/the_gathering_storm.txt`
- `localisation/english/PPB_countries_l_english.yml`
- `localisation/english/PPB_focus_l_english.yml`
- `localisation/english/PPB_events_l_english.yml`
- `localisation/english/PPB_ideas_l_english.yml`
- `localisation/spanish/PPB_countries_l_spanish.yml`
- `localisation/spanish/PPB_focus_l_spanish.yml`
- `localisation/spanish/PPB_events_l_spanish.yml`
- `localisation/spanish/PPB_ideas_l_spanish.yml`
- `gfx/flags/BRG.tga`
- `gfx/flags/medium/BRG.tga`
- `gfx/flags/small/BRG.tga`

Nota: aunque los identificadores internos deben usar `PPB_`, el TAG de pais de HOI4 debe ser de tres letras. La excepcion recomendada es `BRG`.

## Archivos del juego base que habra que sobrescribir mediante el mod

Estos archivos no se editan en la instalacion original. En la implementacion real, se copiaran o recrearan dentro del mod con el mismo path relativo cuando sea necesario.

- `history/states/17-Alcase Lorraine.txt`
- `history/states/20-Franche-comte.txt`
- `history/states/27-Champagne2.txt`
- `common/bookmarks/the_gathering_storm.txt`

Posibles sobrescrituras adicionales:

- `common/countries/colors.txt`, solo si no basta con definir color en `common/countries/PPB_Burgundy.txt`.

## Orden de implementacion propuesto

1. Repetir comprobacion de TAG `BRG` tras cualquier actualizacion.
2. Confirmar propuesta territorial final con el usuario.
3. Crear declaracion de TAG y archivo de pais.
4. Crear localizacion inglesa y espanola minima de pais.
5. Crear banderas provisionales en tres tamanos.
6. Crear historia de pais con capital, politica 45/45/10 y personaje provisional.
7. Crear personaje `PPB_provisional_president` y rasgo `PPB_pragmatic_statesman`.
8. Sobrescribir estados seleccionados dentro del mod para cambiar propietario y nucleos.
9. Anadir Borgona al bookmark de 1936.
10. Crear arbol de focos provisional con tronco y dos rutas mutuamente excluyentes.
11. Crear eventos minimos y disparo inicial seguro.
12. Probar arranque, seleccion, carga de escenario y `error.log`.

## Dependencias

- El TAG debe existir antes de que historia, estados, bookmark, eventos o focos lo referencien.
- La localizacion debe existir antes de probar seleccion en launcher/bookmark para evitar claves visibles.
- Las banderas deben existir antes de probar seleccion visual.
- El personaje debe existir antes de reclutarlo en historia de pais.
- El arbol de focos debe estar asignado por TAG antes de probarlo en partida.
- El evento inicial debe activarse solo cuando el pais y sus flags/focos existan.
- Los estados deben reasignarse solo despues de confirmar la propuesta territorial.

## Riesgos de crash o errores graves

- Referenciar `BRG` antes de declararlo.
- Reasignar estados a `BRG` sin crear historia de pais y capital valida.
- Usar un retrato `GFX_portrait_*` inexistente.
- Crear localizacion con encoding incorrecto o cabecera `l_english:` / `l_spanish:` mal escrita.
- Sobrescribir `the_gathering_storm.txt` incompleto y romper el bookmark de 1936.
- Copiar estados base y perder bloques de historia fechados, recursos, nucleos o edificios.
- Usar comandos de eventos no confirmados para anexion, titere o final de campana.
- Activar opciones de evento que apunten a contenido futuro inexistente.
- Depender de autonomia o funciones de DLC. La alpha debe funcionar sin DLC obligatorio.
- Confusion visual o narrativa con la Borgona cosmetica oficial `BEL_burgundy`.

## Pruebas necesarias

La secuencia detallada esta en `docs/06_planificacion/checklist_pruebas_alpha_01.md`.

Ademas:

- Probar con todos los DLC desactivados si el launcher lo permite.
- Probar con DLC oficiales activados para detectar conflictos con `BEL_burgundy`.
- Revisar `Documents/Paradox Interactive/Hearts of Iron IV/logs/error.log`.
- Revisar que no aparezcan claves sin localizar en ingles ni espanol.
- Verificar que Francia conserva coherencia territorial y no queda con capital o estados esenciales rotos.

## Datos pendientes antes de implementar

- Confirmar si la propuesta territorial recomendada es `17 + 20 + 27` o si se prefiere la alternativa estricta `17 + 27`.
- Confirmar nombre visible provisional del lider o aceptar una clave generica como "Provisional President" / "Presidente provisional".
- Confirmar si se acepta usar un retrato generico vanilla concreto, una silueta propia o ninguna imagen personalizada.
- Confirmar color nacional de Borgona.
- Confirmar diseno de bandera provisional.
- Confirmar si Borgona debe empezar independiente o ya con alguna relacion diplomatica inicial con Francia en la alpha tecnica.
- Confirmar si `STATE_20` Rodano/Lyon es aceptable por jugabilidad pese a no ser Borgona estricta.
- Confirmar si la ruta federal debe formar un cosmetic tag, cambiar TAG, anexionar Francia o usar otra solucion tecnica en fases posteriores.

