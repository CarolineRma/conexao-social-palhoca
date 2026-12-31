```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conexão Social Palhoça | Impacto em Tempo Real</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fonte Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Leaflet (Mapa Interativo) -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            800: '#065f46',
                            900: '#064e3b',
                        },
                        ocean: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                        },
                        warm: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        html { scroll-behavior: smooth; }
        @keyframes pulse-soft {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.06); opacity: 0.85; }
        }
        .animate-pulse-soft { animation: pulse-soft 2.5s infinite; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in { animation: fadeIn 0.3s ease-out forwards; }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        .leaflet-popup-content-wrapper { border-radius: 1rem; box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.15); }
        .leaflet-popup-content { margin: 14px 16px; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-brand-100 selection:text-brand-800">

    <!-- Cabeçalho -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Logo -->
                <a href="#inicio" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brand-500 to-ocean-600 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
                        <i data-lucide="heart-handshake" class="w-5 h-5"></i>
                    </div>
                    <div class="leading-tight">
                        <span class="block text-base sm:text-lg font-extrabold text-slate-900 tracking-tight">Conexão Social</span>
                        <span class="block text-xs font-semibold text-brand-600 uppercase tracking-wider">Palhoça • SC</span>
                    </div>
                </a>

                <!-- Navegação Desktop -->
                <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
                    <a href="#inicio" class="hover:text-brand-600 transition-colors">Início</a>
                    <a href="#impacto" class="hover:text-brand-600 transition-colors">Impacto ao Vivo</a>
                    <a href="#areas" class="hover:text-brand-600 transition-colors">Áreas</a>
                    <a href="#eventos" class="hover:text-brand-600 transition-colors">Ações e Eventos</a>
                    <a href="#seja-voluntario" class="hover:text-brand-600 transition-colors">Voluntários</a>
                    <a href="#doacoes" class="hover:text-brand-600 transition-colors">Doações</a>
                </nav>

                <!-- Botões de Ação -->
                <div class="flex items-center gap-3">
                    <button id="openAdminBtn" class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-semibold px-4 py-2.5 rounded-xl shadow-sm transition-all active:scale-95">
                        <i data-lucide="shield-check" class="w-4 h-4 text-warm-400"></i>
                        <span>Área do Admin</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Seção Hero + Contador em Tempo Real -->
    <section id="inicio" class="relative overflow-hidden bg-gradient-to-br from-ocean-900 via-brand-900 to-slate-900 text-white">
        <div class="absolute inset-0 opacity-10">
            <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
                <defs>
                    <pattern id="grid-pattern" width="40" height="40" patternUnits="userSpaceOnUse">
                        <path d="M 40 0 L 0 0 0 40" fill="none" stroke="white" stroke-width="1"/>
                    </pattern>
                </defs>
                <rect width="100%" height="100%" fill="url(#grid-pattern)" />
            </svg>
        </div>
        <div class="absolute -top-24 -right-24 w-96 h-96 bg-brand-500/20 rounded-full blur-3xl"></div>
        <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-ocean-500/20 rounded-full blur-3xl"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                <!-- Texto Principal -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md border border-white/20 px-3.5 py-1.5 rounded-full text-xs font-semibold text-emerald-200">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse-soft"></span>
                        <span id="connectionStatusText">Impacto social em tempo real em Palhoça</span>
                    </div>
                    <h1 class="text-3xl sm:text-5xl font-black tracking-tight leading-tight">
                        Conectando quem quer ajudar a quem <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-300 to-sky-300">precisa agora</span>.
                    </h1>
                    <p class="text-slate-200 text-sm sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Acompanhe em tempo real o número de pessoas atendidas e voluntários cadastrados em nossa rede solidária pelos bairros de Palhoça.
                    </p>
                    <div class="flex flex-wrap justify-center lg:justify-start gap-3 pt-2">
                        <a href="#seja-voluntario" class="inline-flex items-center gap-2 bg-brand-500 hover:bg-brand-600 text-white font-bold px-6 py-3 rounded-xl shadow-lg shadow-brand-900/30 transition-all active:scale-95">
                            <i data-lucide="heart-handshake" class="w-4 h-4"></i>
                            Quero ser Voluntário
                        </a>
                        <a href="#eventos" class="inline-flex items-center gap-2 bg-white/10 hover:bg-white/20 backdrop-blur-md border border-white/20 text-white font-bold px-6 py-3 rounded-xl transition-all">
                            <i data-lucide="map-pin" class="w-4 h-4"></i>
                            Ver Ações no Mapa
                        </a>
                    </div>
                </div>

                <!-- Card de Impacto ao Vivo -->
                <div id="impacto" class="lg:col-span-5">
                    <div class="bg-white/10 backdrop-blur-xl border border-white/20 rounded-3xl p-6 sm:p-8 shadow-2xl space-y-6">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-bold uppercase tracking-wider text-emerald-200 flex items-center gap-2">
                                <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse-soft"></span>
                                Impacto ao Vivo
                            </span>
                            <span id="lastUpdateText" class="text-[11px] text-slate-300">Sincronizando...</span>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 gap-4">
                            <div class="bg-slate-900/40 rounded-2xl p-5 border border-white/10">
                                <p class="text-xs font-semibold text-slate-300 uppercase tracking-wide mb-1">Pessoas Atendidas</p>
                                <p id="heroPeopleServed" class="text-4xl sm:text-5xl font-black text-white tabular-nums">0</p>
                            </div>
                            <div class="bg-slate-900/40 rounded-2xl p-5 border border-white/10">
                                <p class="text-xs font-semibold text-slate-300 uppercase tracking-wide mb-1">Voluntários Cadastrados</p>
                                <p id="heroVolunteersTotal" class="text-4xl sm:text-5xl font-black text-sky-300 tabular-nums">0</p>
                            </div>
                        </div>

                        <div class="grid grid-cols-3 gap-3 pt-2 border-t border-white/10 text-center">
                            <div>
                                <p id="statEvents" class="text-xl font-extrabold text-white">0</p>
                                <p class="text-[11px] text-slate-300">Ações</p>
                            </div>
                            <div>
                                <p id="statVolunteers" class="text-xl font-extrabold text-emerald-300">0</p>
                                <p class="text-[11px] text-slate-300">Voluntários</p>
                            </div>
                            <div>
                                <p id="statNeighborhoods" class="text-xl font-extrabold text-sky-300">0</p>
                                <p class="text-[11px] text-slate-300">Bairros</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção Áreas de Atuação (Saúde, Beleza, Educação e Outros) -->
    <section id="areas" class="py-16 sm:py-20 bg-white border-b border-slate-200/70">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-brand-700 bg-brand-50 border border-brand-200 px-3 py-1 rounded-full mb-3">
                    <i data-lucide="layout-grid" class="w-3.5 h-3.5"></i> Frentes de Ação
                </span>
                <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Áreas de Atuação</h2>
                <p class="text-slate-600 mt-2">Conheça os serviços e atendimentos gratuitos oferecidos em nossos mutirões pelos bairros de Palhoça.</p>
            </div>

            <!-- Abas -->
            <div class="flex flex-wrap justify-center gap-2 mb-8">
                <button type="button" data-area-tab="saude" class="area-tab-btn inline-flex items-center gap-2 px-5 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-brand-600 text-white shadow-sm transition-all">
                    <i data-lucide="stethoscope" class="w-4 h-4"></i> Saúde
                </button>
                <button type="button" data-area-tab="beleza" class="area-tab-btn inline-flex items-center gap-2 px-5 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">
                    <i data-lucide="sparkles" class="w-4 h-4"></i> Beleza
                </button>
                <button type="button" data-area-tab="educacao" class="area-tab-btn inline-flex items-center gap-2 px-5 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">
                    <i data-lucide="graduation-cap" class="w-4 h-4"></i> Educação
                </button>
                <button type="button" data-area-tab="outros" class="area-tab-btn inline-flex items-center gap-2 px-5 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition-all">
                    <i data-lucide="hand-heart" class="w-4 h-4"></i> Outros
                </button>
            </div>

            <!-- Conteúdo da Aba: Saúde -->
            <div id="area-saude" class="area-tab-content bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm animate-fade-in">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
                    <div>
                        <span class="inline-block text-xs font-bold uppercase tracking-wider text-rose-700 bg-rose-50 border border-rose-200 px-2.5 py-1 rounded-full mb-3">Saúde & Bem-estar</span>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-3">Cuidado preventivo para toda a família</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">Profissionais voluntários levam orientação médica, prevenção e triagem gratuita diretamente às comunidades mais afastadas.</p>
                        <ul class="space-y-2 text-sm text-slate-700">
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Aferição de pressão arterial e glicemia</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Testes rápidos e orientação de enfermagem</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Atendimento nutricional e saúde bucal</li>
                        </ul>
                    </div>
                    <div class="bg-white rounded-2xl p-6 border border-slate-200/80 text-center">
                        <div class="w-16 h-16 mx-auto rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-4">
                            <i data-lucide="heart-pulse" class="w-8 h-8"></i>
                        </div>
                        <p class="text-sm font-bold text-slate-900 mb-1">É da área da saúde?</p>
                        <p class="text-xs text-slate-500 mb-4">Médicos, enfermeiros, dentistas e estudantes são bem-vindos.</p>
                        <a href="#seja-voluntario" class="inline-flex items-center gap-2 bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition-colors">Atuar na Saúde</a>
                    </div>
                </div>
            </div>

            <!-- Conteúdo da Aba: Beleza -->
            <div id="area-beleza" class="area-tab-content hidden bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm animate-fade-in">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
                    <div>
                        <span class="inline-block text-xs font-bold uppercase tracking-wider text-pink-700 bg-pink-50 border border-pink-200 px-2.5 py-1 rounded-full mb-3">Beleza & Autoestima</span>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-3">Cuidado pessoal que renova a autoestima</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">Ações voltadas ao bem-estar e valorização pessoal, oferecendo atendimentos estéticos gratuitos durante os eventos sociais.</p>
                        <ul class="space-y-2 text-sm text-slate-700">
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Corte de cabelo masculino, feminino e infantil</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Design de sobrancelhas e manicure solidária</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Oficinas de autocuidado e maquiagem</li>
                        </ul>
                    </div>
                    <div class="bg-white rounded-2xl p-6 border border-slate-200/80 text-center">
                        <div class="w-16 h-16 mx-auto rounded-2xl bg-pink-50 text-pink-600 flex items-center justify-center mb-4">
                            <i data-lucide="scissors" class="w-8 h-8"></i>
                        </div>
                        <p class="text-sm font-bold text-slate-900 mb-1">Trabalha com beleza?</p>
                        <p class="text-xs text-slate-500 mb-4">Cabeleireiros, barbeiros e esteticistas fazem toda a diferença.</p>
                        <a href="#seja-voluntario" class="inline-flex items-center gap-2 bg-pink-600 hover:bg-pink-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition-colors">Atuar na Beleza</a>
                    </div>
                </div>
            </div>

            <!-- Conteúdo da Aba: Educação -->
            <div id="area-educacao" class="area-tab-content hidden bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm animate-fade-in">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
                    <div>
                        <span class="inline-block text-xs font-bold uppercase tracking-wider text-blue-700 bg-blue-50 border border-blue-200 px-2.5 py-1 rounded-full mb-3">Educação & Capacitação</span>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-3">Oportunidades através do conhecimento</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">Apoio escolar para crianças e jovens, além de oficinas práticas para qualificação profissional de adultos da comunidade.</p>
                        <ul class="space-y-2 text-sm text-slate-700">
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Reforço escolar de Português e Matemática</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Oficinas de leitura e contação de histórias</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Orientação para currículo e primeiro emprego</li>
                        </ul>
                    </div>
                    <div class="bg-white rounded-2xl p-6 border border-slate-200/80 text-center">
                        <div class="w-16 h-16 mx-auto rounded-2xl bg-blue-50 text-blue-600 flex items-center justify-center mb-4">
                            <i data-lucide="book-open" class="w-8 h-8"></i>
                        </div>
                        <p class="text-sm font-bold text-slate-900 mb-1">Gosta de ensinar?</p>
                        <p class="text-xs text-slate-500 mb-4">Professores, universitários e mentores são essenciais.</p>
                        <a href="#seja-voluntario" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition-colors">Atuar na Educação</a>
                    </div>
                </div>
            </div>

            <!-- Conteúdo da Aba: Outros -->
            <div id="area-outros" class="area-tab-content hidden bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm animate-fade-in">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
                    <div>
                        <span class="inline-block text-xs font-bold uppercase tracking-wider text-amber-700 bg-amber-50 border border-amber-200 px-2.5 py-1 rounded-full mb-3">Apoio Social & Outros</span>
                        <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-3">Serviços essenciais e integração comunitária</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">Além das frentes principais, reunimos voluntários para logística, arrecadação, lazer infantil e orientação cidadã.</p>
                        <ul class="space-y-2 text-sm text-slate-700">
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Distribuição de cestas básicas e roupas</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Recreação infantil, esporte e atividades culturais</li>
                            <li class="flex items-center gap-2"><i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i> Orientação jurídica e encaminhamento social</li>
                        </ul>
                    </div>
                    <div class="bg-white rounded-2xl p-6 border border-slate-200/80 text-center">
                        <div class="w-16 h-16 mx-auto rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center mb-4">
                            <i data-lucide="users" class="w-8 h-8"></i>
                        </div>
                        <p class="text-sm font-bold text-slate-900 mb-1">Quer ajudar de outra forma?</p>
                        <p class="text-xs text-slate-500 mb-4">Apoio em organização, transporte e acolhimento é sempre bem-vindo.</p>
                        <a href="#seja-voluntario" class="inline-flex items-center gap-2 bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition-colors">Quero Ajudar</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção Ações e Eventos + Mapa Interativo -->
    <section id="eventos" class="py-16 sm:py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-brand-700 bg-brand-50 border border-brand-200 px-3 py-1 rounded-full mb-3">
                    <i data-lucide="map" class="w-3.5 h-3.5"></i> Ações em Palhoça
                </span>
                <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Ações e Eventos</h2>
                <p class="text-slate-600 mt-2">Filtre por bairro ou categoria para encontrar ações sociais perto de você no mapa e no mural.</p>
            </div>

            <!-- Filtros -->
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm mb-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                <div class="relative">
                    <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                    <input type="text" id="searchInput" placeholder="Buscar ação ou local..." class="w-full pl-10 pr-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                </div>
                <select id="neighborhoodFilter" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <option value="">Todos os bairros</option>
                    <option value="Centro">Centro</option>
                    <option value="Pedra Branca">Pedra Branca</option>
                    <option value="Pagani">Pagani</option>
                    <option value="Ponte do Imaruim">Ponte do Imaruim</option>
                    <option value="Barra do Aririú">Barra do Aririú</option>
                    <option value="Passa Vinte">Passa Vinte</option>
                    <option value="Bela Vista">Bela Vista</option>
                    <option value="Aririú">Aririú</option>
                    <option value="Pinheira">Pinheira</option>
                </select>
                <select id="categoryFilter" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <option value="">Todas as categorias</option>
                    <option value="Assistência Social">Assistência Social</option>
                    <option value="Saúde">Saúde</option>
                    <option value="Educação">Educação</option>
                    <option value="Esporte & Lazer">Esporte & Lazer</option>
                    <option value="Alimentação">Alimentação</option>
                </select>
                <button id="clearFiltersBtn" type="button" class="w-full px-4 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold rounded-xl transition-colors">
                    Limpar filtros
                </button>
            </div>

            <!-- Mapa Interativo -->
            <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden mb-10">
                <div class="px-5 py-3.5 border-b border-slate-100 flex items-center justify-between">
                    <h3 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                        <i data-lucide="map-pin" class="w-4 h-4 text-brand-600"></i>
                        Mapa das Ações em Palhoça
                    </h3>
                    <span id="mapCounterText" class="text-xs font-semibold text-slate-500">Mostrando 0 locais</span>
                </div>
                <div id="eventsMap" class="w-full h-80 sm:h-96 z-10"></div>
            </div>

            <!-- Mural de Cards -->
            <div id="eventsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Preenchido via JS -->
            </div>

            <!-- Estado Vazio -->
            <div id="emptyState" class="hidden bg-white rounded-2xl border border-slate-200 p-10 text-center">
                <p class="text-slate-600 font-medium">Nenhuma ação encontrada com esses filtros.</p>
            </div>
        </div>
    </section>

    <!-- Seção Formulário: Quero ser Voluntário -->
    <section id="seja-voluntario" class="py-16 sm:py-20 bg-white border-t border-slate-200/70">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-10">
                <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-ocean-700 bg-ocean-50 border border-ocean-200 px-3 py-1 rounded-full mb-3">
                    <i data-lucide="heart-handshake" class="w-3.5 h-3.5"></i> Faça Parte
                </span>
                <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Quero ser Voluntário</h2>
                <p class="text-slate-600 mt-2">Preencha seus dados abaixo. Nossa equipe administrativa entrará em contato para direcionar você às ações da sua região.</p>
            </div>

            <form id="volunteerForm" class="bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm space-y-5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">Nome completo *</label>
                        <input type="text" id="volName" required placeholder="Seu nome" class="w-full px-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">WhatsApp / Telefone *</label>
                        <input type="tel" id="volPhone" required placeholder="(48) 99999-9999" class="w-full px-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">E-mail</label>
                        <input type="email" id="volEmail" placeholder="voce@exemplo.com" class="w-full px-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">Bairro *</label>
                        <select id="volNeighborhood" required class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <option value="Centro">Centro</option>
                            <option value="Pedra Branca">Pedra Branca</option>
                            <option value="Pagani">Pagani</option>
                            <option value="Ponte do Imaruim">Ponte do Imaruim</option>
                            <option value="Barra do Aririú">Barra do Aririú</option>
                            <option value="Passa Vinte">Passa Vinte</option>
                            <option value="Bela Vista">Bela Vista</option>
                            <option value="Aririú">Aririú</option>
                            <option value="Pinheira">Pinheira</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">Área de interesse *</label>
                    <select id="volArea" required class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        <option value="Assistência Social">Assistência Social</option>
                        <option value="Saúde e Bem-estar">Saúde e Bem-estar</option>
                        <option value="Educação e Reforço">Educação e Reforço</option>
                        <option value="Esporte e Lazer">Esporte e Lazer</option>
                        <option value="Alimentação e Logística">Alimentação e Logística</option>
                    </select>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-2">Disponibilidade</label>
                    <div class="flex flex-wrap gap-3 text-xs font-semibold text-slate-700">
                        <label class="inline-flex items-center gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
                            <input type="checkbox" name="volAvail" value="Manhã" class="accent-brand-600"> Manhã
                        </label>
                        <label class="inline-flex items-center gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
                            <input type="checkbox" name="volAvail" value="Tarde" class="accent-brand-600"> Tarde
                        </label>
                        <label class="inline-flex items-center gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
                            <input type="checkbox" name="volAvail" value="Sábado" class="accent-brand-600"> Sábado
                        </label>
                        <label class="inline-flex items-center gap-2 bg-white px-3 py-2 rounded-xl border border-slate-200 cursor-pointer">
                            <input type="checkbox" name="volAvail" value="Domingo" class="accent-brand-600"> Domingo
                        </label>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">Mensagem / Experiência (opcional)</label>
                    <textarea id="volMessage" rows="3" placeholder="Conte um pouco sobre como gostaria de ajudar..." class="w-full px-4 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>
                </div>

                <div id="volSuccessMsg" class="hidden bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-semibold px-4 py-3 rounded-xl">
                    Inscrição enviada com sucesso! Nossa equipe entrará em contato em breve pelo WhatsApp.
                </div>

                <button type="submit" class="w-full py-3.5 bg-brand-600 hover:bg-brand-700 text-white text-sm font-bold rounded-xl shadow-md shadow-brand-900/20 transition-all active:scale-95">
                    Enviar Inscrição de Voluntário
                </button>
            </form>
        </div>
    </section>

    <!-- Seção Doações (PIX, Físicas e Patrocínio) -->
    <section id="doacoes" class="py-16 sm:py-20 bg-slate-50 border-t border-slate-200/70">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-warm-600 bg-amber-50 border border-amber-200 px-3 py-1 rounded-full mb-3">
                    <i data-lucide="gift" class="w-3.5 h-3.5"></i> Solidariedade
                </span>
                <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Doações e Patrocínio</h2>
                <p class="text-slate-600 mt-2">Escolha como deseja apoiar as ações sociais nos bairros de Palhoça.</p>
            </div>

            <!-- Abas de Doações -->
            <div class="flex flex-wrap justify-center gap-1.5 bg-slate-200/70 p-1.5 rounded-2xl max-w-xl mx-auto mb-8">
                <button type="button" data-donation-tab="pix" class="donation-tab-btn flex-1 min-w-[110px] py-2.5 px-3 text-xs sm:text-sm font-bold rounded-xl bg-white text-slate-900 shadow-sm transition-all">
                    PIX / Valores
                </button>
                <button type="button" data-donation-tab="fisicas" class="donation-tab-btn flex-1 min-w-[110px] py-2.5 px-3 text-xs sm:text-sm font-bold rounded-xl text-slate-500 hover:text-slate-800 transition-all">
                    Doações Físicas
                </button>
                <button type="button" data-donation-tab="patrocinio" class="donation-tab-btn flex-1 min-w-[110px] py-2.5 px-3 text-xs sm:text-sm font-bold rounded-xl text-slate-500 hover:text-slate-800 transition-all">
                    Patrocínio
                </button>
            </div>

            <!-- ABA: Doar Valores (PIX) -->
            <div id="donation-pix" class="donation-tab-content bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm space-y-6">
                <div class="text-center space-y-2">
                    <div class="w-14 h-14 mx-auto rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                        <i data-lucide="qr-code" class="w-7 h-7"></i>
                    </div>
                    <h3 class="text-xl font-extrabold text-slate-900">Doação via PIX</h3>
                    <p class="text-sm text-slate-600 max-w-md mx-auto">Qualquer valor ajuda a manter nossos mutirões de saúde, educação, beleza e alimentação ativos em Palhoça.</p>
                </div>

                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row items-center justify-between gap-3">
                    <div class="text-center sm:text-left">
                        <p class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Chave PIX (E-mail)</p>
                        <p id="pixKeyText" class="text-sm sm:text-base font-extrabold text-slate-900 select-all">doacoes@conexaosocialpalhoca.org.br</p>
                    </div>
                    <button type="button" id="copyPixBtn" class="inline-flex items-center gap-2 px-5 py-2.5 bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-sm transition-all active:scale-95 whitespace-nowrap">
                        <i data-lucide="copy" class="w-4 h-4"></i> Copiar Chave PIX
                    </button>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-center">
                    <div class="bg-emerald-50/60 border border-emerald-100 rounded-2xl p-4">
                        <p class="text-lg font-black text-emerald-700">R$ 25</p>
                        <p class="text-xs text-slate-600 mt-1">Ajuda com kits de higiene e lanche comunitário</p>
                    </div>
                    <div class="bg-sky-50/60 border border-sky-100 rounded-2xl p-4">
                        <p class="text-lg font-black text-sky-700">R$ 60</p>
                        <p class="text-xs text-slate-600 mt-1">Contribui com material escolar e reforço</p>
                    </div>
                    <div class="bg-amber-50/60 border border-amber-100 rounded-2xl p-4">
                        <p class="text-lg font-black text-amber-700">R$ 120</p>
                        <p class="text-xs text-slate-600 mt-1">Garante uma cesta básica completa para uma família</p>
                    </div>
                </div>
            </div>

            <!-- ABA: Doações Físicas -->
            <div id="donation-fisicas" class="donation-tab-content hidden bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm space-y-6">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm text-slate-700">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                        <h4 class="font-bold text-slate-900 mb-2">Itens aceitos</h4>
                        <ul class="space-y-1 text-xs">
                            <li>• Alimentos não perecíveis e cestas básicas</li>
                            <li>• Roupas, calçados e cobertores em bom estado</li>
                            <li>• Produtos de higiene pessoal e limpeza</li>
                            <li>• Material escolar e livros infantis</li>
                        </ul>
                    </div>
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                        <h4 class="font-bold text-slate-900 mb-2">Pontos de coleta</h4>
                        <ul class="space-y-1 text-xs">
                            <li>• <strong>Centro:</strong> Praça XV de Novembro (Sede Comunitária)</li>
                            <li>• <strong>Pedra Branca:</strong> Passeio Pedra Branca (Ponto Solidário)</li>
                            <li>• <strong>Pagani:</strong> Parque da Cidade (Apoio Social)</li>
                        </ul>
                    </div>
                </div>

                <!-- Formulário de Descrição de Doação Física e Contato -->
                <form id="physicalDonationForm" class="bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-4">
                    <div>
                        <h4 class="font-bold text-slate-900 text-sm">Descrever Doação e Falar com a Equipe</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Conte o que você deseja doar para combinarmos a entrega ou coleta.</p>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input type="text" id="donName" required placeholder="Seu nome *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        <input type="tel" id="donPhone" required placeholder="WhatsApp / Telefone *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        <select id="donNeighborhood" required class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <option value="Centro">Centro</option>
                            <option value="Pedra Branca">Pedra Branca</option>
                            <option value="Pagani">Pagani</option>
                            <option value="Ponte do Imaruim">Ponte do Imaruim</option>
                            <option value="Barra do Aririú">Barra do Aririú</option>
                            <option value="Passa Vinte">Passa Vinte</option>
                            <option value="Bela Vista">Bela Vista</option>
                            <option value="Aririú">Aririú</option>
                            <option value="Pinheira">Pinheira</option>
                        </select>
                        <select id="donType" required class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <option value="Alimentos">Alimentos / Cesta Básica</option>
                            <option value="Roupas e Calçados">Roupas e Calçados</option>
                            <option value="Higiene e Limpeza">Higiene e Limpeza</option>
                            <option value="Material Escolar">Material Escolar / Livros</option>
                            <option value="Outros">Outros itens</option>
                        </select>
                    </div>
                    <textarea id="donDescription" required rows="3" placeholder="Descreva a doação (ex.: 2 cestas básicas, 1 saco de roupas infantis tamanho 6-8) *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>

                    <div id="donSuccessMsg" class="hidden bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-semibold px-4 py-3 rounded-xl">
                        Doação registrada! Você também pode enviar os detalhes direto no WhatsApp da equipe.
                    </div>

                    <div class="flex flex-col sm:flex-row gap-2.5">
                        <button type="submit" class="flex-1 py-3 bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-sm transition-all active:scale-95">
                            Registrar e Falar com a Equipe
                        </button>
                        <button type="button" id="donWhatsAppBtn" class="inline-flex items-center justify-center gap-2 px-5 py-3 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-sm transition-all active:scale-95">
                            <i data-lucide="message-circle" class="w-4 h-4"></i> Chamar no WhatsApp
                        </button>
                    </div>
                </form>
            </div>

            <!-- ABA: Patrocínio -->
            <div id="donation-patrocinio" class="donation-tab-content hidden bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-sm space-y-6">
                <div class="text-center space-y-2">
                    <div class="w-14 h-14 mx-auto rounded-2xl bg-ocean-50 text-ocean-600 flex items-center justify-center">
                        <i data-lucide="building-2" class="w-7 h-7"></i>
                    </div>
                    <h3 class="text-xl font-extrabold text-slate-900">Seja uma Empresa Patrocinadora</h3>
                    <p class="text-sm text-slate-600 max-w-lg mx-auto">Empresas e comércios locais podem patrocinar ações específicas, fornecer estrutura ou apoiar com insumos e cestas básicas.</p>
                </div>

                <form id="sponsorshipForm" class="bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <input type="text" id="sponCompany" required placeholder="Nome da empresa / marca *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500">
                        <input type="text" id="sponContact" required placeholder="Nome do responsável *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500">
                        <input type="tel" id="sponPhone" required placeholder="WhatsApp / Telefone *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500">
                        <input type="email" id="sponEmail" placeholder="E-mail corporativo" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500">
                    </div>
                    <textarea id="sponMessage" required rows="3" placeholder="Como sua empresa gostaria de patrocinar ou apoiar? *" class="w-full px-3.5 py-2.5 bg-white border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500"></textarea>

                    <div id="sponSuccessMsg" class="hidden bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-semibold px-4 py-3 rounded-xl">
                        Proposta de patrocínio enviada! Nossa equipe entrará em contato para conversar.
                    </div>

                    <button type="submit" class="w-full py-3 bg-ocean-600 hover:bg-ocean-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-sm transition-all active:scale-95">
                        Enviar Proposta de Patrocínio
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Modal de Login / PIN do Administrador -->
    <div id="pinModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 animate-fade-in">
            <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-2.5">
                    <div class="w-10 h-10 rounded-xl bg-slate-900 text-warm-400 flex items-center justify-center">
                        <i data-lucide="lock" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-slate-900">Acesso Restrito</h3>
                        <p class="text-xs text-slate-500">Área exclusiva do ADM</p>
                    </div>
                </div>
                <button type="button" onclick="window.closePinModal()" class="p-2 text-slate-400 hover:text-slate-600 rounded-xl">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="pinForm" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wide text-slate-500 mb-1.5">Digite o PIN do Administrador</label>
                    <input type="password" id="adminPinInput" required placeholder="••••" class="w-full px-4 py-3 text-center tracking-widest text-lg font-bold bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <p id="pinErrorMsg" class="hidden text-xs font-semibold text-rose-600 mt-1.5">PIN incorreto. Tente novamente.</p>
                </div>
                <button type="submit" class="w-full py-3 bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl transition-all active:scale-95">
                    Entrar no Painel ADM
                </button>
                <p class="text-[11px] text-center text-slate-400">PIN de demonstração: <strong>1234</strong></p>
            </form>
        </div>
    </div>

    <!-- Modal do Painel do Administrador -->
    <div id="adminModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-3 sm:p-6">
        <div class="bg-slate-50 rounded-3xl max-w-4xl w-full max-h-[92vh] flex flex-col shadow-2xl border border-slate-200 overflow-hidden animate-fade-in">
            <!-- Cabeçalho do Painel ADM -->
            <div class="bg-slate-900 text-white px-6 py-4 flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-white/10 flex items-center justify-center text-warm-400">
                        <i data-lucide="shield-check" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-sm sm:text-base">Painel do Administrador</h3>
                        <p class="text-[11px] text-slate-300">Somente o ADM pode alterar os contadores e gerenciar o site</p>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" id="logoutAdminBtn" class="px-3 py-1.5 bg-white/10 hover:bg-white/20 text-xs font-semibold rounded-lg transition-colors">Sair</button>
                    <button type="button" onclick="window.closeAdminModal()" class="p-1.5 text-slate-300 hover:text-white rounded-lg">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <!-- Abas do Painel ADM -->
            <div class="bg-white border-b border-slate-200 px-4 sm:px-6 flex gap-2 overflow-x-auto">
                <button type="button" data-admin-tab="counter" class="admin-tab-btn py-3 px-4 text-xs sm:text-sm font-bold border-b-2 border-brand-600 text-brand-700 whitespace-nowrap">
                    Contadores (Desde o Início)
                </button>
                <button type="button" data-admin-tab="volunteers" class="admin-tab-btn py-3 px-4 text-xs sm:text-sm font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap inline-flex items-center gap-1.5">
                    Voluntários Inscritos
                    <span id="adminVolBadge" class="bg-slate-200 text-slate-700 text-[10px] font-bold px-2 py-0.5 rounded-full">0</span>
                </button>
                <button type="button" data-admin-tab="events" class="admin-tab-btn py-3 px-4 text-xs sm:text-sm font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 whitespace-nowrap">
                    Gerenciar Eventos
                </button>
            </div>

            <!-- Conteúdo com scroll -->
            <div class="p-6 overflow-y-auto flex-1">
                <!-- ABA 1: Controle dos Contadores (Desde o Início) -->
                <div id="tab-counter" class="admin-tab-content space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <!-- Card Controle: Pessoas Atendidas -->
                        <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
                            <div class="text-center pb-3 border-b border-slate-100">
                                <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Pessoas Atendidas (Desde o Início)</p>
                                <p id="adminCurrentCount" class="text-5xl font-black text-brand-600 tabular-nums">0</p>
                            </div>
                            <div class="grid grid-cols-4 gap-2">
                                <button onclick="window.updateCounterByDelta('peopleServed', 1, 'Pessoas atendidas (+1)')" class="py-2.5 bg-brand-50 hover:bg-brand-100 text-brand-700 font-extrabold rounded-xl border border-brand-200 transition-all active:scale-95">+1</button>
                                <button onclick="window.updateCounterByDelta('peopleServed', 5, 'Pessoas atendidas (+5)')" class="py-2.5 bg-brand-50 hover:bg-brand-100 text-brand-700 font-extrabold rounded-xl border border-brand-200 transition-all active:scale-95">+5</button>
                                <button onclick="window.updateCounterByDelta('peopleServed', 10, 'Pessoas atendidas (+10)')" class="py-2.5 bg-brand-50 hover:bg-brand-100 text-brand-700 font-extrabold rounded-xl border border-brand-200 transition-all active:scale-95">+10</button>
                                <button onclick="window.updateCounterByDelta('peopleServed', 50, 'Pessoas atendidas (+50)')" class="py-2.5 bg-brand-50 hover:bg-brand-100 text-brand-700 font-extrabold rounded-xl border border-brand-200 transition-all active:scale-95">+50</button>
                            </div>
                            <div class="flex gap-2">
                                <input type="number" id="customCountInput" min="0" placeholder="Valor exato total..." class="flex-1 px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                                <button id="setExactBtn" class="px-4 py-2.5 bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold rounded-xl transition-colors whitespace-nowrap">Salvar Novo Total</button>
                            </div>
                            <input type="text" id="updateNoteInput" placeholder="Observação opcional (ex.: Mutirão Centro)" class="w-full px-3.5 py-2 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-brand-500">
                        </div>

                        <!-- Card Controle: Voluntários Cadastrados -->
                        <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
                            <div class="text-center pb-3 border-b border-slate-100">
                                <p class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Voluntários (Desde o Início)</p>
                                <p id="adminCurrentVolunteers" class="text-5xl font-black text-ocean-600 tabular-nums">0</p>
                            </div>
                            <div class="grid grid-cols-4 gap-2">
                                <button onclick="window.updateCounterByDelta('volunteersTotal', 1, 'Voluntários (+1)')" class="py-2.5 bg-ocean-50 hover:bg-ocean-100 text-ocean-700 font-extrabold rounded-xl border border-ocean-200 transition-all active:scale-95">+1</button>
                                <button onclick="window.updateCounterByDelta('volunteersTotal', 5, 'Voluntários (+5)')" class="py-2.5 bg-ocean-50 hover:bg-ocean-100 text-ocean-700 font-extrabold rounded-xl border border-ocean-200 transition-all active:scale-95">+5</button>
                                <button onclick="window.updateCounterByDelta('volunteersTotal', 10, 'Voluntários (+10)')" class="py-2.5 bg-ocean-50 hover:bg-ocean-100 text-ocean-700 font-extrabold rounded-xl border border-ocean-200 transition-all active:scale-95">+10</button>
                                <button onclick="window.updateCounterByDelta('volunteersTotal', 50, 'Voluntários (+50)')" class="py-2.5 bg-ocean-50 hover:bg-ocean-100 text-ocean-700 font-extrabold rounded-xl border border-ocean-200 transition-all active:scale-95">+50</button>
                            </div>
                            <div class="flex gap-2">
                                <input type="number" id="customVolInput" min="0" placeholder="Valor exato total..." class="flex-1 px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-ocean-500">
                                <button id="setExactVolBtn" class="px-4 py-2.5 bg-ocean-700 hover:bg-ocean-800 text-white text-xs font-bold rounded-xl transition-colors whitespace-nowrap">Salvar Novo Total</button>
                            </div>
                            <input type="text" id="updateVolNoteInput" placeholder="Observação opcional (ex.: Novos voluntários)" class="w-full px-3.5 py-2 bg-slate-50 border border-slate-200 rounded-xl text-xs focus:outline-none focus:ring-2 focus:ring-ocean-500">
                        </div>
                    </div>

                    <!-- Histórico Recente -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="px-6 py-3.5 border-b border-slate-100 flex items-center justify-between">
                            <h4 class="font-bold text-slate-900 text-sm">Histórico Recente de Alterações nos Contadores</h4>
                            <span class="text-xs text-slate-400">Últimas 20 ações</span>
                        </div>
                        <div id="logsList" class="divide-y divide-slate-100 max-h-60 overflow-y-auto">
                            <!-- Preenchido via JS -->
                        </div>
                    </div>
                </div>

                <!-- ABA 2: Voluntários Inscritos -->
                <div id="tab-volunteers" class="admin-tab-content hidden space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
                        <div>
                            <h4 class="font-bold text-slate-900">Formulários Recebidos</h4>
                            <p class="text-xs text-slate-500">Total de <strong id="volReceivedCount">0</strong> pessoas inscritas pelo formulário do site.</p>
                        </div>
                        <button id="copyVolunteersBtn" class="inline-flex items-center justify-center gap-2 px-4 py-2 bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold rounded-xl transition-colors">
                            <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                            Copiar Lista de Voluntários
                        </button>
                    </div>

                    <div id="volunteersList" class="space-y-3">
                        <!-- Preenchido via JS -->
                    </div>
                </div>

                <!-- ABA 3: Gerenciar Eventos -->
                <div id="tab-events" class="admin-tab-content hidden space-y-6">
                    <form id="adminEventForm" class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
                        <div class="flex items-center justify-between">
                            <h4 id="eventFormTitle" class="font-bold text-slate-900">Novo Evento / Ação Social</h4>
                            <button type="button" id="cancelEditBtn" class="hidden text-xs font-semibold text-rose-600 hover:underline">Cancelar edição</button>
                        </div>
                        <input type="hidden" id="editEventId">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <input type="text" id="evTitle" required placeholder="Título da ação *" class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <select id="evCategory" required class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                                <option value="Assistência Social">Assistência Social</option>
                                <option value="Saúde">Saúde</option>
                                <option value="Educação">Educação</option>
                                <option value="Esporte & Lazer">Esporte & Lazer</option>
                                <option value="Alimentação">Alimentação</option>
                            </select>
                            <select id="evNeighborhood" required class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                                <option value="Centro">Centro</option>
                                <option value="Pedra Branca">Pedra Branca</option>
                                <option value="Pagani">Pagani</option>
                                <option value="Ponte do Imaruim">Ponte do Imaruim</option>
                                <option value="Barra do Aririú">Barra do Aririú</option>
                                <option value="Passa Vinte">Passa Vinte</option>
                                <option value="Bela Vista">Bela Vista</option>
                                <option value="Aririú">Aririú</option>
                                <option value="Pinheira">Pinheira</option>
                            </select>
                            <input type="text" id="evLocation" required placeholder="Local / Endereço *" class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <input type="date" id="evDate" required class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                            <input type="time" id="evTime" required class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500">
                        </div>
                        <textarea id="evDescription" required rows="2" placeholder="Descrição da ação social *" class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>
                        <div class="flex justify-end">
                            <button type="submit" id="saveEventBtn" class="px-6 py-2.5 bg-brand-600 hover:bg-brand-700 text-white text-sm font-bold rounded-xl shadow-sm transition-all">
                                Publicar Evento
                            </button>
                        </div>
                    </form>

                    <!-- Lista de Eventos Existentes -->
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="px-6 py-4 border-b border-slate-100">
                            <h4 class="font-bold text-slate-900">Eventos Cadastrados</h4>
                        </div>
                        <div id="adminEventsList" class="divide-y divide-slate-100">
                            <!-- Preenchido via JS -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast de Feedback -->
    <div id="toast" class="fixed bottom-5 right-5 z-[60] hidden items-center gap-3 bg-slate-900 text-white px-5 py-3.5 rounded-xl shadow-xl text-sm font-medium animate-fade-in">
        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
        <span id="toastMessage">Ação concluída!</span>
    </div>

    <!-- Firebase SDK & Lógica da Aplicação -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import {
            getFirestore, doc, getDoc, setDoc, updateDoc, deleteDoc, addDoc,
            collection, onSnapshot, increment, serverTimestamp
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Configuração do ambiente
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'conexao-social-palhoca';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

        let db = null;
        let auth = null;
        let currentUser = null;
        let currentPeopleServed = 0;
        let currentVolunteersTotal = 0;
        let eventsData = [];
        let logsData = [];
        let volunteersData = [];
        let isAdminAuthenticated = false;
        let map = null;
        let mapMarkers = [];

        // Coordenadas aproximadas dos bairros de Palhoça - SC
        const neighborhoodCoords = {
            'Centro': [-27.6455, -48.6696],
            'Pedra Branca': [-27.6256, -48.6806],
            'Pagani': [-27.6388, -48.6743],
            'Ponte do Imaruim': [-27.6272, -48.6606],
            'Barra do Aririú': [-27.6742, -48.6478],
            'Passa Vinte': [-27.6328, -48.6694],
            'Bela Vista': [-27.6619, -48.6789],
            'Aririú': [-27.6667, -48.6667],
            'Pinheira': [-27.8789, -48.5906]
        };

        function initMap() {
            const mapEl = document.getElementById('eventsMap');
            if (!mapEl || map || typeof L === 'undefined') return;
            map = L.map('eventsMap').setView([-27.6455, -48.6696], 12);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; OpenStreetMap contributors',
                maxZoom: 18
            }).addTo(map);
        }

        function updateMapMarkers(filteredEvents) {
            if (!map) initMap();
            if (!map) return;

            mapMarkers.forEach(m => map.removeLayer(m));
            mapMarkers = [];

            const counterEl = document.getElementById('mapCounterText');
            if (counterEl) {
                counterEl.textContent = filteredEvents.length === 1
                    ? 'Mostrando 1 local'
                    : `Mostrando ${filteredEvents.length} locais`;
            }

            const bounds = [];
            filteredEvents.forEach((ev, idx) => {
                const base = neighborhoodCoords[ev.neighborhood] || [-27.6455, -48.6696];
                // Pequeno deslocamento para não sobrepor marcadores no mesmo bairro
                const jitterLat = (idx % 3 - 1) * 0.0012;
                const jitterLng = (Math.floor(idx / 3) % 3 - 1) * 0.0012;
                const latLng = [base[0] + jitterLat, base[1] + jitterLng];
                bounds.push(latLng);

                const marker = L.marker(latLng).addTo(map);
                marker.bindPopup(`
                    <div class="font-sans min-w-[200px]">
                        <span class="inline-block text-[10px] font-bold uppercase tracking-wider text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-full mb-1">${ev.category}</span>
                        <h4 class="font-bold text-slate-900 text-sm leading-snug mb-1">${ev.title}</h4>
                        <p class="text-xs text-slate-600 mb-1"><strong>${ev.neighborhood}</strong> • ${ev.location}</p>
                        <p class="text-xs text-slate-500 mb-2">${formatDate(ev.date)} às ${ev.time}</p>
                        <a href="#seja-voluntario" class="inline-block text-xs font-bold text-white bg-emerald-600 hover:bg-emerald-700 px-3 py-1.5 rounded-lg">Quero ser Voluntário</a>
                    </div>
                `);
                mapMarkers.push(marker);
            });

            if (bounds.length > 0) {
                map.fitBounds(bounds, { padding: [40, 40], maxZoom: 14 });
            } else {
                map.setView([-27.6455, -48.6696], 12);
            }
        }

        // Dados iniciais padrão (caso o banco esteja vazio)
        const seedEvents = [
            {
                title: 'Mutirão de Saúde e Prevenção',
                category: 'Saúde',
                neighborhood: 'Ponte do Imaruim',
                location: 'Salão Comunitário da Ponte do Imaruim',
                date: '2027-01-16',
                time: '08:30',
                description: 'Aferição de pressão, testes rápidos e orientações nutricionais gratuitas para a comunidade.',
                volunteers: 18
            },
            {
                title: 'Distribuição de Cestas Básicas',
                category: 'Alimentação',
                neighborhood: 'Pagani',
                location: 'Praça próxima ao Parque da Cidade',
                date: '2027-01-23',
                time: '09:30',
                description: 'Entrega de alimentos e arrecadação drive-thru para famílias cadastradas no bairro.',
                volunteers: 24
            },
            {
                title: 'Reforço Escolar Comunitário',
                category: 'Educação',
                neighborhood: 'Pedra Branca',
                location: 'Centro Educacional Comunitário',
                date: '2027-01-30',
                time: '14:00',
                description: 'Aulas gratuitas de Matemática e Português para estudantes do ensino fundamental.',
                volunteers: 12
            },
            {
                title: 'Manhã de Lazer e Esporte',
                category: 'Esporte & Lazer',
                neighborhood: 'Bela Vista',
                location: 'Quadra Poliesportiva do Bela Vista',
                date: '2027-02-06',
                time: '09:00',
                description: 'Atividades recreativas, futebol e oficina de artes para crianças e adolescentes.',
                volunteers: 15
            }
        ];

        const categoryBadges = {
            'Saúde': 'bg-rose-50 text-rose-700 border-rose-200',
            'Educação': 'bg-blue-50 text-blue-700 border-blue-200',
            'Assistência Social': 'bg-purple-50 text-purple-700 border-purple-200',
            'Esporte & Lazer': 'bg-amber-50 text-amber-700 border-amber-200',
            'Alimentação': 'bg-emerald-50 text-emerald-700 border-emerald-200'
        };

        // Toast
        let toastTimer;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMessage').textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3500);
        }

        function formatDate(d) {
            if (!d) return '';
            const parts = d.split('-');
            return parts.length === 3 ? `${parts[2]}/${parts[1]}/${parts[0]}` : d;
        }

        function formatTimeAgo(isoStr) {
            if (!isoStr) return 'Agora mesmo';
            const dt = new Date(isoStr);
            if (isNaN(dt.getTime())) return 'Recentemente';
            return dt.toLocaleString('pt-BR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' });
        }

        // Atualizar interface dos contadores
        function renderStats() {
            document.getElementById('heroPeopleServed').textContent = currentPeopleServed.toLocaleString('pt-BR');
            document.getElementById('heroVolunteersTotal').textContent = currentVolunteersTotal.toLocaleString('pt-BR');
            document.getElementById('adminCurrentCount').textContent = currentPeopleServed.toLocaleString('pt-BR');
            document.getElementById('adminCurrentVolunteers').textContent = currentVolunteersTotal.toLocaleString('pt-BR');

            const totalEvents = eventsData.length;
            const uniqueBairros = new Set(eventsData.map(ev => ev.neighborhood)).size;

            document.getElementById('statEvents').textContent = totalEvents;
            document.getElementById('statVolunteers').textContent = currentVolunteersTotal.toLocaleString('pt-BR');
            document.getElementById('statNeighborhoods').textContent = uniqueBairros;
        }

        // Renderizar Voluntários Inscritos no Painel Admin
        function renderVolunteers() {
            const list = document.getElementById('volunteersList');
            const badge = document.getElementById('adminVolBadge');
            const countEl = document.getElementById('volReceivedCount');
            badge.textContent = volunteersData.length;
            countEl.textContent = volunteersData.length;

            if (volunteersData.length === 0) {
                list.innerHTML = '<div class="bg-white rounded-2xl p-8 text-center text-sm text-slate-500 border border-slate-200">Nenhum voluntário inscrito ainda.</div>';
                return;
            }

            const statusColors = {
                'Novo': 'bg-blue-50 text-blue-700 border-blue-200',
                'Em contato': 'bg-amber-50 text-amber-700 border-amber-200',
                'Aprovado': 'bg-emerald-50 text-emerald-700 border-emerald-200'
            };

            const sorted = [...volunteersData].sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0));
            list.innerHTML = sorted.map(v => {
                const digits = (v.phone || '').replace(/\D/g, '');
                const waNumber = digits.startsWith('55') ? digits : `55${digits}`;
                const stClass = statusColors[v.status] || statusColors['Novo'];
                return `
                <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-3">
                    <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-2">
                        <div>
                            <div class="flex items-center gap-2 flex-wrap">
                                <h5 class="font-bold text-slate-900">${v.name}</h5>
                                <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full border ${stClass}">${v.status || 'Novo'}</span>
                            </div>
                            <p class="text-xs text-slate-500 mt-0.5">${v.neighborhood} • ${v.area} • ${formatTimeAgo(v.createdAt)}</p>
                        </div>
                        <div class="flex items-center gap-2 flex-wrap">
                            <a href="https://wa.me/${waNumber}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg">
                                WhatsApp
                            </a>
                            <button onclick="window.deleteVolunteer('${v.id}')" class="px-2.5 py-1.5 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold rounded-lg">Excluir</button>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs text-slate-600 bg-slate-50 p-3 rounded-xl border border-slate-100">
                        <div><strong>Tel:</strong> ${v.phone}</div>
                        <div><strong>E-mail:</strong> ${v.email || 'Não informado'}</div>
                        <div><strong>Disponib.:</strong> ${(v.availability || []).join(', ') || 'Não informada'}</div>
                    </div>
                    ${v.message ? `<p class="text-xs text-slate-600 italic">"${v.message}"</p>` : ''}
                    <div class="flex items-center gap-2 pt-1 flex-wrap">
                        <span class="text-[11px] font-semibold text-slate-500">Alterar status:</span>
                        <button onclick="window.setVolunteerStatus('${v.id}', 'Novo')" class="px-2.5 py-1 text-[11px] font-semibold rounded-lg border border-blue-200 bg-blue-50 text-blue-700 hover:bg-blue-100">Novo</button>
                        <button onclick="window.setVolunteerStatus('${v.id}', 'Em contato')" class="px-2.5 py-1 text-[11px] font-semibold rounded-lg border border-amber-200 bg-amber-50 text-amber-700 hover:bg-amber-100">Em contato</button>
                        <button onclick="window.setVolunteerStatus('${v.id}', 'Aprovado')" class="px-2.5 py-1 text-[11px] font-semibold rounded-lg border border-emerald-200 bg-emerald-50 text-emerald-700 hover:bg-emerald-100">Aprovado</button>
                    </div>
                </div>
                `;
            }).join('');
        }

        // Renderizar Mural Público de Eventos
        function renderEvents() {
            const grid = document.getElementById('eventsGrid');
            const emptyState = document.getElementById('emptyState');
            const q = document.getElementById('searchInput').value.trim().toLowerCase();
            const nb = document.getElementById('neighborhoodFilter').value;
            const cat = document.getElementById('categoryFilter').value;

            const filtered = eventsData.filter(ev => {
                const matchQ = !q || ev.title.toLowerCase().includes(q) || ev.description.toLowerCase().includes(q) || ev.location.toLowerCase().includes(q);
                const matchNb = !nb || ev.neighborhood === nb;
                const matchCat = !cat || ev.category === cat;
                return matchQ && matchNb && matchCat;
            });

            grid.innerHTML = '';
            if (filtered.length === 0) {
                grid.classList.add('hidden');
                emptyState.classList.remove('hidden');
                updateMapMarkers([]);
                return;
            }
            grid.classList.remove('hidden');
            emptyState.classList.add('hidden');
            updateMapMarkers(filtered);

            filtered.forEach(ev => {
                const badge = categoryBadges[ev.category] || 'bg-slate-100 text-slate-700 border-slate-200';
                const card = document.createElement('article');
                card.className = 'bg-white rounded-2xl border border-slate-200/80 shadow-sm hover:shadow-lg transition-all flex flex-col p-6 animate-fade-in';
                card.innerHTML = `
                    <div class="flex items-center justify-between gap-2 mb-3">
                        <span class="text-xs font-semibold px-2.5 py-1 rounded-full border ${badge}">${ev.category}</span>
                        <span class="inline-flex items-center gap-1 text-xs font-medium text-slate-500">
                            <i data-lucide="map-pin" class="w-3.5 h-3.5 text-brand-600"></i> ${ev.neighborhood}
                        </span>
                    </div>
                    <h3 class="text-lg font-bold text-slate-900 mb-2 leading-snug">${ev.title}</h3>
                    <p class="text-sm text-slate-600 mb-4 flex-1">${ev.description}</p>
                    <div class="bg-slate-50 rounded-xl p-3 border border-slate-100 text-xs text-slate-600 space-y-1.5 mb-4">
                        <div class="flex items-center gap-2"><i data-lucide="calendar" class="w-3.5 h-3.5 text-slate-400"></i> <strong>${formatDate(ev.date)}</strong> às <strong>${ev.time}</strong></div>
                        <div class="flex items-center gap-2"><i data-lucide="navigation" class="w-3.5 h-3.5 text-slate-400"></i> ${ev.location}</div>
                    </div>
                    <div class="flex items-center justify-between gap-3 pt-1">
                        <span class="text-xs font-semibold text-slate-600 flex items-center gap-1.5">
                            <i data-lucide="users" class="w-4 h-4 text-brand-600"></i>
                            <strong class="text-slate-900">${ev.volunteers || 0}</strong> voluntários
                        </span>
                        <button onclick="window.joinEvent('${ev.id}')" class="px-4 py-2 bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold rounded-xl shadow-sm transition-all active:scale-95">
                            Quero ser Voluntário
                        </button>
                    </div>
                `;
                grid.appendChild(card);
            });
            lucide.createIcons();
        }

        // Renderizar Lista no Painel Admin
        function renderAdminEvents() {
            const list = document.getElementById('adminEventsList');
            if (eventsData.length === 0) {
                list.innerHTML = '<div class="p-6 text-center text-sm text-slate-500">Nenhum evento cadastrado.</div>';
                return;
            }
            list.innerHTML = eventsData.map(ev => `
                <div class="p-4 sm:px-6 flex flex-col sm:flex-row sm:items-center justify-between gap-3 hover:bg-slate-50">
                    <div>
                        <p class="font-bold text-slate-900 text-sm">${ev.title}</p>
                        <p class="text-xs text-slate-500">${ev.neighborhood} • ${formatDate(ev.date)} às ${ev.time} • ${ev.volunteers || 0} voluntários</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="window.editEvent('${ev.id}')" class="px-3 py-1.5 text-xs font-semibold bg-ocean-50 text-ocean-700 hover:bg-ocean-100 rounded-lg">Editar</button>
                        <button onclick="window.deleteEvent('${ev.id}')" class="px-3 py-1.5 text-xs font-semibold bg-rose-50 text-rose-700 hover:bg-rose-100 rounded-lg">Excluir</button>
                    </div>
                </div>
            `).join('');
        }

        // Renderizar Histórico de Atualizações
        function renderLogs() {
            const list = document.getElementById('logsList');
            if (logsData.length === 0) {
                list.innerHTML = '<div class="p-6 text-center text-sm text-slate-500">Nenhuma atualização registrada ainda.</div>';
                return;
            }
            const sorted = [...logsData].sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0)).slice(0, 20);
            list.innerHTML = sorted.map(log => `
                <div class="p-4 sm:px-6 flex items-center justify-between gap-4">
                    <div>
                        <p class="text-sm font-semibold text-slate-800">${log.note || 'Atualização do contador'}</p>
                        <p class="text-xs text-slate-400">${formatTimeAgo(log.timestamp)}</p>
                    </div>
                    <div class="text-right">
                        <span class="inline-block text-xs font-bold px-2.5 py-1 rounded-full ${log.delta >= 0 ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-700'}">
                            ${log.delta >= 0 ? '+' : ''}${log.delta}
                        </span>
                        <p class="text-[11px] text-slate-500 mt-0.5">Total: ${log.newValue}</p>
                    </div>
                </div>
            `).join('');
        }

        // Funções Globais (acessíveis pelos botões)
        window.updateCounterByDelta = async function(field, delta, note) {
            if (!isAdminAuthenticated) {
                showToast('Acesso restrito: apenas o ADM pode alterar os números.');
                return;
            }
            const current = field === 'volunteersTotal' ? currentVolunteersTotal : currentPeopleServed;
            const newValue = Math.max(0, current + delta);
            await persistCounter(field, newValue, delta, note);
        };

        async function persistCounter(field, newValue, delta, note) {
            if (!isAdminAuthenticated) {
                showToast('Acesso restrito: faça login como ADM para salvar.');
                return;
            }
            const nowIso = new Date().toISOString();
            const label = field === 'volunteersTotal' ? 'Voluntários' : 'Pessoas atendidas';
            try {
                if (db && currentUser) {
                    const statsRef = doc(db, 'artifacts', appId, 'public', 'data', 'stats', 'main');
                    await setDoc(statsRef, { [field]: newValue, updatedAt: nowIso }, { merge: true });
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'logs'), {
                        field, delta, newValue, note: note || `${label} atualizado`, timestamp: nowIso, createdAtMs: Date.now()
                    });
                } else {
                    if (field === 'volunteersTotal') currentVolunteersTotal = newValue;
                    else currentPeopleServed = newValue;
                    logsData.unshift({ field, delta, newValue, note: note || `${label} atualizado`, timestamp: nowIso, createdAtMs: Date.now() });
                    document.getElementById('lastUpdateText').textContent = `Última atualização: ${formatTimeAgo(nowIso)}`;
                    renderStats();
                    renderLogs();
                }
                showToast(`${label} atualizado para ${newValue.toLocaleString('pt-BR')}!`);
            } catch (err) {
                console.error(err);
                showToast('Erro ao salvar atualização.');
            }
        }

        window.setVolunteerStatus = async function(id, status) {
            try {
                if (db && currentUser) {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'volunteers', id), { status });
                } else {
                    const v = volunteersData.find(item => item.id === id);
                    if (v) v.status = status;
                    renderVolunteers();
                }
                showToast(`Status alterado para "${status}".`);
            } catch (err) {
                console.error(err);
                showToast('Erro ao atualizar status.');
            }
        };
        // Modais e Autenticação do ADM
        const ADMIN_PIN = '1234';

        document.getElementById('openAdminBtn').addEventListener('click', () => {
            if (isAdminAuthenticated) {
                document.getElementById('adminModal').classList.remove('hidden');
                document.getElementById('adminModal').classList.add('flex');
            } else {
                document.getElementById('pinErrorMsg').classList.add('hidden');
                document.getElementById('adminPinInput').value = '';
                document.getElementById('pinModal').classList.remove('hidden');
                document.getElementById('pinModal').classList.add('flex');
            }
        });

        document.getElementById('pinForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const pin = document.getElementById('adminPinInput').value.trim();
            if (pin === ADMIN_PIN) {
                isAdminAuthenticated = true;
                window.closePinModal();
                document.getElementById('adminModal').classList.remove('hidden');
                document.getElementById('adminModal').classList.add('flex');
                showToast('Bem-vindo ao Painel do Administrador!');
            } else {
                document.getElementById('pinErrorMsg').classList.remove('hidden');
            }
        });

        document.getElementById('logoutAdminBtn').addEventListener('click', () => {
            isAdminAuthenticated = false;
            window.closeAdminModal();
            showToast('Sessão administrativa encerrada.');
        });

        // Troca de abas do Painel ADM
        document.querySelectorAll('.admin-tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const target = btn.getAttribute('data-admin-tab');
                document.querySelectorAll('.admin-tab-btn').forEach(b => {
                    b.classList.remove('border-brand-600', 'text-brand-700');
                    b.classList.add('border-transparent', 'text-slate-500');
                });
                btn.classList.add('border-brand-600', 'text-brand-700');
                btn.classList.remove('border-transparent', 'text-slate-500');

                document.querySelectorAll('.admin-tab-content').forEach(c => c.classList.add('hidden'));
                document.getElementById(`tab-${target}`).classList.remove('hidden');
            });
        });

        window.closePinModal = () => {
            document.getElementById('pinModal').classList.add('hidden');
            document.getElementById('pinModal').classList.remove('flex');
        };
        window.closeAdminModal = () => {
            document.getElementById('adminModal').classList.add('hidden');
            document.getElementById('adminModal').classList.remove('flex');
        };

        // Inicializar Firebase
        async function initFirebase() {
            if (!firebaseConfig) {
                document.getElementById('connectionStatusText').textContent = 'Modo demonstração local (ativo)';
                currentPeopleServed = 1248;
                currentVolunteersTotal = 69;
                eventsData = seedEvents.map((e, idx) => ({ ...e, id: 'seed-' + idx }));
                logsData = [{ delta: 12, newValue: 1248, note: 'Ação inicial - Centro', timestamp: new Date().toISOString(), createdAtMs: Date.now() }];
                volunteersData = [{
                    id: 'seed-vol-1',
                    name: 'Ana Paula Oliveira',
                    phone: '(48) 99123-4567',
                    email: 'ana.paula@exemplo.com',
                    neighborhood: 'Pedra Branca',
                    area: 'Saúde e Bem-estar',
                    availability: ['Sábado', 'Manhã'],
                    message: 'Sou enfermeira e gostaria de ajudar nos mutirões.',
                    status: 'Novo',
                    createdAt: new Date().toISOString(),
                    createdAtMs: Date.now()
                }];
                document.getElementById('lastUpdateText').textContent = `Última atualização: ${formatTimeAgo(new Date().toISOString())}`;
                renderStats();
                renderEvents();
                renderAdminEvents();
                renderVolunteers();
                renderLogs();
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                currentUser = auth.currentUser;
                document.getElementById('connectionStatusText').textContent = 'Conectado em tempo real via Firebase';

                // Listener 1: Contadores (Pessoas Atendidas & Voluntários)
                const statsRef = doc(db, 'artifacts', appId, 'public', 'data', 'stats', 'main');
                const statsSnap = await getDoc(statsRef);
                if (!statsSnap.exists()) {
                    await setDoc(statsRef, { peopleServed: 1248, volunteersTotal: 69, updatedAt: new Date().toISOString() });
                }
                onSnapshot(statsRef, (snap) => {
                    if (snap.exists()) {
                        const data = snap.data();
                        currentPeopleServed = Number(data.peopleServed) || 0;
                        currentVolunteersTotal = Number(data.volunteersTotal) || 0;
                        document.getElementById('lastUpdateText').textContent = `Última atualização: ${formatTimeAgo(data.updatedAt)}`;
                        renderStats();
                    }
                }, (err) => console.error('Stats snapshot error:', err));

                // Listener 2: Eventos
                const eventsCol = collection(db, 'artifacts', appId, 'public', 'data', 'events');
                onSnapshot(eventsCol, async (snap) => {
                    if (snap.empty) {
                        for (const ev of seedEvents) {
                            await addDoc(eventsCol, ev);
                        }
                        return;
                    }
                    eventsData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                    renderEvents();
                    renderStats();
                    renderAdminEvents();
                }, (err) => console.error('Events snapshot error:', err));

                // Listener 3: Histórico de Logs
                const logsCol = collection(db, 'artifacts', appId, 'public', 'data', 'logs');
                onSnapshot(logsCol, (snap) => {
                    logsData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                    renderLogs();
                }, (err) => console.error('Logs snapshot error:', err));

                // Listener 4: Voluntários Inscritos
                const volCol = collection(db, 'artifacts', appId, 'public', 'data', 'volunteers');
                onSnapshot(volCol, (snap) => {
                    volunteersData = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                    renderVolunteers();
                }, (err) => console.error('Volunteers snapshot error:', err));

            } catch (error) {
                console.error('Firebase init error:', error);
                document.getElementById('connectionStatusText').textContent = 'Modo offline (erro na nuvem)';
            }
        }
        // Envio do Formulário de Voluntários
        document.getElementById('volunteerForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const avail = Array.from(document.querySelectorAll('input[name="volAvail"]:checked')).map(el => el.value);
            const payload = {
                name: document.getElementById('volName').value.trim(),
                phone: document.getElementById('volPhone').value.trim(),
                email: document.getElementById('volEmail').value.trim(),
                neighborhood: document.getElementById('volNeighborhood').value,
                area: document.getElementById('volArea').value,
                availability: avail,
                message: document.getElementById('volMessage').value.trim(),
                status: 'Novo',
                createdAt: new Date().toISOString(),
                createdAtMs: Date.now()
            };

            try {
                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'volunteers'), payload);
                } else {
                    volunteersData.unshift({ id: 'vol-' + Date.now(), ...payload });
                    renderVolunteers();
                }
                document.getElementById('volunteerForm').reset();
                const success = document.getElementById('volSuccessMsg');
                success.classList.remove('hidden');
                showToast('Inscrição de voluntário enviada com sucesso!');
                setTimeout(() => success.classList.add('hidden'), 8000);
            } catch (err) {
                console.error(err);
                showToast('Erro ao enviar inscrição. Tente novamente.');
            }
        });

        // Copiar lista de voluntários
        document.getElementById('copyVolunteersBtn').addEventListener('click', () => {
            if (volunteersData.length === 0) {
                showToast('Não há voluntários para copiar.');
                return;
            }
            const text = volunteersData.map(v => `${v.name} | ${v.phone} | ${v.neighborhood} | ${v.area} | Status: ${v.status || 'Novo'}`).join('\n');
            const ta = document.createElement('textarea');
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast('Lista de voluntários copiada!');
        });

        // Ajuste exato dos contadores
        document.getElementById('setExactBtn').addEventListener('click', async () => {
            const val = parseInt(document.getElementById('customCountInput').value, 10);
            if (isNaN(val) || val < 0) return;
            const note = document.getElementById('updateNoteInput').value.trim() || 'Ajuste manual (Pessoas Atendidas)';
            const delta = val - currentPeopleServed;
            await persistCounter('peopleServed', val, delta, note);
            document.getElementById('customCountInput').value = '';
            document.getElementById('updateNoteInput').value = '';
        });

        document.getElementById('setExactVolBtn').addEventListener('click', async () => {
            const val = parseInt(document.getElementById('customVolInput').value, 10);
            if (isNaN(val) || val < 0) return;
            const note = document.getElementById('updateVolNoteInput').value.trim() || 'Ajuste manual (Voluntários)';
            const delta = val - currentVolunteersTotal;
            await persistCounter('volunteersTotal', val, delta, note);
            document.getElementById('customVolInput').value = '';
            document.getElementById('updateVolNoteInput').value = '';
        });

        // Form Evento Admin
        document.getElementById('cancelEditBtn').addEventListener('click', () => {
            document.getElementById('adminEventForm').reset();
            document.getElementById('editEventId').value = '';
            document.getElementById('eventFormTitle').textContent = 'Novo Evento / Ação Social';
            document.getElementById('saveEventBtn').textContent = 'Publicar Evento';
            document.getElementById('cancelEditBtn').classList.add('hidden');
        });

        document.getElementById('adminEventForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const editId = document.getElementById('editEventId').value;
            const payload = {
                title: document.getElementById('evTitle').value.trim(),
                category: document.getElementById('evCategory').value,
                neighborhood: document.getElementById('evNeighborhood').value,
                location: document.getElementById('evLocation').value.trim(),
                date: document.getElementById('evDate').value,
                time: document.getElementById('evTime').value,
                description: document.getElementById('evDescription').value.trim()
            };

            if (editId) {
                if (db && currentUser) {
                    await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'events', editId), payload);
                } else {
                    const idx = eventsData.findIndex(item => item.id === editId);
                    if (idx !== -1) eventsData[idx] = { ...eventsData[idx], ...payload };
                    renderEvents(); renderAdminEvents(); renderStats();
                }
                showToast('Evento atualizado com sucesso!');
            } else {
                payload.volunteers = 0;
                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'events'), payload);
                } else {
                    eventsData.unshift({ id: 'ev-' + Date.now(), ...payload });
                    renderEvents(); renderAdminEvents(); renderStats();
                }
                showToast('Novo evento publicado com sucesso!');
            }

            document.getElementById('adminEventForm').reset();
            document.getElementById('editEventId').value = '';
            document.getElementById('eventFormTitle').textContent = 'Novo Evento / Ação Social';
            document.getElementById('saveEventBtn').textContent = 'Publicar Evento';
            document.getElementById('cancelEditBtn').classList.add('hidden');
        });

        // Abas da Seção Áreas de Atuação (Saúde, Beleza, Educação, Outros)
        document.querySelectorAll('.area-tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const target = btn.getAttribute('data-area-tab');
                document.querySelectorAll('.area-tab-btn').forEach(b => {
                    b.classList.remove('bg-brand-600', 'text-white', 'shadow-sm');
                    b.classList.add('bg-slate-100', 'text-slate-600');
                });
                btn.classList.add('bg-brand-600', 'text-white', 'shadow-sm');
                btn.classList.remove('bg-slate-100', 'text-slate-600');

                document.querySelectorAll('.area-tab-content').forEach(c => c.classList.add('hidden'));
                document.getElementById(`area-${target}`).classList.remove('hidden');
            });
        });

        // Abas da Seção de Doações (Valores / Físicas)
        document.querySelectorAll('.donation-tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const target = btn.getAttribute('data-donation-tab');
                document.querySelectorAll('.donation-tab-btn').forEach(b => {
                    b.classList.remove('bg-white', 'text-slate-900', 'shadow-sm');
                    b.classList.add('text-slate-500');
                });
                btn.classList.add('bg-white', 'text-slate-900', 'shadow-sm');
                btn.classList.remove('text-slate-500');

                document.querySelectorAll('.donation-tab-content').forEach(c => c.classList.add('hidden'));
                document.getElementById(`donation-${target}`).classList.remove('hidden');
            });
        });

        // Copiar Chave PIX
        document.getElementById('copyPixBtn').addEventListener('click', () => {
            const pixKey = document.getElementById('pixKeyText').textContent.trim();
            const ta = document.createElement('textarea');
            ta.value = pixKey;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast('Chave PIX copiada para a área de transferência!');
        });

        // Envio do Formulário de Doações Físicas
        const buildDonationWhatsAppUrl = (name, phone, neighborhood, type, desc) => {
            const teamPhone = '5548999999999'; // Substitua pelo WhatsApp real da equipe
            const text = `Olá! Gostaria de fazer uma doação física pelo Conexão Social Palhoça.%0A%0A*Nome:* ${encodeURIComponent(name)}%0A*Telefone:* ${encodeURIComponent(phone)}%0A*Bairro:* ${encodeURIComponent(neighborhood)}%0A*Categoria:* ${encodeURIComponent(type)}%0A*Descrição:* ${encodeURIComponent(desc)}`;
            return `https://wa.me/${teamPhone}?text=${text}`;
        };

        document.getElementById('physicalDonationForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const name = document.getElementById('donName').value.trim();
            const phone = document.getElementById('donPhone').value.trim();
            const neighborhood = document.getElementById('donNeighborhood').value;
            const type = document.getElementById('donType').value;
            const description = document.getElementById('donDescription').value.trim();

            const payload = {
                name, phone, neighborhood, type, description,
                createdAt: new Date().toISOString(),
                createdAtMs: Date.now()
            };

            try {
                if (db && currentUser) {
                    await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'donations'), payload);
                }
                document.getElementById('donSuccessMsg').classList.remove('hidden');
                showToast('Descrição da doação enviada para a equipe!');
                window.open(buildDonationWhatsAppUrl(name, phone, neighborhood, type, description), '_blank', 'noopener,noreferrer');
                document.getElementById('physicalDonationForm').reset();
            } catch (err) {
                console.error(err);
                showToast('Erro ao registrar doação. Tente novamente.');
            }
        });

        document.getElementById('donWhatsAppBtn').addEventListener('click', () => {
            const name = document.getElementById('donName').value.trim() || 'Visitante';
            const phone = document.getElementById('donPhone').value.trim() || 'Não informado';
            const neighborhood = document.getElementById('donNeighborhood').value;
            const type = document.getElementById('donType').value;
            const description = document.getElementById('donDescription').value.trim() || 'Gostaria de combinar uma doação física.';
            window.open(buildDonationWhatsAppUrl(name, phone, neighborhood, type, description), '_blank', 'noopener,noreferrer');
        });

        // Envio do Formulário de Patrocínio
        const sponForm = document.getElementById('sponsorshipForm');
        if (sponForm) {
            sponForm.addEventListener('submit', async (e) => {
                e.preventDefault();
                const company = document.getElementById('sponCompany').value.trim();
                const contact = document.getElementById('sponContact').value.trim();
                const phone = document.getElementById('sponPhone').value.trim();
                const email = document.getElementById('sponEmail').value.trim();
                const message = document.getElementById('sponMessage').value.trim();

                try {
                    if (db && currentUser) {
                        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'sponsorships'), {
                            company, contact, phone, email, message,
                            createdAt: new Date().toISOString(),
                            createdAtMs: Date.now()
                        });
                    }
                    document.getElementById('sponSuccessMsg').classList.remove('hidden');
                    showToast('Proposta de patrocínio enviada com sucesso!');
                    sponForm.reset();
                } catch (err) {
                    console.error(err);
                    showToast('Erro ao enviar proposta. Tente novamente.');
                }
            });
        }

        lucide.createIcons();
        initMap();
        initFirebase();
    </script>
</body>
</html>
