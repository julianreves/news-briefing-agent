# News Briefing Agent

Su propio podcast diario de noticias, en su idioma y sobre sus países, hecho por Claude mientras duermen.

English version: [README.md](README.md)

La forma más fácil de configurarlo es la guía animada en **https://briefing.revorio.es/es/**. Aquí abajo están los mismos cuatro pasos.

Necesitan un plan de paga de Claude (Pro, Max, Team o Enterprise) y una cuenta gratuita de [GitHub](https://github.com). No necesitan programar ni dejar una computadora encendida.

## 1. Hagan su propia copia

Abran [este enlace](https://github.com/julianreves/news-briefing-agent/generate), pónganle `my-news-briefing` a su copia, elijan **Private** y opriman **Create repository**.

## 2. Dejen entrar a Claude

1. [Den acceso a Claude](https://github.com/apps/claude/installations/new) a su copia. Elijan **Only select repositories**, seleccionen `my-news-briefing` e instalen.
2. Abran [claude.ai/code](https://claude.ai/code) y conecten GitHub si lo pide.
3. Abran el selector de entorno que está debajo de la caja de mensaje y elijan **New environment**. Pónganle `News`, abran **Network access**, elijan **Full** y opriman **Add environment**.

El acceso Full permite que la tarea lea cualquier sitio, que es lo que necesita para las noticias. No guarden contraseñas ni llaves en su copia.

## 3. Dejen que Claude lo configure

Abran una sesión en `my-news-briefing`, con el entorno `News`, y manden:

```
Configura mi resumen de noticias. Lee prompts/setup.md y guíame en español, una pregunta a la vez.
```

Claude pregunta por su idioma, sus países y la duración, y después graba una muestra corta. Cuando les guste, contesten **Está bien** para que Claude guarde su configuración.

## 4. Prográmenlo

1. Entren a [claude.ai/code/routines](https://claude.ai/code/routines) y opriman **New task**. Si les da a elegir, escojan **Set up manually**.
2. Pónganle `Daily briefing` y peguen esto como las instrucciones:

   ```
   Read prompts/daily-run.md and do today's run.
   ```

3. Elijan un horario diario al menos 30 minutos antes de la hora en que quieran escuchar, su copia y el entorno `News`.
4. Abran **Advanced settings** y quiten todos los conectores. La tarea no necesita su correo ni sus archivos.
5. Créenla y opriman **Run now** una vez.

Cada episodio aparece en **Releases**, en la página de su repositorio. Claude también puede adjuntar el MP3 en la ejecución.

## Cuando algo falla

| Problema | Qué hacer |
| --- | --- |
| Claude no puede entrar a su repositorio | Repitan la primera parte del paso 2 |
| Todos los sitios de noticias salen bloqueados | Revisen que la sesión y la tarea usen el entorno `News` con acceso Full |
| No hay MP3 en Releases | Abran la pestaña Actions de su repositorio y lean la última ejecución |
| La voz dice mal un nombre | Agréguenlo a `my-pronunciations.json` o pídanselo a Claude |
| Una fuente no trae nada | Pidan a Claude que revise `my-sources.md` y reemplace las que ya no sirven |
| La ejecución se corta | Quizá su plan se quedó sin uso. Pidan un episodio más corto |

Pueden preguntarle a Claude sobre cualquiera de estos problemas en una sesión en su copia.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
| --- | --- |
| `prompts/setup.md` | La entrevista de configuración |
| `prompts/daily-run.md` | Lo que pasa cada día |
| `prompts/1-select.md` a `4-fact-check.md` | Cómo se eligen, explican, escriben y revisan las noticias |
| `templates/` | Configuración en blanco y fuentes iniciales |
| `voice/` | La voz gratuita que graba el audio |
| `.github/workflows/publish.yml` | Guarda cada grabación en Releases |
| `CLAUDE.md` | Le dice a Claude cómo ayudarles |

## Límites que conviene saber

- La voz es gratuita y se nota que es sintética.
- El audio funciona en español, inglés, portugués, francés, italiano e hindi. En otros idiomas hay resumen escrito.
- La inteligencia artificial puede equivocarse aun después de revisar. Abran las fuentes antes de actuar.
- Su resumen debe ser un texto propio con enlaces. No republiquen artículos de otros.
- Las tareas programadas de Claude son nuevas, y sus límites y menús pueden cambiar.

## Crédito y licencia

Hecho por [Julián Revorio](https://www.linkedin.com/in/julianrevorio/) después de construir [El Briefing Diario](https://julianreves.github.io/briefing-diario/). La voz es [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) por medio de [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx). Licencia MIT.
