<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Guía de Instalación y Ejecución</h1>
<p>Esta guía detalla los pasos para clonar, configurar, ejecutar y probar la API de <strong>Petlove Backend</strong> en tu entorno local.</p>
<hr>
<h2>📋 Requisitos Previos</h2>
<p>Antes de comenzar, asegúrate de tener instalado lo siguiente en tu máquina:</p>
<ul>
<li><strong><a href="https://nodejs.org/" rel="noopener noreferrer" target="_blank">Node.js<span aria-hidden="true" data-assistant-external-link-icon=""><svg data-rtl-flip="" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></strong> — Versión LTS recomendada: <code>v18</code> o superior, compatible con NestJS 11.</li>
<li><strong><a href="https://git-scm.com/" rel="noopener noreferrer" target="_blank">Git<span aria-hidden="true" data-assistant-external-link-icon=""><svg data-rtl-flip="" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></strong> — Para el control de versiones.</li>
<li><strong>npm</strong> — Gestor de paquetes de Node.js, instalado por defecto junto con Node.js.</li>
</ul>
<p>Puedes verificar que las herramientas estén instaladas correctamente ejecutando:</p>
<pre><code class="language-bash">node -v
npm -v
git --version
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<hr>
<h2>📥 Instalación</h2>
<h3>1. Clonar el repositorio</h3>
<p>Abre una terminal y clona el proyecto desde el repositorio oficial:</p>
<pre><code class="language-bash">git clone https://github.com/bootcamp-uchile-2026/grupo-3-backend.git
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>2. Acceder a la carpeta del proyecto</h3>
<pre><code class="language-bash">cd grupo-3-backend
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>3. Instalar las dependencias</h3>
<p>Descarga e instala todos los paquetes necesarios definidos en el <code>package.json</code>:</p>
<pre><code class="language-bash">npm install
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<hr>
<h2>🚀 Ejecución del Servidor</h2>
<p>El proyecto está configurado con múltiples scripts de npm para facilitar las distintas fases de desarrollo.</p>
<h3>1. Entorno de Desarrollo</h3>
<p>Es el modo recomendado durante el desarrollo. Levanta el servidor local con detección automática de cambios (<em>Watch Mode</em>).</p>
<p>Cada vez que guardes un archivo, el servidor se reiniciará automáticamente:</p>
<pre><code class="language-bash">npm run start:dev
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<p>Por defecto, el servidor estará disponible en:</p>
<pre><code class="language-text">http://localhost:3000
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>2. Modo Debug / Depuración</h3>
<p>Este modo es útil para inspeccionar el flujo de ejecución de la API utilizando herramientas como Chrome DevTools o las herramientas de depuración de tu IDE, por ejemplo, VS Code.</p>
<pre><code class="language-bash">npm run start:debug
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>3. Entorno de Producción</h3>
<p>Para ejecutar la aplicación en producción, primero debes compilar el código TypeScript a JavaScript y luego ejecutar los archivos generados.</p>
<p><strong>Compilar la aplicación:</strong></p>
<pre><code class="language-bash">npm run build
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<p>Este comando genera la carpeta <code>/dist</code>.</p>
<p><strong>Iniciar la aplicación compilada:</strong></p>
<pre><code class="language-bash">npm run start:prod
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<hr>
<h2>🧪 Ejecución de Pruebas</h2>
<p>El proyecto utiliza <strong>Jest</strong> para la realización de pruebas de software.</p>
<h3>Pruebas unitarias</h3>
<p>Ejecuta todas las pruebas unitarias:</p>
<pre><code class="language-bash">npm run test
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>Pruebas unitarias en modo Watch</h3>
<p>Ejecuta las pruebas automáticamente cada vez que detecta cambios:</p>
<pre><code class="language-bash">npm run test:watch
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>Pruebas End-to-End</h3>
<p>Ejecuta las pruebas de integración End-to-End:</p>
<pre><code class="language-bash">npm run test:e2e
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>Reporte de cobertura</h3>
<p>Genera un reporte de cobertura del código:</p>
<pre><code class="language-bash">npm run test:cov
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<p>El reporte se generará en la carpeta:</p>
<pre><code class="language-text">/coverage
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<p>Para visualizarlo gráficamente, abre el siguiente archivo en tu navegador:</p>
<pre><code class="language-text">/coverage/lcov-report/index.html
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<hr>
<h2>🎨 Calidad de Código y Estilos</h2>
<p>Para mantener un estilo de código uniforme en todo el equipo, el proyecto utiliza <strong>ESLint</strong> y <strong>Prettier</strong>.</p>
<p>Se recomienda ejecutar estos comandos antes de realizar un <code>commit</code> o <code>push</code> de tus cambios.</p>
<h3>ESLint</h3>
<p>Busca errores de sintaxis y problemas relacionados con las buenas prácticas de código. Además, corrige automáticamente los problemas que puedan ser solucionados:</p>
<pre><code class="language-bash">npm run lint
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<h3>Prettier</h3>
<p>Formatea automáticamente los archivos de código fuente según las reglas de estilo configuradas en el proyecto:</p>
<pre><code class="language-bash">npm run format
</code><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar código" data-code-copy-state="idle" data-oai-tooltip=""><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></pre>
<hr>
<h2>📌 Resumen de Comandos</h2>
<div data-assistant-markdown-table="" data-assistant-table="" class="_wdUoQG_tableFrame"><div data-assistant-markdown-table-scroller="" class="_wdUoQG_tableScroller">
Comando | Descripción
-- | --
npm install | Instala las dependencias del proyecto
npm run start:dev | Inicia el servidor en modo desarrollo
npm run start:debug | Inicia el servidor en modo debug
npm run build | Compila la aplicación
npm run start:prod | Inicia la aplicación compilada
npm run test | Ejecuta las pruebas unitarias
npm run test:watch | Ejecuta las pruebas en modo Watch
npm run test:e2e | Ejecuta las pruebas End-to-End
npm run test:cov | Genera el reporte de cobertura
npm run lint | Analiza y corrige problemas de ESLint
npm run format | Formatea el código con Prettier


</div><button class="wm-button wm-button--small wm-button--ghost wm-button--radius-full _wdUoQG_codeBlockCopyButton _wdUoQG_tableCopyButton" data-icon-only="" data-radius="full" data-size="small" data-variant="ghost" data-w-component="button" type="button" aria-label="Copiar tabla" data-oai-tooltip="" data-table-copy-state="idle"><span class="_wdUoQG_codeBlockCopyIcon"><svg aria-hidden="true" fill="none" height="16" viewBox="0 0 16 16" width="16" class="_wdUoQG_messageActionIcon"><use href="#lightweight-conversation-copy-compact"></use></svg></span></button></div></body></html><!--EndFragment-->
</body>
</html>⚙️ Guía de Instalación y Ejecución

Esta guía detalla los pasos para clonar, configurar, ejecutar y probar la API de Petlove Backend en tu entorno local.

📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente en tu máquina:

[Node.js](https://nodejs.org/)
 — Versión LTS recomendada: v18 o superior, compatible con NestJS 11.
[Git](https://git-scm.com/)
 — Para el control de versiones.
npm — Gestor de paquetes de Node.js, instalado por defecto junto con Node.js.

Puedes verificar que las herramientas estén instaladas correctamente ejecutando:

node -v
npm -v
git --version

📥 Instalación
1. Clonar el repositorio

Abre una terminal y clona el proyecto desde el repositorio oficial:

git clone https://github.com/bootcamp-uchile-2026/grupo-3-backend.git

2. Acceder a la carpeta del proyecto
cd grupo-3-backend

3. Instalar las dependencias

Descarga e instala todos los paquetes necesarios definidos en el package.json:

npm install

🚀 Ejecución del Servidor

El proyecto está configurado con múltiples scripts de npm para facilitar las distintas fases de desarrollo.

1. Entorno de Desarrollo

Es el modo recomendado durante el desarrollo. Levanta el servidor local con detección automática de cambios (Watch Mode).

Cada vez que guardes un archivo, el servidor se reiniciará automáticamente:

npm run start:dev


Por defecto, el servidor estará disponible en:

http://localhost:3000

2. Modo Debug / Depuración

Este modo es útil para inspeccionar el flujo de ejecución de la API utilizando herramientas como Chrome DevTools o las herramientas de depuración de tu IDE, por ejemplo, VS Code.

npm run start:debug

3. Entorno de Producción

Para ejecutar la aplicación en producción, primero debes compilar el código TypeScript a JavaScript y luego ejecutar los archivos generados.

Compilar la aplicación:

npm run build


Este comando genera la carpeta /dist.

Iniciar la aplicación compilada:

npm run start:prod

🧪 Ejecución de Pruebas

El proyecto utiliza Jest para la realización de pruebas de software.

Pruebas unitarias

Ejecuta todas las pruebas unitarias:

npm run test

Pruebas unitarias en modo Watch

Ejecuta las pruebas automáticamente cada vez que detecta cambios:

npm run test:watch

Pruebas End-to-End

Ejecuta las pruebas de integración End-to-End:

npm run test:e2e

Reporte de cobertura

Genera un reporte de cobertura del código:

npm run test:cov


El reporte se generará en la carpeta:

/coverage


Para visualizarlo gráficamente, abre el siguiente archivo en tu navegador:

/coverage/lcov-report/index.html

🎨 Calidad de Código y Estilos

Para mantener un estilo de código uniforme en todo el equipo, el proyecto utiliza ESLint y Prettier.

Se recomienda ejecutar estos comandos antes de realizar un commit o push de tus cambios.

ESLint

Busca errores de sintaxis y problemas relacionados con las buenas prácticas de código. Además, corrige automáticamente los problemas que puedan ser solucionados:

npm run lint

Prettier

Formatea automáticamente los archivos de código fuente según las reglas de estilo configuradas en el proyecto:

npm run format

📌 Resumen de Comandos
Comando	Descripción
npm install	Instala las dependencias del proyecto
npm run start:dev	Inicia el servidor en modo desarrollo
npm run start:debug	Inicia el servidor en modo debug
npm run build	Compila la aplicación
npm run start:prod	Inicia la aplicación compilada
npm run test	Ejecuta las pruebas unitarias
npm run test:watch	Ejecuta las pruebas en modo Watch
npm run test:e2e	Ejecuta las pruebas End-to-End
npm run test:cov	Genera el reporte de cobertura
npm run lint	Analiza y corrige problemas de ESLint
npm run format	Formatea el código con Prettier
