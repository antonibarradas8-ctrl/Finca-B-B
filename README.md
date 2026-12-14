# ```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#1B4332">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Finca B&B">
    <title>Finca B&B | Gestión Integral Agropecuaria</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        forest: { 50: '#f0fdf4', 100: '#dcfce7', 700: '#15803d', 800: '#166534', 900: '#1B4332', 950: '#081c15' },
                        earth:  { 50: '#fafaf9', 100: '#f5f5f4', 200: '#e7e5e4', 700: '#44403c', 800: '#292524' },
                        gold:   { 400: '#fbbf24', 500: '#D97706', 600: '#B45309' }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', system-ui, -apple-system, sans-serif; background-color: #f5f5f4; -webkit-tap-highlight-color: transparent; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .tab-active { border-bottom: 3px solid #D97706; color: #1B4332; font-weight: 700; }
        .card-shadow { box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05); }
    </style>
</head>
<body class="text-earth-800 pb-24 md:pb-10">

    <!-- HEADER SUPERIOR -->
    <header class="bg-forest-900 text-white sticky top-0 z-40 shadow-md">
        <div class="max-w-7xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="bg-gold-500 text-forest-950 p-2.5 rounded-xl font-bold text-lg shadow">
                    <i class="fa-solid fa-tractor"></i>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="font-extrabold text-base md:text-lg leading-tight tracking-wide">FINCA B&amp;B</h1>
                        <span class="text-[10px] font-bold bg-forest-800 text-gold-400 px-2 py-0.5 rounded-full border border-forest-700">v3.0</span>
                    </div>
                    <p class="text-xs text-forest-100 opacity-85">Guanarito, Portuguesa • Gestión Integral</p>
                </div>
            </div>
            <div class="flex items-center space-x-2">
                <span class="hidden lg:inline-flex items-center text-xs bg-forest-800 px-2.5 py-1.5 rounded-full text-emerald-300 border border-emerald-700">
                    <i class="fa-solid fa-shield-halved mr-1.5"></i> Guardado Local Activo
                </span>
                <button onclick="openTransactionModal()" class="bg-gold-500 hover:bg-gold-600 text-white font-semibold px-3.5 py-2 rounded-xl text-sm shadow transition flex items-center cursor-pointer">
                    <i class="fa-solid fa-plus mr-1.5"></i> Nuevo Registro
                </button>
            </div>
        </div>

        <!-- NAVEGACIÓN ESCRITORIO -->
        <nav class="hidden md:block bg-white text-earth-700 border-b border-earth-200 overflow-x-auto no-scrollbar">
            <div class="max-w-7xl mx-auto px-4 flex space-x-5 whitespace-nowrap text-sm">
                <button onclick="switchTab('dashboard')"   id="tab-dashboard"   class="py-3 tab-active flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-chart-pie"></i> Resumen General</button>
                <button onclick="switchTab('cultivos')"    id="tab-cultivos"    class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-seedling"></i> Siembra y Cultivos</button>
                <button onclick="switchTab('pecuario')"    id="tab-pecuario"    class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-piggy-bank"></i> Gestión Pecuaria</button>
                <button onclick="switchTab('inventario')"  id="tab-inventario"  class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-boxes-stacked"></i> Inventario <span id="badge-stock-nav" class="hidden bg-rose-600 text-white text-[10px] font-bold px-1.5 py-0.2 rounded-full">!</span></button>
                <button onclick="switchTab('socios')"      id="tab-socios"      class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-handshake"></i> Socios</button>
                <button onclick="switchTab('inversiones')" id="tab-inversiones" class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-solar-panel"></i> Inversiones</button>
                <button onclick="switchTab('movimientos')" id="tab-movimientos" class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-book"></i> Libro</button>
                <button onclick="switchTab('ajustes')"     id="tab-ajustes"     class="py-3 hover:text-forest-900 flex items-center gap-2 transition cursor-pointer"><i class="fa-solid fa-gear"></i> Ajustes</button>
            </div>
        </nav>
    </header>

    <!-- CONTENEDOR PRINCIPAL -->
    <main class="max-w-7xl mx-auto px-4 pt-6">

        <!-- ========================================================= -->
        <!-- TAB 1: RESUMEN GENERAL (DASHBOARD)                        -->
        <!-- ========================================================= -->
        <section id="view-dashboard" class="space-y-6">
            <!-- 4 KPIs -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-white p-4 rounded-xl card-shadow border-l-4 border-emerald-600">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-xs font-semibold text-gray-500 uppercase">Ingresos Totales</p>
                            <h3 id="kpi-ingresos" class="text-2xl font-bold text-emerald-700 mt-1">$0.00</h3>
                        </div>
                        <div class="p-2.5 bg-emerald-50 text-emerald-600 rounded-xl"><i class="fa-solid fa-arrow-trend-up"></i></div>
                    </div>
                    <p class="text-xs text-gray-400 mt-2">Ventas de cosechas y ganado</p>
                </div>
                <div class="bg-white p-4 rounded-xl card-shadow border-l-4 border-rose-600">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-xs font-semibold text-gray-500 uppercase">Gastos Operativos</p>
                            <h3 id="kpi-gastos" class="text-2xl font-bold text-rose-700 mt-1">$0.00</h3>
                        </div>
                        <div class="p-2.5 bg-rose-50 text-rose-600 rounded-xl"><i class="fa-solid fa-arrow-trend-down"></i></div>
                    </div>
                    <p class="text-xs text-gray-400 mt-2">Insumos, mano de obra, alimento</p>
                </div>
                <div class="bg-white p-4 rounded-xl card-shadow border-l-4 border-amber-500">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-xs font-semibold text-gray-500 uppercase">Inversión en Activos</p>
                            <h3 id="kpi-activos" class="text-2xl font-bold text-amber-600 mt-1">$0.00</h3>
                        </div>
                        <div class="p-2.5 bg-amber-50 text-amber-600 rounded-xl"><i class="fa-solid fa-hammer"></i></div>
                    </div>
                    <p class="text-xs text-gray-400 mt-2">Infraestructura, riego, solar</p>
                </div>
                <div class="bg-forest-900 text-white p-4 rounded-xl card-shadow border-l-4 border-gold-400">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-xs font-semibold text-forest-100 uppercase">Balance Neto</p>
                            <h3 id="kpi-balance" class="text-2xl font-bold text-gold-400 mt-1">$0.00</h3>
                        </div>
                        <div class="p-2.5 bg-forest-800 text-gold-400 rounded-xl"><i class="fa-solid fa-scale-balanced"></i></div>
                    </div>
                    <p class="text-xs text-forest-100 opacity-75 mt-2">Flujo consolidado Finca B&amp;B</p>
                </div>
            </div>

            <!-- Balance por Rubro Productivo -->
            <div>
                <h2 class="text-base font-bold text-forest-900 mb-3 flex items-center gap-2">
                    <i class="fa-solid fa-layer-group text-gold-500"></i> Balance por Rubro Productivo
                </h2>
                <div id="rubros-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>

            <!-- Gráfico y Desgloses -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="bg-white p-5 rounded-xl card-shadow lg:col-span-2">
                    <h3 class="font-bold text-forest-900 text-sm mb-4">Comparativa Ingresos vs. Egresos por Rubro (USD)</h3>
                    <div class="h-64"><canvas id="rubrosChart"></canvas></div>
                </div>
                <div class="bg-white p-5 rounded-xl card-shadow flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="font-bold text-forest-900 text-sm">Desglose por Responsable</h3>
                            <button onclick="switchTab('socios')" class="text-xs font-semibold text-gold-600 hover:underline cursor-pointer">Ver liquidación →</button>
                        </div>
                        <div id="socios-list" class="space-y-2.5"></div>
                    </div>
                    <div class="mt-5 pt-4 border-t border-gray-100">
                        <h4 class="font-bold text-xs text-gray-500 uppercase mb-2">Por Método de Pago</h4>
                        <div id="metodos-list" class="space-y-2 text-xs"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 2: SIEMBRA Y CULTIVOS                                 -->
        <!-- ========================================================= -->
        <section id="view-cultivos" class="hidden space-y-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-forest-900">Control de Siembra y Lotes Agrícolas</h2>
                    <p class="text-xs text-gray-500">Edita hectáreas, etapa fenológica o metas en cualquier momento con el botón de lápiz</p>
                </div>
                <button onclick="openLoteModal('agricola')" class="bg-forest-800 hover:bg-forest-900 text-white px-4 py-2.5 rounded-xl text-sm font-medium shadow flex items-center gap-2 self-start cursor-pointer">
                    <i class="fa-solid fa-plus"></i> Nuevo Lote de Siembra
                </button>
            </div>
            <div id="cultivos-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 3: GESTIÓN PECUARIA                                   -->
        <!-- ========================================================= -->
        <section id="view-pecuario" class="hidden space-y-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-forest-900">Inventario Pecuario (Porcinos y Ganadería)</h2>
                    <p class="text-xs text-gray-500">Actualiza cantidad de cabezas, peso promedio y estado sanitario de cada lote</p>
                </div>
                <button onclick="openLoteModal('pecuario')" class="bg-forest-800 hover:bg-forest-900 text-white px-4 py-2.5 rounded-xl text-sm font-medium shadow flex items-center gap-2 self-start cursor-pointer">
                    <i class="fa-solid fa-plus"></i> Nuevo Lote Animal
                </button>
            </div>
            <div id="pecuario-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 4: INVENTARIO DE INSUMOS (NUEVA PESTAÑA)              -->
        <!-- ========================================================= -->
        <section id="view-inventario" class="hidden space-y-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-forest-900 flex items-center gap-2">
                        <i class="fa-solid fa-boxes-stacked text-gold-500"></i> Inventario de Insumos y Alimento
                    </h2>
                    <p class="text-xs text-gray-500">Control físico en depósito: registra consumo diario (-1) o reposiciones (+1) con alertas automáticas</p>
                </div>
                <button onclick="openInventarioModal()" class="bg-forest-800 hover:bg-forest-900 text-white px-4 py-2.5 rounded-xl text-sm font-medium shadow flex items-center gap-2 self-start cursor-pointer">
                    <i class="fa-solid fa-plus"></i> Agregar Insumo
                </button>
            </div>

            <!-- Resumen rápido de inventario -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div class="bg-white p-4 rounded-xl card-shadow border border-gray-100 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-gray-500 uppercase">Productos Registrados</p>
                        <p id="inv-total-items" class="text-xl font-bold text-forest-900 mt-0.5">0</p>
                    </div>
                    <div class="p-2.5 bg-forest-50 text-forest-800 rounded-xl"><i class="fa-solid fa-clipboard-list"></i></div>
                </div>
                <div class="bg-white p-4 rounded-xl card-shadow border border-gray-100 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-gray-500 uppercase">Alertas Stock Bajo</p>
                        <p id="inv-low-items" class="text-xl font-bold text-rose-600 mt-0.5">0</p>
                    </div>
                    <div class="p-2.5 bg-rose-50 text-rose-600 rounded-xl"><i class="fa-solid fa-triangle-exclamation"></i></div>
                </div>
                <div class="bg-white p-4 rounded-xl card-shadow border border-gray-100 flex items-center justify-between">
                    <div>
                        <p class="text-xs font-semibold text-gray-500 uppercase">Valor Estimado en Depósito</p>
                        <p id="inv-total-value" class="text-xl font-bold text-amber-600 mt-0.5">$0.00</p>
                    </div>
                    <div class="p-2.5 bg-amber-50 text-amber-600 rounded-xl"><i class="fa-solid fa-sack-dollar"></i></div>
                </div>
            </div>

            <div id="inventario-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 5: SOCIOS Y LIQUIDACIÓN (NUEVA PESTAÑA)               -->
        <!-- ========================================================= -->
        <section id="view-socios" class="hidden space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                    <h2 class="text-lg font-bold text-forest-900 flex items-center gap-2">
                        <i class="fa-solid fa-handshake text-gold-500"></i> Liquidación y Cuentas entre Socios
                    </h2>
                    <p class="text-xs text-gray-500">Cálculo automático de aportes ejecutados, ingresos cobrados y compensación según participación</p>
                </div>
                <button onclick="copySociosWhatsApp()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2.5 rounded-xl text-xs font-semibold shadow flex items-center gap-2 self-start cursor-pointer">
                    <i class="fa-brands fa-whatsapp text-base"></i> Copiar Estado de Socios
                </button>
            </div>

            <!-- Configuración rápida de porcentajes de participación -->
            <div class="bg-white p-4 rounded-xl card-shadow border border-gray-100 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <h3 class="font-bold text-sm text-forest-900">Porcentaje de Participación Societaria</h3>
                    <p class="text-xs text-gray-500">Ajusta el porcentaje acordado entre Anthony y Javier Barreto (debe sumar 100%)</p>
                </div>
                <div class="flex flex-wrap items-center gap-3">
                    <div class="flex items-center gap-1.5 bg-earth-50 px-3 py-1.5 rounded-lg border border-earth-200">
                        <label class="text-xs font-bold text-forest-900">Anthony:</label>
                        <input type="number" id="pct-anthony" min="0" max="100" step="1" onchange="updatePartnerShares('anthony')" class="w-16 border border-gray-300 rounded px-2 py-1 text-xs font-bold text-center bg-white">
                        <span class="text-xs font-bold text-gray-500">%</span>
                    </div>
                    <div class="flex items-center gap-1.5 bg-earth-50 px-3 py-1.5 rounded-lg border border-earth-200">
                        <label class="text-xs font-bold text-forest-900">Javier Barreto:</label>
                        <input type="number" id="pct-javier" min="0" max="100" step="1" onchange="updatePartnerShares('javier')" class="w-16 border border-gray-300 rounded px-2 py-1 text-xs font-bold text-center bg-white">
                        <span class="text-xs font-bold text-gray-500">%</span>
                    </div>
                </div>
            </div>

            <!-- Cuadro destacado: Estado de Liquidación -->
            <div id="liquidacion-banner" class="bg-forest-900 text-white p-5 rounded-2xl card-shadow border-l-4 border-gold-400"></div>

            <!-- Tarjetas detalladas por Socio y Ejecutores -->
            <div id="socios-detail-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

            <!-- Encargados / Caja Finca -->
            <div class="bg-white p-5 rounded-xl card-shadow border border-gray-100">
                <h3 class="font-bold text-sm text-forest-900 mb-3 flex items-center gap-2">
                    <i class="fa-solid fa-cash-register text-gold-500"></i> Movimientos Administrados por Encargado y Caja Finca
                </h3>
                <div id="otros-responsables-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 6: INVERSIONES GENERALES       
