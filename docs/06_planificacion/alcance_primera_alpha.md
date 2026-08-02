# Alcance de la primera alpha

## Alcance actual

La fase actual es documentación de diseño y planificación técnica. No se implementa contenido jugable.

Por ahora no se implementan:

- el país colonial;
- cambios de fronteras;
- eventos;
- efectos;
- integración;
- líderes;
- árbol jugable definitivo.

## Archivos que serán necesarios más adelante

Lista provisional de archivos o carpetas futuras:

- `common/national_focus/`: árbol político de Borgoña.
- `common/ideas/`: espíritus nacionales y rasgos de líderes.
- `common/country_leader/` o sistema equivalente: definición de líderes, si aplica según la versión del juego.
- `common/decisions/`: decisiones de integración federal, crisis constitucional y administración territorial.
- `common/scripted_effects/`: efectos reutilizables para cambios de gobierno, integración y penalizadores.
- `common/scripted_triggers/`: condiciones para integración, guerra activa, cumplimiento y control de resistencia.
- `common/on_actions/`: disparadores de eventos importantes, si se usan.
- `events/`: eventos de crisis constitucional, ruta histórica, ruta federal y exilio.
- `history/countries/`: historia inicial de Borgoña y países relacionados.
- `history/states/`: cambios de estado solo si se aprueba modificar historia de estados.
- `localisation/english/`: claves técnicas en inglés.
- `localisation/spanish/`: localización española, si se decide mantener traducción propia.
- `gfx/leaders/`: retratos futuros.
- `gfx/interface/ideas/`: iconos de ideas y competencias federales.
- `interface/`: registros gráficos para iconos e interfaz.

Esta lista no autoriza todavía su creación como archivos jugables.

## Dependencias entre sistemas

Orden lógico de dependencias:

1. Definir alcance político inicial.
2. Decidir nombre, retrato y rasgos del líder provisional.
3. Diseñar árbol político conceptual.
4. Diseñar eventos de crisis constitucional.
5. Diseñar ideas nacionales y penalizadores.
6. Implementar ruta histórica profrancesa.
7. Implementar ruta federal francesa.
8. Implementar Gobierno Francés en el Exilio.
9. Implementar integración federal europea.
10. Equilibrar cohesión, nacionalismo regional y recompensas finales.

## Orden recomendado de implementación

Primera alpha jugable mínima:

1. Crear Borgoña como país inicial, solo cuando se apruebe implementar países.
2. Añadir líder provisional y rasgo inicial.
3. Añadir crisis constitucional como evento inicial.
4. Añadir rama de obediencia al líder.
5. Implementar ruta histórica profrancesa hasta la propuesta de anexión de 1939.
6. Implementar rechazo de anexión como continuación básica.
7. Documentar y bloquear ramas futuras no disponibles.

Alpha federal posterior:

1. Implementar maniobras constitucionales.
2. Implementar formación de la Federación Francesa.
3. Implementar penalizadores iniciales.
4. Implementar Gobierno Francés en el Exilio con árbol genérico.
5. Implementar integración de un segundo país europeo.
6. Implementar cambio a Federación de Europa Occidental.
7. Implementar La Convención Federal.
8. Implementar Una Constitución Europea.

## Riesgos técnicos

Riesgos identificados:

- Crear un país colonial sin romper la lógica francesa vanilla.
- Transferir colonias correctamente sin modificar mapa de forma prematura.
- Forzar neutralidad permanente del Gobierno Francés en el Exilio.
- Impedir uniones a facciones y justificaciones sin efectos secundarios.
- Entregar Indochina a Japón de forma compatible con eventos vanilla.
- Entregar Somalia Francesa a Italia sin provocar guerras no deseadas.
- Gestionar núcleos o equivalentes de integración sin desbalancear la partida.
- Medir cumplimiento y resistencia por estados de forma fiable.
- Cambiar nombre de país de Federación Francesa a Federación de Europa Occidental con localización dinámica o etiquetas separadas.
- Evitar que la ruta federal contradiga la cronología de De Gaulle.

## Datos pendientes

Datos **PENDIENTE DE DECIDIR**:

- nombre definitivo del líder provisional;
- retrato del líder provisional;
- capital definitiva de la Federación Francesa;
- líder inicial del Gobierno Francés en el Exilio;
- papel cronológico exacto de De Gaulle;
- lista exacta de colonias controladas por el Gobierno Francés en el Exilio;
- exclusiones territoriales definitivas;
- valores exactos de penalizadores de la Federación Francesa;
- valores exactos de los espíritus del exilio;
- umbrales de Federal Cohesion y Regional Nationalism;
- requisitos de integración federal;
- si la integración total concede núcleos o usa un sistema equivalente;
- nombres técnicos definitivos de ideas, eventos, focos y decisiones;
- idioma o idiomas finales de localización jugable.

