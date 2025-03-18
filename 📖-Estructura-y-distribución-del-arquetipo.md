
### 📅 Última edición – **Marzo 2025**

El arquetipo sigue las mejores prácticas para proyectos Angular modernos, asegurando mantenibilidad, escalabilidad y buenas prácticas de desarrollo.

## 🏛 Arquitectura y Principios

- ✅ Atomic Design – Organización de componentes en átomos, moléculas, organismos.

Los componentes se organizan en una estructura basada en el diseño atómico:

```bash
📂 src/app/components/
  ├── atoms/
  │   ├── button/
  │   │   ├── button.component.ts
  │   │   ├── button.component.html
  │   │   ├── button.component.scss
  ├── molecules/
  │   ├── card/
  │   │   ├── card.component.ts
  ├── organisms/
  │   ├── navbar/

``` 

- ✅ NgRx – Manejo avanzado del estado con Redux en Angular.
- ✅ SOLID y LIFT – Principios de diseño de software para código limpio y modular.

## 🎨 Estilos y Diseño
- ✅ BEM – Metodología para escribir CSS modular y escalable.

Usa la metodología BEM para organizar los estilos CSS:

```scss
.card {
  &__header {
    font-size: 1.5rem;
    font-weight: bold;
  }
  
  &__content {
    padding: 10px;
    background: #f9f9f9;
  }
  
  &--highlight {
    border: 2px solid red;
  }
}
```
```html
<div class="card card--highlight">
  <div class="card__header">Título</div>
  <div class="card__content">Contenido de la tarjeta</div>
</div>
```

- ✅ SASS – Preprocesador CSS con variables, mixins y más.

## 🔧 Buenas Prácticas y Calidad
- ✅ Pruebas Unitarias con Jest – Orientadas a la lógica de negocio más que a la implementación.
- ✅ Linting y Formateo – EsLint configurado con reglas estrictas.
- ✅ Git Flow y Husky – Gestión de ramas y pre-commits automáticos.

## 🚀 Optimización y Performance
- ✅ Lazy Loading – Carga diferida de módulos para mejorar el rendimiento.

Carga diferida de módulos para mejorar la velocidad de la aplicación:

```ts
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'dashboard', loadChildren: () => import('./dashboard/dashboard.module').then(m => m.DashboardModule) }
];

```
- ✅ Interceptors y Guards – Seguridad y manejo avanzado de peticiones HTTP.

## 🌍 Internacionalización y Accesibilidad
- ✅ Ngx-translate – Soporte para múltiples idiomas.
- ✅ SEO Optimización – Mejores prácticas para indexación en buscadores.

## 📜 Documentación
- ✅ Compodoc – Generación automática de documentación interactiva. Ver más [Aquí](https://pragma.workplace.com/work/knowledge/3174035239567193)



# 📌 Diagrama de arquitectura para visualizar la estructura del arquetipo

![image](https://github.com/user-attachments/assets/ad1e7ea4-a814-4892-8940-cf7c1cf29a03)