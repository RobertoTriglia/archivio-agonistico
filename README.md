# Roberto Triglia — Archivio Agonistico & Cronaca Ufficiale (2009–2015)

Pacchetto web statico pronto per la pubblicazione immediata su **GitHub Pages**, **Netlify** o **Vercel**.

## Struttura delle cartelle

```text
roberto-triglia-archivio/
├── index.html                  # Pagina principale completa con palmarès, cronologia e galleria
├── README.md                   # Istruzioni rapide di caricamento
└── assets/
    ├── style.css               # Foglio di stile responsive (tema motorsport dark)
    ├── script.js               # Filtri per stagione e visualizzatore Lightbox a schermo intero
    ├── docs/                   # Cartella opzionale dove inserire i PDF ufficiali
    └── img/
        ├── 2009/               # vallelunga-2009-01.jpg, vallelunga-2009-02.jpg
        ├── 2010/               # vallelunga-2010-01.jpg, magione-2010-01.jpg, targhe-spoleto-2010.jpg
        └── 2014_2015/          # civs-forca-di-cerro-2014.jpg, civs-carpasio-2015.jpg
```

## Come pubblicarlo su GitHub Pages in 3 minuti

1. Crea una nuova repository su GitHub (es. `archivio-agonistico`).
2. Copia le tue fotografie `.jpg` nelle rispettive sottocartelle di `assets/img/` (finché non le carichi, il sito mostra segnaposto automatici).
3. Carica l'intero contenuto della cartella nella repository (`Add file` -> `Upload files`).
4. Vai su **Settings** -> **Pages** -> sotto **Build and deployment** imposta **Branch: `main` / `/ (root)`** e salva.
