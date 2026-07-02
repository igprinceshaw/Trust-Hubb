<!DOCTYPE html>
<html lang="en" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Universal AI Chat Interface</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        gemini: {
                            lightBg: '#f8fafd',
                            lightSidebar: '#f0f4f9',
                            darkBg: '#131314',
                            darkSidebar: '#1e1f20',
                            accent: '#1a73e8',
                            accentHover: '#1557b0'
                        }
                    }
                }
            }
        }
    </script>
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Google+Sans:wght@400;500;600&family=Roboto:wght@400;500&display=swap">
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons+Outlined">
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        h1, h2, h3, h4, h5, h6 {
            font-family: 'Google Sans', sans-serif;
        }
        /* Custom scrollbar styles */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(155, 155, 155, 0.4);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(155, 155, 155, 0.6);
        }
        /* Markdown rendering styles */
        .markdown-content p { margin-bottom: 0.75rem; line-height: 1.6; }
        .markdown-content p:last-child { margin-bottom: 0; }
        .markdown-content code { background-color: rgba(0,0,0,0.05); padding: 0.2rem 0.4rem; border-radius: 4px; font-size: 85%; font-family: monospace; }
        .dark .markdown-content code { background-color: rgba(255,255,255,0.1); }
        .markdown-content pre { background-color: #2d3748; color: #fff; padding: 1rem; border-radius: 8px; overflow-x: auto; margin-bottom: 0.75rem; font-family: monospace; font-size: 90%; }
        .markdown-content ul, .markdown-content ol { margin-left: 1.5rem; margin-bottom: 0.75rem; list-style-type: disc; }
        .markdown-content ol { list-style-type: decimal; }
        
        /* Ensure input bar stays interactive on mobile */
        .safe-bottom {
            padding-bottom: env(safe-area-inset-bottom, 0px);
        }
    </style>
</head>
<body class="bg-gemini-lightBg text-gray-900 dark:bg-gemini-darkBg dark:text-gray-100 transition-colors duration-200 min-h-screen flex flex-col antialiased">

    <div id="loading-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-white dark:bg-gemini-darkBg transition-opacity duration-300">
        <div class="animate-spin rounded-full h-12 w-12 border-4 border-gemini-accent border-t-transparent mb-4"></div>
        <p class="text-gray-600 dark:text-gray-400 font-medium">Initializing Workspace...</p>
    </div>

    <div id="app-container" class="hidden flex flex-1 w-full min-h-screen relative overflow-x-hidden">
        
        <div id="sidebar-overlay" class="fixed inset-0 bg-black/50 z-30 opacity-0 pointer-events-none transition-opacity duration-300 lg:hidden"></div>

        <aside id="sidebar" class="fixed lg:static top-0 bottom-0 left-0 w-72 bg-gemini-lightSidebar dark:bg-gemini-darkSidebar z-40 transform -translate-x-full lg:translate-x-0 transition-transform duration-300 flex flex-col justify-between border-r border-gray-200 dark:border-gray-800 h-full">
            <div class="p-4 flex flex-col flex-1 min-h-0">
                <button onclick="createNewChat()" class="flex items-center gap-3 px-4 py-3 bg-white dark:bg-zinc-800 border border-gray-300 dark:border-zinc-700 rounded-full text-sm font-medium shadow-sm hover:shadow transition-all duration-200 w-full mb-6 text-gray-700 dark:text-gray-200">
                    <span class="material-icons-outlined text-gemini-accent">add</span>
                    <span>New chat</span>
                </button>

                <div class="text-xs font-semibold text-gray-500 dark:text-gray-400 px-2 mb-2 uppercase tracking-wider">Recent Conversations</div>

                <div id="chat-list" class="flex-1 overflow-y-auto space-y-1 pr-1">
                    </div>
            </div>

            <div class="p-4 border-t border-gray-200 dark:border-gray-800 space-y-2">
                <button onclick="openModal('settings-modal')" class="flex items-center gap-3 w-full px-3 py-2 text-sm rounded-lg hover:bg-gray-200 dark:hover:bg-zinc-800 transition-colors text-gray-700 dark:text-gray-300">
                    <span class="material-icons-outlined">settings</span>
                    <span>Connection Settings</span>
                </button>
                <button onclick="openModal('system-modal')" class="flex items-center gap-3 w-full px-3 py-2 text-sm rounded-lg hover:bg-gray-200 dark:hover:bg-zinc-800 transition-colors text-gray-700 dark:text-gray-300">
                    <span class="material-icons-outlined">psychology</span>
                    <span>System Prompts</span>
                </button>
                <button onclick="toggleDarkMode()" class="flex items-center gap-3 w-full px-3 py-2 text-sm rounded-lg hover:bg-gray-200 dark:hover:bg-zinc-800 transition-colors text-gray-700 dark:text-gray-300">
                    <span id="dark-mode-icon" class="material-icons-outlined">dark_mode</span>
                    <span id="dark-mode-text">Dark Theme</span>
                </button>
            </div>
        </aside>

        <main class="flex-1 flex flex-col h-screen min-w-0 relative">
            
            <header class="h-14 border-b border-gray-200 dark:border-gray-800 flex items-center justify-between px-4 bg-white/80 dark:bg-gemini-darkBg/80 backdrop-blur sticky top-0 z-20">
                <div class="flex items-center gap-3">
                    <button id="hamburger-btn" onclick="toggleSidebar(true)" class="lg:hidden p-2 rounded-full hover:bg-gray-100 dark:hover:bg-zinc-800 text-gray-600 dark:text-gray-300">
                        <span class="material-icons-outlined">menu</span>
                    </button>
                    <span class="text-xl font-medium tracking-tight text-gemini-accent font-semibold flex items-center gap-1">
                        Gemini <span class="text-xs bg-gemini-accent/10 text-gemini-accent px-1.5 py-0.5 rounded border border-gemini-accent/20">Clone</span>
                    </span>
                </div>
                <div id="active-chat-title" class="hidden md:block text-sm text-gray-500 dark:text-gray-400 font-medium truncate max-w-xs lg:max-w-md"></div>
                <div class="flex items-center gap-2">
                    <span id="status-indicator" class="inline-block w-2.5 h-2.5 rounded-full bg-amber-400" title="API Key Required"></span>
                </div>
            </header>

            <div id="messages-container" class="flex-1 overflow-y-auto p-4 md:p-6 space-y-6 pb-32">
                <div id="welcome-screen" class="h-full flex flex-col items-center justify-center text-center max-w-xl mx-auto space-y-4 px-4 py-12">
                    <h1 class="text-4xl font-semibold bg-gradient-to-r from-blue-600 via-purple-500 to-pink-500 bg-clip-text text-transparent">Hello, Explorer</h1>
                    <p class="text-gray-500 dark:text-gray-400 text-base">An adaptable minimalist frontend client interface for custom deployment workflows. Enter an OpenRouter key configuration rule set to run operations.</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 w-full max-w-lg mt-6">
                        <div class="p-4 rounded-xl border border-gray-200 dark:border-zinc-800 bg-white dark:bg-zinc-900/50 text-left text-sm cursor-pointer hover:bg-gray-50 dark:hover:bg-zinc-800 transition-colors" onclick="populatePrompt('Explain quantum computing like I am five years old.')">
                            <p class="font-medium mb-1 text-gray-700 dark:text-gray-300">Explain quantum computing</p>
                            <p class="text-gray-400 text-xs">Break down conceptual steps clearly.</p>
                        </div>
                        <div class="p-4 rounded-xl border border-gray-200 dark:border-zinc-800 bg-white dark:bg-zinc-900/50 text-left text-sm cursor-pointer hover:bg-gray-50 dark:hover:bg-zinc-800 transition-colors" onclick="populatePrompt('Write an optimized clean vanilla Javascript implementation for an intersection observer.')">
                            <p class="font-medium mb-1 text-gray-700 dark:text-gray-300">Write clean JavaScript</p>
                            <p class="text-gray-400 text-xs">Generate highly efficient runtime code layout.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="absolute bottom-0 left-0 right-0 p-4 bg-gradient-to-t from-gemini-lightBg via-gemini-lightBg to-transparent dark:from-gemini-darkBg dark:via-gemini-darkBg pointer-events-none safe-bottom">
                <div class="max-w-3xl mx-auto w-full pointer-events-auto">
                    <form id="chat-input-form" onsubmit="handleFormSubmit(event)" class="relative flex items-center bg-white dark:bg-zinc-900 border border-gray-200 dark:border-zinc-800 shadow-lg rounded-2xl overflow-hidden focus-within:ring-2 focus-within:ring-gemini-accent/50 transition-all">
                        <textarea id="chat-input" rows="1" placeholder="Message assistant..." class="w-full pl-4 pr-14 py-4 bg-transparent resize-none border-none focus:outline-none text-sm leading-relaxed max-h-36 overflow-y-auto text-gray-800 dark:text-zinc-100" oninput="autoGrow(this)" onkeydown="handleKeyDown(event)"></textarea>
                        <div class="absolute right-3 bottom-2.5 flex items-center gap-1">
                            <button type="submit" id="send-btn" class="p-2 rounded-xl bg-gemini-accent text-white hover:bg-gemini-accentHover transition-colors disabled:opacity-40 disabled:hover:bg-gemini-accent flex items-center justify-center">
                                <span class="material-icons-outlined text-sm">send</span>
                            </button>
                        </div>
                    </form>
                    <div class="text-center text-[11px] text-gray-400 mt-2">
                        Execution proxy operates via target context rules directly within local host bounds.
                    </div>
                </div>
            </div>
        </main>
    </div>

    <div id="settings-modal" class="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 opacity-0 pointer-events-none transition-opacity duration-200">
        <div class="bg-white dark:bg-zinc-900 w-full max-w-md rounded-2xl shadow-xl overflow-hidden transform scale-95 transition-transform duration-200 flex flex-col">
            <div class="p-5 border-b border-gray-100 dark:border-zinc-800 flex justify-between items-center">
                <h3 class="text-lg font-semibold flex items-center gap-2"><span class="material-icons-outlined text-gemini-accent">settings</span> Connection Rules</h3>
                <button onclick="closeModal('settings-modal')" class="p-1 rounded-full hover:bg-gray-100 dark:hover:bg-zinc-800"><span class="material-icons-outlined">close</span></button>
            </div>
            <div class="p-5 space-y-4 flex-1">
                <div>
                    <label class="block text-xs font-semibold mb-1.5 uppercase tracking-wider text-gray-500 dark:text-gray-400">OpenRouter Token Authority</label>
                    <input type="password" id="setting-api-key" placeholder="sk-or-..." class="w-full px-3 py-2 text-sm bg-gray-50 dark:bg-zinc-800 border border-gray-200 dark:border-zinc-700 rounded-lg focus:ring-2 focus:ring-gemini-accent/50 focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold mb-1.5 uppercase tracking-wider text-gray-500 dark:text-gray-400">Target Core Model Identifier</label>
                    <input type="text" id="setting-model" placeholder="deepseek/deepseek-r1:free" class="w-full px-3 py-2 text-sm bg-gray-50 dark:bg-zinc-800 border border-gray-200 dark:border-zinc-700 rounded-lg focus:ring-2 focus:ring-gemini-accent/50 focus:outline-none">
                </div>
            </div>
            <div class="p-4 bg-gray-50 dark:bg-zinc-900/50 border-t border-gray-100 dark:border-zinc-800 flex justify-end gap-2">
                <button onclick="closeModal('settings-modal')" class="px-4 py-2 text-xs font-medium rounded-lg hover:bg-gray-200 dark:hover:bg-zinc-800">Cancel</button>
                <button onclick="saveSettings()" class="px-4 py-2 text-xs font-medium bg-gemini-accent text-white rounded-lg hover:bg-gemini-accentHover">Commit Configurations</button>
            </div>
        </div>
    </div>

    <div id="system-modal" class="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 opacity-0 pointer-events-none transition-opacity duration-200">
        <div class="bg-white dark:bg-zinc-900 w-full max-w-md rounded-2xl shadow-xl overflow-hidden transform scale-95 transition-transform duration-200 flex flex-col">
            <div class="p-5 border-b border-gray-100 dark:border-zinc-800 flex justify-between items-center">
                <h3 class="text-lg font-semibold flex items-center gap-2"><span class="material-icons-outlined text-gemini-accent">psychology</span> Directives System Rules</h3>
                <button onclick="closeModal('system-modal')" class="p-1 rounded-full hover:bg-gray-100 dark:hover:bg-zinc-800"><span class="material-icons-outlined">close</span></button>
            </div>
            <div class="p-5 space-y-4 flex-1">
                <div>
                    <label class="block text-xs font-semibold mb-1.5 uppercase tracking-wider text-gray-500 dark:text-gray-400">Global System Behavior Directives</label>
                    <textarea id="setting-system-prompt" rows="5" placeholder="You are an expert software developer and technical document designer..." class="w-full px-3 py-2 text-sm bg-gray-50 dark:bg-zinc-800 border border-gray-200 dark:border-zinc-700 rounded-lg focus:ring-2 focus:ring-gemini-accent/50 focus:outline-none resize-none"></textarea>
                </div>
            </div>
            <div class="p-4 bg-gray-50 dark:bg-zinc-900/50 border-t border-gray-100 dark:border-zinc-800 flex justify-end gap-2">
                <button onclick="closeModal('system-modal')" class="px-4 py-2 text-xs font-medium rounded-lg hover:bg-gray-200 dark:hover:bg-zinc-800">Cancel</button>
                <button onclick="saveSystemPrompt()" class="px-4 py-2 text-xs font-medium bg-gemini-accent text-white rounded-lg hover:bg-gemini-accentHover">Store Directives</button>
            </div>
        </div>
    </div>

    <script>
        // System Engine Reactive Parameters Declarations Space
        let state = {
            conversations: [],
            activeChatId: null,
            config: {
                apiKey: '',
                model: 'deepseek/deepseek-r1:free',
                systemPrompt: 'You are a helpful, precise, and intelligent AI assistant.'
            },
            theme: 'light',
            isGenerating: false
        };

        // Network Client Configuration Directives Pointer
        const ENDPOINT = 'https://openrouter.ai/api/v1/chat/completions';

        // Startup Bootloader Execution Script Entry Point
        window.addEventListener('DOMContentLoaded', () => {
            try {
                loadStateFromStorage();
                initTheme();
                renderChatList();
                renderActiveChat();
                setupResponsiveListeners();
                updateStatusIndicator();
            } catch (e) {
                console.error("Initialization fault exception error triggered:", e);
            } finally {
                // Remove Loading Mask UI presentation
                const loader = document.getElementById('loading-screen');
                const app = document.getElementById('app-container');
                if (loader && app) {
                    loader.style.opacity = '0';
                    setTimeout(() => {
                        loader.style.display = 'none';
                        app.classList.remove('hidden');
                    }, 300);
                }
            }
        });

        // Application State Synchronizers Storage Engines
        function loadStateFromStorage() {
            try {
                const storedConfig = localStorage.getItem('gemini_clone_config');
                if (storedConfig) {
                    state.config = { ...state.config, ...JSON.parse(storedConfig) };
                }
                const storedConversations = localStorage.getItem('gemini_clone_chats');
                if (storedConversations) {
                    state.conversations = JSON.parse(storedConversations);
                }
                const storedActiveId = localStorage.getItem('gemini_clone_active_id');
                if (storedActiveId && state.conversations.some(c => c.id === storedActiveId)) {
                    state.activeChatId = storedActiveId;
                } else if (state.conversations.length > 0) {
                    state.activeChatId = state.conversations[0].id;
                }
                const storedTheme = localStorage.getItem('gemini_clone_theme');
                if (storedTheme) {
                    state.theme = storedTheme;
                }
            } catch (err) {
                console.error("Error standardizing application engine data state loads:", err);
            }
        }

        function saveStateToStorage() {
            try {
                localStorage.setItem('gemini_clone_config', JSON.stringify(state.config));
                localStorage.setItem('gemini_clone_chats', JSON.stringify(state.conversations));
                localStorage.setItem('gemini_clone_active_id', state.activeChatId || '');
            } catch (err) {
                console.error("Storage write operational sync fault Exception:", err);
            }
        }

        // Theme Control Infrastructure Pipeline
        function initTheme() {
            if (state.theme === 'dark' || (!('gemini_clone_theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
                state.theme = 'dark';
            } else {
                document.documentElement.classList.remove('dark');
                state.theme = 'light';
            }
            updateThemeUIElements();
        }

        function toggleDarkMode() {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                state.theme = 'light';
            } else {
                document.documentElement.classList.add('dark');
                state.theme = 'dark';
            }
            localStorage.setItem('gemini_clone_theme', state.theme);
            updateThemeUIElements();
        }

        function updateThemeUIElements() {
            const icon = document.getElementById('dark-mode-icon');
            const text = document.getElementById('dark-mode-text');
            if (!icon || !text) return;
            if (state.theme === 'dark') {
                icon.t
