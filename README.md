<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Geschichts-Challenge: Zeitstrahl & Quiz</title>
    <!-- Tailwind CSS für modernes, responsives Design -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cinzel für historische Überschriften & Inter für klare Lesbarkeit -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['Cinzel', 'Georgia', 'serif'],
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        parchment: {
                            50: '#fcfaf5',
                            100: '#f7f1e3',
                            200: '#ede0c4',
                            300: '#dec79b',
                            800: '#4a3c28',
                            900: '#2c2215',
                        },
                        royal: {
                            800: '#1e293b',
                            900: '#0f172a',
                            950: '#080d1a',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#d97706',
                            600: '#b45309',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Styles für historische Textur und weiche Animationen */
        body {
            background-color: #0f172a;
            background-image: 
                radial-gradient(at 0% 0%, rgba(217, 119, 6, 0.12) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(30, 58, 138, 0.25) 0px, transparent 50%);
            min-height: 100vh;
            -webkit-tap-highlight-color: transparent;
        }

        .parchment-card {
            background: linear-gradient(145deg, #fcfaf5 0%, #f5ebd6 100%);
            box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(217, 119, 6, 0.3);
        }

        .gold-border {
            border: 1px solid rgba(217, 119, 6, 0.4);
        }

        @keyframes fadeInScale {
            from { opacity: 0; transform: translateY(10px) scale(0.98); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        .animate-enter {
            animation: fadeInScale 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }

        .animate-shake {
            animation: shake 0.35s ease-in-out;
        }

        /* Zeitstrahl Linie */
        .timeline-connector {
            position: relative;
        }
        .timeline-connector::before {
            content: '';
            position: absolute;
            left: 1.35rem;
            top: 0;
            bottom: 0;
            width: 3px;
            background: linear-gradient(to bottom, #d97706, #92400e);
            border-radius: 999px;
            z-index: 0;
        }
    </style>
</head>
<body class="font-sans text-slate-900 flex flex-col items-center justify-center p-3 sm:p-6">

    <!-- ===================================================================== -->
    <!-- KONFIGURATIONSBEREICH FÜR DEIN REFERAT                                -->
    <!-- Hier kannst du Titel, Ereignisse und Quizfragen ganz einfach ändern!  -->
    <!-- ===================================================================== -->
    <script>
        const GAME_DATA = {
            // 1. Allgemeines zum Referat
            topicTitle: "Die neue Ostpolitik von 1969",
            subtitle: "Im Fokus: Willy Brandt",
            presenterName: "Schneider-Geschichten",

            // 2. RUNDE 1: Zeitstrahl-Ereignisse
            // WICHTIG: Trage die Ereignisse hier in der RICHTIGEN chronologischen Reihenfolge ein!
            // Das Spiel mischt sie beim Start automatisch durch.
            timelineEvents: [
                {
                    year: "ab 1955",
                    title: "Politische Pattsituation (Hallstein-Doktrin)",
                    hint: "Wer den anderen deutschen Staat anerkennt, mit dem bricht die Bundesrepublik die Beziehungen ab."
                },
                {
                    year: "Okt. 1969",
                    title: "Regierungserklärung Willy Brandts",
                    hint: "Willy Brandt wird erster sozialdemokratischer Bundeskanzler und bietet der DDR sowie den Oststaaten Verhandlungen an."
                },
                {
                    year: "März 1970",
                    title: "Erfurter Gipfeltreffen",
                    hint: "Erste Begegnung der Regierungschefs von BRD und DDR (Willy Brandt und Willi Stoph) in Erfurt."
                },
                {
                    year: "Aug. / Dez. 1970",
                    title: "Moskauer und Warschauer Vertrag",
                    hint: "Die Staaten einigen sich auf Gewaltverzicht und erkennen die bestehenden Grenzen an – begleitet von Brandts Kniefall in Warschau."
                },
                {
                    year: "Sept. 1971",
                    title: "Viermächteabkommen über Berlin",
                    hint: "Die Siegermächte sichern den Transitverkehr nach West-Berlin und erleichtern Besuche zwischen Ost und West."
                },
                {
                    year: "Dez. 1972",
                    title: "Grundlagenvertrag zwischen BRD und DDR",
                    hint: "Beide deutschen Staaten erkennen sich als gleichberechtigte, souveräne Staaten an und richten Ständige Vertretungen ein."
                }
            ],

            // 3. RUNDE 2: Wissens-Quiz (Multiple Choice)
            // correctIndex: 0 = 1. Antwort, 1 = 2. Antwort, 2 = 3. Antwort, 3 = 4. Antwort
            quizQuestions: [
                {
                    question: "Unter welchem bekannten Leitspruch stand Willy Brandts Neue Ostpolitik gegenüber der DDR?",
                    options: [
                        "„Wandel durch Annäherung“",
                        "„Politik der Stärke“",
                        "„Einheit durch Abgrenzung“",
                        "„Zurück zur Hallstein-Doktrin“"
                    ],
                    correctIndex: 0,
                    explanation: "Der Leitspruch „Wandel durch Annäherung“ stammte von Brandts engem Berater Egon Bahr: Durch Gespräche und Verträge sollten menschliche Erleichterungen geschaffen und die Teilung langfristig überwunden werden."
                },
                {
                    question: "Was besagte die zuvor geltende Hallstein-Doktrin der Bundesrepublik?",
                    options: [
                        "Dass alle Deutschen frei zwischen Ost und West reisen durften",
                        "Dass die BRD diplomatische Beziehungen zu jedem Staat abbrach, der die DDR anerkannte",
                        "Dass Berlin unter alleinige Verwaltung der UNO gestellt werden sollte",
                        "Dass die BRD und die DDR gemeinsam der NATO beitreten sollten"
                    ],
                    correctIndex: 1,
                    explanation: "Mit dem sogenannten Alleinvertretungsanspruch wollte die Bundesregierung verhindern, dass die DDR international als eigenständiger Staat anerkannt wird – was jedoch zu einer außenpolitischen Blockade führte."
                },
                {
                    question: "Welche historische Geste Willy Brandts im Dezember 1970 ging als Symbol für Versöhnung um die Welt?",
                    options: [
                        "Seine Rede vor den Vereinten Nationen in New York",
                        "Sein Kniefall vor dem Denkmal für die Helden des Warschauer Ghettos",
                        "Die Unterzeichnung der Römischen Verträge",
                        "Sein Handschlag mit Charles de Gaulle in Paris"
                    ],
                    correctIndex: 1,
                    explanation: "Am 7. Dezember 1970 sank Willy Brandt am Denkmal des Warschauer Ghettos spontan auf die Knie – eine stumme Bitte um Vergebung für die deutschen Verbrechen im Zweiten Weltkrieg."
                },
                {
                    question: "Warum verzichtete die Bundesregierung im Grundlagenvertrag (1972) auf den Austausch von „Botschaftern“ mit der DDR?",
                    options: [
                        "Weil die DDR keine eigenen Diplomaten hatte",
                        "Weil die BRD die DDR nicht als Ausland, sondern als Teil einer deutschen Nation betrachtete",
                        "Weil die Sowjetunion Botschaften in Berlin verbot",
                        "Weil dafür das Geld im Bundeshaushalt fehlte"
                    ],
                    correctIndex: 1,
                    explanation: "Statt Botschaftern wurden „Ständige Vertretungen“ eingerichtet. So unterstrich die Bundesrepublik, dass die DDR für sie kein fremdes Ausland sei und das Ziel der Wiedervereinigung bestehen blieb."
                },
                {
                    question: "Welche Auszeichnung erhielt Willy Brandt 1971 für seine Entspannungs- und Ostpolitik?",
                    options: [
                        "Den Karlspreis der Stadt Aachen",
                        "Den Friedensnobelpreis",
                        "Das Bundesverdienstkreuz am Bande",
                        "Den Sacharow-Preis"
                    ],
                    correctIndex: 1,
                    explanation: "Für seinen Mut zur Versöhnung mit den osteuropäischen Staaten und seinen Beitrag zum Frieden in Europa wurde Willy Brandt 1971 mit dem Friedensnobelpreis geehrt."
                }
            ]
        };
    </script>
    <!-- ===================================================================== -->
    <!-- ENDE DES KONFIGURATIONSBEREICHS                                       -->
    <!-- ===================================================================== -->


    <!-- Hauptcontainer der App -->
    <main class="w-full max-w-2xl mx-auto">
        
        <!-- Kopfbereich mit Titel und Punktestand (wird im Spiel angezeigt) -->
        <header id="game-header" class="hidden mb-4 flex items-center justify-between text-parchment-100 px-1">
            <div class="flex items-center gap-2">
                <span class="inline-flex items-center justify-center w-8 h-8 rounded-full bg-gold-500/20 border border-gold-400/50 text-gold-400">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                </span>
                <div>
                    <p id="header-round-label" class="text-xs uppercase tracking-wider text-gold-400 font-semibold">Runde 1 von 2</p>
                    <p id="header-topic-mini" class="text-xs text-slate-400 truncate max-w-[160px] sm:max-w-[260px]">Geschichts-Challenge</p>
                </div>
            </div>
            
            <div class="flex items-center gap-3 bg-royal-900/90 border border-gold-500/30 px-3.5 py-1.5 rounded-full shadow-lg">
                <span class="text-xs text-slate-300 uppercase tracking-wider">Punkte</span>
                <span id="score-display" class="font-serif font-bold text-lg text-gold-400">0</span>
            </div>
        </header>

        <!-- Fortschrittsbalken -->
        <div id="progress-container" class="hidden w-full bg-royal-800 h-2 rounded-full mb-4 overflow-hidden border border-slate-700/60">
            <div id="progress-bar" class="bg-gradient-to-r from-gold-600 to-gold-400 h-full transition-all duration-500 ease-out" style="width: 10%"></div>
        </div>

        <!-- KARTE 1: STARTBILDSCHIRM -->
        <section id="screen-start" class="parchment-card rounded-2xl p-6 sm:p-10 text-center animate-enter">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-royal-900 text-gold-400 text-xs font-semibold uppercase tracking-widest mb-4 shadow-sm">
                <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 20 20">
                    <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
                </svg>
                <span id="start-presenter">Interaktives Referats-Spiel</span>
            </div>

            <h1 id="start-title" class="font-serif text-2xl sm:text-4xl font-extrabold text-royal-950 leading-tight mb-3">
                Geschichts-Challenge
            </h1>
            <p id="start-subtitle" class="text-parchment-800 text-sm sm:text-base max-w-lg mx-auto mb-6 leading-relaxed">
                Teste dein Wissen aus dem Referat in zwei spannenden Runden!
            </p>

            <!-- Spielregeln Übersicht -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-left mb-7">
                <div class="bg-white/70 rounded-xl p-4 border border-parchment-300 shadow-sm">
                    <div class="flex items-center gap-2.5 mb-1.5">
                        <span class="w-7 h-7 rounded-lg bg-royal-900 text-gold-400 font-serif font-bold flex items-center justify-center text-sm">I</span>
                        <h2 class="font-bold text-royal-900 text-sm sm:text-base">Runde 1: Zeitstrahl</h2>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                        Bringe die historischen Ereignisse in die richtige chronologische Reihenfolge von oben (frühestes) nach unten (spätestes).
                    </p>
                </div>

                <div class="bg-white/70 rounded-xl p-4 border border-parchment-300 shadow-sm">
                    <div class="flex items-center gap-2.5 mb-1.5">
                        <span class="w-7 h-7 rounded-lg bg-royal-900 text-gold-400 font-serif font-bold flex items-center justify-center text-sm">II</span>
                        <h2 class="font-bold text-royal-900 text-sm sm:text-base">Runde 2: Wissens-Quiz</h2>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                        Beantworte die Quizfragen richtig. Je schneller du antwortest, desto höher fällt dein Zeitbonus aus!
                    </p>
                </div>
            </div>

            <!-- Namenseingabe (Optional für Vergleich im Klassenzimmer) -->
            <div class="max-w-xs mx-auto mb-6">
                <label for="player-name" class="block text-xs font-semibold uppercase tracking-wider text-parchment-800 mb-1.5">
                    Dein Name / Spitzname (optional)
                </label>
                <input type="text" id="player-name" maxlength="20" placeholder="z. B. Historiker_99" 
                    class="w-full px-4 py-2.5 rounded-xl bg-white border border-parchment-300 text-center font-medium text-royal-900 focus:outline-none focus:ring-2 focus:ring-gold-500 shadow-inner">
            </div>

            <button onclick="startGame()" 
                class="w-full sm:w-auto px-8 py-4 rounded-xl bg-gradient-to-r from-royal-900 to-royal-800 hover:from-royal-800 hover:to-slate-800 text-gold-400 font-serif font-bold text-base sm:text-lg tracking-wide shadow-xl hover:shadow-2xl transform transition active:scale-95 flex items-center justify-center gap-3 mx-auto border border-gold-500/40">
                <span>Challenge starten</span>
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
                </svg>
            </button>
        </section>


        <!-- KARTE 2: RUNDE 1 - ZEITSTRAHL SORTIEREN -->
        <section id="screen-timeline" class="hidden parchment-card rounded-2xl p-5 sm:p-8 animate-enter">
            <div class="mb-4">
                <span class="inline-block px-2.5 py-0.5 rounded-md bg-gold-500/20 text-gold-600 font-bold text-xs uppercase tracking-wider mb-1">
                    Runde 1 • Chronologie
                </span>
                <h2 class="font-serif text-xl sm:text-2xl font-bold text-royal-950">Ordne den Zeitstrahl</h2>
                <p class="text-xs sm:text-sm text-parchment-800 mt-1">
                    Nutze die Pfeile <strong class="text-royal-900">▲ / ▼</strong>, um die Ereignisse von <strong class="text-royal-900">oben (früher)</strong> nach <strong class="text-royal-900">unten (später)</strong> zu sortieren.
                </p>
            </div>

            <!-- Liste der sortierbaren Ereignisse -->
            <div id="timeline-list" class="timeline-connector space-y-2.5 my-5">
                <!-- Wird dynamisch per JS gefüllt -->
            </div>

            <!-- Feedback-Box nach Überprüfung -->
            <div id="timeline-feedback" class="hidden rounded-xl p-4 mb-4 text-sm border"></div>

            <!-- Aktions-Buttons -->
            <div class="flex flex-col sm:flex-row gap-3 mt-4">
                <button id="btn-check-timeline" onclick="checkTimeline()" 
                    class="w-full py-3.5 px-6 rounded-xl bg-royal-900 hover:bg-royal-800 text-gold-400 font-bold text-sm sm:text-base shadow-lg transition active:scale-95 flex items-center justify-center gap-2 border border-gold-500/40">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                    <span>Reihenfolge überprüfen</span>
                </button>

                <button id="btn-next-round" onclick="startQuizRound()" 
                    class="hidden w-full py-3.5 px-6 rounded-xl bg-gradient-to-r from-gold-600 to-gold-500 hover:from-gold-500 hover:to-gold-400 text-royal-950 font-bold text-sm sm:text-base shadow-lg transition active:scale-95 flex items-center justify-center gap-2">
                    <span>Weiter zu Runde 2 (Quiz)</span>
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
                    </svg>
                </button>
            </div>
        </section>


        <!-- KARTE 3: RUNDE 2 - MULTIPLE-CHOICE QUIZ -->
        <section id="screen-quiz" class="hidden parchment-card rounded-2xl p-5 sm:p-8 animate-enter">
            <!-- Quiz Header: Fragennummer & Timer -->
            <div class="flex items-center justify-between mb-4 pb-3 border-b border-parchment-300">
                <span id="quiz-counter" class="px-3 py-1 rounded-lg bg-royal-900 text-gold-400 font-bold text-xs uppercase tracking-wider">
                    Frage 1 / 5
                </span>
                
                <div class="flex items-center gap-1.5 text-royal-900 font-bold text-sm bg-white/80 px-3 py-1 rounded-lg border border-parchment-300">
                    <svg id="timer-icon" class="w-4 h-4 text-gold-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                    <span id="quiz-timer">20s</span>
                </div>
            </div>

            <!-- Fragetext -->
            <h2 id="quiz-question" class="font-serif text-lg sm:text-xl font-bold text-royal-950 leading-snug mb-5">
                Hier steht die Frage...
            </h2>

            <!-- Antwortmöglichkeiten -->
            <div id="quiz-options" class="space-y-3">
                <!-- Wird dynamisch per JS gefüllt -->
            </div>

            <!-- Erklärung nach Antwort -->
            <div id="quiz-explanation" class="hidden mt-5 rounded-xl p-4 bg-royal-900/5 border border-royal-900/15 text-sm text-royal-900">
                <p id="quiz-feedback-title" class="font-bold mb-1"></p>
                <p id="quiz-explanation-text" class="text-slate-700 leading-relaxed"></p>
            </div>

            <!-- Weiter-Button -->
            <button id="btn-next-question" onclick="nextQuestion()" 
                class="hidden mt-5 w-full py-3.5 px-6 rounded-xl bg-royal-900 hover:bg-royal-800 text-gold-400 font-bold text-sm sm:text-base shadow-lg transition active:scale-95 flex items-center justify-center gap-2 border border-gold-500/40">
                <span id="btn-next-question-text">Nächste Frage</span>
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
                </svg>
            </button>
        </section>


        <!-- KARTE 4: AUSWERTUNG & ERGEBNIS -->
        <section id="screen-result" class="hidden parchment-card rounded-2xl p-6 sm:p-10 text-center animate-enter">
            <!-- Medaille / Trophäe -->
            <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-gradient-to-br from-gold-400 to-gold-600 p-1 shadow-xl">
                <div class="w-full h-full rounded-full bg-royal-950 flex items-center justify-center text-gold-400">
                    <svg class="w-10 h-10" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M5 2a1 1 0 011 1v1h1a1 1 0 010 2H6v1a1 1 0 01-2 0V6H3a1 1 0 010-2h1V3a1 1 0 011-1zm0 10a1 1 0 011 1v1h1a1 1 0 110 2H6v1a1 1 0 11-2 0v-1H3a1 1 0 110-2h1v-1a1 1 0 011-1zM12 2a1 1 0 01.967.744L14.146 7.2 17.5 9.134a1 1 0 010 1.732l-3.354 1.935-1.18 4.455a1 1 0 01-1.933 0L9.854 12.8 6.5 10.866a1 1 0 010-1.732l3.354-1.935 1.18-4.455A1 1 0 0112 2z" clip-rule="evenodd" />
                    </svg>
                </div>
            </div>

            <p id="result-player-greeting" class="text-xs uppercase tracking-widest font-bold text-gold-600 mb-1">
                Challenge abgeschlossen!
            </p>
            <h2 id="result-rank-title" class="font-serif text-2xl sm:text-3xl font-extrabold text-royal-950 mb-2">
                Meister-Historiker/in
            </h2>
            <p id="result-rank-desc" class="text-sm text-parchment-800 max-w-md mx-auto mb-6">
                Hervorragende Leistung! Du hast das Thema des Referats bestens verstanden.
            </p>

            <!-- Gesamtpunktzahl Box -->
            <div class="bg-royal-950 text-parchment-50 rounded-2xl p-5 mb-6 border border-gold-500/40 shadow-inner">
                <p class="text-xs uppercase tracking-wider text-slate-400 mb-1">Deine Gesamtpunktzahl</p>
                <div class="flex items-baseline justify-center gap-2">
                    <span id="final-score" class="font-serif text-4xl sm:text-5xl font-extrabold text-gold-400">0</span>
                    <span id="final-max-score" class="text-sm text-slate-400">/ 1000 Pkt.</span>
                </div>

                <!-- Aufschlüsselung -->
                <div class="grid grid-cols-2 gap-3 mt-4 pt-4 border-t border-slate-800 text-xs sm:text-sm">
                    <div class="bg-royal-900/80 rounded-xl p-2.5">
                        <span class="block text-slate-400 text-xs">Runde 1: Zeitstrahl</span>
                        <span id="stat-timeline" class="font-bold text-white">0 / 6 richtig</span>
                    </div>
                    <div class="bg-royal-900/80 rounded-xl p-2.5">
                        <span class="block text-slate-400 text-xs">Runde 2: Quiz</span>
                        <span id="stat-quiz" class="font-bold text-white">0 / 5 richtig</span>
                    </div>
                </div>
            </div>

            <!-- Buttons: Ergebnis kopieren & Nochmal spielen -->
            <div class="flex flex-col sm:flex-row gap-3 justify-center">
                <button onclick="copyResultToClipboard()" id="btn-copy-result"
                    class="py-3.5 px-5 rounded-xl bg-white hover:bg-parchment-100 text-royal-900 font-bold text-sm border border-parchment-300 shadow-sm transition active:scale-95 flex items-center justify-center gap-2">
                    <svg class="w-4 h-4 text-gold-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"></path>
                    </svg>
                    <span>Ergebnis kopieren</span>
                </button>

                <button onclick="resetGame()" 
                    class="py-3.5 px-6 rounded-xl bg-royal-900 hover:bg-royal-800 text-gold-400 font-bold text-sm shadow-lg transition active:scale-95 flex items-center justify-center gap-2 border border-gold-500/40">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
                    </svg>
                    <span>Nochmal spielen</span>
                </button>
            </div>
        </section>

        <!-- Dezenter Footer -->
        <footer class="text-center mt-5 text-slate-400 text-xs">
            <p>Geschichts-Minigame • Optimiert für Smartphone & Tablet</p>
        </footer>
    </main>

    <!-- Spiellogik -->
    <script>
        // Spielzustand
        let state = {
            playerName: "",
            score: 0,
            timelineOrder: [],
            timelineEvaluated: false,
            timelineCorrectCount: 0,
            currentQuestionIndex: 0,
            quizCorrectCount: 0,
            questionAnswered: false,
            timerInterval: null,
            timeLeft: 20
        };

        const POINTS_PER_TIMELINE_ITEM = 100;
        const POINTS_PER_QUIZ_BASE = 150;
        const POINTS_PER_SECOND_BONUS = 5;

        // Initialisierung beim Laden der Seite
        window.onload = function() {
            document.getElementById('start-title').textContent = GAME_DATA.topicTitle;
            document.getElementById('start-subtitle').textContent = GAME_DATA.subtitle;
            document.getElementById('start-presenter').textContent = GAME_DATA.presenterName;
            document.getElementById('header-topic-mini').textContent = GAME_DATA.topicTitle;
        };

        // Hilfsfunktion: Array zufällig mischen (Fisher-Yates)
        function shuffleArray(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            // Sicherstellen, dass es nicht zufällig schon exakt richtig sortiert ist
            const isAlreadySorted = arr.every((item, idx) => item.correctOrder === idx);
            if (isAlreadySorted && arr.length > 1) {
                [arr[0], arr[1]] = [arr[1], arr[0]];
            }
            return arr;
        }

        // Punkteanzeige aktualisieren
        function addScore(points) {
            state.score += points;
            const scoreEl = document.getElementById('score-display');
            scoreEl.textContent = state.score;
            scoreEl.classList.add('scale-125', 'text-white');
            setTimeout(() => scoreEl.classList.remove('scale-125', 'text-white'), 300);
        }

        // Fortschrittsbalken aktualisieren
        function updateProgress(percent) {
            document.getElementById('progress-bar').style.width = `${percent}%`;
        }

        // Spiel starten
        function startGame() {
            const nameInput = document.getElementById('player-name').value.trim();
            state.playerName = nameInput || "Gast-Historiker/in";
            state.score = 0;
            state.timelineEvaluated = false;
            state.timelineCorrectCount = 0;
            state.currentQuestionIndex = 0;
            state.quizCorrectCount = 0;

            document.getElementById('score-display').textContent = "0";
            document.getElementById('screen-start').classList.add('hidden');
            document.getElementById('screen-result').classList.add('hidden');
            document.getElementById('game-header').classList.remove('hidden');
            document.getElementById('progress-container').classList.remove('hidden');

            initTimelineRound();
        }

        // ==========================================
        // RUNDE 1: ZEITSTRAHL-LOGIK
        // ==========================================
        function initTimelineRound() {
            document.getElementById('header-round-label').textContent = "Runde 1 von 2 • Zeitstrahl";
            updateProgress(15);

            // Ereignisse mit ursprünglichem Index versehen und mischen
            const indexedEvents = GAME_DATA.timelineEvents.map((ev, index) => ({
                ...ev,
                correctOrder: index
            }));
            state.timelineOrder = shuffleArray(indexedEvents);

            document.getElementById('timeline-feedback').classList.add('hidden');
            document.getElementById('btn-check-timeline').classList.remove('hidden');
            document.getElementById('btn-next-round').classList.add('hidden');
            document.getElementById('screen-timeline').classList.remove('hidden');

            renderTimelineList();
        }

        function renderTimelineList() {
            const container = document.getElementById('timeline-list');
            container.innerHTML = '';

            state.timelineOrder.forEach((item, index) => {
                const isFirst = index === 0;
                const isLast = index === state.timelineOrder.length - 1;
                const isCorrect = state.timelineEvaluated && item.correctOrder === index;
                const isWrong = state.timelineEvaluated && item.correctOrder !== index;

                let cardStyle = "bg-white border-parchment-300";
                let badgeStyle = "bg-royal-900 text-gold-400";
                let badgeContent = index + 1;

                if (isCorrect) {
                    cardStyle = "bg-emerald-50 border-emerald-500 ring-1 ring-emerald-500";
                    badgeStyle = "bg-emerald-600 text-white";
                    badgeContent = "✓";
                } else if (isWrong) {
                    cardStyle = "bg-rose-50 border-rose-400";
                    badgeStyle = "bg-rose-600 text-white";
                    badgeContent = "✗";
                }

                const card = document.createElement('div');
                card.className = `relative z-10 flex items-center justify-between gap-3 p-3 sm:p-3.5 rounded-xl border shadow-sm transition-all duration-200 ${cardStyle}`;
                
                card.innerHTML = `
                    <div class="flex items-start sm:items-center gap-3 flex-1 min-w-0">
                        <div class="w-8 h-8 rounded-full ${badgeStyle} font-bold text-xs flex items-center justify-center shrink-0 shadow-sm mt-0.5 sm:mt-0">
                            ${badgeContent}
                        </div>
                        <div class="min-w-0 flex-1">
                            ${state.timelineEvaluated ? `<span class="inline-block text-xs font-extrabold px-2 py-0.5 rounded bg-royal-900/10 text-royal-900 mb-0.5">${item.year}</span>` : ''}
                            <h3 class="font-bold text-royal-950 text-sm sm:text-base leading-snug">${item.title}</h3>
                            <p class="text-xs text-slate-600 leading-snug mt-0.5">${item.hint}</p>
                        </div>
                    </div>

                    ${!state.timelineEvaluated ? `
                    <div class="flex flex-col gap-1 shrink-0">
                        <button onclick="moveTimelineItem(${index}, -1)" ${isFirst ? 'disabled' : ''} 
                            aria-label="Nach oben"
                            class="w-9 h-8 rounded-lg flex items-center justify-center border transition ${isFirst ? 'bg-slate-100 text-slate-300 border-slate-200 cursor-not-allowed' : 'bg-parchment-100 hover:bg-gold-500/20 text-royal-900 border-parchment-300 active:scale-90'}">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 15l7-7 7 7"></path></svg>
                        </button>
                        <button onclick="moveTimelineItem(${index}, 1)" ${isLast ? 'disabled' : ''} 
                            aria-label="Nach unten"
                            class="w-9 h-8 rounded-lg flex items-center justify-center border transition ${isLast ? 'bg-slate-100 text-slate-300 border-slate-200 cursor-not-allowed' : 'bg-parchment-100 hover:bg-gold-500/20 text-royal-900 border-parchment-300 active:scale-90'}">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"></path></svg>
                        </button>
                    </div>
                    ` : `
                    <div class="text-right shrink-0">
                        <span class="text-xs font-semibold ${isCorrect ? 'text-emerald-700' : 'text-rose-700'}">
                            ${isCorrect ? '+' + POINTS_PER_TIMELINE_ITEM + ' Pkt.' : 'Pos. ' + (item.correctOrder + 1)}
                        </span>
                    </div>
                    `}
                `;
                container.appendChild(card);
            });
        }

        function moveTimelineItem(index, direction) {
            if (state.timelineEvaluated) return;
            const targetIndex = index + direction;
            if (targetIndex < 0 || targetIndex >= state.timelineOrder.length) return;

            // Tauschen
            const temp = state.timelineOrder[index];
            state.timelineOrder[index] = state.timelineOrder[targetIndex];
            state.timelineOrder[targetIndex] = temp;

            renderTimelineList();
        }

        function checkTimeline() {
            if (state.timelineEvaluated) return;
            state.timelineEvaluated = true;

            let correctCount = 0;
            state.timelineOrder.forEach((item, index) => {
                if (item.correctOrder === index) {
                    correctCount++;
                }
            });

            state.timelineCorrectCount = correctCount;
            const earnedPoints = correctCount * POINTS_PER_TIMELINE_ITEM;
            addScore(earnedPoints);
            updateProgress(45);

            renderTimelineList();

            const feedbackBox = document.getElementById('timeline-feedback');
            const total = state.timelineOrder.length;
            feedbackBox.classList.remove('hidden');

            if (correctCount === total) {
                feedbackBox.className = "rounded-xl p-4 mb-4 text-sm border bg-emerald-50 border-emerald-300 text-emerald-900";
                feedbackBox.innerHTML = `<strong>Perfekt! Alle ${total} Ereignisse richtig eingeordnet!</strong> Du sicherst dir volle ${earnedPoints} Punkte.`;
            } else if (correctCount >= Math.ceil(total / 2)) {
                feedbackBox.className = "rounded-xl p-4 mb-4 text-sm border bg-amber-50 border-amber-300 text-amber-900";
                feedbackBox.innerHTML = `<strong>Gut gemacht! ${correctCount} von ${total} Positionen stimmen.</strong> Oben siehst du nun die genauen Jahreszahlen (+${earnedPoints} Punkte).`;
            } else {
                feedbackBox.className = "rounded-xl p-4 mb-4 text-sm border bg-rose-50 border-rose-300 text-rose-900";
                feedbackBox.innerHTML = `<strong>${correctCount} von ${total} richtig.</strong> Schau dir die eingeblendeten Jahreszahlen an – gleich im Quiz kannst du wieder aufholen! (+${earnedPoints} Punkte)`;
            }

            document.getElementById('btn-check-timeline').classList.add('hidden');
            document.getElementById('btn-next-round').classList.remove('hidden');
        }

        // ==========================================
        // RUNDE 2: QUIZ-LOGIK
        // ==========================================
        function startQuizRound() {
            document.getElementById('screen-timeline').classList.add('hidden');
            document.getElementById('screen-quiz').classList.remove('hidden');
            document.getElementById('header-round-label').textContent = "Runde 2 von 2 • Wissens-Quiz";
            state.currentQuestionIndex = 0;
            loadQuestion();
        }

        function loadQuestion() {
            clearInterval(state.timerInterval);
            state.questionAnswered = false;
            state.timeLeft = 20;

            const qIndex = state.currentQuestionIndex;
            const totalQ = GAME_DATA.quizQuestions.length;
            const currentQ = GAME_DATA.quizQuestions[qIndex];

            // Fortschritt berechnen (45% bis 95%)
            const progressPercent = 45 + Math.round(((qIndex) / totalQ) * 50);
            updateProgress(progressPercent);

            document.getElementById('quiz-counter').textContent = `Frage ${qIndex + 1} / ${totalQ}`;
            document.getElementById('quiz-question').textContent = currentQ.question;
            document.getElementById('quiz-explanation').classList.add('hidden');
            document.getElementById('btn-next-question').classList.add('hidden');

            // Timer anzeigen & starten
            updateTimerDisplay();
            state.timerInterval = setInterval(() => {
                state.timeLeft--;
                updateTimerDisplay();
                if (state.timeLeft <= 0) {
                    clearInterval(state.timerInterval);
                    handleTimeOut();
                }
            }, 1000);

            // Antwort-Buttons generieren
            const optionsContainer = document.getElementById('quiz-options');
            optionsContainer.innerHTML = '';
            const letters = ['A', 'B', 'C', 'D'];

            currentQ.options.forEach((optText, idx) => {
                const btn = document.createElement('button');
                btn.id = `quiz-opt-${idx}`;
                btn.onclick = () => selectAnswer(idx);
                btn.className = "w-full text-left p-3.5 sm:p-4 rounded-xl bg-white hover:bg-parchment-100 border border-parchment-300 shadow-sm transition-all duration-150 flex items-center gap-3.5 active:scale-[0.99]";
                btn.innerHTML = `
                    <span class="w-8 h-8 rounded-lg bg-royal-900/10 text-royal-900 font-bold text-sm flex items-center justify-center shrink-0">
                        ${letters[idx]}
                    </span>
                    <span class="text-sm sm:text-base font-medium text-royal-950 leading-snug">${optText}</span>
                `;
                optionsContainer.appendChild(btn);
            });
        }

        function updateTimerDisplay() {
            const timerEl = document.getElementById('quiz-timer');
            const iconEl = document.getElementById('timer-icon');
            timerEl.textContent = `${state.timeLeft}s`;
            if (state.timeLeft <= 5) {
                timerEl.classList.add('text-rose-600');
                iconEl.classList.add('text-rose-600');
            } else {
                timerEl.classList.remove('text-rose-600');
                iconEl.classList.remove('text-rose-600');
            }
        }

        function handleTimeOut() {
            if (state.questionAnswered) return;
            state.questionAnswered = true;
            const currentQ = GAME_DATA.quizQuestions[state.currentQuestionIndex];
            revealQuizFeedback(false, currentQ.correctIndex, -1, true);
        }

        function selectAnswer(selectedIndex) {
            if (state.questionAnswered) return;
            state.questionAnswered = true;
            clearInterval(state.timerInterval);

            const currentQ = GAME_DATA.quizQuestions[state.currentQuestionIndex];
            const isCorrect = selectedIndex === currentQ.correctIndex;

            if (isCorrect) {
                state.quizCorrectCount++;
                const timeBonus = state.timeLeft * POINTS_PER_SECOND_BONUS;
                addScore(POINTS_PER_QUIZ_BASE + timeBonus);
            }

            revealQuizFeedback(isCorrect, currentQ.correctIndex, selectedIndex, false);
        }

        function revealQuizFeedback(isCorrect, correctIdx, selectedIdx, isTimeout) {
            const currentQ = GAME_DATA.quizQuestions[state.currentQuestionIndex];

            // Alle Optionen einfärben und deaktivieren
            currentQ.options.forEach((_, idx) => {
                const btn = document.getElementById(`quiz-opt-${idx}`);
                btn.disabled = true;
                btn.classList.remove('hover:bg-parchment-100');

                if (idx === correctIdx) {
                    btn.className = "w-full text-left p-3.5 sm:p-4 rounded-xl bg-emerald-50 border-2 border-emerald-500 shadow-sm flex items-center gap-3.5";
                    btn.querySelector('span:first-child').className = "w-8 h-8 rounded-lg bg-emerald-600 text-white font-bold text-sm flex items-center justify-center shrink-0";
                    btn.querySelector('span:first-child').textContent = "✓";
                } else if (idx === selectedIdx && !isCorrect) {
                    btn.className = "w-full text-left p-3.5 sm:p-4 rounded-xl bg-rose-50 border-2 border-rose-500 shadow-sm flex items-center gap-3.5 animate-shake";
                    btn.querySelector('span:first-child').className = "w-8 h-8 rounded-lg bg-rose-600 text-white font-bold text-sm flex items-center justify-center shrink-0";
                    btn.querySelector('span:first-child').textContent = "✗";
                } else {
                    btn.className = "w-full text-left p-3.5 sm:p-4 rounded-xl bg-white/50 border border-parchment-200 opacity-60 flex items-center gap-3.5";
                }
            });

            // Erklärung anzeigen
            const expBox = document.getElementById('quiz-explanation');
            const titleEl = document.getElementById('quiz-feedback-title');
            const textEl = document.getElementById('quiz-explanation-text');

            expBox.classList.remove('hidden');
            if (isTimeout) {
                titleEl.textContent = "⏰ Zeit abgelaufen!";
                titleEl.className = "font-bold mb-1 text-rose-700";
            } else if (isCorrect) {
                const bonus = state.timeLeft * POINTS_PER_SECOND_BONUS;
                titleEl.textContent = `🎉 Richtig! (+${POINTS_PER_QUIZ_BASE} Pkt. + ${bonus} Zeitbonus)`;
                titleEl.className = "font-bold mb-1 text-emerald-700";
            } else {
                titleEl.textContent = "❌ Leider nicht richtig";
                titleEl.className = "font-bold mb-1 text-rose-700";
            }
            textEl.textContent = currentQ.explanation;

            // Button-Text anpassen
            const nextBtn = document.getElementById('btn-next-question');
            const nextBtnText = document.getElementById('btn-next-question-text');
            if (state.currentQuestionIndex === GAME_DATA.quizQuestions.length - 1) {
                nextBtnText.textContent = "Auswertung anzeigen";
            } else {
                nextBtnText.textContent = "Nächste Frage";
            }
            nextBtn.classList.remove('hidden');
        }

        function nextQuestion() {
            state.currentQuestionIndex++;
            if (state.currentQuestionIndex < GAME_DATA.quizQuestions.length) {
                loadQuestion();
            } else {
                showResults();
            }
        }

        // ==========================================
        // AUSWERTUNG & RANGLISTE
        // ==========================================
        function showResults() {
            updateProgress(100);
            document.getElementById('screen-quiz').classList.add('hidden');
            document.getElementById('game-header').classList.add('hidden');
            document.getElementById('screen-result').classList.remove('hidden');

            const maxTimelinePoints = GAME_DATA.timelineEvents.length * POINTS_PER_TIMELINE_ITEM;
            const maxQuizPoints = GAME_DATA.quizQuestions.length * (POINTS_PER_QUIZ_BASE + 20 * POINTS_PER_SECOND_BONUS);
            const maxTotalPoints = maxTimelinePoints + maxQuizPoints;
            const percentage = Math.round((state.score / maxTotalPoints) * 100);

            document.getElementById('result-player-greeting').textContent = `Stark gespielt, ${state.playerName}!`;
            document.getElementById('final-score').textContent = state.score;
            document.getElementById('final-max-score').textContent = `/ ${maxTotalPoints} Pkt.`;
            document.getElementById('stat-timeline').textContent = `${state.timelineCorrectCount} / ${GAME_DATA.timelineEvents.length} richtig`;
            document.getElementById('stat-quiz').textContent = `${state.quizCorrectCount} / ${GAME_DATA.quizQuestions.length} richtig`;

            // Historischen Rang vergeben
            let rankTitle = "";
            let rankDesc = "";

            if (percentage >= 80) {
                rankTitle = "🏛️ Geschichts-Professor/in";
                rankDesc = "Exzellent! Du beherrschst sowohl die zeitliche Einordnung als auch die historischen Hintergründe souverän.";
            } else if (percentage >= 55) {
                rankTitle = "📜 Chronist/in der Geschichte";
                rankDesc = "Sehr solide Leistung! Du hast beim Referat gut aufgepasst und kennst die wichtigsten Zusammenhänge.";
            } else if (percentage >= 30) {
                rankTitle = "🧭 Geschichts-Entdecker/in";
                rankDesc = "Guter Einstieg! Ein paar Jahreszahlen oder Details waren knifflig – probier es gerne direkt noch einmal.";
            } else {
                rankTitle = "⏳ Zeitreisende/r in Ausbildung";
                rankDesc = "Aller Anfang ist schwer! Jetzt kennst du die Lösungen – starte eine zweite Runde für den Highscore!";
            }

            document.getElementById('result-rank-title').textContent = rankTitle;
            document.getElementById('result-rank-desc').textContent = rankDesc;
        }

        // Ergebnis in die Zwischenablage kopieren (für Chat/Tafelvergleich)
        function copyResultToClipboard() {
            const text = `🏆 ${GAME_DATA.topicTitle} – Geschichts-Challenge\n👤 ${state.playerName}: ${state.score} Punkte (${document.getElementById('result-rank-title').textContent})`;
            
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            const btn = document.getElementById('btn-copy-result');
            const originalHTML = btn.innerHTML;
            btn.innerHTML = `<span class="text-emerald-700 font-bold">✓ Ergebnis kopiert!</span>`;
            setTimeout(() => {
                btn.innerHTML = originalHTML;
            }, 2000);
        }

        function resetGame() {
            document.getElementById('screen-result').classList.add('hidden');
            document.getElementById('progress-container').classList.add('hidden');
            document.getElementById('screen-start').classList.remove('hidden');
        }
    </script>
</body>
</html>
