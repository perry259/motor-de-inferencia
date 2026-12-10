# Motor de inferencia con árboles semánticos

Aplicación web que recibe una **base de conocimiento escrita en español** (reglas y hechos), la traduce a **lógica proposicional** y construye el **árbol semántico** (tableau) para encontrar las condiciones en las que **todas las reglas se cumplen**.

Proyecto para la materia **Sistemas Expertos** — Prof. José Ramón Navarro Márquez.
Ingeniería en Mecatrónica, CETI Plantel Colomos.

---

## ¿Qué hace?

1. Escribes tus reglas en lenguaje natural, una por línea (también acepta hechos simples como «Es de día»).
2. Detecta cada **proposición simple** y le asigna una letra (`p`, `q`, `r`, …).
3. Convierte los **conectores del texto** en conectivos lógicos y arma la fórmula de cada regla.
4. Construye el **árbol semántico** partiendo de que todas las reglas son verdaderas.
5. Cierra las ramas contradictorias (✕) y lista las **ramas abiertas como asignaciones de valores** (p = V, q = V, r = F).
6. Si todas las ramas se cierran, informa que la base de conocimiento es **inconsistente**.

Todo corre en el navegador: es un solo archivo `index.html`, sin servidor y sin instalar nada.

## Cómo usarlo

1. Abre la página publicada o el archivo `index.html` directo en tu navegador.
2. Escribe tus reglas en **Base de conocimiento**, una por línea.
3. Presiona **Construir árbol** (o `Ctrl + Enter`).
4. Revisa:
   - **Tabla de átomos:** letra, significado y en qué reglas aparece.
   - **Reglas y fórmulas:** cada regla con sus conectores resaltados y su fórmula (`R1: p → q`).
   - **Árbol semántico:** con controles para verlo **paso a paso** (inicio, anterior, reproducir, siguiente, final), zoom y las flechas ← → del teclado.
   - **Resultado:** ramas cerradas y abiertas, modelos en V/F, la frase en español de cada modelo y una comprobación con tabla de verdad.
5. Hay ejemplos listos con un clic: *Ejemplo del video*, *Base inconsistente*, *Bicondicional*, *Negaciones* y *Paréntesis y corchetes*.
6. **Copiar resumen** copia átomos, fórmulas y resultado en texto, para pegarlo en un reporte.

## Cómo escribir las reglas

### Los cinco conectivos

| Texto            | Símbolo | Ejemplo                                       | Fórmula   |
|------------------|:-------:|-----------------------------------------------|-----------|
| «y»              | ∧       | Llueve y hace frío                            | `p ∧ q`   |
| «o»              | ∨       | Estudio o trabajo                             | `p ∨ q`   |
| «no»             | ¬       | No voy a trabajar                             | `¬q`      |
| «si… entonces»   | →       | Si es de día, entonces voy a trabajar         | `p → q`   |
| «si y solo si»   | ↔       | Voy a la fiesta si y solo si termino la tarea | `p ↔ q`   |

### Formas extra que también entiende

| Texto                                   | Se interpreta como |
|-----------------------------------------|--------------------|
| «Si A, B» (sin «entonces»)              | `A → B`            |
| «A si B»                                | `B → A`            |
| «A solo si B»                           | `A → B`            |
| «A implica B»                           | `A → B`            |
| «pero», «e»                             | ∧                  |
| «u», «o bien»                           | ∨                  |
| «ni A ni B»                             | `¬A ∧ ¬B`          |
| «no es cierto que…», «es falso que…»    | ¬( … ) sobre el resto de la frase |
| Símbolos `->`, `<->`, `&`, `\|`, `~`, `∧`, `∨`, `¬`, `→`, `↔` | sus conectivos |

### Reglas importantes

- **La misma idea, escrita igual, es el mismo átomo.** «voy a trabajar» en dos reglas siempre es `q`. No importan mayúsculas, acentos ni puntuación («Es de día» = «es de dia»).
- **La negación no crea átomos nuevos:** «no voy a trabajar» se representa como `¬q`. Escribe el «no» al inicio de la proposición.
- **Paréntesis** para agrupar: `Si (llueve o hace frío), entonces me quedo en casa` → `(p ∨ q) → r`.
- **[Corchetes]** para que una frase que contiene «y» u «o» cuente como un solo átomo: `Salgo con [Ana y Luis]`.
- Puedes pegar varias reglas en una línea si van entre comillas «…» o separadas por punto o punto y coma.
- Las líneas que empiezan con `#` o `//` se ignoran (comentarios).
- Si una línea no se entiende, la página te dice cuál y por qué (por ejemplo: *«Después de “Si …” falta la consecuencia: sepárala con una coma o con “entonces”»*).

## Cómo funciona por dentro

### 1. Del español a fórmulas

- Un **tokenizador** separa palabras y reconoce las frases conectoras (las más largas primero, para que «si y solo si» no se confunda con «si»).
- Un **analizador sintáctico descendente** arma la fórmula respetando la precedencia `¬` > `∧` > `∨` > `→` > `↔`.
- Cada proposición simple se normaliza (minúsculas, sin acentos, sin signos) para que la misma idea siempre reciba la misma letra.
- Las fórmulas se imprimen **bien formadas**, con paréntesis cuando hacen falta: `(p ∨ q) → r`, `¬(p ∧ q)`.

### 2. Árbol semántico

Se parte suponiendo que **todas las reglas son verdaderas**: R1 … Rn forman el tronco del árbol.

**Reglas que no ramifican** (se escriben una debajo de otra):

| Fórmula     | Se agrega       |
|-------------|-----------------|
| `A ∧ B`     | `A`, `B`        |
| `¬(A ∨ B)`  | `¬A`, `¬B`      |
| `¬(A → B)`  | `A`, `¬B`       |
| `¬¬A`       | `A`             |

**Reglas que ramifican** (abren dos ramas):

| Fórmula     | Rama izquierda | Rama derecha |
|-------------|----------------|--------------|
| `A ∨ B`     | `A`            | `B`          |
| `A → B`     | `¬A`           | `B`          |
| `A ↔ B`     | `A`, `B`       | `¬A`, `¬B`   |
| `¬(A ∧ B)`  | `¬A`           | `¬B`         |
| `¬(A ↔ B)`  | `A`, `¬B`      | `¬A`, `B`    |

Estrategia del motor:

1. Primero aplica las reglas que **no ramifican** y después las que **sí ramifican**, en el orden en que aparecen.
2. Cada fórmula se desarrolla **debajo de todas las ramas abiertas que pasan por ella** y se marca con **✓**.
3. Una rama se **cierra (✕)** en cuanto contiene un átomo y su negación (`q` y `¬q`); ya no se sigue desarrollando.
4. El árbol termina cuando en las ramas abiertas **solo quedan letras o letras negadas**.
5. Cada **rama abierta** se convierte en una asignación: átomo afirmado = V, átomo negado = F, y si no aparece se indica que puede ser V o F.
6. Si **todas las ramas se cierran**, la base de conocimiento es **inconsistente**.

Como respaldo, la página también evalúa la **tabla de verdad** completa (hasta 16 átomos) y confirma que el resultado coincide con el árbol.

## Caso de prueba mínimo (el ejemplo del video)

Entrada:

```
Si es de día, entonces voy a trabajar
Si llueve, entonces no voy a trabajar
Es de día
```

Átomos: `p` = es de día, `q` = voy a trabajar, `r` = llueve

```
R1: p → q
R2: r → ¬q
R3: p
```

Árbol:

```
          1. p → q   ✓ (R1)
          2. r → ¬q  ✓ (R2)
          3. p         (R3)
           /            \
   4. ¬p  (1 →)       5. q  (1 →)
      ✕                /        \
     rama 1     6. ¬r (2 →)   7. ¬q (2 →)
                   ○              ✕
                 rama 2         rama 3
```

Resultado: **dos ramas cerradas y una abierta**. La rama abierta da el modelo **p = V, q = V, r = F**:
*«Es de día, voy a trabajar y no llueve.»*

## Más casos de prueba

Cada bloque se copia tal cual en *Base de conocimiento*. En todos, la comprobación con tabla de verdad debe decir «coincide con el árbol».

| # | Qué valida | Fórmulas | Resultado esperado |
|---|------------|----------|--------------------|
| 1 | Caso mínimo del video | `p → q`, `r → ¬q`, `p` | 3 ramas: 2 cerradas, 1 abierta (p = V, q = V, r = F) |
| 2 | Varias reglas en una línea con comillas | igual que el 1 | igual que el 1 |
| 3 | Base inconsistente | `p → q`, `p`, `¬q` | 2 ramas, todas cerradas: inconsistente |
| 4 | Conjunción (∧) | `p ∧ q`, `q → r` | 2 ramas: 1 cerrada, 1 abierta (p = V, q = V, r = V) |
| 5 | Varias ramas abiertas | `p ∨ q`, `q → r`, `¬r ∨ s` | 7 ramas: 3 cerradas, 4 abiertas; tabla de verdad 5 de 16 |
| 6 | Bicondicional (↔) | `p ↔ q`, `q ∨ r`, `¬r` | 4 ramas: 3 cerradas, 1 abierta (p = V, q = V, r = F) |
| 7 | ¬→, ¬¬, ¬∨, ¬∧ | `¬(p ∧ q)`, `¬(r → q)`, `¬¬p`, `¬(s ∨ t)`, `q ∨ u` | 3 ramas: 2 cerradas, 1 abierta (p = V, q = F, r = V, s = F, t = F, u = V) |
| 8 | ¬↔ | `¬(p ↔ q)`, `p` | 2 ramas: 1 cerrada, 1 abierta (p = V, q = F) |
| 9 | Paréntesis y corchetes | `(p ∨ q) → r`, `¬r`, `p ∨ s` | 3 ramas: 2 cerradas, 1 abierta (p = F, q = F, r = F, s = V) |
| 10 | A si B, ni… ni, solo si, pero | `q → p`, `¬r ∧ ¬s`, `t → p`, `q ∧ ¬t` | 3 ramas: 1 cerrada, 2 abiertas con la misma asignación |
| 11 | Mismo átomo con mayúsculas y acentos | `p → q`, `p`, `q → r` | 3 átomos; 3 ramas: 2 cerradas, 1 abierta (p = V, q = V, r = V) |
| 12 | Inconsistente con bicondicional | `p ↔ q`, `¬q`, `p` | 2 ramas, todas cerradas: inconsistente |
| 13 | Mensajes de error | — | No construye el árbol y marca las 4 líneas |

**1. Caso mínimo del video**
```
Si es de día, entonces voy a trabajar
Si llueve, entonces no voy a trabajar
Es de día
```

**2. Varias reglas en una línea**
```
«Si es de día, entonces voy a trabajar», «Si llueve, entonces no voy a trabajar», «Es de día».
```

**3. Base inconsistente**
```
Si estudio, entonces apruebo
Estudio
No apruebo
```

**4. Conjunción**
```
Llueve y hace frío
Si hace frío, entonces uso chamarra
```

**5. Varias ramas abiertas**
```
Estudio o trabajo
Si trabajo, entonces gano dinero
No gano dinero o ahorro
```

**6. Bicondicional**
```
Voy a la fiesta si y solo si termino la tarea
Termino la tarea o estoy cansado
No estoy cansado
```

**7. Negaciones**
```
No es cierto que llueve y nieva
Es falso que si hace frío entonces nieva
No es cierto que no llueve
No es cierto que graniza o hay tormenta
Nieva o hace viento
```

**8. Negación del bicondicional**
```
No es cierto que salgo si y solo si hace sol
Salgo
```

**9. Paréntesis y corchetes**
```
Si (llueve o hace frío), entonces me quedo en casa
No me quedo en casa
Llueve o salgo con [Ana y Luis]
```

**10. Otras formas de escribir**
```
Salgo si hace sol
Ni llueve ni nieva
Compro helado solo si salgo
Hace sol pero no compro helado
```

**11. Mismo átomo con mayúsculas y acentos**
```
Si es de dia entonces voy a trabajar
ES DE DÍA
Si voy a trabajar, entonces tomo el camión
```

**12. Inconsistente con bicondicional**
```
Prendo el robot si y solo si hay batería
No hay batería
Prendo el robot
```

**13. Errores**
```
Si llueve voy al cine
Es de día, voy a trabajar
(llueve y nieva
entonces llueve
```
Mensajes esperados:
- Línea 1: falta la consecuencia, hay que separar con una coma o con «entonces».
- Línea 2: falta un conector antes de «voy a trabajar».
- Línea 3: falta cerrar un paréntesis.
- Línea 4: falta una proposición antes de «entonces».

## Lista de requisitos y dónde se cumplen

| Requisito | Dónde se ve |
|-----------|-------------|
| Acepta varias reglas a la vez (base de conocimiento) | Cuadro *Base de conocimiento*, una regla por línea |
| Acepta hechos simples («Es de día») | R3 del ejemplo del video |
| Detecta cada proposición simple | *Tabla de átomos* y resaltado en *Reglas y fórmulas* |
| La misma idea escrita igual es el mismo átomo | «voy a trabajar» es `q` en R1 y R2 |
| Reconoce la negación («no voy a trabajar» = `¬q`) | R2 del ejemplo: `r → ¬q` |
| Muestra la tabla de átomos (letra y significado) | *Tabla de átomos* |
| Reconoce y, o, no, si… entonces, si y solo si | Casos 4 a 8 |
| Fórmulas bien formadas con paréntesis | Caso 9: `(p ∨ q) → r` |
| Muestra cada regla con su fórmula (R1: p → q) | *Reglas y fórmulas* |
| Parte suponiendo que todas las reglas son verdaderas | Paso 0 del árbol |
| Reglas ∧, ¬∨, ¬→, ¬¬ (no ramifican) | Casos 4 y 7; tarjetas *Reglas de expansión* |
| Reglas ∨, →, ↔, ¬∧, ¬↔ (ramifican) | Casos 1, 5, 6, 7 y 8 |
| Desarrolla cada fórmula en las ramas que tiene debajo | Texto de cada paso: «en cada una de las ramas abiertas…» |
| Marca las fórmulas ya aplicadas | ✓ junto a la fórmula |
| Cierra ramas con un átomo y su negación (✕) | ✕ rojo con el par que se contradice |
| Termina cuando solo quedan letras o letras negadas | Último paso del árbol |
| Deja claro qué ramas están abiertas o cerradas | ○ azul = abierta, ✕ rojo = cerrada, y tabla de ramas |
| Lista las ramas abiertas como asignaciones | Tabla V/F y *Condiciones en las que se cumplen todas las reglas* |
| Si todas las ramas se cierran, la base es inconsistente | Casos 3 y 12 |

## Publicar con GitHub Pages

1. Sube `index.html` y `README.md` a la raíz del repositorio `motor-de-inferencia` (botón **Add file → Upload files** y luego **Commit changes**).
2. En el repositorio entra a **Settings → Pages**.
3. En **Build and deployment → Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y presiona **Save**.
4. Espera uno o dos minutos y recarga **Settings → Pages**: ahí aparece la dirección pública del sitio, lista para entregar.

## Estructura del repositorio

```
motor-de-inferencia/
├── index.html    ← toda la aplicación (HTML + CSS + JavaScript, sin dependencias)
└── README.md     ← este documento
```

Dentro de `index.html`, el motor lógico está separado entre los comentarios `// ==MOTOR==` y `// ==FIN MOTOR==` (analizador del español, construcción del árbol y tabla de verdad); lo demás es la interfaz.

## Limitaciones conocidas

- La identificación de átomos es **por texto**: «llueve» y «lloverá» (o el subjuntivo «llueva») son átomos distintos. Escribe la misma idea siempre igual.
- Una «y» u «o» dentro de una proposición se toma como conectivo («salgo con Ana y Luis» se parte en dos). Para evitarlo usa corchetes: `salgo con [Ana y Luis]`.
- El alcance de «no es cierto que» es el resto de la frase: «No es cierto que llueve y nieva» = `¬(p ∧ q)`. Si quieres `¬p ∧ q`, escribe «No llueve y nieva».
- El árbol se detiene si pasa de 3000 nodos, para no congelar el navegador.

## Autor

**Marco Antonio Palos López** — Ingeniería en Mecatrónica, CETI Colomos.
Materia: Sistemas Expertos — Prof. José Ramón Navarro Márquez.
