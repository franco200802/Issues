# Contribucion Open Source - Junio 2026

## Repositorio elegido
**jMonkeyEngine** — motor de juegos 3D en Java
https://github.com/jMonkeyEngine/jmonkeyengine

## Issue elegido
**#2316 — Add some "tester" methods to JSON abstraction**
https://github.com/jMonkeyEngine/jmonkeyengine/issues/2316

Sin asignar | Sin PR | Sin comentarios al momento de elegirlo

### Que hay que hacer
Agregar 4 metodos de tipo-check a la capa de abstraccion JSON del proyecto:
- `isJsonObject()`
- `isJsonArray()`
- `isJsonPrimitive()`
- `isJsonNull()`

---

## Archivos a modificar

### 1. Interfaz base
`jme3-plugins-json/src/main/java/com/jme3/plugins/json/JsonElement.java`

Agregar los 4 metodos como `default` (devuelven `false` por defecto, sin romper compatibilidad):

```java
default boolean isJsonObject() {
    return false;
}

default boolean isJsonArray() {
    return false;
}

default boolean isJsonPrimitive() {
    return false;
}

default boolean isJsonNull() {
    return false;
}
```

### 2. Implementacion Gson
`jme3-plugins-json-gson/src/main/java/com/jme3/plugins/gson/GsonElement.java`

Sobreescribir los 4 metodos delegando al elemento Gson interno:

```java
@Override
public boolean isJsonObject() {
    return element.isJsonObject();
}

@Override
public boolean isJsonArray() {
    return element.isJsonArray();
}

@Override
public boolean isJsonPrimitive() {
    return element.isJsonPrimitive();
}

@Override
public boolean isJsonNull() {
    return element.isJsonNull();
}
```

---

## Pasos pendientes

- [ ] Comentar en el issue #2316 que se va a trabajar en el
- [ ] Fork del repositorio en GitHub
- [ ] Clonar el fork localmente
- [ ] Crear branch: `git checkout -b add-json-tester-methods`
- [ ] Modificar `JsonElement.java`
- [ ] Modificar `GsonElement.java`
- [ ] Verificar build: `./gradlew clean build`
- [ ] Commit referenciando el issue
- [ ] Abrir Pull Request con descripcion clara y `Closes #2316`

---

## Convencion del proyecto
- Indentacion: 4 espacios
- Limite de linea: 110 caracteres
- Estilo: Google Java Style Guide (con modificaciones del proyecto)
- Merge: squash and merge

---

## Prompt para continuar este proyecto

Pega esto en una nueva sesion de Claude Code para retomar:

---

> Estoy haciendo una contribucion open source al repositorio jMonkeyEngine (https://github.com/jMonkeyEngine/jmonkeyengine) como parte de una practica mensual.
>
> **Issue:** #2316 — Add isJsonObject/isJsonArray/isJsonPrimitive/isJsonNull to JsonElement interface
> URL: https://github.com/jMonkeyEngine/jmonkeyengine/issues/2316
>
> **Que hay que hacer:**
> Agregar 4 metodos default en la interfaz `JsonElement.java` (modulo `jme3-plugins-json`) y sobreescribirlos en `GsonElement.java` (modulo `jme3-plugins-json-gson`) delegando al objeto Gson interno.
>
> **Archivos clave:**
> - `jme3-plugins-json/src/main/java/com/jme3/plugins/json/JsonElement.java`
> - `jme3-plugins-json-gson/src/main/java/com/jme3/plugins/gson/GsonElement.java`
>
> **Estado actual:** [COMPLETAR — ej: "ya modifique JsonElement.java, ahora necesito ayuda con GsonElement.java" o "el build falla con este error: ..."]
>
> Ayudame a continuar / corregir lo que necesito.
