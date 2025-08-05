<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki del Proyecto: Gestión Financiera Inmobiliaria</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        .wiki-section {
            padding: 2rem;
            margin-bottom: 1.5rem;
            border-radius: 1rem;
            background-color: white;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
        .nav-link {
            transition: all 0.2s;
        }
        .nav-link:hover {
            transform: scale(1.05);
            background-color: rgba(255, 255, 255, 0.1);
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">
    <div class="container mx-auto p-8 lg:p-12">
        <!-- Main Title -->
        <header class="text-center mb-12">
            <h1 class="text-4xl lg:text-5xl font-bold text-gray-900 flex items-center justify-center space-x-4">
                <span>🏡</span>
                <span>Wiki del Proyecto: Gestión Financiera Inmobiliaria</span>
            </h1>
            <p class="mt-4 text-xl text-gray-600">
                Tu guía completa para entender y utilizar la aplicación.
            </p>
        </header>

        <!-- Navigation Sidebar -->
        <nav class="fixed top-24 left-8 hidden lg:block bg-blue-600 text-white rounded-xl shadow-lg p-4">
            <ul class="space-y-4">
                <li><a href="#resumen" class="nav-link flex items-center space-x-2 p-3 rounded-lg">🚀 Resumen</a></li>
                <li><a href="#tecnologias" class="nav-link flex items-center space-x-2 p-3 rounded-lg">🛠️ Tecnologías</a></li>
                <li><a href="#estructura" class="nav-link flex items-center space-x-2 p-3 rounded-lg">📂 Estructura del Código</a></li>
                <li><a href="#esquema-bd" class="nav-link flex items-center space-x-2 p-3 rounded-lg">🗃️ Esquema de la Base de Datos</a></li>
                <li><a href="#logica" class="nav-link flex items-center space-x-2 p-3 rounded-lg">🧠 Lógica y Reportes</a></li>
                <li><a href="#configuracion" class="nav-link flex items-center space-x-2 p-3 rounded-lg">⚙️ Configuración</a></li>
            </ul>
        </nav>

        <main class="lg:ml-64">
            <!-- 1. Resumen del Proyecto -->
            <section id="resumen" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>🚀</span>
                    <span>1. Resumen del Proyecto</span>
                </h2>
                <p class="text-gray-700 leading-relaxed">
                    Este es un sistema de gestión web diseñado para un único usuario 🧑‍💼, enfocado en el seguimiento y análisis financiero de proyectos de bienes raíces. La aplicación te permite:
                </p>
                <ul class="list-disc list-inside mt-4 space-y-2 text-gray-700">
                    <li><strong class="font-medium text-blue-600">Gestión de Proyectos:</strong> 🏗️ Crear, ver y archivar proyectos de inversión.</li>
                    <li><strong class="font-medium text-blue-600">Control Financiero:</strong> 💰 Registrar gastos y ventas para cada propiedad.</li>
                    <li><strong class="font-medium text-blue-600">Reportes Visuales:</strong> 📈 Obtener análisis de rentabilidad y un estado financiero consolidado de tu portafolio.</li>
                </ul>
            </section>

            <!-- 2. Tecnologías y Librerías -->
            <section id="tecnologias" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>🛠️</span>
                    <span>2. Tecnologías y Librerías</span>
                </h2>
                <p class="text-gray-700 leading-relaxed">
                    El proyecto está construido con las siguientes herramientas para un desarrollo simple y efectivo:
                </p>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mt-6">
                    <div class="p-6 bg-gray-50 rounded-lg shadow-inner text-center">
                        <span class="text-4xl block mb-2">📄</span>
                        <h3 class="font-semibold text-gray-800">HTML5</h3>
                        <p class="text-sm text-gray-600">Estructura y contenido de la interfaz.</p>
                    </div>
                    <div class="p-6 bg-gray-50 rounded-lg shadow-inner text-center">
                        <span class="text-4xl block mb-2">💅</span>
                        <h3 class="font-semibold text-gray-800">Tailwind CSS</h3>
                        <p class="text-sm text-gray-600">Estilos y diseño responsivo.</p>
                    </div>
                    <div class="p-6 bg-gray-50 rounded-lg shadow-inner text-center">
                        <span class="text-4xl block mb-2">📜</span>
                        <h3 class="font-semibold text-gray-800">Vanilla JS (ES6+)</h3>
                        <p class="text-sm text-gray-600">Toda la lógica del lado del cliente.</p>
                    </div>
                    <div class="p-6 bg-gray-50 rounded-lg shadow-inner text-center">
                        <span class="text-4xl block mb-2">📊</span>
                        <h3 class="font-semibold text-gray-800">Chart.js</h3>
                        <p class="text-sm text-gray-600">Generación de reportes visuales.</p>
                    </div>
                </div>
            </section>

            <!-- 3. Estructura del Código -->
            <section id="estructura" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>📂</span>
                    <span>3. Estructura del Código</span>
                </h2>
                <p class="text-gray-700 leading-relaxed mb-4">
                    El código reside en un único archivo `real_estate_app.html`, organizado en bloques lógicos.
                </p>
                <ul class="list-disc list-inside space-y-2 text-gray-700">
                    <li><strong class="font-medium text-blue-600">`Firebase Configuration`</strong>: 🔑 Credenciales para la conexión a Firestore.</li>
                    <li><strong class="font-medium text-blue-600">`DatabaseManager`</strong>: 💾 Maneja la interacción con la base de datos (CRUD).</li>
                    <li><strong class="font-medium text-blue-600">`UIManager`</strong>: 🧠 El "cerebro" de la interfaz de usuario.</li>
                    <li><strong class="font-medium text-blue-600">Inicialización</strong>: 🏁 Arranca la aplicación al cargar la página.</li>
                </ul>
            </section>

            <!-- 4. Esquema de la Base de Datos -->
            <section id="esquema-bd" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>🗃️</span>
                    <span>4. Esquema de la Base de Datos</span>
                </h2>
                <p class="text-gray-700 leading-relaxed mb-4">
                    La información se organiza en tres colecciones en Firebase Firestore.
                </p>
                <div class="overflow-x-auto">
                    <table class="min-w-full bg-white rounded-lg shadow-md">
                        <thead>
                            <tr class="bg-gray-100 text-left text-gray-600">
                                <th class="py-3 px-6 font-semibold">Colección</th>
                                <th class="py-3 px-6 font-semibold">Descripción</th>
                                <th class="py-3 px-6 font-semibold">Campos Clave</th>
                            </tr>
                        </thead>
                        <tbody class="text-gray-700">
                            <tr class="border-b">
                                <td class="py-4 px-6 font-medium">`projects`</td>
                                <td class="py-4 px-6">Almacena los proyectos de inversión.</td>
                                <td class="py-4 px-6">`name`, `type`, `isClosed`, `saleAmount`</td>
                            </tr>
                            <tr class="border-b">
                                <td class="py-4 px-6 font-medium">`expenses`</td>
                                <td class="py-4 px-6">Contiene todos los gastos, asociados por `projectId`.</td>
                                <td class="py-4 px-6">`projectId`, `amount`, `category`, `date`</td>
                            </tr>
                            <tr>
                                <td class="py-4 px-6 font-medium">`categories`</td>
                                <td class="py-4 px-6">Permite personalizar las categorías de gastos.</td>
                                <td class="py-4 px-6">`name`</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <!-- 5. Lógica y Reportes -->
            <section id="logica" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>🧠</span>
                    <span>5. Lógica de Negocio y Reportes</span>
                </h2>
                <p class="text-gray-700 leading-relaxed mb-4">
                    La aplicación utiliza las siguientes fórmulas para el análisis financiero:
                </p>
                <ul class="list-disc list-inside space-y-2 text-gray-700">
                    <li>**Costo Total:** 💲 Suma de todos los gastos de un proyecto.</li>
                    <li>**Ganancia Bruta:** 🤑 `Monto de Venta - Costo Total`.</li>
                    <li>**Margen de Ganancia:** 📈 `(Ganancia Bruta / Costo Total) * 100`.</li>
                    <li>**Costo por m²:** 📉 `Costo Total / Metros Cuadrados`.</li>
                </ul>
            </section>

            <!-- 6. Guía de Configuración -->
            <section id="configuracion" class="wiki-section">
                <h2 class="text-3xl font-semibold text-gray-900 flex items-center space-x-2 mb-4">
                    <span>⚙️</span>
                    <span>6. Guía de Configuración y Puesta en Marcha</span>
                </h2>
                <p class="text-gray-700 leading-relaxed mb-4">
                    Para que todo funcione correctamente, sigue estos pasos:
                </p>
                <div class="space-y-4">
                    <div class="p-4 bg-blue-50 rounded-lg border border-blue-200 flex items-center space-x-4">
                        <span class="text-xl font-bold text-blue-600">1.</span>
                        <p>
                            **Crea tu proyecto de Firebase** y obtén tu objeto `firebaseConfig` de la consola.
                        </p>
                    </div>
                    <div class="p-4 bg-blue-50 rounded-lg border border-blue-200 flex items-center space-x-4">
                        <span class="text-xl font-bold text-blue-600">2.</span>
                        <p>
                            **Pega tus credenciales** en el bloque de script `<code class="bg-gray-200 p-1 rounded-md">Firebase Configuration</code>` en el archivo HTML.
                        </p>
                    </div>
                    <div class="p-4 bg-blue-50 rounded-lg border border-blue-200 flex items-center space-x-4">
                        <span class="text-xl font-bold text-blue-600">3.</span>
                        <p>
                            **Abre el archivo** en tu navegador. ¡Listo!
                        </p>
                    </div>
                </div>
            </section>
        </main>
    </div>
</body>
</html>
