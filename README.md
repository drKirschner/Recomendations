# Recomendations
My first repository on GitHub
<!DOCTYPE html>
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>სამედიცინო დანიშნულება — საბეჭდი ფორმა</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans Georgian -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Georgian:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Noto Sans Georgian', sans-serif;
            background-color: #f1f5f9;
            color: #0f172a;
        }

        /* A4 ფურცლის ზომები ეკრანზე */
        .a4-sheet {
            width: 210mm;
            min-height: 297mm;
            background: #ffffff;
            box-shadow: 0 10px 30px -5px rgba(15, 23, 42, 0.12);
            margin: 0 auto;
            padding: 16mm 18mm;
            box-sizing: border-box;
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        /* მობილურ და პატარა ეკრანებზე A4 ფურცლის ადაპტაცია */
        @media screen and (max-width: 1200px) {
            .a4-wrapper {
                overflow-x: auto;
                padding-bottom: 1rem;
            }
        }

        /* ბეჭდვის ოპტიმიზაცია (@media print) */
        @media print {
            @page {
                size: A4 portrait;
                margin: 0;
            }

            html, body {
                width: 210mm;
                height: 297mm;
                background: #ffffff !important;
                margin: 0 !important;
                padding: 0 !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }

            /* მარცხენა პანელის, ჰედერის და ღილაკების დამალვა */
            .no-print {
                display: none !important;
            }

            .main-layout {
                display: block !important;
                padding: 0 !important;
                margin: 0 !important;
            }

            .preview-pane {
                width: 100% !important;
                padding: 0 !important;
                margin: 0 !important;
                background: transparent !important;
                overflow: visible !important;
            }

            .a4-wrapper {
                overflow: visible !important;
                padding: 0 !important;
                margin: 0 !important;
            }

            .a4-sheet {
                width: 210mm !important;
                min-height: 297mm !important;
                box-shadow: none !important;
                margin: 0 !important;
                padding: 15mm 18mm !important;
                border: none !important;
                page-break-after: avoid;
            }
        }

        /* სქროლბარის სტილიზაცია */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="antialiased selection:bg-teal-100 selection:text-teal-900">

    <!-- ზედა სამართავი პანელი (არ იბეჭდება) -->
    <header class="no-print sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200 px-4 sm:px-6 py-3 shadow-sm">
        <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-sm">
                    <!-- სამედიცინო ჯვრის / დოკუმენტის აიქონი -->
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-3-3v6m5 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                    </svg>
                </div>
                <div>
                    <h1 class="text-base sm:text-lg font-bold text-slate-800 leading-tight">სამედიცინო დანიშნულება</h1>
                    <p class="text-xs text-slate-500">საბეჭდი რეცეპტისა და დანიშნულების ფურცლის გენერატორი</p>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <button type="button" onclick="fillDemoData()" class="px-3 py-2 text-xs sm:text-sm font-medium text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-xl transition flex items-center gap-1.5" title="ნიმუშის შევსება">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-slate-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
                    </svg>
                    <span>ნიმუში</span>
                </button>

                <button type="button" onclick="openClearModal()" class="px-3.5 py-2 text-xs sm:text-sm font-medium text-rose-700 bg-rose-50 hover:bg-rose-100 border border-rose-200 rounded-xl transition flex items-center gap-1.5">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                    </svg>
                    <span>ფორმის გასუფთავება</span>
                </button>

                <button type="button" onclick="window.print()" class="px-4 sm:px-5 py-2 text-xs sm:text-sm font-semibold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 rounded-xl shadow-sm transition flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
                    </svg>
                    <span>ამობეჭდვა / PDF-ად შენახვა</span>
                </button>
            </div>
        </div>
    </header>

    <!-- შეტყობინების Toast ბანერი -->
    <div id="toast" class="no-print fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-800 text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-lg flex items-center gap-2.5">
        <span class="w-2 h-2 rounded-full bg-teal-400"></span>
        <span id="toast-message">მონაცემები შენახულია</span>
    </div>

    <!-- მთავარი ორნაწილიანი კონტეინერი -->
    <main class="main-layout max-w-[1600px] mx-auto grid grid-cols-1 lg:grid-cols-12 gap-6 p-4 sm:p-6">

        <!-- მარცხენა პანელი: შესავსები ფორმა (Editor) -->
        <section class="no-print lg:col-span-5 xl:col-span-5 space-y-5">

            <!-- 1. კლინიკისა და ექიმის რეკვიზიტები (ინახება localStorage-ში) -->
            <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                <div class="bg-slate-50/80 px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-teal-100 text-teal-700 text-xs font-bold flex items-center justify-center">1</span>
                        <h2 class="font-semibold text-sm text-slate-800">კლინიკა და ექიმი</h2>
                    </div>
                    <span class="text-[11px] font-medium text-teal-700 bg-teal-50 border border-teal-200/70 px-2.5 py-0.5 rounded-full">
                        ავტომატურად ინახება
                    </span>
                </div>

                <div class="p-5 space-y-4">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">კლინიკის / დაწესებულების დასახელება</label>
                        <input type="text" id="clinicName" placeholder="მაგ: შპს „მედცენტრი პლუსი“"
                            class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">მისამართი</label>
                            <input type="text" id="clinicAddress" placeholder="მაგ: თბილისი, ჭავჭავაძის გამზ. №12"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">საკონტაქტო ტელეფონი</label>
                            <input type="text" id="clinicPhone" placeholder="მაგ: 032 2 00 00 00"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                    </div>

                    <div class="border-t border-slate-100 pt-3 grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">ექიმის სახელი და გვარი</label>
                            <input type="text" id="doctorName" placeholder="მაგ: დოქტ. გიორგი ბერიძე"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">ექიმის სპეციალობა</label>
                            <input type="text" id="doctorSpecialty" placeholder="მაგ: ექიმი-თერაპევტი / კარდიოლოგი"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                    </div>
                </div>
            </div>

            <!-- 2. პაციენტის მონაცემები და თარიღი -->
            <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                <div class="bg-slate-50/80 px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-teal-100 text-teal-700 text-xs font-bold flex items-center justify-center">2</span>
                        <h2 class="font-semibold text-sm text-slate-800">პაციენტის მონაცემები</h2>
                    </div>
                    <span class="text-[11px] text-slate-400">ვიზიტის რეკვიზიტები</span>
                </div>

                <div class="p-5 space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        <div class="sm:col-span-2">
                            <label class="block text-xs font-medium text-slate-600 mb-1">პაციენტის სახელი და გვარი</label>
                            <input type="text" id="patientName" placeholder="მაგ: ნინო კვარაცხელია"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">ვიზიტის თარიღი</label>
                            <input type="date" id="visitDate"
                                class="w-full px-3 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">ასაკი / დაბადების თარიღი</label>
                            <input type="text" id="patientAge" placeholder="მაგ: 34 წელი (12.05.1992)"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">პირადი ნომერი <span class="text-slate-400 font-normal">(არასავალდებულო)</span></label>
                            <input type="text" id="patientId" maxlength="11" placeholder="01000000000"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">დიაგნოზი / ჩივილები (ICD-10)</label>
                        <textarea id="diagnosis" rows="2" placeholder="მაგ: J06.9 — ზედა სასუნთქი გზების მწვავე ინფექცია, დაუზუსტებელი..."
                            class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition resize-y"></textarea>
                    </div>
                </div>
            </div>

            <!-- 3. მედიკამენტები და დანიშნულება -->
            <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                <div class="bg-slate-50/80 px-5 py-3.5 border-b border-slate-200/80 flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span class="w-6 h-6 rounded-lg bg-teal-100 text-teal-700 text-xs font-bold flex items-center justify-center">3</span>
                        <h2 class="font-semibold text-sm text-slate-800">მედიკამენტების დანიშნულება (Rp/)</h2>
                    </div>
                    <button type="button" onclick="addMedication()" class="px-3 py-1.5 text-xs font-semibold text-teal-700 bg-teal-50 hover:bg-teal-100 border border-teal-200 rounded-lg transition flex items-center gap-1">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                        </svg>
                        <span>მედიკამენტის დამატება</span>
                    </button>
                </div>

                <div class="p-5 space-y-3" id="medications-container">
                    <!-- მედიკამენტების ბლოკები გენერირდება დინამიურად JS-ით -->
                </div>
            </div>

            <!-- 4. დამატებითი რეკომენდაციები და განმეორებითი ვიზიტი -->
            <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
                <div class="bg-slate-50/80 px-5 py-3.5 border-b border-slate-200/80 flex items-center gap-2">
                    <span class="w-6 h-6 rounded-lg bg-teal-100 text-teal-700 text-xs font-bold flex items-center justify-center">4</span>
                    <h2 class="font-semibold text-sm text-slate-800">რეჟიმი და რეკომენდაციები</h2>
                </div>

                <div class="p-5 space-y-4">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">დამატებითი რეკომენდაციები / კვებისა და ცხოვრების რეჟიმი</label>
                        <textarea id="recommendations" rows="3" placeholder="მაგ: თბილი სითხეების მიღება, მოსვენებითი რეჟიმი, ლაბორატორიული ანალიზების კონტროლი..."
                            class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition resize-y"></textarea>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">განმეორებითი ვიზიტის თარიღი</label>
                            <input type="date" id="followUpDate"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-slate-600 mb-1">დოკუმენტის ნომერი <span class="text-slate-400 font-normal">(არასავალდებულო)</span></label>
                            <input type="text" id="docNumber" placeholder="მაგ: № 2026-0412"
                                class="w-full px-3.5 py-2 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500 transition">
                        </div>
                    </div>
                </div>
            </div>

        </section>

        <!-- მარჯვენა პანელი: A4 საბეჭდი ფურცლის წინასწარი ხედი (Live Preview) -->
        <section class="preview-pane lg:col-span-7 xl:col-span-7 flex flex-col items-center">
            <div class="no-print w-full max-w-[210mm] flex items-center justify-between mb-3 px-1">
                <span class="text-xs font-medium text-slate-500 flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                    ცოცხალი წინასწარი ხედი (A4 ფორმატი — 210 × 297 მმ)
                </span>
                <span class="text-xs text-slate-400">ბეჭდვისას ავტომატურად სწორდება ფურცელზე</span>
            </div>

            <div class="a4-wrapper w-full">
                <!-- უშუალოდ A4 საბეჭდი დოკუმენტი -->
                <article id="printable-document" class="a4-sheet text-slate-900">
                    
                    <!-- ზედა და შუა ნაწილი -->
                    <div>
                        <!-- კლინიკის ბლანკის თავსართი (Letterhead) -->
                        <header class="border-b-2 border-teal-700 pb-4 mb-5 flex justify-between items-start gap-4">
                            <div class="flex items-start gap-3">
                                <!-- მინიმალისტური სამედიცინო ემბლემა -->
                                <div class="w-11 h-11 rounded-lg border-2 border-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-teal-700" viewBox="0 0 24 24" fill="currentColor">
                                        <path d="M10 3h4v7h7v4h-7v7h-4v-7H3v-4h7V3z"/>
                                    </svg>
                                </div>
                                <div>
                                    <h1 id="prev-clinicName" class="text-lg font-bold text-slate-900 tracking-tight">სამედიცინო დაწესებულების დასახელება</h1>
                                    <p id="prev-clinicAddress" class="text-xs text-slate-600 mt-0.5">მისამართი მითითებული არ არის</p>
                                    <p id="prev-clinicPhone" class="text-xs text-slate-600">ტელ: —</p>
                                </div>
                            </div>

                            <div class="text-right shrink-0">
                                <div class="inline-block bg-teal-50 border border-teal-200 px-3 py-1 rounded text-xs font-bold text-teal-800 uppercase tracking-wider">
                                    სამედიცინო დანიშნულება
                                </div>
                                <p id="prev-docNumber-wrap" class="text-xs text-slate-500 mt-1.5 hidden">
                                    დოკუმენტი: <span id="prev-docNumber" class="font-semibold text-slate-700"></span>
                                </p>
                                <p class="text-xs text-slate-600 mt-1">
                                    თარიღი: <span id="prev-visitDate" class="font-semibold text-slate-900"></span>
                                </p>
                            </div>
                        </header>

                        <!-- პაციენტის საინფორმაციო ბლოკი -->
                        <div class="bg-slate-50 border border-slate-200 rounded-lg p-3.5 mb-5">
                            <div class="grid grid-cols-12 gap-y-2 gap-x-4 text-xs">
                                <div class="col-span-8">
                                    <span class="text-slate-500 block text-[10px] uppercase tracking-wider">პაციენტი (სახელი, გვარი)</span>
                                    <span id="prev-patientName" class="text-sm font-bold text-slate-900">____________________________________</span>
                                </div>
                                <div class="col-span-4">
                                    <span class="text-slate-500 block text-[10px] uppercase tracking-wider">ასაკი / დაბ. თარიღი</span>
                                    <span id="prev-patientAge" class="text-sm font-semibold text-slate-800">—</span>
                                </div>
                                <div id="prev-patientId-wrap" class="col-span-12 pt-1 border-t border-slate-200/70 hidden">
                                    <span class="text-slate-500 text-[11px]">პირადი ნომერი: </span>
                                    <span id="prev-patientId" class="font-mono font-semibold text-slate-800"></span>
                                </div>
                            </div>
                        </div>

                        <!-- დიაგნოზი / ჩივილები -->
                        <div class="mb-5">
                            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800 border-b border-slate-200 pb-1 mb-2">
                                დიაგნოზი / კლინიკური შეფასება
                            </h2>
                            <p id="prev-diagnosis" class="text-xs leading-relaxed text-slate-800 whitespace-pre-line min-h-[24px]">
                                —
                            </p>
                        </div>

                        <!-- დანიშნული მედიკამენტების ცხრილი -->
                        <div class="mb-6">
                            <div class="flex items-center justify-between border-b border-slate-200 pb-1 mb-2.5">
                                <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">
                                    დანიშნული მედიკამენტები (Rp/)
                                </h2>
                                <span class="text-[10px] text-slate-400">მიღების წესი და ხანგრძლივობა</span>
                            </div>

                            <table class="w-full border-collapse text-left text-xs">
                                <thead>
                                    <tr class="bg-slate-100 text-slate-700 border-y border-slate-300">
                                        <th class="py-2 px-2.5 font-semibold w-8 text-center">№</th>
                                        <th class="py-2 px-2.5 font-semibold w-[36%]">მედიკამენტი და დოზირება</th>
                                        <th class="py-2 px-2.5 font-semibold w-[40%]">მიღების წესი / ჯერადობა</th>
                                        <th class="py-2 px-2.5 font-semibold w-[16%] text-right">ხანგრძლივობა</th>
                                    </tr>
                                </thead>
                                <tbody id="prev-medications-body" class="divide-y divide-slate-200">
                                    <!-- მედიკამენტების სტრიქონები გენერირდება JS-ით -->
                                </tbody>
                            </table>
                        </div>

                        <!-- დამატებითი რეკომენდაციები და განმეორებითი ვიზიტი -->
                        <div id="prev-recommendations-section" class="mb-4">
                            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800 border-b border-slate-200 pb-1 mb-2">
                                დამატებითი რეკომენდაციები და რეჟიმი
                            </h2>
                            <p id="prev-recommendations" class="text-xs leading-relaxed text-slate-800 whitespace-pre-line">
                                —
                            </p>
                        </div>

                        <div id="prev-followUp-wrap" class="mt-3 inline-flex items-center gap-2 bg-amber-50/80 border border-amber-200/80 px-3 py-1.5 rounded text-xs hidden">
                            <span class="font-semibold text-amber-900">განმეორებითი ვიზიტი:</span>
                            <span id="prev-followUpDate" class="font-bold text-slate-900"></span>
                        </div>
                    </div>

                    <!-- ქვედა ნაწილი: ექიმის ხელმოწერა და ბეჭდის ადგილი -->
                    <footer class="pt-6 mt-8 border-t border-slate-300">
                        <div class="flex justify-between items-end gap-6">
                            <!-- ექიმის მონაცემები -->
                            <div class="space-y-1">
                                <p class="text-[11px] uppercase tracking-wider text-slate-400">მკურნალი ექიმი</p>
                                <p id="prev-doctorName" class="text-sm font-bold text-slate-900">ექიმის სახელი, გვარი</p>
                                <p id="prev-doctorSpecialty" class="text-xs text-slate-600">სპეციალობა</p>
                            </div>

                            <!-- ხელმოწერისა და ბეჭდის ადგილი -->
                            <div class="flex items-end gap-6">
                                <div class="text-center">
                                    <div class="w-40 border-b border-slate-400 h-10"></div>
                                    <span class="text-[10px] text-slate-500 block mt-1">ექიმის ხელმოწერა</span>
                                </div>

                                <div class="w-20 h-20 rounded-full border border-dashed border-slate-300 flex items-center justify-center text-center p-1 shrink-0">
                                    <span class="text-[9px] text-slate-400 leading-tight">ბეჭდის<br>ადგილი<br>(ბ.ა.)</span>
                                </div>
                            </div>
                        </div>

                        <div class="mt-4 pt-2 border-t border-slate-100 flex justify-between text-[10px] text-slate-400">
                            <span>დოკუმენტი ძალაშია ექიმის ხელმოწერითა და პირადი/დაწესებულების ბეჭდით</span>
                            <span id="prev-footer-clinic"></span>
                        </div>
                    </footer>

                </article>
            </div>
        </section>

    </main>

    <!-- ფორმის გასუფთავების დამადასტურებელი მოდალი (alert/confirm-ის ნაცვლად) -->
    <div id="clear-modal" class="no-print fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 transform transition-all">
            <div class="flex items-center gap-3 mb-3">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                    </svg>
                </div>
                <h3 class="text-base font-bold text-slate-900">პაციენტის ფორმის გასუფთავება</h3>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed mb-5">
                გასუფთავდება პაციენტის მონაცემები, დიაგნოზი, მედიკამენტები და რეკომენდაციები. 
                <strong class="text-slate-800">კლინიკისა და ექიმის რეკვიზიტები შენარჩუნდება.</strong>
            </p>
            <div class="flex justify-end gap-2.5">
                <button type="button" onclick="closeClearModal()" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition">
                    გაუქმება
                </button>
                <button type="button" onclick="confirmClearPatientData()" class="px-4 py-2 text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700 rounded-xl transition">
                    დიახ, გასუფთავდეს
                </button>
            </div>
        </div>
    </div>

    <script>
        // localStorage-ის გასაღები კლინიკისა და ექიმის მუდმივი რეკვიზიტებისთვის
        const STORAGE_KEY = 'med_prescription_provider_v1';

        // მედიკამენტების მასივი
        let medications = [
            { id: Date.now(), name: '', dosage: '', instructions: '', duration: '' }
        ];

        // დღევანდელი თარიღის მიღება YYYY-MM-DD ფორმატში
        function getTodayISO() {
            const now = new Date();
            const offset = now.getTimezoneOffset();
            const localDate = new Date(now.getTime() - (offset * 60 * 1000));
            return localDate.toISOString().split('T')[0];
        }

        // თარიღის ფორმატირება ქართულ/სტანდარტულ ვიზუალზე (DD.MM.YYYY)
        function formatDateGE(isoDate) {
            if (!isoDate) return '—';
            const parts = isoDate.split('-');
            if (parts.length !== 3) return isoDate;
            return `${parts[2]}.${parts[1]}.${parts[0]}`;
        }

        // შეტყობინების ჩვენება (Toast)
        let toastTimer;
        function showToast(message) {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-message');
            msgEl.textContent = message;
            toast.classList.remove('translate-y-20', 'opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 2500);
        }

        // კლინიკისა და ექიმის მონაცემების შენახვა localStorage-ში
        function saveProviderInfo() {
            try {
                const data = {
                    clinicName: document.getElementById('clinicName').value,
                    clinicAddress: document.getElementById('clinicAddress').value,
                    clinicPhone: document.getElementById('clinicPhone').value,
                    doctorName: document.getElementById('doctorName').value,
                    doctorSpecialty: document.getElementById('doctorSpecialty').value
                };
                localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
            } catch (e) {
                console.warn('localStorage მიუწვდომელია:', e);
            }
        }

        // შენახული რეკვიზიტების ჩატვირთვა localStorage-იდან
        function loadProviderInfo() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const data = JSON.parse(saved);
                    document.getElementById('clinicName').value = data.clinicName || '';
                    document.getElementById('clinicAddress').value = data.clinicAddress || '';
                    document.getElementById('clinicPhone').value = data.clinicPhone || '';
                    document.getElementById('doctorName').value = data.doctorName || '';
                    document.getElementById('doctorSpecialty').value = data.doctorSpecialty || '';
                }
            } catch (e) {
                console.warn('მონაცემების წაკითხვის შეცდომა:', e);
            }
        }

        // ახალი მედიკამენტის დამატება
        function addMedication() {
            medications.push({
                id: Date.now() + Math.random(),
                name: '',
                dosage: '',
                instructions: '',
                duration: ''
            });
            renderMedicationsEditor();
            updatePreview();
        }

        // მედიკამენტის წაშლა
        function removeMedication(id) {
            if (medications.length === 1) {
                // თუ მხოლოდ ერთია, უბრალოდ გავასუფთაოთ ველები
                medications[0] = { id: medications[0].id, name: '', dosage: '', instructions: '', duration: '' };
            } else {
                medications = medications.filter(m => m.id !== id);
            }
            renderMedicationsEditor();
            updatePreview();
        }

        // მედიკამენტის ველის განახლება
        function updateMedicationField(id, field, value) {
            const med = medications.find(m => m.id === id);
            if (med) {
                med[field] = value;
                updatePreview();
            }
        }

        // მარცხენა პანელში მედიკამენტების ფორმების რენდერი
        function renderMedicationsEditor() {
            const container = document.getElementById('medications-container');
            container.innerHTML = '';

            medications.forEach((med, index) => {
                const card = document.createElement('div');
                card.className = 'p-3.5 bg-slate-50/90 border border-slate-200/90 rounded-xl space-y-2.5 relative group';

                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold text-teal-700">მედიკამენტი #${index + 1}</span>
                        <button type="button" onclick="removeMedication(${med.id})" class="text-slate-400 hover:text-rose-600 p-1 rounded-lg hover:bg-rose-50 transition" title="წაშლა">
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        <div class="sm:col-span-2">
                            <input type="text" value="${escapeHtml(med.name)}" oninput="updateMedicationField(${med.id}, 'name', this.value)"
                                placeholder="მედიკამენტის დასახელება (მაგ: ამოქსიცილინი)"
                                class="w-full px-3 py-1.5 text-sm bg-white border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500">
                        </div>
                        <div>
                            <input type="text" value="${escapeHtml(med.dosage)}" oninput="updateMedicationField(${med.id}, 'dosage', this.value)"
                                placeholder="დოზა (მაგ: 500 მგ)"
                                class="w-full px-3 py-1.5 text-sm bg-white border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        <div class="sm:col-span-2">
                            <input type="text" value="${escapeHtml(med.instructions)}" oninput="updateMedicationField(${med.id}, 'instructions', this.value)"
                                placeholder="მიღების წესი (მაგ: 1 ტაბ. 2-ჯერ დღეში ჭამის შემდეგ)"
                                class="w-full px-3 py-1.5 text-sm bg-white border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500">
                        </div>
                        <div>
                            <input type="text" value="${escapeHtml(med.duration)}" oninput="updateMedicationField(${med.id}, 'duration', this.value)"
                                placeholder="ხანგრძლივობა (7 დღე)"
                                class="w-full px-3 py-1.5 text-sm bg-white border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-teal-500/30 focus:border-teal-500">
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        // XSS-ისგან დაცვა HTML ატრიბუტებში ჩასმისას
        function escapeHtml(str) {
            if (!str) return '';
            return str
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        // მარჯვენა A4 დოკუმენტის რეალურ დროში განახლება
        function updatePreview() {
            // 1. კლინიკა და ექიმი
            const clinicName = document.getElementById('clinicName').value.trim();
            const clinicAddress = document.getElementById('clinicAddress').value.trim();
            const clinicPhone = document.getElementById('clinicPhone').value.trim();
            const doctorName = document.getElementById('doctorName').value.trim();
            const doctorSpecialty = document.getElementById('doctorSpecialty').value.trim();

            document.getElementById('prev-clinicName').textContent = clinicName || 'სამედიცინო დაწესებულება';
            document.getElementById('prev-clinicAddress').textContent = clinicAddress || 'მისამართი მითითებული არ არის';
            document.getElementById('prev-clinicPhone').textContent = clinicPhone ? `ტელ: ${clinicPhone}` : 'ტელ: —';
            document.getElementById('prev-footer-clinic').textContent = clinicName || '';

            document.getElementById('prev-doctorName').textContent = doctorName || '_______________________';
            document.getElementById('prev-doctorSpecialty').textContent = doctorSpecialty || 'ექიმი-სპეციალისტი';

            // 2. პაციენტი და თარიღი
            const patientName = document.getElementById('patientName').value.trim();
            const visitDate = document.getElementById('visitDate').value;
            const patientAge = document.getElementById('patientAge').value.trim();
            const patientId = document.getElementById('patientId').value.trim();
            const diagnosis = document.getElementById('diagnosis').value.trim();

            document.getElementById('prev-patientName').textContent = patientName || '____________________________________';
            document.getElementById('prev-visitDate').textContent = formatDateGE(visitDate);
            document.getElementById('prev-patientAge').textContent = patientAge || '—';

            const idWrap = document.getElementById('prev-patientId-wrap');
            if (patientId) {
                idWrap.classList.remove('hidden');
                document.getElementById('prev-patientId').textContent = patientId;
            } else {
                idWrap.classList.add('hidden');
            }

            document.getElementById('prev-diagnosis').textContent = diagnosis || '—';

            // 3. მედიკამენტების ცხრილი
            const tbody = document.getElementById('prev-medications-body');
            tbody.innerHTML = '';

            const validMeds = medications.filter(m => m.name.trim() || m.dosage.trim() || m.instructions.trim() || m.duration.trim());

            if (validMeds.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="4" class="py-4 px-3 text-center text-slate-400 italic">
                            მედიკამენტები ჯერ არ არის დამატებული
                        </td>
                    </tr>
                `;
            } else {
                validMeds.forEach((med, idx) => {
                    const tr = document.createElement('tr');
                    tr.className = idx % 2 === 1 ? 'bg-slate-50/60' : 'bg-white';

                    const nameAndDose = [med.name.trim(), med.dosage.trim()].filter(Boolean).join(' — ');

                    tr.innerHTML = `
                        <td class="py-2.5 px-2.5 text-center font-semibold text-slate-600 align-top">${idx + 1}.</td>
                        <td class="py-2.5 px-2.5 font-bold text-slate-900 align-top">${escapeHtml(nameAndDose || '—')}</td>
                        <td class="py-2.5 px-2.5 text-slate-800 align-top">${escapeHtml(med.instructions.trim() || '—')}</td>
                        <td class="py-2.5 px-2.5 text-right font-medium text-slate-800 align-top">${escapeHtml(med.duration.trim() || '—')}</td>
                    `;
                    tbody.appendChild(tr);
                });
            }

            // 4. რეკომენდაციები და განმეორებითი ვიზიტი
            const recommendations = document.getElementById('recommendations').value.trim();
            const followUpDate = document.getElementById('followUpDate').value;
            const docNumber = document.getElementById('docNumber').value.trim();

            document.getElementById('prev-recommendations').textContent = recommendations || '—';

            const followUpWrap = document.getElementById('prev-followUp-wrap');
            if (followUpDate) {
                followUpWrap.classList.remove('hidden');
                document.getElementById('prev-followUpDate').textContent = formatDateGE(followUpDate);
            } else {
                followUpWrap.classList.add('hidden');
            }

            const docNumWrap = document.getElementById('prev-docNumber-wrap');
            if (docNumber) {
                docNumWrap.classList.remove('hidden');
                document.getElementById('prev-docNumber').textContent = docNumber;
            } else {
                docNumWrap.classList.add('hidden');
            }
        }

        // მოდალის მართვა ფორმის გასუფთავებისთვის
        function openClearModal() {
            const modal = document.getElementById('clear-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeClearModal() {
            const modal = document.getElementById('clear-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // პაციენტის მონაცემების გასუფთავება (კლინიკისა და ექიმის მონაცემების შენარჩუნებით)
        function confirmClearPatientData() {
            document.getElementById('patientName').value = '';
            document.getElementById('visitDate').value = getTodayISO();
            document.getElementById('patientAge').value = '';
            document.getElementById('patientId').value = '';
            document.getElementById('diagnosis').value = '';
            document.getElementById('recommendations').value = '';
            document.getElementById('followUpDate').value = '';
            document.getElementById('docNumber').value = '';

            medications = [
                { id: Date.now(), name: '', dosage: '', instructions: '', duration: '' }
            ];

            renderMedicationsEditor();
            updatePreview();
            closeClearModal();
            showToast('პაციენტის ფორმა გასუფთავდა');
        }

        // სადემონსტრაციო მონაცემების სწრაფი შევსება სანახავად
        function fillDemoData() {
            if (!document.getElementById('clinicName').value) {
                document.getElementById('clinicName').value = 'შპს „მედცენტრი ვიტა“';
                document.getElementById('clinicAddress').value = 'ქ. თბილისი, ი. ჭავჭავაძის გამზ. №37';
                document.getElementById('clinicPhone').value = '032 2 45 67 89';
                document.getElementById('doctorName').value = 'დოქტ. გიორგი მაისურაძე';
                document.getElementById('doctorSpecialty').value = 'ექიმი-თერაპევტი';
                saveProviderInfo();
            }

            document.getElementById('patientName').value = 'ნინო ბერიძე';
            document.getElementById('visitDate').value = getTodayISO();
            document.getElementById('patientAge').value = '32 წელი (14.08.1994)';
            document.getElementById('patientId').value = '01024056789';
            document.getElementById('diagnosis').value = 'J06.9 — ზედა სასუნთქი გზების მწვავე რესპირატორული ინფექცია, მსუბუქი მიმდინარეობა.';
            document.getElementById('recommendations').value = '1. თბილი სითხეების უხვად მიღება (1.5–2 ლიტრი დღეში).\n2. ოთახის ხშირი განიავება და მოსვენებითი რეჟიმი 3-4 დღის განმავლობაში.\n3. ტემპერატურის 38.5°C-ზე მეტად მატების შემთხვევაში სიცხის დამწევი საშუალების მიღება.';
            document.getElementById('docNumber').value = '№ 2026-108';

            // 7 დღის შემდეგი თარიღი განმეორებითი ვიზიტისთვის
            const nextWeek = new Date();
            nextWeek.setDate(nextWeek.getDate() + 7);
            document.getElementById('followUpDate').value = nextWeek.toISOString().split('T')[0];

            medications = [
                {
                    id: Date.now() + 1,
                    name: 'პარაცეტამოლი',
                    dosage: '500 მგ',
                    instructions: '1 ტაბლეტი საჭიროებისამებრ (ტემპერატურა > 38.5°C), არაუმეტეს 4-ჯერ დღეში',
                    duration: '3-5 დღე'
                },
                {
                    id: Date.now() + 2,
                    name: 'ვიტამინი C + თუთია',
                    dosage: '500 მგ / 15 მგ',
                    instructions: '1 კაფსულა 1-ჯერ დღეში, დილით ჭამის შემდეგ',
                    duration: '10 დღე'
                },
                {
                    id: Date.now() + 3,
                    name: 'ყელის საწუწნი ტაბლეტები (ანტისეპტიკი)',
                    dosage: '1 ტაბ.',
                    instructions: '1 ტაბლეტი გასაწუწნად ყოველ 4 საათში ერთხელ (ჭამის შემდეგ)',
                    duration: '5 დღე'
                }
            ];

            renderMedicationsEditor();
            updatePreview();
            showToast('სადემონსტრაციო დანიშნულება შეივსო');
        }

        // აპლიკაციის ინიციალიზაცია
        window.addEventListener('DOMContentLoaded', () => {
            loadProviderInfo();
            document.getElementById('visitDate').value = getTodayISO();

            // ავტომატური შენახვა კლინიკისა და ექიმის ველების შეცვლისას
            const providerFields = ['clinicName', 'clinicAddress', 'clinicPhone', 'doctorName', 'doctorSpecialty'];
            providerFields.forEach(id => {
                document.getElementById(id).addEventListener('input', () => {
                    saveProviderInfo();
                    updatePreview();
                });
            });

            // პაციენტისა და დანიშნულების ველების მოსმენა
            const patientFields = ['patientName', 'visitDate', 'patientAge', 'patientId', 'diagnosis', 'recommendations', 'followUpDate', 'docNumber'];
            patientFields.forEach(id => {
                document.getElementById(id).addEventListener('input', updatePreview);
            });

            renderMedicationsEditor();
            updatePreview();
        });
    </script>
</body>
</html>
