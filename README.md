# 🎮 Pokemon Vue App - Buscador Interactivo

Una aplicación Vue.js completa que consume la PokeAPI para buscar y mostrar información detallada de Pokémon con una interfaz moderna y totalmente interactiva.

## ✨ Características

- **🔍 Buscador Inteligente**: Busca Pokémon por nombre con validación de formularios
- **📱 Diseño Responsivo**: Interfaz adaptativa con Bootstrap 5
- **🎨 Interfaz Moderna**: Diseño atractivo con gradientes y efectos visuales
- **⚡ Completamente Interactivo**: Tarjetas clickeables, modales, animaciones
- **🔄 Tarjetas con Volteo**: Animación 3D para mostrar información en el reverso
- **🎲 Carga Automática**: 20 Pokémon aleatorios al iniciar la aplicación
- **🚀 Búsquedas Rápidas**: Botones para Pokémon populares
- **📊 Información Detallada**: Estadísticas, tipos, altura, peso y más
- **✅ Validación de Formularios**: Métodos para validar entradas del usuario
- **🎯 Manejo de Errores**: Mensajes claros cuando no se encuentra un Pokémon

## 🛠️ Tecnologías utilizadas

- **Vue.js 3**: Framework JavaScript reactivo
- **Bootstrap 5**: Framework CSS para diseño responsivo
- **Axios**: Cliente HTTP para peticiones a la API
- **Vite**: Herramienta de desarrollo rápida
- **PokeAPI**: API oficial de Pokémon (https://pokeapi.co/)
- **Font Awesome**: Iconos vectoriales

## 🚀 Instalación y Uso

### Prerrequisitos
- Node.js (versión 16 o superior)
- npm o yarn

### Pasos de instalación

1. **Instalar dependencias:**
```bash
npm install
```

2. **Ejecutar en modo desarrollo:**
```bash
npm run dev
```

3. **Abrir en el navegador:**
La aplicación se abrirá automáticamente en `http://localhost:3000`

### Comandos disponibles

```bash
npm run dev      # Servidor de desarrollo
npm run build    # Construir para producción
npm run preview  # Vista previa de la build
```

## 🎯 Funcionalidades Implementadas

### ✅ Requerimientos Cumplidos

- **✅ Proyecto Vue.js**: Aplicación completa con Vue 3
- **✅ Input de búsqueda**: Campo para buscar Pokémon por nombre
- **✅ Lista de Pokémon**: Muestra resultados de la búsqueda
- **✅ Métodos de validación**: Validación de formularios implementada
- **✅ Bootstrap**: Diseño responsivo con Bootstrap 5
- **✅ Mensaje de error**: "El pokemon que desea buscar no existe"
- **✅ Completamente interactivo**: Tarjetas, modales, animaciones

### 🎮 Características Adicionales

- **Carga automática**: 20 Pokémon aleatorios al iniciar
- **Tarjetas con volteo**: Animación 3D para mostrar información detallada
- **Búsquedas rápidas**: Botones para Pokémon populares
- **Modal de detalles**: Vista expandida con información completa
- **Animaciones suaves**: Transiciones y efectos visuales 3D
- **Estados de carga**: Indicadores visuales durante las búsquedas
- **Manejo de errores**: Validación y mensajes de error claros
- **Diseño responsivo**: Funciona en todos los dispositivos
- **Botón de recarga**: Para obtener nuevos Pokémon aleatorios

## 📱 Cómo usar la aplicación

1. **Carga automática**: Al iniciar, se cargan 20 Pokémon aleatorios automáticamente
2. **Voltear tarjetas**: Haz clic en cualquier tarjeta para ver la información en el reverso
3. **Buscar Pokémon**: Escribe el nombre de un Pokémon en el campo de búsqueda
4. **Búsquedas rápidas**: Usa los botones de Pokémon populares
5. **Recargar**: Usa el botón "Recargar Pokémon" para obtener nuevos Pokémon aleatorios
6. **Ver detalles**: Haz clic en cualquier tarjeta para ver información completa en el modal

## 📂 Estructura del proyecto

```
pokepoke/
├── src/
│   ├── App.vue          # Componente principal
│   └── main.js          # Punto de entrada
├── index.html           # HTML principal
├── package.json         # Dependencias y scripts
├── vite.config.js       # Configuración de Vite
└── README.md           # Este archivo
```

## 🎨 Personalización

Puedes modificar fácilmente:
- **Colores**: Cambia los gradientes en el CSS
- **Pokémon rápidos**: Modifica el array `quickSearches` en App.vue
- **Validaciones**: Ajusta los métodos de validación
- **Estilos**: Personaliza los estilos de Bootstrap

## 🚀 Despliegue

Para desplegar en producción:

```bash
npm run build
```

Los archivos optimizados se generarán en la carpeta `dist/`.

¡Disfruta explorando el mundo Pokémon con Vue.js! 🎮✨
