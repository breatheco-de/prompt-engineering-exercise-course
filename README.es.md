<!-- hide -->
<div align="center">

# Curso de Ingeniería de prompts para principiantes

[![Curso certificado por 4Geeks Academy](https://img.shields.io/badge/certificado%20por-4Geeks%20Academy-2563eb)](https://4geeks.com/es/interactive-exercise/curso-de-prompt-engineering)
[![Autocorregido con LearnPack](https://img.shields.io/badge/autocorregido%20con-LearnPack-2563eb)](https://learnpack.co/)
[![Abrir en GitHub Codespaces](https://img.shields.io/badge/abrir%20en-Codespaces-fb5a1f)](https://codespaces.new/breatheco-de/prompt-engineering-exercise-course)

🇺🇸 [Read this README in English](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/README.md)

</div>
<!-- endhide -->

Este curso enseña ingeniería de prompts en 14 pasos de LearnPack: 7 lecturas breves y 7 retos prácticos. Escribes tu prompt en un fichero `prompt.txt` y un modelo Llama 3.3 70B ejecutado en Groq lo corrige, respondiendo `GOOD_PROMPT` o `BAD_PROMPT` con explicación escrita. Cubre instrucciones detalladas, roles de experto, delimitadores, ejemplos zero/one/few-shot y contexto para evitar alucinaciones. Unas 5 horas, sin conocimientos previos, en español e inglés.

<!-- hide -->
## 📋 Sobre este tutorial

- **Dificultad:** principiante, no hace falta saber programar ni haber tocado IA antes
- **Duración estimada:** 5 horas
- **Pasos:** 14 carpetas de ejercicio (7 lecturas y 7 retos con corrección automática)
- **Tecnologías:** ingeniería de prompts, IA generativa, API de Groq, Python
- **Corrección:** automática y aislada, con el modelo `llama-3.3-70b-versatile`
- **Idiomas:** español e inglés, cada paso tiene las dos versiones
- **Dónde se ejecuta:** GitHub Codespaces, VS Code con la extensión de LearnPack o tu propia terminal
<!-- endhide -->

## 🎯 ¿Qué vas a aprender?

- El vocabulario mínimo antes de escribir un solo prompt: qué diferencia hay entre inteligencia artificial, IA generativa y modelo (GPT-4, DALL·E, Llama, Gemini).
- Qué es un prompt y qué es un output, y las cuatro palancas que cambian el resultado: instrucciones claras, rol de experto, contexto y ejemplos.
- Cómo convertir una petición vaga en una detallada indicando estructura, tono, extensión y público — la distancia que hay entre "escribe una historia sobre emprendimiento" y un encargo de 300 palabras con un personaje con nombre y una emoción concreta.
- Cómo hacer que el modelo responda como un especialista, con el patrón "eres un experto médico con 20 años de experiencia en cardiología".
- Cómo aislar el texto sobre el que debe trabajar el modelo usando delimitadores (comillas, comillas triples, corchetes, llaves, paréntesis o signos de menor y mayor) para que nunca confunda tus instrucciones con el contenido.
- La diferencia real entre zero-shot, one-shot, few-shot y many-shot, y por qué a un modelo grande suelen bastarle 2 o 3 ejemplos.
- Qué es una alucinación, por qué se produce y cómo desaparece en cuanto pegas el material de origen dentro del prompt.
- Cómo crear una API Key de Groq y guardarla en un fichero `.env` en lugar de dejarla escrita en el código.

## 👀 ¿Qué vas a construir?

Siete de los catorce pasos son retos corregidos. En cada uno editas `prompt.txt` y un evaluador de IA lo compara con una lista de requisitos escrita de antemano:

1. **Guardar tu API Key** — ejecutas el script que trae el ejercicio, pegas tu clave de Groq y queda escrita en un fichero `.env` en la raíz del proyecto. El test solo comprueba que ese fichero contenga `GROQ_API_KEY=`.
2. **Tu primer prompt** — pedirle a la IA una historia sobre emprendimiento. El evaluador solo acepta prompts que describan los personajes, la escena y al menos un elemento más.
3. **Un tuit de 200 caracteres** — mejorar "escribe un tuit sobre marketing digital" hasta que indique el tono, pida hashtags de forma explícita y fije el límite de 200 caracteres.
4. **Una historia clínica estructurada** — dar un ejemplo del historial que quieres y pedirle al modelo que actúe como profesional sanitario. Se comprueban las dos cosas.
5. **Arreglar un prompt de traducción roto** — el prompt de partida es ambiguo y el modelo acaba traduciendo sus propias instrucciones. Hay que encerrar el texto exacto entre delimitadores para que traduzca solo eso.
6. **Un catálogo de productos legible** — convertir tres fichas desordenadas en una lista limpia. Tu prompt necesita contexto, delimitadores y al menos un ejemplo del formato de salida que esperas.
7. **La filtración del algoritmo de Google** — el prompt inicial alucina porque el modelo nunca vio la noticia. Hay que pegarle el contexto entre delimitadores y pedirle un análisis en tono sarcástico.

Los otros siete pasos son lecturas cortas: la bienvenida al curso y una lectura por técnica, colocada justo antes de practicarla — fundamentos de IA generativa, qué es el prompting, actuar como experto, delimitadores, los "shots" y contexto frente a alucinaciones.

## 🎓 ¿Qué necesitas antes de empezar?

- **Ningún conocimiento previo.** El curso está pensado para gente que nunca ha escrito un prompt más allá de un mensaje de chat, y en ningún momento te pide escribir código.
- **Una cuenta de Groq.** El curso usa [Groq](https://console.groq.com/playground) por su velocidad y porque ofrece uso sin coste a desarrolladores que están probando la plataforma. Tu clave la creas tú en [console.groq.com/keys](https://console.groq.com/keys) durante el segundo paso.
- **Un navegador**, si haces el curso en GitHub Codespaces. No instalas nada más.
- **Node.js, Python y VS Code**, solo si prefieres trabajar en tu ordenador. Las dos dependencias de Python que instala el curso son `python-dotenv` y `groq`.

## ✅ ¿Cómo funciona la corrección automática?

La corrección está configurada en modo aislado, así que cada ejercicio se evalúa por su cuenta y puedes reintentar tantas veces como quieras.

Seis de los siete retos funcionan igual. Tu `prompt.txt` se envía a `llama-3.3-70b-versatile` a través de la API de Groq junto con un prompt de sistema que enumera los requisitos de ese ejercicio concreto. Si los cumples todos, el modelo responde `GOOD_PROMPT` y el test pasa. Si no, responde `BAD_PROMPT`, señala qué requisito falta y te propone un ejemplo de prompt que sí funcionaría.

Antes de esa evaluación se ejecutan dos comprobaciones básicas en esos seis retos: que `prompt.txt` exista y que su contenido sea un texto de más de 10 caracteres.

El comentario completo se guarda como informe en markdown dentro de `.learn/reports/`, en una carpeta con el nombre del ejercicio, para que puedas releerlo cuando la terminal ya haya scrolleado. Además, el evaluador tiene instrucciones de responder en el mismo idioma en el que escribiste tu prompt: si escribes en español, la corrección llega en español.

El reto restante, el de la API Key, no llama a la IA: se limita a leer tu fichero `.env` y comprobar que `GROQ_API_KEY` está definida.

## 💡 ¿Qué errores conviene evitar?

- **Editar el fichero equivocado.** Los tests leen el `prompt.txt` de la carpeta del ejercicio y nada más. Tocar el README o los scripts auxiliares no hace que pase la prueba.
- **Dejar el prompt de partida tal cual.** El primer reto viene con "escribe una historia sobre un emprendedor" precisamente para que falle y veas la diferencia.
- **Cumplir solo parte de la lista.** El ejercicio del tuit exige tres cosas a la vez: tono, hashtags y los 200 caracteres. Con dos de tres sigues recibiendo `BAD_PROMPT`.
- **Dar el rol pero no el ejemplo.** En la historia clínica, decirle al modelo que actúe como profesional sanitario es solo la mitad: el evaluador también busca un ejemplo de la estructura del historial.
- **Olvidar los delimitadores.** Tres de los retos los comprueban de forma explícita. Sirve cualquier estilo — `"` `'` `[ ]` `{ }` `( )` `< >` o comillas triples — lo que falla es no poner ninguno.
- **Lanzar un test antes de guardar la clave.** El código compartido construye el cliente de Groq a partir de la variable `GROQ_API_KEY`, así que sin ella no se puede evaluar ningún prompt.
- **Fiarte del resultado sin leerlo.** El propio curso lo avisa justo donde escribes tu primer prompt de historia: la IA generativa puede devolver resultados de baja calidad, y siempre hace falta que una persona los revise y los mejore.

## ❓ Preguntas frecuentes

### ¿Hay que saber programar para aprender ingeniería de prompts aquí?

No. Todos los retos se resuelven escribiendo texto plano en un fichero `prompt.txt`. Python solo se usa por detrás para enviar tu prompt al modelo y comprobar la respuesta, y ese código no lo tocas nunca.

### ¿Qué modelo de IA usa el curso y cuesta dinero?

Usa `llama-3.3-70b-versatile` a través de la API de Groq. El curso eligió Groq por su velocidad y porque ofrece uso sin coste a desarrolladores que prueban la plataforma; la clave la generas tú, así que conviene revisar los límites vigentes de Groq antes de encadenar cientos de intentos.

### ¿Puedo hacer el curso entero en español?

Sí. Cada paso incluye un `README.md` y un `README.es.md`, y el evaluador de IA tiene instrucciones explícitas de responder en el idioma en el que esté escrito tu prompt. Puedes escribir tus prompts en español y recibir la corrección en español.

### ¿Cuánto se tarda en terminarlo?

La duración estimada es de 5 horas repartidas en 14 pasos. Las lecturas son cortas; el tiempo se va en reescribir prompts hasta que el evaluador los acepta, que es justo el ejercicio.

### ¿Qué pasa cuando un test falla?

Recibes un veredicto `BAD_PROMPT` con el desglose de qué requisitos se cumplieron y cuáles no, más un ejemplo de prompt válido. Ese mismo comentario queda guardado como informe en markdown en `.learn/reports/`. Corriges el prompt y vuelves a lanzar el test: no hay límite de intentos.

### ¿Puedo reutilizar o republicar este material?

El repositorio es público y hacer el curso no cuesta nada, pero no incluye fichero LICENSE, así que no concede permisos explícitos de reutilización ni de redistribución. Los prompts que escribas son tuyos. Si quieres usar el contenido en otro sitio, abre un issue y pregunta antes a quienes lo mantienen.

<!-- hide -->
## 📝 Tutoriales relacionados

- [Dominio Práctico de la Ingeniería de Prompts](https://4geeks.com/es/interactive-exercise/dominio-practico-de-la-ingenieria-de-prompts) — el paso siguiente cuando domines lo básico de aquí.
- [Conceptos de IA: Una exploración dentro de la IA](https://4geeks.com/es/interactive-exercise/conceptos-de-ia-una-exploracion-dentro-de-la-ia) — cómo funcionan los modelos por dentro.

## 🚀 ¿Cómo empezar?

El camino más rápido es GitHub Codespaces: no instalas nada y todo se ejecuta en la nube.

1. Abre [el repositorio](https://github.com/breatheco-de/prompt-engineering-exercise-course) y pulsa el botón **Fork** de la esquina superior derecha.

    ![Ubicación del botón Fork en la esquina superior derecha de la página del repositorio del curso de ingeniería de prompts en GitHub](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/how-to-fork.png)

2. Confirma la creación del fork. Puedes cambiarle el nombre a tu copia si quieres; los ejercicios funcionan igual.

    ![Ventana de GitHub para crear un fork, con los campos de propietario y nombre del repositorio antes de crear tu propia copia del curso](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/fork-modal.png)

3. Ya en tu repositorio, pulsa el botón verde **Code**.

    ![Botón verde Code de un repositorio de GitHub, que abre el menú de clonado y de Codespaces](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/code-button.png)

4. Cambia a la pestaña **Codespaces** y pulsa **Create codespace on main**. Espera a que se construya el contenedor y LearnPack abrirá solo el primer ejercicio.

    ![Pestaña Codespaces del menú Code de GitHub con el botón que crea un entorno de desarrollo en la nube para el curso](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/create-codespace.png)

5. En el segundo paso te pedirá una API Key de Groq. Créala en la [sección API Keys de la consola de Groq](https://console.groq.com/keys) y pégala cuando la terminal te lo pida.

    ![Página API Keys de la consola de Groq con el botón Create API Key para generar la clave secreta que necesita el curso](https://raw.githubusercontent.com/breatheco-de/prompt-engineering-exercise-course/main/.learn/assets/groq-keys.png)

> 💡 Atajo: [abre el curso directamente en Codespaces](https://codespaces.new/breatheco-de/prompt-engineering-exercise-course), sin hacer fork primero.

## 💻 Instalación local

Si prefieres trabajar en tu ordenador, instala antes [Node.js](https://nodejs.org/), [Python](https://www.python.org/) y [VS Code](https://code.visualstudio.com/), y después:

1. Instala LearnPack de forma global:

    ```bash
    npm install -g @learnpack/learnpack
    ```

2. Instala la [extensión de LearnPack](https://marketplace.visualstudio.com/items?itemName=learn-pack.learnpack-vscode) desde el panel de extensiones de VS Code.

3. Clona el repositorio y entra en la carpeta:

    ```bash
    git clone https://github.com/breatheco-de/prompt-engineering-exercise-course.git
    cd prompt-engineering-exercise-course
    ```

4. Arranca el curso:

    ```bash
    learnpack start
    ```

LearnPack se encarga solo de instalar lo que le falte. Y si prefieres montarlo todo dentro de Docker, el repositorio incluye una [guía para crear tu propio Codespace local](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/howTo-Local-Codespace/README_LocalCodespace.es.md).

## 📚 Cómo están organizados los ejercicios

Todo el contenido vive en [la carpeta `exercises`](https://github.com/breatheco-de/prompt-engineering-exercise-course/tree/HEAD/exercises). Cada paso es un directorio propio, numerado para que LearnPack los ordene, y las lecturas se intercalan con los retos: a la lectura `01-what-is-prompting` le sigue el reto corregido `01.1-obtain-api-key`.

Dentro de cada carpeta te encuentras:

- `README.md` y `README.es.md` — las instrucciones en los dos idiomas.
- `prompt.txt` — el fichero que editas; contiene el prompt que se envía al modelo.
- `test.py` — solo en los pasos corregidos; es el que lanza la evaluación con IA.
- `solution.hide.txt` — una respuesta válida, disponible en un par de los retos más difíciles.

El código compartido está en `utils/prompt.py`, que crea el cliente de Groq, llama al modelo y escribe los informes de corrección. Los metadatos del curso (título, duración, dificultad) se declaran en [`learn.json`](https://github.com/breatheco-de/prompt-engineering-exercise-course/blob/HEAD/learn.json).

## 🤝 Colaboradores

¿Has visto una errata, un test que falla o una lección que se puede explicar mejor? Abre un [issue](https://github.com/breatheco-de/prompt-engineering-exercise-course/issues) o manda un pull request: las mejoras en los ejercicios y en las traducciones son especialmente bienvenidas. Gracias a [todas las personas que ya han contribuido](https://github.com/breatheco-de/prompt-engineering-exercise-course/graphs/contributors).
<!-- endhide -->
