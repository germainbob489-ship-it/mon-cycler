# mon-cycler
```html
<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebCycler Progressif 1506</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body { background: #050505; color: #fff; }
        .red-glow { box-shadow: 0 0 50px rgba(220, 38, 38, 0.5); }
    </style>
</head>
<body class="flex flex-col h-screen overflow-hidden">

    <!-- Interface -->
    <div id="main-ui" class="flex flex-col items-center justify-center h-full z-20 transition-all duration-500">
        <h1 class="text-4xl font-black uppercase tracking-widest mb-2 italic text-red-500">WebCycler 1506</h1>
        <p class="text-slate-400 text-sm mb-12">Rotation progressive (1.5s / site)</p>
        
        <button id="btn-power" class="w-64 h-64 rounded-full bg-red-600 hover:bg-red-500 flex flex-col items-center justify-center transition-all transform active:scale-95 red-glow border-8 border-red-800">
            <i data-lucide="power" class="w-24 h-24 text-white"></i>
            <span id="power-text" class="text-2xl font-bold mt-4 uppercase">Lancer</span>
        </button>

        <p id="status-text" class="mt-12 text-slate-500 font-mono text-sm">Prêt. 1506 sites en file d'attente.</p>
    </div>

    <!-- Iframe -->
    <div id="cycle-container" class="fixed inset-0 z-10 opacity-0 pointer-events-none transition-opacity duration-300">
        <iframe id="browser-frame" src="about:blank" class="w-full h-full border-none bg-white"></iframe>
    </div>

    <script>
        lucide.createIcons();

        // Les bases de la playlist
        const baseSites = [
            "https://lichess.org/tv/frame",
            "https://hextris.io/",
            "https://fr.wikipedia.org/wiki/Sp%C3%A9cial:Page_au_hasard",
            "https://www.openstreetmap.org/export/embed.html?bbox=-10%2C35%2C15%2C55&layer=mapnik",
            "https://wttr.in/?An2",
            "https://www.google.com/search?q=actualites",
            "https://duckduckgo.com/?q=science",
            "https://www.bing.com",
            "https://en.wikipedia.org/wiki/Special:Random",
            "https://www.flickr.com/explore"
        ];

        let isRunning = false;
        let currentIndex = 0;
        const totalSites = 1506;

        const btnPower = document.getElementById('btn-power');
        const mainUi = document.getElementById('main-ui');
        const cycleContainer = document.getElementById('cycle-container');
        const browserFrame = document.getElementById('browser-frame');
        const powerText = document.getElementById('power-text');
        const statusText = document.getElementById('status-text');

        function startCycle() {
            isRunning = true;
            mainUi.classList.add('opacity-0');
            cycleContainer.classList.remove('opacity-0');
            cycleContainer.classList.add('pointer-events-auto');
            powerText.textContent = "Arrêter";
            runRotation();
        }

        function stopCycle() {
            isRunning = false;
            mainUi.classList.remove('opacity-0');
            cycleContainer.classList.add('opacity-0');
            cycleContainer.classList.remove('pointer-events-auto');
            browserFrame.src = "about:blank";
            powerText.textContent = "Lancer";
            currentIndex = 0;
            statusText.textContent = "Cycle arrêté.";
        }

        // Fonction de rotation qui avance d'un seul cran à la fois
        async function runRotation() {
            while (isRunning && currentIndex < totalSites) {
                // Sélectionne le service de base et ajoute un index unique pour forcer le changement
                let base = baseSites[currentIndex % baseSites.length];
                let uniqueUrl = base + (base.includes('?') ? '&' : '?') + 'step=' + currentIndex + '&' + Date.now();
                
                browserFrame.src = uniqueUrl;
                statusText.textContent = `Navigation ${currentIndex + 1} / ${totalSites} (Progressif)...`;
                
                // Attente de 1.5s avant de passer au prochain site
                await new Promise(resolve => setTimeout(resolve, 1500));
                
                currentIndex++;
            }
            if (currentIndex >= totalSites) {
                stopCycle();
                alert("Cycle des 1506 sites terminé !");
            }
        }

        btnPower.addEventListener('click', () => {
            if (!isRunning) startCycle();
            else stopCycle();
        });
    </script>
</body>
</html>

```

