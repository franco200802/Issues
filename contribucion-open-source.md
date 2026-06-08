# Contribución Open Source — Junio 2026

## Información general

| Campo | Detalle |
|-------|---------|
| **Alumno** | Franco Marotta |
| **Repositorio elegido** | [jMonkeyEngine/jmonkeyengine](https://github.com/jMonkeyEngine/jmonkeyengine) |
| **Issue resuelto** | [#2316 — Add some "tester" methods to JSON abstraction](https://github.com/jMonkeyEngine/jmonkeyengine/issues/2316) |
| **Pull Request** | [franco200802/jmonkeyengine → jMonkeyEngine/jmonkeyengine](https://github.com/jMonkeyEngine/jmonkeyengine/compare/master...franco200802:jmonkeyengine:add-json-tester-methods) |
| **Branch** | `add-json-tester-methods` |
| **Fecha de entrega** | 7 de junio de 2026 |

---

## ¿Qué es jMonkeyEngine?

jMonkeyEngine es un motor de juegos 3D open source escrito en Java. Es utilizado para el desarrollo de videojuegos y aplicaciones 3D multiplataforma. El proyecto tiene más de 3800 estrellas en GitHub y una comunidad activa de desarrolladores.

---

## El Issue (#2316)

**Autor del issue:** [tonihele](https://github.com/tonihele) (Contributor del proyecto)  
**Fecha de apertura:** 23 de octubre de 2024  
**Label:** `enhancement`

### Descripción del problema

El proyecto tiene una capa de abstracción JSON (interfaz `JsonElement`) que permite trabajar con diferentes librerías JSON (GSON, etc.) de forma uniforme. Sin embargo, **no existían métodos para verificar el tipo de un elemento JSON** antes de hacer casting.

Los métodos solicitados eran:
- `isJsonObject()` — ¿es un objeto JSON `{}`?
- `isJsonArray()` — ¿es un array JSON `[]`?
- `isJsonPrimitive()` — ¿es un valor primitivo (string, number, boolean)?
- `isJsonNull()` — ¿es null?

### ¿Por qué es necesario?

Sin estos métodos, el desarrollador tiene que hacer try-catch o casteos inseguros para determinar el tipo de un elemento JSON. Con los métodos tester, se puede hacer:

```java
JsonElement element = obj.get("campo");
if (element.isJsonArray()) {
    JsonArray array = element.getAsJsonArray();
    // procesar array
} else if (element.isJsonObject()) {
    JsonObject nested = element.getAsJsonObject();
    // procesar objeto
}
```

### Contexto adicional

- Hubo un PR anterior (#2344) de otro contribuidor que intentó resolver esto pero fue **cerrado** porque incluía demasiados cambios riesgosos (generics, wrappers). Los maintainers pidieron una solución más simple y de bajo riesgo.
- Mi PR se enfoca **exclusivamente** en agregar los 4 métodos pedidos, sin modificar nada existente.

---

## Proceso paso a paso

### 1. Selección del issue

Verifiqué que:
- El issue estuviera abierto ✅
- No tuviera un PR abierto asociado ✅
- No estuviera asignado a nadie ✅
- El PR anterior (#2344) estuviera cerrado ✅

### 2. Comenté en el issue

Comenté en el issue para avisar que iba a trabajar en él:
> "Hey, is this issue still available? It's for a school project."

**Respuesta del maintainer** ([riccardobl](https://github.com/riccardobl), Member del proyecto):
> "Yes, I think it is."

### 3. Fork y clone del repositorio

```bash
# Fork realizado desde GitHub (botón Fork)
# Clone del fork:
git clone https://github.com/franco200802/jmonkeyengine.git
cd jmonkeyengine
```

### 4. Creación del branch

```bash
git checkout master
git checkout -b add-json-tester-methods
```

Nombre del branch: descriptivo y en inglés, siguiendo la convención del proyecto.

### 5. Implementación

#### Archivo 1: `JsonElement.java` (interfaz)

**Ruta:** `jme3-plugins-json/src/main/java/com/jme3/plugins/json/JsonElement.java`

Agregué 4 métodos `default` al final de la interfaz:

```java
/**
 * Check if this element is a JsonObject
 * @return true if this element is a JsonObject, false otherwise
 */
default boolean isJsonObject() {
    return this instanceof JsonObject;
}

/**
 * Check if this element is a JsonArray
 * @return true if this element is a JsonArray, false otherwise
 */
default boolean isJsonArray() {
    return this instanceof JsonArray;
}

/**
 * Check if this element is a JsonPrimitive
 * @return true if this element is a JsonPrimitive, false otherwise
 */
default boolean isJsonPrimitive() {
    return this instanceof JsonPrimitive;
}

/**
 * Check if this element is a JSON null
 * @return true if this element represents a null value, false otherwise
 */
default boolean isJsonNull() {
    return false;
}
```

**¿Por qué `default`?** Porque así no se rompe la compatibilidad con otras implementaciones de la interfaz. Cualquier clase que ya implemente `JsonElement` sigue funcionando sin cambios.

**¿Por qué `instanceof`?** Es la implementación genérica más segura. Si una implementación concreta (como GSON) puede dar una respuesta más precisa, sobreescribe el método.

**¿Por qué `isJsonNull()` retorna `false`?** Porque por defecto un elemento no es null. Las implementaciones que necesiten detectar null lo sobreescriben.

#### Archivo 2: `GsonElement.java` (implementación GSON)

**Ruta:** `jme3-plugins-json-gson/src/main/java/com/jme3/plugins/gson/GsonElement.java`

Agregué los 4 `@Override` delegando a los métodos nativos de GSON:

```java
@Override
public boolean isJsonObject() {
    return element != null && element.isJsonObject();
}

@Override
public boolean isJsonArray() {
    return element != null && element.isJsonArray();
}

@Override
public boolean isJsonPrimitive() {
    return element != null && element.isJsonPrimitive();
}

@Override
public boolean isJsonNull() {
    return isNull(element);
}
```

**¿Por qué sobreescribir si ya hay `default`?** Porque GSON tiene sus propios métodos de verificación de tipo que son más precisos que un simple `instanceof`. Además, se maneja el caso `element == null` que la interfaz no conoce.

**¿Por qué `isNull(element)` en `isJsonNull()`?** Porque la clase ya tenía un helper method `isNull()` que verifica tanto `element == null` como `element.isJsonNull()`. Se reutiliza para mantener consistencia.

### 6. Commit

```bash
git add .
git commit -m "Add tester methods to JSON abstraction

Added default methods to JsonElement interface:
- isJsonObject()
- isJsonArray()
- isJsonPrimitive()
- isJsonNull()

Also added overriding implementations in GsonElement that
delegate to the underlying com.google.gson.JsonElement methods.

Closes jMonkeyEngine#2316"
```

El mensaje del commit:
- Primera línea: resumen conciso (50 chars)
- Cuerpo: detalle de los cambios
- `Closes jMonkeyEngine#2316`: referencia al issue para que se cierre automáticamente al mergear

### 7. Push al fork

```bash
git push --set-upstream origin add-json-tester-methods
```

### 8. Apertura del Pull Request

PR abierto desde `franco200802:add-json-tester-methods` → `jMonkeyEngine:master` con:
- Título: "Add tester methods to JSON abstraction"
- Descripción detallada de los cambios
- Referencia `Closes #2316`

---

## Resumen de cambios

| Archivo | Líneas agregadas | Tipo de cambio |
|---------|-----------------|----------------|
| `JsonElement.java` | +32 | Métodos `default` en interfaz |
| `GsonElement.java` | +20 | `@Override` con delegación a GSON |
| **Total** | **+52** | Solo adiciones, sin modificar código existente |

---

## Decisiones de diseño

| Decisión | Justificación |
|----------|---------------|
| Usar `default` methods | No rompe compatibilidad con implementaciones existentes |
| `instanceof` en la interfaz | Fallback genérico que funciona para cualquier implementación |
| Override en GSON con null-check | GSON puede tener `element == null`, hay que manejarlo |
| Reutilizar `isNull()` existente | Mantiene consistencia con el código ya existente |
| No tocar otros archivos | Mínimo riesgo, el PR #2344 fue cerrado por hacer demasiado |

---

## Manejo de Git

```
master (3498b443d) ──── add-json-tester-methods (b5393aab9)
         │                        │
         └── base                 └── 1 commit con los 4 métodos
```

- Branch creado desde `master` actualizado
- Un solo commit limpio y descriptivo
- Push al fork personal
- PR hacia el repositorio original

---

## Links relevantes

- **Issue:** https://github.com/jMonkeyEngine/jmonkeyengine/issues/2316
- **Mi Fork:** https://github.com/franco200802/jmonkeyengine
- **Branch:** https://github.com/franco200802/jmonkeyengine/tree/add-json-tester-methods
- **PR anterior cerrado (referencia):** https://github.com/jMonkeyEngine/jmonkeyengine/pull/2344
- **CONTRIBUTING.md del proyecto:** https://github.com/jMonkeyEngine/jmonkeyengine/blob/master/CONTRIBUTING.md
