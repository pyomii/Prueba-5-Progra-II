# Práctica 5 — Explorador, analizador y gestor de archivos

Aplicación de escritorio en **Java Swing** que explora un directorio, muestra su árbol, calcula estadísticas, busca archivos con filtros, detecta duplicados y permite gestionar archivos desde una interfaz gráfica.

El proyecto está hecho con un nivel de **Programación 2**: clases pequeñas, `File`, recursividad, `FileReader`/`FileWriter`, excepciones y `SwingWorker`. No usa librerías externas.

## Funcionalidades

- Explorar un directorio y mostrar su árbol en un `JTree`.
- Calcular estadísticas por extensión y datos globales (archivo más grande, más reciente, profundidad y carpetas).
- Buscar archivos por nombre, extensión, tamaño, fecha y profundidad.
- Detectar duplicados por nombre y tamaño en carpetas distintas.
- Crear y eliminar archivos o carpetas; renombrar, copiar y mover archivos.
- Ver y editar texto, y generar reportes `.txt` / `.csv`.
- Recorridos en segundo plano con progreso y botón de cancelar.

## Estructura del proyecto

```text
src/
├── controlador/
│   ├── ControladorPrincipal.java   # fachada delgada: conecta vista y subcontroladores
│   ├── ControladorAnalisis.java    # recorridos, búsqueda, duplicados y SwingWorker
│   └── ControladorGestion.java     # crear, renombrar, copiar, mover, eliminar, reportes
├── excepcion/
│   └── RutaInvalidaException.java  # excepción personalizada
├── modelo/
│   ├── ModeloArchivos.java         # recorrido, búsqueda y duplicados
│   ├── GestorArchivos.java         # operaciones, texto, bitácora y reportes
│   ├── Estadisticas.java           # contadores del análisis
│   └── NodoArchivo.java            # nodo usado por el JTree
├── prueba5/
│   └── Prueba5.java                # método main
└── vista/
    ├── Menu.form                   # diseño Swing de NetBeans (menú, campos y resultados)
    ├── Menu.java                   # código generado + eventos del diseño
    └── VistaPrincipal.java         # interfaz usada por los controladores
```

## Requisitos

- JDK 8 o superior.
- NetBeans (opcional; también se puede compilar con `javac`).
- Sin dependencias externas.
