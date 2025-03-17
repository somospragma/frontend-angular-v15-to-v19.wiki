Bienvenido/a a este arquetipo de Angular. Si eres nuevo en Angular, esta guía te ayudará a entender cómo configurar el proyecto desde cero, ejecutar comandos básicos y comprender su arquitectura.

## 📥 1. Clonando el Repositorio
Antes de empezar, necesitas obtener el código fuente del proyecto.

### ¿Por qué clonar el repositorio?
Esto te permite obtener una copia del proyecto en tu computadora, con todas sus dependencias y configuraciones.

Si deseas clonar una rama específica sin mantener el historial de commits (para ahorrar espacio y mejorar la velocidad), ejecuta:

```bash
git clone --depth=1 --branch <nombre-rama> <URL_DEL_REPO>
```
📌 Explicación de los parámetros:

- **--depth=1**: Solo clona el historial más reciente (sin commits antiguos).
- **--branch <nombre-rama>**: Especifica la rama que deseas clonar.
- **<URL_DEL_REPO>**: Dirección del repositorio donde se encuentra el código.

🔹 Ejemplo: Si quieres clonar la rama main (v17-standalone):

```bash
git clone --depth=1 --branch main https://gitlab.com/usuario/repositorio.git
```

🔹 Ejemplo: Si quieres clonar la rama especifica por ejemplo v19-standalone:

```bash
git clone --depth=1 --branch v19-standalone https://gitlab.com/usuario/repositorio.git
```

### ⚠️ Importante: 
Cambiar el origen del repositorio antes de subir cambios
Cuando clonas un repositorio, este conserva la referencia al repositorio original como origin, lo que significa que cualquier cambio que hagas se intentará subir allí. Si deseas trabajar en tu propia copia del código y subir los cambios a tu propio repositorio, debes cambiar el origen o reiniciar Git en el proyecto.

✅ Opción 1: Cambiar el origen del repositorio
Si ya tienes un repositorio en GitLab/GitHub donde quieres subir los cambios, puedes cambiar el origen con:

```bash
git remote set-url origin https://gitlab.com/tu-usuario/tu-repositorio.git
```
> https://gitlab.com/tu-usuario/tu-repositorio.git  es la url de tu repositorio. 

Puedes verificar que el cambio se realizó correctamente con:
```bash
git remote -v
```

✅ Opción 2: Eliminar el repositorio Git y reinicializar
Si deseas empezar desde cero sin ninguna referencia al repositorio original, puedes eliminar el directorio .git y volver a inicializar Git:

```bash
rm -rf .git
git init
git remote add origin https://gitlab.com/tu-usuario/tu-repositorio.git
git add .
git commit -m "Primer commit en mi propio repositorio"
git push -u origin main
```

Con estos pasos, te aseguras de que todos los cambios que hagas serán subidos a tu propio repositorio en lugar del repositorio original.

## 🚀 2. Instalando Dependencias

### ¿Por qué instalar dependencias?
Cuando clonas un proyecto, el código base está disponible, pero las herramientas necesarias para ejecutarlo (como librerías y frameworks) no se incluyen. Debes instalarlas con:

```bash
npm install
```
📌 ¿Qué hace este comando?

Descarga e instala todas las dependencias especificadas en package.json.
Crea una carpeta llamada node_modules donde se guardan estas librerías.

Si este paso falla, asegúrate de que tienes Node.js y npm instalados correctamente, para controlar las versione especificas de node te recomendamos hacer uso de nvm. Puedes verificarlo con:

```bash
node -v  # Verifica la versión de Node.js
npm -v   # Verifica la versión de npm
```


## 💻 3. Ejecutando el Servidor de Desarrollo

### ¿Por qué necesitamos un servidor de desarrollo?
Angular es un framework de frontend que se ejecuta en el navegador. Para probarlo en vivo mientras desarrollamos, usamos un servidor local.

Ejecuta el siguiente comando:

```bash
ng serve
```

O bien:

```bash
npm run start
```

📌 ¿Qué hace este comando?

- Inicia un servidor de desarrollo en http://localhost:4200/.
- Recarga automáticamente la aplicación cuando modificas un archivo.
- Permite probar componentes en tiempo real.

## 📂 4. Arquitectura del Código

### ¿Cómo está organizado el proyecto?
Angular usa un patrón basado en componentes standalones.

Para generar nuevos elementos en el proyecto, usa Angular CLI. Por ejemplo, para crear un nuevo componente:

```bash
ng generate component nombre-componente --standalone
```

📌 Otros comandos útiles:

ng generate directive|pipe|service|class|guard|interface|enum|module → Para generar otros tipos de elementos.

💡 Consejo: Usa la extensión Angular Schematics en VS Code para facilitar la creación de componentes.

## 🏗 5. Compilando el Proyecto (Build)

### ¿Por qué compilar el proyecto?
Para distribuir la aplicación en producción, debes convertir el código TypeScript en archivos JavaScript optimizados.

Ejecuta:

```bash
npm run build
```

📌 ¿Qué hace este comando?

Genera los archivos optimizados en la carpeta **dist/.**
Reduce el tamaño de los archivos para mejorar el rendimiento en producción.

## 🧪 6. Ejecutando Pruebas Unitarias

### ¿Por qué hacer pruebas?
Las pruebas unitarias aseguran que cada parte del código funcione correctamente, evitando errores en producción.

Ejecuta las pruebas con:
```bash
npm run test
```
Para mantener las pruebas activas mientras desarrollas:

```bash
npm run test:watch
```

Para ver la cobertura del código probado:

```bash
npm run test:coverage
```

📌 Nota: Se recomienda que cada componente tenga una cobertura de pruebas mínima del 70%.

## 🎨 7. Formateo y Calidad del Código (ESLint & Prettier)

### ¿Por qué usar herramientas de linting?
Mantienen el código limpio y estandarizado, evitando errores de sintaxis o malas prácticas.

Ejecuta:

```bash
npm run lint
```

Para corregir automáticamente errores de formato:

```bash
npm run lint:fix
```

📌 Extensiones recomendadas para VS Code:

- ESLint → dbaeumer.vscode-eslint
- Prettier → esbenp.prettier-vscode

## 🏹 8. Uso de Git y Convenciones de Commits

### ¿Por qué seguir convenciones en Git?
Facilita la colaboración en equipo.
Mantiene un historial claro de cambios.

📌 Estrategia de ramas:
Antes de crear una nueva funcionalidad, revisa la estrategia de Branching del proyecto.

📌 Commits siguiendo Conventional Commits:
Para asegurar una estructura uniforme, usa:

```bash
git commit -m "feat: descripción del cambio"
```

Ejemplo:

```bash
git commit -m "fix(auth): corregido error en autenticación"
```

📌 Más info: [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

## 🔧 9. Uso de Husky (Pre-commits)

### ¿Por qué usar Husky?
Husky ejecuta validaciones antes de hacer un commit para evitar errores en el código.

Ejecuta automáticamente:

- npm run lint:fix → Corrige errores de formato.
- npm run test → Asegura que las pruebas pasen antes de subir cambios.

⚠ Si hay errores, el commit no se realizará hasta que los corrijas. 🚀

## 📖 10. Documentación con Compodoc

### ¿Por qué documentar el código?
Ayuda a otros desarrolladores (¡y a ti mismo en el futuro!) a entender mejor el proyecto.

Genera la documentación con:

```bash
npm run compodoc:build-and-serve
```

📌 Más información: [Compodoc en Workplace](https://pragma.workplace.com/work/knowledge/3174035239567193)

## 📚 11. Recursos Adicionales

### Documentación Oficial de Angular:

[Angular CLI](https://angular.io/cli)

Guía Oficial de Angular
🔹 WIKI del arquetipo:

[Arquetipo Pragma WIKI](https://github.com/somospragma/frontend-angular-v15-to-v19/wiki)

## 🎁 Expresiones de Gratitud

Si esta guía te ha sido útil, considera compartirla con otros desarrolladores o contribuir con mejoras. 🚀