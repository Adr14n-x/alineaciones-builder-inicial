# Actividad 1 - Patrones de creación: sistema inicial

Sistema de alineaciones para fútbol y League of Legends construido con el patrón Builder.

| Papel en el patrón | Clase |
|---|---|
| Builder | `Alineacion` |
| Builder concreto | `AlineacionFutbol`, `AlineacionLol` |
| Director | `Entrenador` |
| Producto | `Equipo`, `EquipoFutbol`, `EquipoLol` |
| Cliente | `GenerarEquipos` |

Desde consola:

```
javac -encoding UTF-8 -d bin src/alineaciones_misma_jerarquia/*.java
java -cp bin alineaciones_misma_jerarquia.GenerarEquipos
```

## Diagrama de clases

```mermaid
classDiagram
    direction TB

    class Alineacion {
        <<interface>>
        +primeraLinea() void
        +segundaLinea() void
        +terceraLinea() void
        +suplentes() void
        +portero() void
        +generarEquipo() Equipo
    }

    class AlineacionFutbol {
        +AlineacionFutbol()
        +primeraLinea() void
        +segundaLinea() void
        +terceraLinea() void
        +suplentes() void
        +portero() void
        +generarEquipo() Equipo
    }

    class AlineacionLol {
        +AlineacionLol()
        +primeraLinea() void
        +segundaLinea() void
        +terceraLinea() void
        +suplentes() void
        +portero() void
        +generarEquipo() Equipo
    }

    class Entrenador {
        +Entrenador(alineacion : Alineacion)
        +decideAlineacion() Equipo
    }

    class Equipo {
        +num_titulares : int
        +num_suplentes : int
        +Equipo(numTitulares : int, numSuplentes : int)
        +toString() String
    }

    class EquipoFutbol {
        -portero : String
        -defensas : String[5]
        -centros : String[5]
        -delanteros : String[5]
        -suplentes : List~String~
        +EquipoFutbol()
        +setPortero(jugador : String) void
        +setDefensa(posicion : int, jugador : String) void
        +setCentro(posicion : int, jugador : String) void
        +setDelantero(posicion : int, jugador : String) void
        +agregarSuplente(jugador : String) void
        +toString() String
        -anadirLinea(sb : StringBuilder, demarcacion : String, linea : String[])$ void
    }

    class EquipoLol {
        -top : String
        -jungla : String
        -mid : String
        -adc : String
        -support : String
        +EquipoLol()
        +setTop(jugador : String) void
        +setJungla(jugador : String) void
        +setMid(jugador : String) void
        +setAdc(jugador : String) void
        +setSupport(jugador : String) void
        +toString() String
    }

    class GenerarEquipos {
        +main(args : String[])$ void
    }

    Alineacion <|.. AlineacionFutbol
    Alineacion <|.. AlineacionLol
    Entrenador o--> "1" Alineacion : -alineacion
    Equipo <|-- EquipoFutbol
    Equipo <|-- EquipoLol
    AlineacionFutbol --> "1" EquipoFutbol : -equipo
    AlineacionLol --> "1" EquipoLol : -equipo
    Alineacion ..> Equipo : «use»
    Entrenador ..> Equipo : «use»
    GenerarEquipos ..> Entrenador : «create»
    GenerarEquipos ..> Equipo : «use»
    GenerarEquipos ..> AlineacionFutbol : «create»
    GenerarEquipos ..> AlineacionLol : «create»

    note for Alineacion "Builder"
    note for AlineacionFutbol "ConcreteBuilder"
    note for AlineacionLol "ConcreteBuilder"
    note for Entrenador "Director: invoca los pasos en orden"
    note for Equipo "Product"
    note for GenerarEquipos "Cliente"
```
