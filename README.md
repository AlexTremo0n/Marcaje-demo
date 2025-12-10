# 🏊 Sistema de Marcaje - Cronometraje IoT

Sistema de cronometraje deportivo para competencias de natación con simulación automática de carreras.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Descripción

Sistema completo de cronometraje para competencias de natación que incluye:

- **Registro de deportistas** con datos personales, club y categoría
- **Gestión de competencias** por prueba y categoría
- **Dashboard de carrera** con cronómetro en tiempo real y carriles interactivos
- **Resultados** con podio y tabla de posiciones
- **Rankings** generales, por categoría, por prueba y por clubes

## 🚀 Demo en Vivo

Puedes ver la demo en: [GitHub Pages](https://tu-usuario.github.io/sistema-marcaje)

## 📸 Capturas de Pantalla

### Login
Sistema de autenticación con credenciales de prueba.

### Dashboard de Carrera
- Cronómetro digital en tiempo real
- 8 carriles interactivos
- Asignación automática de deportistas
- Registro de llegadas con milésimas

### Resultados
- Podio con medallas (🥇🥈🥉)
- Tabla completa de tiempos
- Historial de competencias

## ⚙️ Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/sistema-marcaje.git
```

2. Abre `index.html` en tu navegador

¡Eso es todo! No requiere servidor ni dependencias.

## 🎮 Uso

### Credenciales de prueba
- **Usuario:** admin
- **Contraseña:** admin123

### Flujo de la aplicación

1. **Inicia sesión** con las credenciales de prueba
2. **Selecciona una prueba** (ej: 100m Libre)
3. **Selecciona una categoría** (ej: Juvenil - 2 participantes)
4. **Click en "Continuar"** para ir al Dashboard
5. La simulación automática comenzará:
   - Asignación de carriles cada 4 segundos
   - Inicio de carrera 2 segundos después del último carril
   - Llegadas automáticas con tiempos realistas
   - Finalización automática al cruzar el último competidor

## ⏱️ Tiempos de la Simulación

| Evento | Tiempo |
|--------|--------|
| Primer carril asignado | 4 segundos |
| Siguientes carriles | +4 segundos cada uno |
| Inicio de carrera | 2 segundos después del último carril |
| Primera llegada | ~6 segundos de carrera |
| Siguientes llegadas | ~4 segundos entre cada una |

## 📁 Estructura del Proyecto

```
sistema-marcaje/
├── index.html      # Aplicación principal (HTML + CSS + JS)
├── README.md       # Documentación
├── LICENSE         # Licencia MIT
└── .gitignore      # Archivos ignorados
```

## 🏗️ Tecnologías

- **HTML5** - Estructura
- **CSS3** - Estilos con variables CSS y animaciones
- **JavaScript** - Lógica de la aplicación (Vanilla JS)
- **Google Fonts** - Tipografías (Orbitron, Inter)

## 📊 Categorías y Deportistas

| Categoría | Rango de Edad | Participantes |
|-----------|---------------|---------------|
| Infantil | 8-11 años | 3 |
| Juvenil | 12-17 años | 2 |
| Senior | 18-35 años | 4 |
| Master | 36+ años | 2 |

## 🏊 Pruebas Disponibles

- 50m Libre
- 100m Libre
- 200m Libre
- 100m Espalda
- 100m Pecho
- 100m Mariposa

## 🎨 Características de UI

- Diseño responsive
- Tema oscuro/claro en diferentes secciones
- Animaciones suaves
- Cronómetro estilo LED digital
- Indicadores visuales de estado
- Modal de resultados con podio animado

## 📝 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## 🤝 Contribuir

1. Fork el proyecto
2. Crea tu rama de feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 👤 Autor

Desarrollado con ❤️ para competencias de natación.

## 🙏 Agradecimientos

- Iconos: Emojis nativos
- Fuentes: Google Fonts (Orbitron, Inter)
