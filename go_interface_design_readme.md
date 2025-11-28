# Go Interface & Package Design — Notes for Juanqui

Estas son tus notas condensadas sobre interfaces, diseño de paquetes, servicios, stores y cómo se compara con Java. Todo explicado en el estilo que fuimos charlando.

---

## 🧠 1. Filosofía general de Go
Go empuja a:
- **Bajo acoplamiento**
- **Interfaces pequeñas y útiles**
- **Implementaciones concretas como API pública**
- **Interfaces como contratos del consumidor (no del productor)**

Esto contrasta con Java, donde es común:
- Devolver **interfaces** como API pública
- Diseñar **interfaces desde el proveedor** (el módulo que ofrece el servicio)
- Usar DI containers que fuerzan esa organización mental

Go no te obliga a nada de eso. Go deja que las interfaces aparezcan donde *se usan*.

---

## 🧱 2. Interfaces en el mismo paquete vs. interfaces externas

### ✔️ Cuando TIENE sentido definir interfaces *dentro del paquete*
- Cuando **exportás un comportamiento público** muy estable (pocos cambios en el tiempo)
- Cuando querés permitir múltiples implementaciones internas del paquete (útil para testing)
- Cuando tu paquete expone **una abstracción fuerte**, como `io.Reader`

### ✔️ Cuando NO es ideal definir una interfaz adentro del paquete
- Cuando la interfaz es demasiado amplia y obliga a acoplar al consumidor
- Cuando el consumidor podría necesitar **otro contrato diferente**
- Cuando la implementación concreta es suficiente como API pública

> En Go es muy común exportar structs concretos y dejar que los consumidores definan sus propias interfaces.

---

## 🔁 3. Por qué *no* devolver interfaces en funciones

### ❌ Problemas al devolver interfaces
1. **Ocultás la implementación concreta** y perdés flexibilidad
2. **Impedís usar métodos adicionales** que no están en la interfaz
3. **Generás acoplamiento prematuro**: el consumidor queda limitado por lo que vos definiste
4. **Interfere con testing**: el consumidor tal vez necesita un mock diferente

### ✔️ Excepciones válidas
- Cuando querés exponer una abstracción muy fuerte (ej: `io.Reader`)
- Cuando querés permitir que el consumidor enchufe *su propia implementacion*
- Cuando devolvés objetos de comportamiento muy genérico

---

## 🧩 4. Paquetes con servicios, stores y handlers
Supongamos tu paquete `invoice`:

```
invoice/
  service.go
  store.go
  handler.go
  model.go
```

### Dentro del paquete
- `Service` puede usar una interfaz `Store` definida ahí → perfecto
- La implementación concreta de `Store` también vive ahí → ok
- Pero esa **interfaz no debería ser pública** a menos que tengas un motivo sólido

### Fuera del paquete
Si un paquete externo (ej: `billing`) quiere usar `invoice.Service`, entonces:
- Consumirá **la implementación concreta**: `invoice.NewService(...)`
- Si `billing` quiere mockear algo, **billing define su propia interfaz**
  - Ej: `type InvoiceService interface { Create(...) error }`

Este es el *flow natural de Go*.

---

## 🚌 5. Cómo pasan las dependencias entre paquetes
### ✔️ Go: El consumidor decide la interfaz
```
type InvoicePort interface {
    CreateInvoice(ctx context.Context, inv invoice.Invoice) error
}
```
Esto pasa en el paquete que usa invoice, no en invoice.

### ✔️ Invoice expone structs concretos
```
s := invoice.NewService(invoice.NewPostgresStore(db))
```

### ✔️ El consumidor envuelve todo en su propia interfaz si lo necesita
Go da libertad total.

---

## 🌟 6. Cuándo es correcto devolver una interfaz
### ✔️ Cuando tenés una abstracción fuerte
Ejemplos reales de la stdlib:
- `io.Reader`
- `http.Handler`

Son **universales**, estables y compartidas entre miles de paquetes.

### ✔️ Cuando tu método puede devolver muchas implementaciones distintas
Ej: un Parser que puede devolver:
- `*JSONParser`
- `*YAMLParser`
- `*XMLParser`

y a vos solo te importa `Parse(data []byte) (map[string]any, error)`

### ✔️ Cuando querés permitir test fácil sin exponer detalles internos
Pero: incluso ahí el consumidor puede definir su interfaz.

---

## 📦 7. Exported structs como API pública
En Go, devolver structs concretos **es la regla**.

Ventajas:
- Más rápido de navegar
- Más fácil de mockear desde afuera
- No obliga a nadie a tus decisiones
- Mantiene el paquete flexible

Ejemplo correcto:
```
func NewService(store Store) *Service
```
`*Service` es tu tipo concreto → cómodo, directo, idiomático.

---

## 📝 8. Reflexión: diferencias clave con Java
| Java | Go |
|------|-----|
| Interfaces everywhere | Interfaces on demand |
| Provider defines contract | Consumer defines contract |
| Devolver interfaces | Devolver structs concretos |
| DI container te obliga | Inyección manual simple |
| Acoplamiento alto | Flexibilidad total |

---

## 📚 9. Cómo seguir (para vos, Juanqui)
- Hacé un repo `go-design-notes` y meté este README
- Después podés agregar ejemplos reales plays
- Podés copiar esto en Notion sin problemas

Si querés, puedo armarte:
- una versión más breve,
- una versión como "best practices for Go devs",
- un ejemplo de arquitectura completa.

Solo decime 😉

---

## 🔐 10. Restricción de comportamiento: usar interfaces para "solo lectura"

Un patrón que vimos en la conversación es usar interfaces para **restringir lo que un tipo puede hacer** en ciertos contextos. Es especialmente útil cuando tenés un tipo que ofrece métodos de lectura y escritura (Get/Set), pero querés que **algunos consumidores** solo puedan leer.

### Ejemplo resumido (IntConfig)
```go
// paquete config
type IntConfig struct { /* ... */ }

func (c *IntConfig) Get() int { /* ... */ }
func (c *IntConfig) Set(v int) { /* ... */ }

// paquete consumidor
type intConfigGetter interface { // interfaz MINIMAL y privada al consumidor
    Get() int
}

type Foo struct {
    threshold intConfigGetter
}

func NewFoo(threshold intConfigGetter) Foo {
    return Foo{threshold: threshold}
}

func (f Foo) Bar() {
    t := f.threshold.Get()
    // no hay forma de llamar Set desde aquí
}
```

### ¿Qué logras con esto?
- **Semántica:** Dejas explícito que quien recibe la dependencia solo puede leer.
- **Seguridad:** Evitás modificaciones accidentales desde capas que no deberían cambiar la config.
- **Flexibilidad:** El objeto real (IntConfig) puede seguir existiendo con Get y Set; sólo lo "enmascarás" en ciertos contextos haciéndolo visible como su interfaz mínima.

### Reglas prácticas
- Definí la interfaz **en el paquete consumidor**, no en el productor, salvo que la interfaz sea parte del propio paquete y necesite múltiples implementaciones internas.
- No intentes "ocultar" setters exportando la interfaz: exportá el struct concreto y dejá que cada consumidor elija su contrato.
- Este patrón es ideal para marcar intenciones (read-only) sin duplicar tipos.

---


