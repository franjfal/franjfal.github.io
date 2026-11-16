---
title: "Calculus Cases: la persecución de Ciudad Delta"
lang: es
page_id: matexp-limits-city-delta-pursuit
date: '2026-07-13 12:00:00 +0200'
categories:
  - experimento
  - análisis
  - cálculo
  - límites
taxonomy: experimento límites continuidad análisis cálculo Calculus-Cases
permalink: "/MatExp/analisis/calculo/limites/persecucion-ciudad-delta/"
header:
  image: "/assets/MatExp/analisis/calculo/limites-ciudad-delta/header-brand.jpg"
excerpt: "Una persecución reconstruida con las fotografías de las cámaras de tráfico: primero la evidencia, después el modelo y, solo entonces, los límites y la continuidad."
feature: "/assets/MatExp/analisis/calculo/limites-ciudad-delta/feature.jpg"
sidebar:
  nav:
    - calculus-casebook
---
<link rel="stylesheet" href="{{ site.baseurl }}/assets/MatExp/calculus-cases/calculus-cases.css?v=20261016d">

Un turismo burdeos se salta el control de salida del puerto de **Ciudad Delta** y atraviesa la ciudad hasta perderse por la autovía del norte. La patrulla no consigue seguirlo: de su recorrido solo queda el registro de las cámaras de tráfico con lectura de matrículas. El inspector jefe, papel que asume el docente, quiere saber por dónde pasó el coche y qué puede afirmarse con seguridad en cada tramo. Tres equipos reciben extractos casi idénticos de ese registro. Por la ciudad circula otro coche del mismo modelo, de un rojo parecido y con una matrícula parecida, y una lectura apresurada puede llevar a la conclusión equivocada.

La actividad tiene dos fases que no se mezclan:

1. **Evidencia, en casa.** Cada fotografía es un dato puntual: una cámara, una hora y una matrícula. El consultor que llevaba el caso dejó su hoja de investigación a medias, con diez pruebas pasadas a limpio como ejemplo; los equipos la retoman, comprueban todas las matrículas, descartan los errores de identificación y proponen *candidatos* para lo que ocurre cerca de cada punto delicado. Solo una foto del coche buscado da su posición en ese instante, y un número finito de fotografías no demuestra ningún límite.
2. **Coordinación y modelo, en clase.** Los equipos comparan sus informes prueba a prueba y después se abre un sobre con un modelo explícito de la trayectoria, dos funciones del tiempo, acompañado de las notas manuscritas del consultor que explican cómo lo dedujo de las fotografías; los dos primeros tramos de cada función son los que el alumnado habrá propuesto en casa. Sobre esas funciones sí se calculan valores, límites laterales y límites, y se clasifican la continuidad, la discontinuidad evitable, el salto, la oscilación y el límite infinito. Antes de la fórmula, la sola hipótesis de continuidad permite usar el teorema del valor intermedio en el túnel.

El plano lleva una cuadrícula de columnas, de oeste a este, y de cotas, de sur a norte. La posición del coche en el instante \(t\) se da con dos números: su columna \(e(t)\) (de *este*) y su cota \(n(t)\) (de *norte*). Cada fotografía válida da los dos a la vez: la hora fija \(t\) y la cámara, la columna y la cota. Sobre el plano, el punto \((e(t),n(t))\) dibuja la calle por la que pasa el coche; para estudiar límites y continuidad, cada coordenada se mira por separado, frente al tiempo. Así aparece sin nombrarla una representación paramétrica: la columna avanza sin saltos, a distinta velocidad en cada tramo, y todos los fenómenos del caso están en la cota.

La actividad sigue el formato de todos los Calculus Cases: se lanza al final de una clase (15–20 minutos, con la presentación proyectada y el reparto de un paquete por equipo), la parte mecánica la hace cada equipo en casa y la clase siguiente se dedica a la reunión de coordinación, el modelo y la exposición de cada equipo.

$$
e(t)=\begin{cases}
1.5t & \text{si } 0\le t\le 2,\\
0.5t+2 & \text{si } 2<t\le 8,\\
1.5t-6 & \text{si } 8<t<12,
\end{cases}
\qquad
n(t)=\begin{cases}
t^{2} & \text{si } 0\le t\le 2,\\
t+2 & \text{si } 2<t<8,\\
11+\sin\!\left(\dfrac{\pi}{10-t}\right) & \text{si } 8\le t<10,\\
10+\dfrac{4}{12-t} & \text{si } 10\le t<12.
\end{cases}
$$

<div class="cc-gallery" aria-label="Algunas fotografías de las cámaras">
  <figure><img data-delta-camera="LO-2" src="{{ site.baseurl }}/assets/MatExp/analisis/calculo/limites-ciudad-delta/photos/lo-2.jpg" alt="Cámara en la isleta de la Glorieta de la Lonja"><figcaption>Glorieta de la Lonja, cerca de \(t=2\).</figcaption></figure>
  <figure><img data-delta-camera="TU-S" src="{{ site.baseurl }}/assets/MatExp/analisis/calculo/limites-ciudad-delta/photos/tu-s.jpg" alt="Portal sur del Túnel del Río"><figcaption>Túnel del Río: sin cámaras entre \(t=3\) y \(t=5\).</figcaption></figure>
  <figure><img data-delta-camera="LB-5" src="{{ site.baseurl }}/assets/MatExp/analisis/calculo/limites-ciudad-delta/photos/lb-5.jpg" alt="Boca de un callejón de El Laberinto sobre la Ronda Norte"><figcaption>El Laberinto: cotas que alternan cerca de \(t=10\).</figcaption></figure>
</div>

## Generador de materiales

Elige la ciudad, la fecha, la hora de inicio y la matrícula del vehículo perseguido. El generador propone una segunda matrícula **confundible**, del mismo formato y con dos o tres caracteres cambiados, que puedes editar. Esa es la matrícula del otro coche: el mismo modelo, en un rojo cobrizo parecido al burdeos del coche buscado, pero distinto si se mira con atención. Las matrículas se colocan en perspectiva sobre cada fotografía, igual en la vista previa que en los PDF.

<section class="cc-case" data-case="delta-city" data-lang="es" aria-label="Generador del caso de Ciudad Delta">
  <section class="cc-workspace">
    <form id="delta-form" class="cc-panel" novalidate>
      <h2>Configura el caso</h2>
      <section class="cc-step" data-cc-step-title="Tu clase">
        <h3>1. Tu clase</h3>
        <p class="cc-step-help">¿Cuántos estudiantes tienes? La web forma equipos de cuatro o cinco y les asigna los dossieres A, B y C por turno; con más de tres equipos se repiten, sin decir a nadie quién comparte expediente. Todo se imprime una copia por equipo, que guarda un custodio; la guía de impresión dará las copias exactas y el total de páginas.</p>
        <label>Número de estudiantes
          <input id="delta-students" type="number" min="9" max="60" step="1" value="24">
        </label>
        <div id="delta-groups" aria-live="polite"></div>
      </section>
      <section class="cc-step" data-cc-step-title="Matrículas">
        <h3>2. Las matrículas</h3>
        <p class="cc-step-help">La matrícula del coche perseguido y la del coche confundible, del mismo modelo y en un rojo parecido. La web propone una confundible del mismo formato con dos o tres caracteres cambiados; puedes pedir otra o escribirla.</p>
        <fieldset>
          <legend>Matrículas</legend>
          <div class="cc-form-grid">
            <label>Vehículo perseguido
              <input id="delta-plate" class="cc-mono" type="text" value="4871 MCV" maxlength="12" autocomplete="off" spellcheck="false" required>
            </label>
            <label>Vehículo confundible
              <span class="cc-inline">
                <input id="delta-alt" class="cc-mono" type="text" value="" maxlength="12" autocomplete="off" spellcheck="false" required>
                <button id="delta-suggest" class="cc-secondary" type="button" title="Proponer otra matrícula confundible">Otra</button>
              </span>
            </label>
          </div>
          <p id="delta-check" class="cc-note" role="status" aria-live="polite"></p>
        </fieldset>
      </section>
      <section class="cc-step" data-cc-step-title="Personalizar (opcional)">
        <h3>3. Personalizar (opcional)</h3>
        <p class="cc-step-help">La ciudad, la fecha y la hora cambian los rótulos y las horas de todas las fotografías; el plano, los instantes y el modelo no cambian.</p>
        <div class="cc-form-grid">
        <label class="cc-full">Nombre de la ciudad
          <input id="delta-city" type="text" value="Ciudad Delta" maxlength="40" required>
        </label>
        <label>Fecha del caso
          <input id="delta-date" type="date" value="2026-10-02">
        </label>
        <label>Hora de inicio (t = 0)
          <input id="delta-start" type="time" value="18:00" step="60">
        </label>
        <label class="cc-full">Formato PDF
          <select id="delta-format">
            <option value="a4" selected>A4</option>
            <option value="letter">Carta / Letter</option>
          </select>
        </label>
        </div>
      </section>
      <section class="cc-step" data-cc-step-title="Generar">
        <h3>4. Generar</h3>
        <p class="cc-step-help">La web compone las fotografías y los documentos. Empieza por la guía de impresión y reparto. La presentación del lanzamiento se proyecta desde aquí.</p>
        <div class="cc-actions">
          <button id="delta-generate" type="submit">Generar documentos</button>
          <button id="delta-project" class="cc-secondary" type="button">Proyectar la presentación</button>
          <button id="delta-clear" class="cc-secondary" type="button">Limpiar descargas</button>
        </div>
        <div id="delta-status" class="cc-status" role="status" aria-live="polite"></div>
      </section>
    </form>

    <aside class="cc-panel" aria-labelledby="delta-summary-title">
      <h2 id="delta-summary-title">Resumen del expediente</h2>
      <ul id="delta-summary" class="cc-summary"></ul>
      <div id="delta-preview" class="cc-preview" aria-live="polite">Cargando la vista previa…</div>
    </aside>
  </section>

  <section id="delta-documents" class="cc-panel cc-documents cc-hidden" aria-labelledby="delta-documents-title">
    <h2 id="delta-documents-title">Documentos de la actividad</h2>
    <p class="cc-download-note">Empieza por la <strong>guía de impresión y reparto</strong>: dice qué imprimir, cómo, cuántas copias y cuándo se entrega cada documento, y cuántas páginas suma. Se imprime por equipos: una copia de cada documento por equipo (unas cinco páginas por estudiante) y una sola de reserva. El paquete docente contiene la comparación de equipos y no debe circular. En cada pestaña, la fila roja descarga un ZIP con todo su contenido; los iconos permiten ver o descargar cada archivo.</p>
    <div class="cc-tabs" role="tablist" aria-label="Tipos de documentos">
      <button class="cc-tab-button" type="button" role="tab" aria-selected="true" aria-controls="delta-panel-bundles" data-cc-tab-target="delta-panel-bundles">Paquetes por rol</button>
      <button class="cc-tab-button" type="button" role="tab" aria-selected="false" aria-controls="delta-panel-separate" data-cc-tab-target="delta-panel-separate">Documentos separados</button>
      <a id="delta-printguide" class="cc-tab-button cc-complete cc-hidden" href="#" download>Guía de impresión y reparto</a>
      <a id="delta-complete" class="cc-tab-button cc-complete cc-hidden" href="#" download>PDF completo</a>
    </div>
    <div id="delta-panel-bundles" class="cc-tab-panel" role="tabpanel"><div id="delta-bundles" class="cc-file-list"></div></div>
    <div id="delta-panel-separate" class="cc-tab-panel" role="tabpanel" hidden><div id="delta-doclist" class="cc-file-list"></div></div>
  </section>
  <noscript><p class="cc-noscript">Este generador necesita JavaScript para componer las fotografías y crear los PDF.</p></noscript>
</section>

## Qué se estudia en cada punto

| Lugar del plano | Evidencia (fase 1) | Con el modelo (fase 2) |
|---|---|---|
| Glorieta de la Lonja, \(t=2\) | Fotos a ambos lados y en el instante exacto | Las dos coordenadas son continuas: \(e(2)=3\), \(n(2)=4\) |
| Túnel del Río, \(3<t<5\) | Solo los dos portales | Con la hipótesis de continuidad, el TVI asegura un instante bajo el río (cota 6) |
| Avenida Diagonal, \(t=6\) | Según el equipo: el coche buscado, el confundible o una detección sin imagen | \(e\) y \(n\) son continuas; el registro automático \(g\) de la cota tiene una discontinuidad evitable |
| Cuesta del Enlace, \(t=8\) | Cotas hacia 10 por la izquierda y hacia 12 por la derecha; la columna no cambia | Salto finito de \(n\); \(e\) continua |
| El Laberinto, \(t\to10^-\) | Cotas que alternan entre 10 y 12 | No existe el límite de \(n\) por la izquierda (oscilación); \(e\) tiende a 9 |
| Autovía del Norte, \(t\to12^-\) | Cotas 14, 18, 30, 50…; columnas cada vez más cerca de 12 | \(n\) tiene límite infinito (asíntota \(t=12\)); \(e\) tiende a 12, el ferrocarril |

Una fotografía de la matrícula confundible **no** es una posición del coche buscado: se clasifica como error de identificación y, en ese instante, la posición del coche buscado queda desconocida para ese equipo. Tampoco una detección sin imagen significa que el coche no tuviera posición: estaba en algún sitio, pero nadie puede comprobar la matrícula.

El plano está estilizado: la columna avanza a un ritmo verosímil, pero la cota exigiría, a escala real, recorridos imposibles cerca de \(t=8\), \(t=10\) y \(t=12\). Por eso no lleva escala en metros y la actividad no pide calcular distancias ni velocidades. El salto, la oscilación y el límite infinito son idealizaciones del modelo, no hechos que una cámara pueda registrar; la guía docente explica cómo tratarlo si la clase lo advierte.

<p class="cc-disclaimer">La ciudad, las matrículas, los vehículos y el registro son ficticios y exclusivamente educativos. Las fotografías se han generado con inteligencia artificial y no representan lugares ni personas reales.</p>

<script src="https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js"></script>
<script src="{{ site.baseurl }}/assets/MatExp/analisis/calculo/limites-ciudad-delta/delta-city-core.js?v=20261014a"></script>
<script src="{{ site.baseurl }}/assets/MatExp/calculus-cases/cc-wizard.js?v=20261016c"></script>
<script src="{{ site.baseurl }}/assets/MatExp/calculus-cases/cc-projector.js?v=20261016c"></script>
<script src="{{ site.baseurl }}/assets/MatExp/analisis/calculo/limites-ciudad-delta/delta-city-generator.js?v=20261117"></script>
