# 🧙‍♂️ Proyecto Wizard - Tablero de Puntuación

Aplicación web completa para llevar el puntaje del juego de cartas Wizard, con sistema de historial, detección automática de ganadores y gestión de archivos JSON.

## ✨ Características Principales

### 🎮 **Sistema de Juego**
- **Formulario inteligente** para 3-6 jugadores
- **Tabla dinámica** que se ajusta automáticamente al número de jugadores
- **Sistema de puntuación automático** con cálculo en tiempo real
- **Rondas adaptativas**: 20 (3 jugadores), 15 (4), 12 (5), 10 (6)

### 🏆 **Detección de Ganadores**
- **Ganador automático**: Se detecta cuando se completa la última ronda
- **Modal de felicitaciones** personalizado con nombre del ganador
- **Sistema de empates**: Detecta empates y muestra mensaje especial
- **Cálculo inteligente**: Puntos = 20 + (10 × predicción acertada) - (10 × diferencia)

### 📊 **Sistema de Historial**
- **Almacenamiento automático** de todas las partidas jugadas
- **Estadísticas en tiempo real**: Total partidas, jugadores únicos, empates
- **Ranking de victorias**: Muestra el jugador con más triunfos
- **Límite inteligente**: Mantiene solo las últimas 50 partidas

### 💾 **Gestión de Archivos JSON**
- **Exportar historial**: Descarga automática en formato JSON legible
- **Importar historial**: Carga partidas desde archivos JSON
- **Validación de archivos**: Verifica formato y estructura
- **Nombres automáticos**: `wizard_historial_YYYY-MM-DD_HH-MM-SS.json`

### 🎨 **Interfaz de Usuario**
- **Diseño responsivo** con Tailwind CSS
- **Fuente especial** "Special Elite" para estilo retro
- **Modales elegantes** para ganadores e historial
- **Botón de historial** posicionado estratégicamente
- **Colores coherentes** con el tema del juego

## 🚀 Instalación

### **Requisitos Previos**
- Node.js (versión 14 o superior)
- npm (incluido con Node.js)

### **Pasos de Instalación**
1. **Clona o descarga** el proyecto
2. **Navega al directorio** del proyecto:
   ```bash
   cd "Proyecto Wizard"
   ```
3. **Instala las dependencias**:
   ```bash
   npm install
   ```

## 🛠️ Desarrollo

### **Construir CSS (Producción)**
```bash
npm run build
```

### **Modo Watch (Desarrollo)**
```bash
npm run watch
```

### **Estructura de Archivos**
```
Proyecto Wizard/
├── index.html              # Aplicación principal
├── src/
│   └── input.css          # CSS de entrada con directivas Tailwind
├── dist/
│   └── output.css         # CSS compilado con todas las utilidades
├── historial.json          # Archivo de historial (estructura base)
├── tailwind.config.js      # Configuración de Tailwind CSS
├── package.json            # Dependencias y scripts
└── README.md              # Este archivo
```

## 🎯 Uso de la Aplicación

### **1. Configuración Inicial**
1. Abre `index.html` en tu navegador
2. Ingresa los nombres de los jugadores (3-6 obligatorios)
3. Haz clic en "Genera tu tablero"

### **2. Durante el Juego**
1. **Apuestas**: Ingresa la predicción de cada jugador por ronda
2. **Puntuaciones**: Registra los puntos reales obtenidos
3. **Cálculo automático**: Los totales se actualizan en tiempo real
4. **Finalización**: El sistema detecta automáticamente cuando termina

### **3. Gestión del Historial**
- **Ver historial**: Botón "📊 Historial" en la esquina superior derecha
- **Exportar**: Botón "📤 Exportar JSON" para descargar
- **Importar**: Botón "📥 Importar JSON" para cargar partidas

## 🔧 Funcionalidades Técnicas

### **Sistema de Puntuación**
```javascript
// Fórmula del juego Wizard
if (predicción === puntuación_real) {
    puntos = 20 + (10 × puntuación_real);
} else {
    puntos = -10 × |predicción - puntuación_real|
}
```

### **Almacenamiento de Datos**
- **localStorage**: Historial persistente en el navegador
- **JSON**: Formato estándar para exportar/importar
- **Estructura de datos**:
  ```json
  {
    "partidas": [
      {
        "id": "timestamp",
        "fecha": "DD/MM/YYYY",
        "hora": "HH:MM:SS",
        "jugadores": ["Nombre1", "Nombre2"],
        "rondas": 15,
        "puntuaciones": [120, 95],
        "ganador": "Nombre1",
        "puntosGanador": 120,
        "empate": false
      }
    ]
  }
  ```

### **Detección de Finalización**
- **Verificación automática** de la última fila completada
- **Retraso inteligente** de 500ms para cálculos finales
- **Modal automático** con resultado del juego

## 🎨 Personalización

### **Colores y Estilos**
- **Tema principal**: Blanco y negro con acentos de color
- **Botones**: Negro (principal), Azul (historial), Verde (exportar)
- **Modales**: Fondo semitransparente con sombras elegantes

### **Fuentes y Tipografía**
- **Título principal**: "Special Elite" - estilo máquina de escribir
- **Tamaños adaptativos**: Desde 9px hasta 22px según contexto
- **Espaciado optimizado**: Tracking y line-height para legibilidad

## 📱 Compatibilidad

### **Navegadores Soportados**
- ✅ Chrome (recomendado)
- ✅ Firefox
- ✅ Safari
- ✅ Edge

### **Dispositivos**
- ✅ Escritorio (PC/Mac)
- ✅ Tablets
- ✅ Móviles (responsive)

## 🚨 Solución de Problemas

### **Problemas Comunes**

#### **1. Historial no se guarda**
- Verifica que el navegador tenga localStorage habilitado
- Intenta en modo incógnito/privado

#### **2. Exportar no funciona**
- Asegúrate de haber jugado al menos una partida
- Verifica permisos de descarga del navegador

#### **3. Importar falla**
- Verifica que el archivo sea JSON válido
- Confirma que tenga la estructura correcta con array "partidas"

### **Límites del Sistema**
- **Máximo jugadores**: 6
- **Máximo partidas guardadas**: 50
- **Tamaño de nombres**: 50 caracteres
- **Rondas máximas**: 20 (con 3 jugadores)

## 🔮 Futuras Mejoras

### **Funcionalidades Planificadas**
- [ ] **Múltiples historiales**: Separar por grupos de jugadores
- [ ] **Estadísticas avanzadas**: Gráficos y análisis detallados
- [ ] **Modo offline**: PWA con sincronización
- [ ] **Temas visuales**: Múltiples esquemas de colores
- [ ] **Exportar a Excel**: Formato CSV para análisis

### **Optimizaciones Técnicas**
- [ ] **Compresión de datos**: Reducir tamaño de localStorage
- [ ] **Caché inteligente**: Mejorar rendimiento en dispositivos lentos
- [ ] **Validación avanzada**: Verificar integridad de datos importados

## 📄 Licencia

**ISC License** - Libre para uso personal.

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si encuentras bugs o tienes ideas para mejorar:

1. **Reporta bugs** con pasos detallados para reproducirlos
2. **Sugiere mejoras** con ejemplos específicos
3. **Envía pull requests** para nuevas funcionalidades

## 📞 Soporte

Para soporte técnico o preguntas:
- **Problemas**: Revisa la sección de solución de problemas
- **Funcionalidades**: Consulta la documentación de uso
- **Bugs críticos**: Abre un issue con detalles completos

---

**¡Disfruta jugando Wizard con tu nuevo tablero digital! 🧙‍♂️✨**
