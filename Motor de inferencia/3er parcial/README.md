# Motor de inferencia — 3er parcial

Extensión del motor de inferencia del 2do parcial. Ahora, además del árbol semántico, el motor hace **encadenamiento hacia adelante**, **encadenamiento hacia atrás** y tiene **interfaz de voz** para dictar reglas, hechos y preguntas y escuchar las respuestas.

Proyecto para la materia **Sistemas Expertos** — Prof. José Ramón Navarro Márquez.
Ingeniería en Mecatrónica, CETI Plantel Colomos.

---

## Parte A: lo que se agregó

| # | Extensión | Dónde está en la página |
|---|-----------|-------------------------|
| 1 | Encadenamiento hacia **adelante**: a partir de los hechos deduce todo lo que se puede concluir y muestra el orden en que se dispara cada regla | Pestaña **Hacia adelante** |
| 2 | Encadenamiento hacia **atrás**: el usuario da una meta y el sistema dice si se puede demostrar, con la cadena de reglas y submetas | Pestaña **Hacia atrás** |
| 3 | **Interfaz de voz**: dictar reglas, hechos o preguntas por micrófono y que el sistema responda en voz | Recuadro **Interfaz de voz** y botón **Preguntar por voz** |

Todo lo del 2do parcial sigue funcionando igual (tabla de átomos, fórmulas, árbol semántico paso a paso, ramas abiertas y cerradas) en la pestaña **Árbol semántico**.

## Cómo usarlo

1. Escribe (o dicta) la base de conocimiento, una regla o hecho por línea.
2. Presiona **Razonar** (o `Ctrl + Enter`).
3. Elige la pestaña:
   - **Hacia adelante:** hechos de partida, orden de disparo de las reglas y base de hechos final.
   - **Hacia atrás:** escribe una meta, por ejemplo `¿voy a trabajar?`, y presiona **Demostrar**. También puedes tocar una de las metas rápidas, que son los átomos de la base.
   - **Árbol semántico:** el árbol del 2do parcial.
4. Elige el tipo de razonamiento (aplica a adelante y atrás):
   - **Solo modus ponens:** como un sistema experto clásico; si se cumple la condición de una regla, se concluye su consecuencia.
   - **Completo:** además usa la **contrapositiva** (si la consecuencia es falsa, la condición también lo es) y el **silogismo disyuntivo** (si una opción de un «o» es falsa, la otra es verdadera).
5. Con **Leer en voz** cualquier resultado se lee en voz alta.

Hay ejemplos listos: *Ejemplo del video*, *Identificar animal*, *Banda transportadora*, *Cadena de reglas*, *Contradicción* y *Bicondicional*.

## 1. Encadenamiento hacia adelante

Va de los **datos a las conclusiones**:

1. Toma como **hechos de partida** las líneas que solo afirman algo (por ejemplo «Es de día», «No apruebo» o «Llueve y hace frío»).
2. Recorre las reglas en orden, **vuelta tras vuelta**. Una regla **se dispara** cuando lo que ya se sabe obliga un valor nuevo.
3. Cada valor nuevo se agrega a la base de hechos y puede disparar otras reglas en la misma vuelta o en la siguiente.
4. Termina cuando en una vuelta completa ninguna regla agrega nada.
5. Si una regla queda falsa con lo que se sabe, se detiene y avisa que la base de conocimiento es **inconsistente**.

Cada disparo se muestra así:

```
R1 se dispara porque p es V → q = V
   Como es de día, entonces voy a trabajar. Vuelta 1, modus ponens.
```

Al final se muestra la **base de hechos** con el valor de cada átomo (V, F o «?» si no se puede concluir) y de dónde salió: un hecho o el número de disparo.

## 2. Encadenamiento hacia atrás

Va de la **meta a los hechos**:

1. La meta se escribe como pregunta: `¿voy a trabajar?`, `¿no llueve?`, `¿es tigre?`. Debe usar las mismas palabras que la base de conocimiento.
2. Si la meta es un **hecho**, queda demostrada.
3. Si no, busca las **reglas que la concluyen** y convierte su condición en **submetas**. Por ejemplo, para demostrar `t` con `R3: (q ∧ s) → t` hay que demostrar `q` y `s`.
4. Repite con cada submeta hasta llegar a hechos. Las metas que se repiten en el mismo camino se descartan para evitar ciclos.
5. Si la meta no se puede demostrar, intenta demostrar **lo contrario** y, si tampoco se puede, dice **qué hechos faltarían**.

La página muestra:

- **Veredicto:** «Sí: se puede demostrar…», «No: se demuestra lo contrario…» o «No se puede demostrar con lo que hay».
- **Cadena que lo justifica:** los pasos en orden, desde los hechos hasta la meta.
- **Árbol de metas y submetas:** cada submeta con ✓ o ✕ y la regla usada. Si falla, se ven todos los intentos.
- **Faltaría saber:** los hechos que harían falta.

## 3. Interfaz de voz

Se hizo con la **Web Speech API** del navegador:

- **Voz a texto:** `SpeechRecognition` en español de México (`es-MX`).
- **Texto a voz:** `speechSynthesis`, con una voz en español si el sistema tiene una.

Cómo se usa:

| Botón o frase | Qué hace |
|---------------|----------|
| **Dictar regla o hecho** y decir «si llueve entonces no voy a trabajar» | Agrega la regla, la analiza y responde con su número y su fórmula |
| **Dictar regla o hecho** y decir «es de día» | Agrega el hecho |
| **Hacer una pregunta** y decir «voy a trabajar» | Hace encadenamiento hacia atrás y responde en voz si se puede demostrar y por qué |
| «qué puedo concluir» | Encadenamiento hacia adelante y lee cada regla disparada |
| «construir árbol» | Muestra el árbol semántico y dice si la base es consistente |
| «leer reglas» | Lee todas las reglas |
| «quitar la última regla» | Borra la última línea |
| «borrar todo» | Vacía la base de conocimiento |
| «ayuda» | Explica qué se puede decir |

Detalles:

- Si una regla dictada no se entiende, **no se agrega** y el sistema dice por qué (por ejemplo, que falta la coma o el «entonces»).
- La casilla **Responder en voz** activa o desactiva las respuestas habladas y **Detener voz** las corta.
- Funciona en **Chrome** y **Edge**. Necesita permiso para usar el micrófono y conexión a internet, porque el reconocimiento lo hace el navegador en línea. En GitHub Pages funciona porque la página se sirve con HTTPS.
- En navegadores sin reconocimiento de voz (por ejemplo Firefox) se puede seguir escribiendo y escuchar las respuestas.

## Casos de prueba

Copia cada bloque en *Base de conocimiento* y presiona **Razonar**. Los resultados son con razonamiento **Completo**, salvo donde se indica.

**1. Ejemplo del video**
```
Si es de día, entonces voy a trabajar
Si llueve, entonces no voy a trabajar
Es de día
```
- Hacia adelante: hecho `p = V`. Disparo 1: `R1 se dispara porque p es V → q = V` (modus ponens). Disparo 2: `R2 se dispara porque q es V → r = F` (contrapositiva). Final: p = V, q = V, r = F.
- Con **Solo modus ponens:** solo se dispara R1; `r` queda sin valor.
- Hacia atrás: `¿voy a trabajar?` → **Sí** (R1 y el hecho R3). `¿llueve?` → **No, se demuestra lo contrario** (no llueve). Con solo modus ponens, `¿llueve?` → no se puede demostrar.

**2. Identificar animal (sistema experto clásico)**
```
Si tiene pelo, entonces es mamífero
Si da leche, entonces es mamífero
Si es mamífero y come carne, entonces es carnívoro
Si es carnívoro y tiene manchas oscuras, entonces es guepardo
Si es carnívoro y tiene rayas negras, entonces es tigre
Tiene pelo
Come carne
Tiene rayas negras
```
- Hacia adelante: se disparan R1 (es mamífero), R3 (es carnívoro) y R5 (es tigre). Quedan sin valor «da leche», «tiene manchas oscuras» y «es guepardo».
- Hacia atrás: `¿es tigre?` → **Sí**, con la cadena R5 → R3 → R1 → hechos. `¿es guepardo?` → **no se puede demostrar**; faltaría saber «tiene manchas oscuras».

**3. Banda transportadora**
```
Si hay energía y el botón está presionado, entonces el motor enciende
Si el motor enciende, entonces la banda avanza
Si la banda avanza y el sensor detecta pieza, entonces la cámara toma foto
Si la cámara toma foto, entonces se mide la pieza
Hay energía
El botón está presionado
El sensor detecta pieza
```
- Hacia adelante: se disparan R1, R2, R3 y R4 en ese orden. Se concluye que el motor enciende, la banda avanza, la cámara toma foto y se mide la pieza.
- Hacia atrás: `¿se mide la pieza?` → **Sí**.

**4. Cadena de reglas en orden inverso (varias vueltas)**
```
Si me gradúo, entonces consigo trabajo
Si apruebo, entonces me gradúo
Si estudio, entonces apruebo
Estudio
```
- Hacia adelante: R3 se dispara en la vuelta 1, R2 en la vuelta 2 y R1 en la vuelta 3. Esto muestra que el motor repite vueltas hasta que ya no hay nada nuevo.
- Hacia atrás: `¿consigo trabajo?` → **Sí**.

**5. Contradicción**
```
Si estudio, entonces apruebo
Estudio
No apruebo
```
- Hacia adelante: hechos p = V y q = F; luego avisa **contradicción en R1** porque con p = V y q = F la regla queda falsa. La base de conocimiento es inconsistente.
- Hacia atrás: `¿apruebo?` → se puede demostrar, pero avisa que **también se demuestra lo contrario**.

**6. Bicondicional**
```
Voy a la fiesta si y solo si termino la tarea
Termino la tarea o estoy cansado
No estoy cansado
```
- Hacia adelante (Completo): hecho r = F. Disparo 1: `R2 se dispara porque r es F → q = V` (silogismo disyuntivo). Disparo 2: `R1 se dispara porque q es V → p = V` (bicondicional).
- Con **Solo modus ponens:** no se dispara ninguna regla.
- Hacia atrás: `¿voy a la fiesta?` → **Sí** en modo Completo.

**7. Prueba de voz** (en Chrome o Edge, con el ejemplo del video cargado)
1. **Dictar regla o hecho** → «si llueve entonces no salgo». Debe responder: «Agregué la regla 4… Su fórmula es r implica no s».
2. **Hacer una pregunta** → «voy a trabajar». Debe responder: «Sí, se puede demostrar que voy a trabajar…».
3. **Dictar regla o hecho** → «qué puedo concluir». Debe leer los disparos de las reglas.
4. **Dictar regla o hecho** → «construir árbol». Debe cambiar a la pestaña del árbol y decir cuántas ramas tiene.
5. **Dictar regla o hecho** → «quitar la última regla». Debe quitar la regla 4.
6. **Dictar regla o hecho** → «si llueve voy al cine». No debe agregarla y debe explicar que falta la coma o el «entonces».

## Lista de requisitos y dónde se cumplen

| Requisito | Dónde se ve |
|-----------|-------------|
| Está en el mismo repositorio del 2do parcial, en la carpeta `3er-parcial` | Esta carpeta |
| Hacia adelante: deduce todo lo que se puede concluir a partir de los hechos | *Base de hechos al terminar* |
| Muestra el orden en que se dispara cada regla («R2 se dispara porque p es V → q = V») | *Orden en que se disparan las reglas* |
| Hacia atrás: el usuario da una meta | Campo *Meta* o botón *Preguntar por voz* |
| Dice si la meta se puede demostrar | Veredicto en la pestaña *Hacia atrás* |
| Muestra la cadena de reglas y submetas que lo justifican | *Cadena que lo justifica* y *Árbol de metas y submetas* |
| Dictar reglas y hechos por micrófono | Botón *Dictar regla o hecho* |
| Dictar preguntas por micrófono | Botones *Hacer una pregunta* y *Preguntar por voz* |
| El sistema responde en voz | Respuestas habladas y botones *Leer en voz* |

## Publicar con GitHub Pages

1. En el repositorio `motor-de-inferencia`, sube la carpeta `3er-parcial` completa, con su `index.html` y este `README.md`. En **Add file → Upload files** puedes arrastrar la carpeta entera y GitHub conserva su nombre.
2. Si GitHub Pages ya está activado para el 2do parcial, no hay que hacer nada más. La página del 3er parcial queda en la misma dirección del sitio con `/3er-parcial/` al final.
3. Si todavía no está activado: **Settings → Pages → Deploy from a branch → main / (root) → Save**.

## Estructura

```
motor-de-inferencia/
├── index.html          ← 2do parcial (árbol semántico)
├── README.md
└── 3er-parcial/
    ├── index.html      ← motor extendido: adelante, atrás, voz y árbol semántico
    └── README.md       ← este documento
```

Dentro de `3er-parcial/index.html` el motor lógico está entre los comentarios `// ==MOTOR==` y `// ==FIN MOTOR==`. Ahí están:

- **Del 2do parcial:** el analizador del español, el árbol semántico y la tabla de verdad.
- **Del 3er parcial:**
  - `ev3`: lógica de tres valores (V, F, desconocido).
  - `forward`: encadenamiento hacia adelante.
  - `backward`: encadenamiento hacia atrás.
  - `parseGoal`: interpreta la meta.

La interfaz de voz está en la parte de la interfaz, en las funciones `micClick`, `handleVoice` y `say`.

## Limitaciones conocidas

- El dictado depende del navegador: funciona en Chrome y Edge, con internet y permiso de micrófono.
- La voz convierte a texto lo que entiende. Si escribe una palabra distinta (por ejemplo, sin acento o con otra conjugación), se toma como otro átomo. Conviene revisar la línea agregada.
- El encadenamiento hacia adelante solo concluye lo que se obliga regla por regla; no razona por casos. Por ejemplo, con «llueve o nieva», «si llueve, me quedo» y «si nieva, me quedo» no concluye «me quedo». El árbol semántico sí muestra que se cumple en todas las ramas.
- El encadenamiento hacia atrás se detiene a 40 niveles de profundidad para no congelar el navegador.

## Autor

**Marco Antonio Palos López** — Ingeniería en Mecatrónica, CETI Colomos.
Materia: Sistemas Expertos — Prof. José Ramón Navarro Márquez.
