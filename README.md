# Sistema FUT - Alfonso Ugarte

Aplicacion web desarrollada para gestionar de manera organizada las solicitudes de Formularios Unicos de Tramite (FUT) de la Institucion Educativa N.° 20191 "Alfonso Ugarte", ubicada en San Vicente.

Permite registrar solicitantes, gestionar tramites, consultar solicitudes y realizar el seguimiento de su estado.

## Tecnologias

- Angular 20
- TypeScript
- HTML5
- CSS3
- Node.js
- npm
- Angular CLI

## Arquitectura

El frontend utiliza una arquitectura basada en funcionalidades (`Feature-Based`):

```text
src/
└── app/
    ├── core/
    ├── shared/
    ├── features/
    │   ├── auth/
    │   ├── fut/
    │   ├── home/
    │   ├── reports/
    │   ├── tracking/
    │   └── users/
    ├── app.component.ts
    ├── app.config.ts
    └── app.routes.ts
```

## Requisitos previos

- Node.js
- npm
- Angular CLI 20
- Visual Studio Code

## Instalacion

Clonar el repositorio:

```bash
git clone https://github.com/JimenaAburtoDev/frontend_ultimo.git
cd frontend_ultimo
```

Instalar las dependencias:

```bash
npm install
```

## Ejecucion

Iniciar el servidor de desarrollo:

```bash
npm start
```

Abrir la aplicacion en:

```text
http://localhost:4200
```

## Compilacion

Generar la version de produccion:

```bash
npm run build
```

Los archivos generados se guardan en `dist/`.

## Pruebas

Ejecutar las pruebas unitarias:

```bash
npm test
```

## Autoria

Proyecto academico desarrollado para la Institucion Educativa N.° 20191 "Alfonso Ugarte".
