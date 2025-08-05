#🏗️ Arquitectura del Proyecto: 
Gestión Financiera InmobiliariaEsta sección detalla la arquitectura de la aplicación, su estructura de código, el flujo de datos y las tecnologías clave utilizadas. 
1. 🏛️Arquitectura General
El proyecto sigue una arquitectura de "cliente único" 🧑‍💼, donde toda la lógica reside en el frontend. La persistencia de datos se gestiona a través de una base de datos en la nube. Esta arquitectura es ideal para un proyecto personal, ya que es simple, rápida de implementar y fácil de mantener. 
Sin Login/Autenticación: La aplicación no requiere un sistema de inicio de sesión. Opera bajo la premisa de un único usuario y la base de datos se configura para ser accesible de forma privada.
2. 📂Estructura de Código
El código está organizado de manera modular y mantenible, a pesar de estar en un único archivo HTML. Las responsabilidades se separan en bloques lógicos de JavaScript para evitar colisiones y facilitar futuras expansiones.main.js: 
El punto de orquestación central. 
Inicializa la aplicación, maneja la navegación principal y enlaza los eventos de la interfaz de usuario con los módulos de funcionalidad.db.js: 
La capa de abstracción de la base de datos. 
Este módulo contiene las funciones para interactuar con Firebase Firestore (ej. getProjects(), addExpense(), updateProject()), aislando el resto de la aplicación de la lógica de la base de datos.ui.js: 
Responsable de toda la manipulación del DOM y el renderizado de la interfaz. 
Funciones como renderProjectTable(), showModal() o updateCharts() se encuentran aquí.projectModule.js: 
Contiene la lógica específica para la gestión de proyectos (creación, cierre, etc.).expenseModule.js: Maneja la lógica para el registro y la visualización de gastos.reportModule.js: 
Se encarga de los cálculos y la preparación de datos para los reportes financieros. 
3. 🔄Flujo de Datos
El flujo de datos sigue un patrón unidireccional y claro:Interacción del Usuario: El usuario hace clic en un botón (ej. "Registrar Gasto").Lógica del Negocio: El ui.js detecta el evento y llama a una función en el expenseModule.js.Comunicación con la Base de Datos: El expenseModule.js llama a una función de la capa db.js (ej. db.addExpense()).Persistencia de Datos: db.js se comunica con Firebase Firestore para guardar la información.Actualización de la Interfaz: Una vez que Firestore responde, la lógica del negocio puede llamar a una función de ui.js para renderizar la tabla o los gráficos con los nuevos datos.
4. 💻Tecnologías Clave
JavaScript (Vanilla): Toda la lógica del lado del cliente se implementa sin frameworks, lo que garantiza un código ligero y un control total sobre cada funcionalidad.
Tailwind CSS: Se utiliza para la estilización y el diseño responsivo de la interfaz. Permite construir una UI moderna y adaptada a cualquier dispositivo de manera eficiente.
Firebase Firestore: Funciona como la base de datos en la nube. Proporciona una solución NoSQL escalable y de bajo costo para almacenar todos los datos del proyecto (proyectos, gastos, categorías).