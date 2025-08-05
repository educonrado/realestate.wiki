Objetivo: Explicar cómo está organizado el código del proyecto, facilitando la navegación y el entendimiento de las responsabilidades de cada archivo.

Estructura de Carpetas:

/tu-proyecto-inmobiliario/

index.html (Punto de entrada de la app)

/css/

tailwind.css (CSS generado por Tailwind)

/js/

main.js (Lógica de navegación y orquestación)

firebaseConfig.js (Configuración de la conexión a Firebase)

db.js (Capa de abstracción para Firestore)

ui.js (Funciones de manipulación del DOM y renderizado)

projectModule.js (Lógica de Proyectos)

expenseModule.js (Lógica de Gastos)

saleModule.js (Lógica de Ventas)

reportModule.js (Lógica de Reportes)

configModule.js (Lógica de Configuraciones)

Flujo de Datos (Visión General):

El usuario interactúa con la Interfaz de Usuario (UI), desencadenando eventos.

main.js o los módulos específicos capturan el evento y llaman a una función de la lógica de negocio (ej. projectModule.js).

La lógica de negocio llama a una función en db.js para interactuar con Firestore.

Firestore responde con los datos.

db.js retorna los datos a la lógica de negocio.

La lógica de negocio (ej. reportModule.js) procesa los datos y llama a ui.js para actualizar la interfaz.

2. Base de Datos (Firebase Firestore)
Objetivo: Detallar la estructura de la base de datos, las colecciones, y los campos relevantes para cada documento.

Colecciones (Estructura de Datos):

projects: Almacena la información principal de cada proyecto.

id: string (generado automáticamente por Firestore)

name: string

type: string

location: string

squareMeters: number

auctionDate: string (YYYY-MM-DD)

isClosed: boolean (Estado del proyecto)

saleDate: string (Opcional, YYYY-MM-DD)

saleAmount: number (Opcional)

createdAt: string (Timestamp de creación)

expenses: Almacena todos los gastos.

id: string (generado automáticamente por Firestore)

projectId: string (ID del proyecto al que pertenece el gasto)

description: string

amount: number

category: string (Referencia al nombre de la categoría)

date: string (YYYY-MM-DD)

createdAt: string (Timestamp de creación)

categories: Almacena las categorías de gastos personalizables.

id: string (generado automáticamente por Firestore)

name: string (Nombre de la categoría)

3. Flujos de Trabajo (Cómo Funciona la App)
Objetivo: Describir paso a paso las funcionalidades clave desde la perspectiva del usuario.

Flujo 1: Creación de un Nuevo Proyecto

El usuario hace clic en "Nuevo Proyecto".

Aparece un modal con el formulario.

El usuario llena los campos y hace clic en "Guardar".

Los datos del formulario se envían a la función handleAddProject() en projectModule.js.

handleAddProject() llama a addDocument('projects', data) en db.js.

Firestore crea el nuevo documento y devuelve el ID.

La UI se actualiza con el nuevo proyecto en la lista principal.

Flujo 2: Registro de un Gasto

El usuario está en la vista de detalle de un proyecto y hace clic en "Registrar Gasto".

Aparece un modal con el formulario de gasto.

El usuario selecciona una categoría (obtenida de la colección categories), llena los campos y guarda.

La función handleAddExpense() en expenseModule.js toma los datos y el projectId.

Llama a addDocument('expenses', data) en db.js.

Firestore guarda el gasto.

La función de callback en expenseModule.js recarga la tabla de gastos y llama a calculateProjectMetrics() para actualizar los reportes.

Flujo 3: Cierre de un Proyecto

El usuario hace clic en "Cerrar Proyecto" en la vista de detalle.

Se muestra una alerta de confirmación.

Si confirma, se llama a handleCloseProject(projectId) en projectModule.js.

Esta función llama a updateDocument('projects', projectId, { isClosed: true }).

Firestore actualiza el documento.

El usuario es redirigido a la vista de proyectos activos, donde el proyecto ya no se muestra.

4. Reportes y Cálculos
Objetivo: Documentar las fórmulas y la lógica detrás de las métricas financieras más importantes.

Métricas de Proyecto:

Costo Total de Adquisición: Suma de todos los amount de los gastos asociados al projectId.

Ganancia Bruta: saleAmount - Costo Total de Adquisición.

Margen de Ganancia (%): (Ganancia Bruta / Costo Total de Adquisición) * 100.

Costo por Metro Cuadrado ($/m²): Costo Total de Adquisición / squareMeters.

Métricas del Portafolio:

Ganancia Neta Total Realizada: Suma de las Ganancia Bruta de todos los proyectos con isClosed: true.

Margen de Ganancia Promedio: (Suma de Ganancias Brutas de proyectos cerrados / Suma de Costos Totales de proyectos cerrados) * 100.

5. Guía de Configuración
Objetivo: Proporcionar instrucciones claras para la instalación y puesta en marcha del proyecto, especialmente para desarrolladores.

Requisitos Previos: Node.js y npm instalados.

Pasos de Instalación:

Clonar el repositorio.

Navegar a la carpeta del proyecto.

Ejecutar npm install.

Configurar Tailwind CSS: npx tailwindcss init.

Iniciar el compilador de Tailwind: npm run build:tailwind.

Configuración de Firebase:

Crear un proyecto en la consola de Firebase.

Configurar Firestore Database y habilitar la lectura y escritura.

Crear una aplicación web y copiar las credenciales.

Pegar las credenciales en el archivo js/firebaseConfig.js.

Ejecución:

Abrir el archivo index.html en un navegador web.