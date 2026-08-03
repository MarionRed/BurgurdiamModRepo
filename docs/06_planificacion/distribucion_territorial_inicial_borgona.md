# Distribucion territorial inicial de Borgona

Este documento registra la division territorial aplicada para la primera alpha tecnica de Pax Per Burgundiam.

No se han creado provincias nuevas. No se han editado `provinces.bmp`, `definition.csv`, `adjacencies.csv` ni regiones estrategicas.

## Estados vanilla usados como base

### STATE_27 Bourgogne

Archivo vanilla:
`history/states/27-Champagne2.txt`

Propietario vanilla:
`FRA`

Provincias originales:
`648 667 680 817 3506 3652 3669 3681 9609 9625 9644 11628`

Poblacion vanilla:
`1370800`

Industria vanilla:
- infrastructure 4
- industrial_complex 2
- air_base 2

Recursos vanilla:
- aluminium 11

### STATE_20 Rhone

Archivo vanilla:
`history/states/20-Franche-comte.txt`

Propietario vanilla:
`FRA`

Provincias originales:
`641 3650 3770 6613 6639 6668 6786 9590 9728 9732 11593 11716 11794`

Poblacion vanilla:
`2973200`

Industria vanilla:
- infrastructure 4
- industrial_complex 2
- arms_factory 1
- air_base 4

Recursos vanilla:
- steel 32
- aluminium 35

## Nueva distribucion aplicada

### STATE_27 Cote-d'Or

Propietario:
`BRG`

Capital:
`3652 Dijon`

Provincias:
`3652 680 817 648 11628`

Poblacion:
`610000`

Industria:
- infrastructure 4
- industrial_complex 1
- arms_factory 1
- air_base 2

Recursos:
- aluminium 8

Punto de victoria:
- `3652 Dijon`: 5

### STATE_1082 Yonne

Propietario:
`BRG`

Capital:
`9644 Auxerre`

Provincias:
`9644 3669 3506 3681`

Poblacion:
`450000`

Industria:
- infrastructure 3
- industrial_complex 1

Recursos:
Sin recursos iniciales.

Punto de victoria:
- `9644 Auxerre`: 2

### STATE_1083 Nievre

Propietario:
`BRG`

Capital:
`9609 Nevers`

Provincias:
`9609 9625 667`

Poblacion:
`370800`

Industria:
- infrastructure 3

Recursos:
- aluminium 3

Punto de victoria:
- `9609 Nevers`: 2

### STATE_1084 Saone-et-Loire

Propietario:
`BRG`

Capital:
`9590 Macon`

Provincias:
`9590 11794 641 3650 6668 6639`

Poblacion:
`580000`

Industria:
- infrastructure 4
- industrial_complex 1

Recursos:
- steel 12
- aluminium 10

Punto de victoria:
- `9590 Macon`: 2

### STATE_20 Rhone

Propietario:
`FRA`

Capital:
`6613 Lyon`

Provincias:
`6613 3770 6786 9728 9732 11593 11716`

Poblacion:
`2453200`

Industria:
- infrastructure 4
- industrial_complex 1
- arms_factory 1
- air_base 4

Recursos:
- steel 20
- aluminium 25

Punto de victoria:
- `6613 Lyon`: 10

## Comprobaciones numericas

Poblacion original combinada:
`1370800 + 2973200 = 4344000`

Poblacion nueva combinada:
`610000 + 450000 + 370800 + 580000 + 2453200 = 4464000`

Incremento artificial aprobado:
`120000`

Recursos originales combinados:
- steel 32
- aluminium 46

Recursos nuevos combinados:
- steel 32
- aluminium 46

Industria original combinada:
- industrial_complex 4
- arms_factory 1
- air_base 6

Industria nueva combinada:
- industrial_complex 4
- arms_factory 2
- air_base 6

Incremento industrial artificial aprobado:
- arms_factory +1 en Cote-d'Or

## Franco Condado

`STATE_17` permanece vanilla y frances. El mod no debe incluir ningun override con `id = 17`.
