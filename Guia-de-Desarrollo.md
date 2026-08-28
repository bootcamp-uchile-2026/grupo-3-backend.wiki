# ⚙️ Guía de Instalación y Ejecución

Esta guía detalla los pasos para clonar, configurar, ejecutar y probar la API de **Petlove Backend** en tu entorno local.

---

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente en tu máquina:

*   **[Node.js](https://nodejs.org/)** (Versión LTS recomendada: `v18` o superior, compatible con NestJS 11).
*   **[Git](https://git-scm.com/)** para el control de versiones.
*   Un gestor de paquetes de Node como **npm** (instalado por defecto con Node.js).

Puedes verificar tus versiones ejecutando:
```bash
node -v
npm -v
```

## Pasos para la Instalación
Clonar el repositorio: Abre una terminal y clona el proyecto desde el repositorio oficial:

Acceder a la carpeta del proyecto:
```bash
git clone https://github.com/bootcamp-uchile-2026/grupo-3-backend.git
```
Acceder a la carpeta del proyecto:
```bash
cd grupo-3-backend
```
Instalar dependencias: Descarga e instala todos los paquetes necesarios definidos en el package.json:

```bash
npm install
```

## 🚀 Ejecución del Servidor
El proyecto está configurado con múltiples scripts de npm para facilitar las distintas fases de desarrollo:

1. Entorno de Desarrollo (Recomendado)
Levanta el servidor local con detección de cambios automática (Watch Mode). Cada vez que guardes un archivo, el servidor se reiniciará automáticamente:

```bash
npm run start:dev
```
El servidor estará disponible por defecto en: http://localhost:3000