# Abdullah-hosting-website
<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عبداللہ ہوسٹنگ اور کوڈ ایڈیٹر - All-in-One Platform</title>
<!-- Tailwind CSS via CDN -->
<script src="https://cdn.tailwindcss.com"></script>
<!-- FontAwesome Icons -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<!-- Google Fonts: Noto Nastaliq Urdu & Inter -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Noto+Naskh+Arabic:wght@400;600;700&display=swap" rel="stylesheet">

<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: {
        colors: {
          gold: {
            300: '#f6e093',
            400: '#eed06c',
            500: '#e8bd58',
            600: '#c59b42',
            700: '#a37b2d',
          },
          dark: {
            900: '#080808',
            800: '#111111',
            700: '#181818',
            600: '#242424',
          }
        },
        fontFamily: {
          urdu: ['Noto Naskh Arabic', 'Tahoma', 'Arial', 'sans-serif'],
          sans: ['Inter', 'sans-serif']
        }
      }
    }
  }
</script>

<style>
  body {
    background-color: #080808;
    color: #f3f4f6;
    font-family: 'Noto Naskh Arabic', 'Inter', sans-serif;
  }
  
  /* Custom Scrollbars */
  ::-webkit-scrollbar {
    width: 6px;
    height: 6px;
  }
  ::-webkit-scrollbar-track {
    background: #111;
  }
  ::-webkit-scrollbar-thumb {
    background: #333;
    border-radius: 3px;
  }
  ::-webkit-scrollbar-thumb:hover {
    background: #c59b42;
  }

  /* Glassmorphism styling */
  .glass-card {
    background: rgba(20, 20, 20, 0.85);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(197, 155, 66, 0.25);
  }
  .glass-card:hover {
    border-color: rgba(232, 189, 88, 0.45);
  }

  /* Custom Glow Effect */
  .gold-glow {
    box-shadow: 0 0 15px rgba(232, 189, 88, 0.15);
  }
  
  .gold-gradient-text {
    background: linear-gradient(135deg, #fff 0%, #e8bd58 50%, #a37b2d 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  /* Code Editor Font */
  .editor-textarea {
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
    tab-size: 2;
  }
</style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-gold-500 selection:text-black">

  <!-- TOP HEADER / NAVIGATION -->
  <header class="sticky top-0 z-50 bg-dark-800/90 backdrop-blur-md border-b border-gold-600/30 px-4 py-3 shadow-lg">
    <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-4">
      
      <!-- Brand Logo -->
      <div class="flex items-center space-x-3 space-x-reverse cursor-pointer" onclick="switchTab('hosting')">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-gold-600 to-gold-400 flex items-center justify-center text-dark-900 font-bold text-xl shadow-md gold-glow">
          <i class="fa-solid fa-server"></i>
        </div>
        <div>
          <span class="text-xl font-extrabold tracking-wider text-white">ABDULLAH <span class="text-gold-500">HOSTING</span></span>
          <span class="block text-xs text-gray-400">مفت ویب ہوسٹنگ اور آن لائن کوڈ ایڈیٹر</span>
        </div>
      </div>

      <!-- Navigation Tabs (One Click Switcher) -->
      <nav class="flex items-center gap-2 bg-dark-900 p-1.5 rounded-xl border border-gold-600/20">
        <button id="btn-tab-hosting" onclick="switchTab('hosting')" 
          class="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-300 bg-gold-500 text-dark-900 shadow-md">
          <i class="fa-solid fa-cloud-arrow-up"></i>
          <span>ہوسٹنگ پورٹل</span>
        </button>

        <button id="btn-tab-editor" onclick="switchTab('editor')" 
          class="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-300 text-gray-300 hover:text-gold-400 hover:bg-dark-700">
          <i class="fa-solid fa-code"></i>
          <span>کوڈ ایڈیٹر</span>
        </button>

        <button id="btn-tab-sites" onclick="switchTab('sites')" 
          class="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-300 text-gray-300 hover:text-gold-400 hover:bg-dark-700">
          <i class="fa-solid fa-folder-tree"></i>
          <span>میری ویب سائٹس</span>
          <span id="site-count-badge" class="bg-gold-500/20 text-gold-400 text-xs px-2 py-0.5 rounded-full border border-gold-500/30">0</span>
        </button>
      </nav>

      <!-- User Account Action / Quick Status -->
      <div class="hidden md:flex items-center gap-3">
        <button onclick="openModal('account-modal')" class="px-3.5 py-2 rounded-xl bg-dark-700 hover:bg-dark-600 border border-gold-600/30 text-sm text-gold-400 transition flex items-center gap-2">
          <i class="fa-solid fa-user-gear"></i>
          <span id="user-display-name">اکاؤنٹ </span>
        </button>
      </div>
    </div>
  </header>

  <!-- MAIN CONTAINER -->
  <main class="max-w-7xl mx-auto w-full px-4 py-6 flex-grow">

    <!-- GLOBAL NOTIFICATION BANNER -->
    <div id="toast" class="hidden mb-6 p-4 rounded-xl border border-gold-500/40 bg-gold-500/10 text-gold-400 flex justify-between items-center transition-all animate-bounce">
      <div class="flex items-center gap-3">
        <i class="fa-solid fa-circle-info text-lg"></i>
        <span id="toast-text" class="text-sm font-medium">پلیٹ فارم میں خوش آمدید!</span>
      </div>
      <button onclick="hideToast()" class="text-gold-400 hover:text-white"><i class="fa-solid fa-xmark"></i></button>
    </div>

    <!-- ================= SECTION 1: HOSTING PORTAL ================= -->
    <section id="view-hosting" class="space-y-6 transition-all duration-300">

      <!-- Hero Banner -->
      <div class="relative overflow-hidden rounded-2xl glass-card p-8 md:p-12 text-center gold-glow">
        <div class="absolute -right-20 -top-20 w-64 h-64 bg-gold-500/10 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute -left-20 -bottom-20 w-64 h-64 bg-gold-600/10 rounded-full blur-3xl pointer-events-none"></div>

        <span class="inline-block px-3 py-1 rounded-full bg-gold-500/10 border border-gold-500/30 text-gold-400 text-xs font-semibold mb-4">
          ✨ فاسٹ، مفت اور آسان ترین ہوسٹنگ 
        </span>

        <h1 class="text-3xl md:text-5xl font-extrabold tracking-tight mb-4 text-white leading-tight">
          اپنی ویب سائٹ <span class="gold-gradient-text">آن لائن بنائیں اور ایڈیٹ کریں</span>
        </h1>
        
        <p class="max-w-2xl mx-auto text-gray-300 text-base md:text-lg mb-8 leading-relaxed">
          اپنے HTML پروجیکٹس اپلوڈ کریں، براہ راست کوڈ لکھیں اور اپنی ویب سائٹس کا انتظام ڈائریکٹ اپنے موبائل یا ڈیسک ٹاپ سے کریں۔
        </p>

        <div class="flex flex-wrap justify-center gap-4">
          <button onclick="document.getElementById('upload-box').scrollIntoView({behavior:'smooth'})" 
            class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold-500 to-gold-600 hover:from-gold-400 hover:to-gold-500 text-dark-900 font-bold shadow-lg transform hover:-translate-y-0.5 transition flex items-center gap-2">
            <i class="fa-solid fa-cloud-arrow-up"></i>
            <span>ویب سائٹ اپلوڈ کریں</span>
          </button>
          
          <button onclick="switchTab('editor')" 
            class="px-6 py-3 rounded-xl bg-dark-700 hover:bg-dark-600 border border-gold-600/40 text-gold-400 font-bold shadow-lg transform hover:-translate-y-0.5 transition flex items-center gap-2">
            <i class="fa-solid fa-code"></i>
            <span>آن لائن ایڈیٹر کھولیں</span>
          </button>
        </div>
      </div>

      <!-- Feature Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="glass-card p-5 rounded-2xl transition hover:-translate-y-1">
          <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-4">
            <i class="fa-brands fa-html5"></i>
          </div>
          <h3 class="text-lg font-bold text-gold-400 mb-2">HTML & CSS ہوسٹنگ</h3>
          <p class="text-sm text-gray-400 leading-relaxed">اپنی فرنٹ اینڈ ویب سائٹس کو فوراً  یو آر ایل پر چلائیں۔</p>
        </div>

        <div class="glass-card p-5 rounded-2xl transition hover:-translate-y-1">
          <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-4">
            <i class="fa-solid fa-file-zipper"></i>
          </div>
          <h3 class="text-lg font-bold text-gold-400 mb-2">ZIP اپلوڈنگ support</h3>
          <p class="text-sm text-gray-400 leading-relaxed">مکمل پروجیکٹ زپ فائل یا سنگل HTML کی صورت میں اپلوڈ کریں۔</p>
        </div>

        <div class="glass-card p-5 rounded-2xl transition hover:-translate-y-1">
          <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-4">
            <i class="fa-solid fa-mobile-screen-button"></i>
          </div>
          <h3 class="text-lg font-bold text-gold-400 mb-2">موبائل فرینڈلی</h3>
          <p class="text-sm text-gray-400 leading-relaxed">تمام ڈیوائسز اور اسکرین سائز پر بہترین رسپانسو کارکردگی۔</p>
        </div>

        <div class="glass-card p-5 rounded-2xl transition hover:-translate-y-1">
          <div class="w-12 h-12 rounded-xl bg-gold-500/10 border border-gold-500/30 text-gold-400 flex items-center justify-center text-xl mb-4">
            <i class="fa-solid fa-laptop-code"></i>
          </div>
          <h3 class="text-lg font-bold text-gold-400 mb-2">لائیو  ایڈیٹر</h3>
          <p class="text-sm text-gray-400 leading-relaxed">ایک ہی کلک میں ایڈیٹر اور ہوسٹنگ کے درمیان سوئچ کریں۔</p>
        </div>
      </div>

      <!-- Upload Form Section -->
      <div id="upload-box" class="glass-card p-6 md:p-8 rounded-2xl">
        <div class="border-b border-gold-600/20 pb-4 mb-6 flex justify-between items-center">
          <div>
            <h2 class="text-xl font-bold text-gold-400 flex items-center gap-2">
              <i class="fa-solid fa-upload"></i>
              ویب سائٹ اپلوڈ کریں
            </h2>
            <p class="text-xs text-gray-400 mt-1">اپنے ویب پروجیکٹ کا نام اور فائل منتخب کریں</p>
          </div>
          <span class="text-xs px-2.5 py-1 rounded-md bg-gold-500/10 text-gold-400 border border-gold-500/30">مفت پلین</span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-300 mb-2">ویب سائٹ کا نام</label>
              <input type="text" id="siteName" placeholder="مثلاً: Portfolio Website" 
                class="w-full bg-dark-900 border border-gold-600/40 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-gold-400 text-sm">
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-300 mb-2">HTML یا ZIP فائل منتخب کریں</label>
              <input type="file" id="siteFile" accept=".html,.htm,.zip" 
                class="w-full text-xs text-gray-400 file:mr-4 file:py-2.5 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-gold-500/20 file:text-gold-400 hover:file:bg-gold-500/30 border border-gold-600/40 rounded-xl bg-dark-900 p-2 cursor-pointer">
            </div>

            <button onclick="uploadSite()" 
              class="w-full py-3.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-dark-900 font-bold transition flex items-center justify-center gap-2 text-sm shadow-md">
              <i class="fa-solid fa-rocket"></i>
              <span>ویب سائٹ اپلوڈ کریں</span>
            </button>
          </div>

          <!-- Upload Guidelines / Quick Tips -->
          <div class="bg-dark-900/60 border border-gold-600/20 p-5 rounded-xl flex flex-col justify-between">
            <div>
              <h4 class="text-sm font-bold text-gold-400 mb-3 flex items-center gap-2">
                <i class="fa-solid fa-circle-exclamation"></i>
                اہم ہدایات
              </h4>
              <ul class="text-xs text-gray-300 space-y-2 leading-relaxed list-disc list-inside">
                <li>صرف HTML، HTM، یا ZIP فائل سپورٹڈ ہیں۔</li>
                <li>فائل کا سائز 20 MB سے زیادہ نہیں ہونا چاہیے۔</li>
                <li>ZIP پروجیکٹ میں `index.html` فائل لازمی موجود ہو۔</li>
                <li>یہ  کلائنٹ سائیڈ ہوسٹنگ سیمولیشن پیش کرتا ہے۔</li>
              </ul>
            </div>
            
            <div class="mt-4 pt-3 border-t border-gold-600/20 text-xs text-gray-400">
              کیا نیا پروجیکٹ کوڈ کرنا چاہتے ہیں؟ 
              <button onclick="switchTab('editor')" class="text-gold-400 underline hover:text-gold-300 mr-1">کوڈ ایڈیٹر پر جائیں</button>
            </div>
          </div>
        </div>
      </div>

    </section>


    <!-- ================= SECTION 2: MOBILE & DESKTOP CODE EDITOR ================= -->
    <section id="view-editor" class="hidden space-y-6 transition-all duration-300">
      
      <!-- Editor Header Controls -->
      <div class="glass-card p-4 rounded-2xl flex flex-wrap justify-between items-center gap-4">
        <div class="flex items-center gap-3 flex-wrap">
          <input type="text" id="projectName" value="My Website" placeholder="پروجیکٹ کا نام" 
            class="bg-dark-900 border border-gold-600/40 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-gold-400 w-40 md:w-56">

          <select id="language" onchange="changeLanguage()" 
            class="bg-dark-900 border border-gold-600/40 rounded-xl px-3 py-2 text-sm text-gold-400 focus:outline-none focus:border-gold-400 font-semibold cursor-pointer">
            <option value="html">HTML5</option>
            <option value="css">CSS3</option>
            <option value="js">JavaScript</option>
            <option value="php">PHP ()</option>
          </select>
        </div>

        <!-- Quick Status -->
        <span id="editor-status" class="text-xs font-semibold text-gold-400 bg-gold-500/10 px-3 py-1.5 rounded-lg border border-gold-500/20">
          ایڈیٹر تیار ہے
        </span>
      </div>

      <!-- Main Editor Container (Grid split into Editor & Preview) -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        
        <!-- Left / Top Column: Code Editor Box -->
        <div class="glass-card p-4 rounded-2xl flex flex-col h-[550px]">
          <!-- Action Toolbar -->
          <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-3 border-b border-gold-600/20 text-xs">
            <span class="font-bold text-gold-400 flex items-center gap-2">
              <i class="fa-solid fa-code"></i> سورس کوڈ
            </span>
            <div class="flex flex-wrap gap-1.5">
              <button onclick="copyCode()" class="px-2.5 py-1.5 rounded-lg bg-dark-900 hover:bg-gold-500/20 text-gray-300 hover:text-gold-400 border border-gold-600/20 transition flex items-center gap-1">
                <i class="fa-regular fa-copy"></i> کاپی
              </button>
              <button onclick="pasteCode()" class="px-2.5 py-1.5 rounded-lg bg-dark-900 hover:bg-gold-500/20 text-gray-300 hover:text-gold-400 border border-gold-600/20 transition flex items-center gap-1">
                <i class="fa-regular fa-clipboard"></i> پیسٹ
              </button>

              <button onclick="saveCode()" class="px-2.5 py-1.5 rounded-lg bg-dark-900 hover:bg-gold-500/20 text-gold-400 border border-gold-600/30 transition flex items-center gap-1 font-semibold">
                <i class="fa-regular fa-floppy-disk"></i> محفوظ
              </button>

              <button onclick="loadCode()" class="px-2.5 py-1.5 rounded-lg bg-dark-900 hover:bg-gold-500/20 text-gray-300 hover:text-gold-400 border border-gold-600/20 transition flex items-center gap-1">
                <i class="fa-solid fa-arrow-rotate-left"></i> لوڈ
              </button>

              <button onclick="clearCode()" class="px-2.5 py-1.5 rounded-lg bg-red-950/40 hover:bg-red-900/60 text-red-400 border border-red-500/30 transition flex items-center gap-1">
                <i class="fa-regular fa-trash-can"></i> صاف
              </button>
            </div>
          </div>

          <!-- Textarea Input -->
          <textarea id="editor" spellcheck="false" 
            class="editor-textarea flex-grow w-full bg-dark-900 text-gold-300 p-4 rounded-xl border border-gold-600/30 focus:outline-none focus:border-gold-400 text-sm leading-relaxed resize-none"
            placeholder="یہاں اپنا کوڈ لکھیں یا پیسٹ کریں..."></textarea>

          <!-- Bottom Actions -->
          <div class="pt-3 mt-3 border-t border-gold-600/20 flex flex-wrap justify-between gap-2">
            <button onclick="previewCode()" 
              class="px-5 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-dark-900 font-bold transition flex items-center gap-2 text-sm shadow-md">
              <i class="fa-solid fa-play"></i> Run / Preview
            </button>

            <div class="flex gap-2">
              <button onclick="downloadCode()" 
                class="px-4 py-2 rounded-xl bg-dark-700 hover:bg-dark-600 text-gray-200 border border-gold-600/30 transition flex items-center gap-2 text-xs">
                <i class="fa-solid fa-download"></i> ڈاؤن لوڈ
              </button>

              <button onclick="deployFromEditor()" 
                class="px-4 py-2 rounded-xl bg-gradient-to-r from-gold-600 to-gold-500 text-dark-900 font-bold hover:brightness-110 transition flex items-center gap-2 text-xs shadow">
                <i class="fa-solid fa-cloud-arrow-up"></i> Direct Host
              </button>
            </div>
          </div>
        </div>

        <!-- Right / Bottom Column: Live Preview Frame -->
        <div class="glass-card p-4 rounded-2xl flex flex-col h-[550px]">
          <div class="flex items-center justify-between pb-3 mb-3 border-b border-gold-600/20 text-xs">
            <span class="font-bold text-gold-400 flex items-center gap-2">
              <i class="fa-solid fa-desktop"></i> لائیو پیش نظارہ (Live Output)
            </span>
            <button onclick="refreshPreview()" class="text-xs text-gray-400 hover:text-gold-400 flex items-center gap-1">
              <i class="fa-solid fa-arrows-rotate"></i> ریفریش
            </button>
          </div>

          <div class="flex-grow w-full bg-white rounded-xl overflow-hidden border border-gold-600/30 relative">
            <iframe id="preview" title="Website Preview" class="w-full h-full border-0" sandbox="allow-scripts allow-modals"></iframe>
          </div>
        </div>

      </div>

    </section>


    <!-- ================= SECTION 3: MY WEBSITES MANAGER ================= -->
    <section id="view-sites" class="hidden space-y-6 transition-all duration-300">
      
      <div class="glass-card p-6 rounded-2xl flex justify-between items-center flex-wrap gap-4">
        <div>
          <h2 class="text-xl font-bold text-gold-400 flex items-center gap-2">
            <i class="fa-solid fa-folder-open"></i>
            میری ہوسٹ شدہ ویب سائٹس
          </h2>
          <p class="text-xs text-gray-400 mt-1">آپ کے رجسٹرڈ  پروجیکٹس کی مکمل فہرست</p>
        </div>

        <div class="flex items-center gap-3">
          <button onclick="switchTab('hosting')" class="px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-dark-900 text-xs font-bold transition flex items-center gap-2">
            <i class="fa-solid fa-plus"></i> نئی ویب سائٹ
          </button>
        </div>
      </div>

      <!-- Sites Grid Container -->
      <div id="siteList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        <!-- Rendered sites will appear here dynamically -->
      </div>

    </section>

  </main>


  <!-- ================= MODALS & DIALOGS ================= -->

  <!-- Account / Login Modal -->
  <div id="account-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden flex items-center justify-center p-4">
    <div class="glass-card w-full max-w-md p-6 rounded-2xl relative gold-glow">
      <button onclick="closeModal('account-modal')" class="absolute top-4 left-4 text-gray-400 hover:text-white">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <h3 class="text-xl font-bold text-gold-400 mb-2 flex items-center gap-2">
        <i class="fa-solid fa-user-lock"></i> عبداللہ ہوسٹنگ اکاؤنٹ
      </h3>
      <p class="text-xs text-gray-400 mb-6"> ڈیش بورڈ میں سائن ان کریں</p>

      <div class="space-y-4">
        <div>
          <label class="block text-xs text-gray-300 mb-1">ای میل ایڈریس</label>
          <input type="email" id="email" placeholder="demo@abdullahhosting.com" 
            class="w-full bg-dark-900 border border-gold-600/40 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400">
        </div>

        <div>
          <label class="block text-xs text-gray-300 mb-1">پاس ورڈ</label>
          <input type="password" id="password" placeholder="••••••••" 
            class="w-full bg-dark-900 border border-gold-600/40 rounded-xl px-4 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400">
        </div>

        <button onclick="demoLogin()" 
          class="w-full py-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-dark-900 font-bold transition text-sm">
          لاگ اِن کریں
        </button>

        <p id="loginMessage" class="text-xs text-center text-gold-400 pt-2"></p>
        <p class="text-[11px] text-center text-gray-500">یہ صرف ایک کلائنٹ سائیڈ فرنٹ اینڈ  ہے۔</p>
      </div>
    </div>
  </div>


  <!-- FOOTER -->
  <footer class="border-t border-gold-600/20 bg-dark-800 py-6 mt-12 text-center text-xs text-gray-500">
    <div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row justify-between items-center gap-3">
      <div>
        <span class="font-bold text-gold-400">Abdullah Hosting & Editor</span> © 2026 - تمام حقوق محفوظ ہیں۔
      </div>
      <div class="text-gray-400">
       ABDULLAHWAINCEOFFICIAL
      </div>
    </div>
  </footer>


  <!-- JAVASCRIPT LOGIC -->
  <script>
    // State management
    let websites = [];
    const defaultStarterHTML = `<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
  <style>
    body {
      background: #0f172a;
      color: #f8fafc;
      font-family: sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
    }
    .card {
      background: #1e293b;
      padding: 2rem;
      border-radius: 1rem;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
      border: 1px solid #38bdf8;
      text-align: center;
    }
    h1 { color: #38bdf8; margin-bottom: 0.5rem; }
    p { color: #94a3b8; }
    button {
      background: #38bdf8;
      color: #0f172a;
      border: none;
      padding: 0.75rem 1.5rem;
      border-radius: 0.5rem;
      font-weight: bold;
      cursor: pointer;
      margin-top: 1rem;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>عبداللہ ہوسٹنگ میں خوش آمدید</h1>
    <p>آپ کا کوڈ کامیابی کے ساتھ آن لائن چل رہا ہے!</p>
    <button onclick="alert('عبداللہ ہوسٹنگ !')">یہاں کلک کریں</button>
  </div>
</body>
</html>`;

    // DOM Elements
    const editor = document.getElementById("editor");
    const languageSelect = document.getElementById("language");
    const statusBox = document.getElementById("editor-status");
    const previewFrame = document.getElementById("preview");

    // Initialize Default Editor Code
    editor.value = defaultStarterHTML;

    // Toast Notification Handler
    function showToast(text) {
      const toast = document.getElementById('toast');
      const toastText = document.getElementById('toast-text');
      toastText.textContent = text;
      toast.classList.remove('hidden');
      setTimeout(() => {
        hideToast();
      }, 5000);
    }

    function hideToast() {
      document.getElementById('toast').classList.add('hidden');
    }

    // Modal Control
    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
    }
    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    // Tab Switcher Logic (One Click Switching)
    function switchTab(tab) {
      // Buttons
      const btnHosting = document.getElementById('btn-tab-hosting');
      const btnEditor = document.getElementById('btn-tab-editor');
      const btnSites = document.getElementById('btn-tab-sites');

      // Views
      const viewHosting = document.getElementById('view-hosting');
      const viewEditor = document.getElementById('view-editor');
      const viewSites = document.getElementById('view-sites');

      // Reset styles
      [btnHosting, btnEditor, btnSites].forEach(btn => {
        btn.className = "flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-300 text-gray-300 hover:text-gold-400 hover:bg-dark-700";
      });

      // Hide all views
      viewHosting.classList.add('hidden');
      viewEditor.classList.add('hidden');
      viewSites.classList.add('hidden');

      // Active state setter
      const activeClass = "flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-300 bg-gold-500 text-dark-900 shadow-md";

      if (tab === 'hosting') {
        btnHosting.className = activeClass;
        viewHosting.classList.remove('hidden');
      } else if (tab === 'editor') {
        btnEditor.className = activeClass;
        viewEditor.classList.remove('hidden');
        previewCode(); // Auto render preview when opening editor
      } else if (tab === 'sites') {
        btnSites.className = activeClass;
        viewSites.classList.remove('hidden');
      }
    }

    // Upload Website Functionality
    function uploadSite() {
      const nameInput = document.getElementById('siteName');
      const fileInput = document.getElementById('siteFile');
      const name = nameInput.value.trim();
      const file = fileInput.files[0];

      if (!name || !file) {
        showToast('براہ کرم ویب سائٹ کا نام اور فائل دونوں فراہم کریں۔');
        return;
      }

      const extension = file.name.split('.').pop().toLowerCase();
      if (!['html', 'htm', 'zip'].includes(extension)) {
        showToast('صرف HTML، HTM یا ZIP فائلیں اپلوڈ کی جا سکتی ہیں۔');
        return;
      }

      if (file.size > 20 * 1024 * 1024) {
        showToast('فائل کا سائز 20MB کی حد سے زیادہ ہے!');
        return;
      }

      const blobUrl = URL.createObjectURL(file);
      const newSite = {
        id: Date.now(),
        name: name,
        filename: file.name,
        url: blobUrl,
        type: extension,
        date: new Date().toLocaleDateString('ur-PK')
      };

      websites.push(newSite);
      renderSites();

      nameInput.value = '';
      fileInput.value = '';
      showToast('ویب سائٹ کامیا بی سے اپلوڈ ہو گئی۔ "میری ویب سائٹس" میں دیکھیں۔');
      switchTab('sites');
    }

    // Direct Host Code from Editor
    function deployFromEditor() {
      const projName = document.getElementById('projectName').value.trim() || 'Editor Project';
      const codeContent = editor.value;

      const blob = new Blob([codeContent], { type: 'text/html' });
      const blobUrl = URL.createObjectURL(blob);

      const newSite = {
        id: Date.now(),
        name: projName,
        filename: 'index.html (تخلیق شدہ)',
        url: blobUrl,
        type: 'html',
        date: new Date().toLocaleDateString('ur-PK')
      };

      websites.push(newSite);
      renderSites();
      showToast('آپ کا کوڈ بطور نئی ویب سائٹ لائیو ہوسٹ ہو گیا ہے!');
      switchTab('sites');
    }

    // Render Hosted Sites List
    function renderSites() {
      const listContainer = document.getElementById('siteList');
      const countBadge = document.getElementById('site-count-badge');
      listContainer.innerHTML = '';

      countBadge.textContent = websites.length;

      if (websites.length === 0) {
        listContainer.innerHTML = `
          <div class="col-span-full glass-card p-8 rounded-2xl text-center text-gray-400">
            <i class="fa-solid fa-folder-open text-4xl text-gold-500/40 mb-3"></i>
            <p class="text-sm">ابھی تک کوئی ویب سائٹ اپلوڈ یا ڈپلائے نہیں کی گئی۔</p>
          </div>
        `;
        return;
      }

      websites.forEach((site, index) => {
        const card = document.createElement('div');
        card.className = 'glass-card p-5 rounded-2xl border border-gold-600/30 flex flex-col justify-between space-y-4 hover:border-gold-400 transition';

        card.innerHTML = `
          <div>
            <div class="flex justify-between items-start gap-2 mb-2">
              <h3 class="font-bold text-gold-400 text-base truncate">${site.name}</h3>
              <span class="text-[10px] px-2 py-0.5 rounded bg-gold-500/10 text-gold-300 border border-gold-500/20 uppercase font-mono">${site.type}</span>
            </div>
            <p class="text-xs text-gray-400 truncate mb-1"><i class="fa-regular fa-file-code"></i> ${site.filename}</p>
            <p class="text-[11px] text-gray-500"><i class="fa-regular fa-clock"></i> تاریخ: ${site.date}</p>
          </div>

          <div class="pt-3 border-t border-gold-600/20 flex items-center justify-between gap-2">
            <a href="${site.url}" target="_blank" rel="noopener" 
              class="px-3 py-1.5 rounded-lg bg-gold-500 hover:bg-gold-400 text-dark-900 text-xs font-bold transition flex items-center gap-1.5">
              <i class="fa-solid fa-arrow-up-right-from-square"></i> فائل کھولیں
            </a>

            <button onclick="deleteSite(${index})" 
              class="px-3 py-1.5 rounded-lg bg-red-950/40 hover:bg-red-900/60 text-red-400 border border-red-500/30 text-xs transition flex items-center gap-1">
              <i class="fa-regular fa-trash-can"></i> حذف
            </button>
          </div>
        `;

        listContainer.appendChild(card);
      });
    }

    // Delete Hosted Site
    function deleteSite(index) {
      if (websites[index]) {
        URL.revokeObjectURL(websites[index].url);
        websites.splice(index, 1);
        renderSites();
        showToast('ویب سائٹ فہرست سے حذف کر دی گئی ہے۔');
      }
    }

    // ================= CODE EDITOR ENGINE ================= //

    function updateStatus(msg) {
      statusBox.textContent = msg;
    }

    // Copy to Clipboard
    async function copyCode() {
      try {
        await navigator.clipboard.writeText(editor.value);
        updateStatus("کوڈ کاپی ہو گیا!");
        showToast("کوڈ کلپ بورڈ پر کاپی ہو گیا۔");
      } catch (e) {
        editor.select();
        document.execCommand('copy');
        updateStatus("کوڈ کاپی ہو گیا!");
      }
    }

    // Paste from Clipboard
    async function pasteCode() {
      try {
        const text = await navigator.clipboard.readText();
        const start = editor.selectionStart;
        const end = editor.selectionEnd;
        editor.setRangeText(text, start, end, "end");
        updateStatus("کوڈ پیسٹ ہو گیا!");
      } catch (e) {
        showToast("ایڈیٹر میں کلک کر کے پیسٹ کریں۔");
      }
    }

    // Local Storage Save
    function saveCode() {
      try {
        localStorage.setItem("abdullah_editor_code", editor.value);
        localStorage.setItem("abdullah_editor_language", languageSelect.value);
        localStorage.setItem("abdullah_editor_name", document.getElementById("projectName").value);
        updateStatus("کوڈ لائیو براؤزر میں محفوظ ہو گیا!");
        showToast("آپ کا کوڈ براؤزر سٹوریج میں محفوظ کر دیا گیا ہے۔");
      } catch (e) {
        updateStatus("محفوظ کرنے میں ناکامی۔");
      }
    }

    // Local Storage Load
    function loadCode() {
      const saved = localStorage.getItem("abdullah_editor_code");
      if (saved === null) {
        updateStatus("کوئی محفوظ شدہ کوڈ نہیں ملا۔");
        showToast("کوئی لمحاتی کوڈ محفوظ نہیں ہے۔");
        return;
      }
      editor.value = saved;
      languageSelect.value = localStorage.getItem("abdullah_editor_language") || "html";
      document.getElementById("projectName").value = localStorage.getItem("abdullah_editor_name") || "My Website";
      updateStatus("محفوظ شدہ کوڈ لوڈ ہو گیا!");
      previewCode();
    }

    // Clear Code Editor
    function clearCode() {
      editor.value = "";
      updateStatus("ایڈیٹر صاف کر دیا گیا ہے۔");
    }

    // Change Starter Templates per Language
    function changeLanguage() {
      const lang = languageSelect.value;
      if (lang === "html") {
        editor.value = defaultStarterHTML;
      } else if (lang === "css") {
        editor.value = `/* CSS Starter Code */\nbody {\n  background-color: #090909;\n  color: #e8bd58;\n  font-family: sans-serif;\n  padding: 20px;\n}`;
      } else if (lang === "js") {
        editor.value = `// JavaScript Starter Code\nconsole.log('Hello from Abdullah Hosting Editor!');\nfunction greet(name) {\n  return 'سلام ' + name;\n}\nconsole.log(greet('صارف'));`;
      } else if (lang === "php") {
        editor.value = `<?php\n// PHP Starter Code (Front-end Simulation)\necho "Hello Abdullah Hosting PHP!";\n$features = ["HTML", "CSS", "JS", "ZIP"];\nprint_r($features);\n?>`;
      }
      updateStatus(lang.toUpperCase() + " ٹیمپلیٹ لوڈ ہوا۔");
      previewCode();
    }

    // Live Render Code Preview
    function previewCode() {
      const lang = languageSelect.value;
      if (lang === "php") {
        previewFrame.srcdoc = `
          <div style="font-family:sans-serif; padding:20px; color:#333;">
            <h3 style="color:#d9ad4d;">PHP  رینڈر:</h3>
            <p>PHP کوڈ کو مکمل طور پر ایگزیکیوٹ کرنے کے لیے سرور بیک اینڈ ضروری ہوتا ہے۔</p>
            <pre style="background:#f4f4f4; padding:10px; border-radius:5px;">${editor.value.replace(/</g, "&lt;")}</pre>
          </div>`;
        updateStatus("PHP  پیش نظارہ");
        return;
      }

      if (lang === "html") {
        previewFrame.srcdoc = editor.value;
      } else if (lang === "css") {
        previewFrame.srcdoc = `<style>${editor.value}</style><div style="padding:20px;"><h2>CSS Preview</h2><p>آپ کے اسٹائلز کا لائیو رزلٹ یہاں نظر آ رہا ہے۔</p></div>`;
      } else if (lang === "js") {
        previewFrame.srcdoc = `
          <html>
          <head><style>body{font-family:monospace;padding:15px;background:#111;color:#00ff66;}</style></head>
          <body>
            <h3>JS کنسول آؤٹ پٹ:</h3>
            <pre id="output"></pre>
            <script>
              const output = document.getElementById('output');
              const logs = [];
              console.log = (...args) => {
                logs.push(args.join(' '));
                output.textContent = logs.join('\\n');
              };
              try {
                ${editor.value}
              } catch(err) {
                output.textContent += '\\nایرر: ' + err.message;
              }
            <\/script>
          </body>
          </html>`;
      }
      updateStatus("پیش نظارہ اپ ڈیٹ ہو گیا!");
    }

    function refreshPreview() {
      previewCode();
      showToast('پیش نظارہ ریفریش کر دیا گیا ہے۔');
    }

    // Download Code File
    function downloadCode() {
      const lang = languageSelect.value;
      const extensions = { html: "html", css: "css", js: "js", php: "php" };
      const rawName = document.getElementById("projectName").value.trim() || "index";
      const sanitizedName = rawName.replace(/[^a-zA-Z0-9_-]/g, "_");

      const blob = new Blob([editor.value], { type: "text/plain;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${sanitizedName}.${extensions[lang]}`;
      a.click();
      URL.revokeObjectURL(url);
      showToast("فائل ڈاؤن لوڈ ہونا شروع ہو گئی ہے۔");
    }

    // Account Demo Function
    function demoLogin() {
      const email = document.getElementById('email').value.trim();
      const password = document.getElementById('password').value;
      const msg = document.getElementById('loginMessage');

      if (email && password) {
        msg.textContent = 'کامیابی سے سائن ان ہو گئے۔ ( سیشن)';
        document.getElementById('user-display-name').textContent = email.split('@')[0];
        setTimeout(() => {
          closeModal('account-modal');
        }, 1200);
      } else {
        msg.textContent = 'براہ کرم ای میل اور پاس ورڈ درج کریں۔';
      }
    }

    // Initial Setup
    renderSites();
  </script>
</body>
</html>
<!-- عبداللہ بھائی - دھاباں کلاں - سوشل لنکس -->
<div style="text-align:center; padding:25px 15px; background:#111; border-radius:18px; margin:20px; border:1px solid #e8bd58;">
  <h3 style="color:#e8bd58; font-size:22px; margin-bottom:5px;"> - عبداللہ وائنس آفیشل</h3>
  <p style="color:#ccc; font-size:14px;">دھاباں کلاں - </p>

  <!-- 1. WhatsApp Number -->
  <a href="https://wa.me/923480752989" target="_blank" style="display:block; background:#25D366; color:white; padding:14px; margin:12px 5px; border-radius:12px; text-decoration:none; font-weight:bold; font-size:16px;">
    📱 واٹس ایپ پر میسج کریں - 03480752989
  </a>

  <!-- 2. WhatsApp Channel -->
  <a href="https://whatsapp.com/channel/0029VbEDrHL35fLx0oXqht1l" target="_blank" style="display:block; background:#128C7E; color:white; padding:14px; margin:12px 5px; border-radius:12px; text-decoration:none; font-weight:bold; font-size:16px;">
    📢 واٹس ایپ چینل جوائن کریں
  </a>

  <!-- 3. TikTok -->
  <a href="https://www.tiktok.com/@abdullahwainceofficial" target="_blank" style="display:block; background:#000; color:white; padding:14px; margin:12px 5px; border-radius:12px; text-decoration:none; font-weight:bold; font-size:16px; border:1px solid #e8bd58;">
    🎵 ٹک ٹاک دیکھیں - @abdullahwainceofficial
  </a>

  <!-- 4. YouTube -->
  <a href="https://www.youtube.com/@abdullahwainceofficial" target="_blank" style="display:block; background:#FF0000; color:white; padding:14px; margin:12px 5px; border-radius:12px; text-decoration:none; font-weight:bold; font-size:16px;">
    ▶️ یوٹیوب چینل دیکھیں - Abdullah Waince Official
  </a>

  <p style="color:#888; font-size:12px; margin-top:15px;">آپ کی ویب سائٹ، آپ کا اپنا ڈیجیٹل مقام 🚀</p>
</div>
