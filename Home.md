# Modelo de Dominio

```mermaid
classDiagram
  class Alumno {
    +id : int
    +nombre : string
    +email : string
  }
  class Nutricionista {
    +id : int
    +nombre : string
    +email : string
  }
  class Alimento {
    +id : int
    +nombre : string
    +marca : string
    +porcion : float
  }
  class InformacionNutricional {
    +calorias : float
    +proteinas : float
    +carbohidratos : float
    +grasas : float
    +fibra : float
  }
  class RegistroAlimentario {
    +id : int
    +fecha : date
    +cantidadTotal : float
    +caloriasRegistradas : float
  }
  class Receta {
    +id : int
    +nombre : string
    +descripcion : string
    +instrucciones : string
    +fechaCreacion : date
  }
  class Comentario {
    +id : int
    +texto : string
    +fecha : date
    +calificacion : int
  }
  class Categoria {
    +id : int
    +nombre : string
  }

  Alumno "1" --> "0..*" RegistroAlimentario : registra
  Alumno "1" --> "0..*" Receta : crea
  Alumno "1" --> "0..*" Comentario : publica
  Nutricionista "1" --> "0..*" Alimento : gestiona
  Nutricionista "1" --> "0..*" InformacionNutricional : valida
  RegistroAlimentario "0..*" --> "1..*" Alimento : contiene
  Receta "0..*" --> "1..*" Alimento : usa como ingrediente
  Comentario "0..*" --> "1" Receta : sobre
  Alimento "1" --> "1" InformacionNutricional : tiene
  Alimento "0..*" --> "1" Categoria : pertenece a
```