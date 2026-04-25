# Actores relevantes y Diagrama de contexto

## Diagrama de Contexto

```mermaid
graph TD
  Alumno -->|Registrar consumo diario| NutriSmart((Plataforma de\nNutriSmart))
  Alumno -->|Gestionar metas de salud| NutriSmart
  Alumno -->|Gestionar perfil y restricciones| NutriSmart
  NutriSmart -->|Recibir retroalimentación nutricional| Alumno
  NutriSmart -->|Consultar progreso| Alumno
  Nutricionista -->|Agregar o corregir alimentos en el catálogo| NutriSmart
  Nutricionista -->|Validar información nutricional de alimentos| NutriSmart
  NutriSmart -->|Revisar reportes de uso general| Nutricionista
  APIFatSecret -->|Proveer datos nutricionales de alimentos| NutriSmart
```

## Actores relevantes

- Alumno
- Nutricionista
- API FatSecret

---

## Diagrama de Clases

```mermaid
classDiagram
  class Alumno {
    +id : int
    +nombre : string
    +email : string
    +contraseña : string
  }
  class Nutricionista {
    +id : int
    +nombre : string
    +email : string
    +contraseña : string
    +revisarReportesUsoGeneral() void
    +agregarAlimentoCatalogo() void
    +corregirAlimentoCatalogo() void
    +validarInformacionNutricional() void
  }
  class APIFatSecret {
    +apiKey : string
    +baseUrl : string
    +proveerDatosNutricionales(query: string) InformacionNutricional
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
  RegistroAlimentario "0..*" --> "1..*" Alimento : contiene
  Receta "0..*" --> "1..*" Alimento : usa como ingrediente
  Comentario "0..*" --> "1" Receta : sobre
  Alimento "1" --> "1" InformacionNutricional : tiene
  Alimento "0..*" --> "1" Categoria : pertenece a
  Nutricionista "1" --> "0..*" Alimento : agrega/corrige en catálogo
  Nutricionista "1" --> "0..*" InformacionNutricional : valida
  Nutricionista "1" --> "0..*" RegistroAlimentario : revisa reportes
  APIFatSecret ..> InformacionNutricional : provee datos
```