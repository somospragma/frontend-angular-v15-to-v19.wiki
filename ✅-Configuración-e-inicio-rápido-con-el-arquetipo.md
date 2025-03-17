
# 1. **Como descargar** 

- Puedes descargar el archivo ZIP del arquetipo desde [AQUI](https://github.com/somospragma/frontend-angular-v15-to-v19/archive/refs/heads/main.zip).
- Si necesitas una versión específica, revisa las etiquetas (tags) en el repositorio y descarga la correspondiente desde [AQUI](https://github.com/somospragma/frontend-angular-v15-to-v19/tags) 
- Para clonar el repositorio desde una rama específica según la versión requerida, sigue estos pasos:

```bash
git clone --depth=1 --branch <nombre-rama> <URL_DEL_REPO>
```
- Cambia el la url de origen (origin) del repositorio si es necesario o reinicia Git.

Importante: Evita realizar cambios en este repositorio, a menos que sea una contribución.

## Servidor de Desarrollo

Ejecute `ng serve` o `npm run start` para un servidor de desarrollo. Navegue hasta `http://localhost:4200/`. La aplicación se recargará automáticamente si cambia alguno de los archivos fuente. Admite componentes independientes.

```bash 
ng serve
``` 

```bash
npm start
``` 


## Aruitectura de Codigo.

Ejecute `ng generate component component-name --standalone` para generar un nuevo componente. También puede usar `ng generate directive|pipe|service|class|guard|interface|enum|module`. Tenga en cuenta el uso del principio LIFT para Angular, puede ver más información [aquí](https://pragma.workplace.com/work/knowledge/3162767777360606) o use la extensión Angular schematics para Visual Studio Code.


## Build

Ejecute `npm run build` para construir el proyecto. Los artefactos de compilación se almacenarán en el directorio `dist/`.

## Ejecutando Test Unitarios

Para ejecutar las pruebas unitarias a través de [JEST](https://jestjs.io/docs/getting-startedo). De forma predeterminada, AppComponent evalúa 3 pruebas unitarias. Cada componente debe contener pruebas unitarias y una covertura minima del 70%. 

Ejeucte los comandos según corresponda:

```bash 
npm run test
``` 
```bash 
npm run test:watch
``` 

```bash 
npm run test:coverage
``` 

# 2. **Control del Versiones**

<table>
  <thead>
    <tr>
      <th colspan="6" style="background-color: #0574c1; text-align: center">
        REGISTRO DE CAMBIOS ENTRE VERSIONES
      </th>
    </tr>
    <tr>
      <th><strong>Versión</strong></th>
      <th><strong>Descripción</strong></th>
      <th><strong>Tipo</strong></th>
      <th><strong>TAG</strong></th>
      <th><strong>RAMA</strong></th>
      <th><strong>Última actualización</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>5.0-alpha</td>
      <td>Angular v19 Alpha</td>
      <td>Arquetipo Standalone</td>
      <td>n/a</td>
      <td>v19-standalone-alpha</td>
      <td>Marzo - 2025</td>
    </tr>
    <tr>
      <td>5.0</td>
      <td>Angular v19 </td>
      <td>Arquetipo Standalone</td>
      <td>v19-standalone</td>
      <td>v19-standalone</td>
      <td>Marzo - 2025</td>
    </tr>
    <tr>
      <td>4.0</td>
      <td>Angular v18</td>
      <td>Arquetipo Standalone</td>
      <td>v18-standalone</td>
      <td>v18-standalone</td>
      <td>Marzo - 2025</td>
    </tr>
    <tr>
      <td>3.0</td>
      <td>Angular v17</td>
      <td>Arquetipo Standalone</td>
      <td>v17-standalone</td>
      <td>main | v17-standalone</td>
      <td>Marzo - 2025</td>
    </tr>
    <tr>
      <td>2.0</td>
      <td>Angular v16</td>
      <td>Arquetipo Standalone</td>
      <td>v16-standalone</td>
      <td>v16-standalone</td>
      <td>Marzo - 2025</td>
    </tr>
    <tr>
      <td>1.0</td>
      <td>Angular v15</td>
      <td>Arquetipo Standalone</td>
      <td>v15-standalone</td>
      <td>v15-standalone</td>
      <td>Marzo - 2025</td>
    </tr>    
  </tbody>
</table>

# 3. **Arquitectura**

 Tenga en cuenta la arquitectura utilizada en el arquetipo. Para más información, consulte [aquí](https://pragma.workplace.com/work/knowledge/3162767777360606) o utilice la extensión Angular Schematics para Visual Studio Code.

<table>
  <thead>
    <tr>
     <th colspan="2" style="background-color: #0574c1; text-align: center">
       ARQUITECTURA PARA ARQUETIPO ANGULAR
     </th>
    </tr>
   </thead>
  <tbody>
  <tr>
    <td>Core</td>
    <td>Carpeta que contiene gran parte de la lógica de la aplicación.</td>
  </tr>
  <tr>
    <td>Modules</td>
    <td>Carpeta que contiene Modules módulos lazy loading.</td>
  </tr>
  <tr>
    <td>Shared</td>
    <td>Contiene componentes, directivas, interfaces o cualquier archivo que sea usado en toda la aplicación.</td>
  </tr>
  <tr>
    <td>Configs</td>
    <td>Carpeta que contiene archivos de configuración de la aplicación.</td>
  </tr>
  <tr>
    <td>Assets</td>
    <td>Carpeta que contiene SCSS, imágenes, iconos, fuentes, etc.</td>
  </tr>
 </tbody>
</table>

# 4. **Caso de uso**

Puede explorar un [SHOWCASE](https://github.com/somospragma/frontend-angular-v15-to-v19) desde la rama **_`showcase`_**, Este caso de uso simula un CRUD de personas y aplica la arquitectura recomendada junto con Atomic Design.

# 5. **Talent Pool** 🎁

"El talento no solo hay que encontrarlo, hay que guiarlo en la dirección correcta." Talent Pool

## Autor 🤖

PRAGMA 💜

<br />
<br />