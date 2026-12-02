[style.css](https://github.com/user-attachments/files/35718799/style.css)
/* ==========================================================================
   HOJA DE ESTILOS CSS - PORTAFOLIO URBANO / GRAFFITI
   ========================================================================== */

/* 1. RESET Y VARIABLES GLOBALES */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    /* PALETA DE COLORES EXTRAÍDA DE LA IMAGEN */
    --color-bg-dark: #ffffff;         /* Fondo muy oscuro de base */
    --color-purple-dark: #7f11da;     /* Púrpura oscuro para secciones */
    --color-purple-medium: #EBA307;   /* Púrpura medio para tarjetas */
    --color-purple-bright: #d400ff;   /* Púrpura brillante botones */
    --color-pink-accent: #802BEE;     /* Rosa fucsia / magenta */
    --color-yellow-accent: #EBA307;   /* Amarillo cintas / detalles */
    --color-white: #ffffff;
    --color-text-gray: #ccc;
    
    /* TIPOGRAFÍAS */
    --font-graffiti: 'Permanent Marker', 'Rubik Glitch', cursive, sans-serif;
    --font-body: 'Poppins', sans-serif;
}

html {
    scroll-behavior: smooth;
    overflow-x: clip;
}

body {
    background-color: var(--color#32332d);
    color: var(--color-white);
    font-family: var(--font-body);
    line-height: 1.6;
    overflow-x: clip;
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

/* ==========================================================================
   2. RECOMPOSICIÓN DE IMÁGENES (PLACEHOLDERS CON COLORES DISTINTIVOS)
   ========================================================================== */
.img-placeholder {
    width: 100%;
    height: 100%;
    min-height: 220px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 15px;
    font-weight: 600;
    font-size: 0.9rem;
    border-radius: 6px;
    border: 0px dashed rgba(35, 182, 84, 0.4);
    transition: transform 0.3s ease, border-color 0.3s ease;
}

.img-placeholder:hover {
    transform: scale(1.02);
    border-color: var(--color-yellow-accent);
}

/* Colores específicos para distinguir cada recuadro en la maquetación */
.img-hero { background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%); min-height: 380px; }
.img-port-1 { background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%); min-height: 280px; }
.img-port-2 { background: linear-gradient(135deg, #ff416c 0%, #ff4b2b 100%); }
.img-port-3 { background: linear-gradient(135deg, #8a2be2 0%, #4a00e0 100%); }
.img-port-4 { background: linear-gradient(135deg, #f80759 0%, #bc4e9c 100%); }
.img-port-5 { background: linear-gradient(135deg, #f7b731 0%, #eb3b5a 100%); }
.img-port-6 { background: linear-gradient(135deg, #20bf6b 0%, #0fb9b1 100%); }

.img-gal-1 { background: #3867d6; min-height: 180px; }
.img-gal-2 { background: #8854d0; min-height: 180px; }
.img-gal-3 { background: #a55eea; min-height: 180px; }
.img-gal-4 { background: #d1d8e0; color: #111; min-height: 180px; }
.img-gal-5 { background: #26de81; color: #111; min-height: 180px; }
.img-gal-6 { background: #fd9644; min-height: 180px; }

.img-bio { background: linear-gradient(135deg, #e024bc 0%, #8a2be2 100%); min-height: 350px; }
.img-contact { background: linear-gradient(135deg, #2bcbba 0%, #0fb9b1 100%); min-height: 250px; }

/* ==========================================================================
   3. NAVEGACIÓN (NAVBAR)
   ========================================================================== */
.navbar {
    position: sticky;
    top: 0;
    z-index: 1000;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 5%;
    background-color: rgba(18, 11, 24, 0.95);
    backdrop-filter: blur(10px);
    border-bottom: 2px solid var(--color-purple-medium);
}

/* EFECTO EN PC (HOVER) Y EN CELULAR (CUANDO EL DEDO TOCA) */

/* SHOP KO-FI */
.nav-links .btn-nav-accent:hover,
.nav-links .btn-nav-accent.pressed {
    background-color: #ffffff !important;
    color: #8a2be2 !important; /* Texto púrpura */
    transition: all 0.15s ease;
}

/* CONTACTAR */
.nav-links .btn-nav-primary:hover,
.nav-links .btn-nav-primary.pressed {
    background-color: #ffffff !important;
    color: #e024bc !important; /* Texto rosa fucsia */
    transition: all 0.15s ease;
}

/* RESTO DE ENLACES DEL MENÚ (Inicio, Sobre mí, etc.) */
.nav-links a:hover,
.nav-links a.pressed {
    color: #ffcc00 !important; /* O el color que tengas para las demás opciones */
    transition: all 0.15s ease;
}

.logo {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: var(--font-graffiti);
    font-size: 1.5rem;
}

.logo img, .logo-img {
    height: 50px !important; /* Ajusta este número (ej. 40px, 60px) según el tamaño que quieras */
    width: auto;
    max-height: 40px;
    display: block;
    object-fit: contain;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 20px;
}

.nav-links a {
    color: var(--color-white);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 1px;
    transition: color 0.3s;
}

.nav-links a:hover {
    color: var(--color-yellow-accent);
}

.btn-nav-accent {
    background-color: var(--color-pink-accent);
    padding: 8px 16px;
    border-radius: 6px;
}

.btn-nav-primary {
    background-color: var(--color-purple-bright);
    padding: 8px 16px;
    border-radius: 6px;
}

.hamburger {
    display: none;
    background: none;
    border: none;
    cursor: pointer;
    flex-direction: column;
    gap: 5px;
}

.hamburger span {
    width: 25px;
    height: 3px;
    background-color: var(--color-white);
    border-radius: 2px;
}

/* ==========================================================================
   4. SECCIÓN HERO
   ========================================================================== */
.hero-section {
    padding: 60px 5%;
    background: radial-gradient(circle at top right, #ffffff 0%, var(--color-bg-dark) 70%);
}

.hero-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 40px;
}

.hero-text {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    
}

.hero-buttons .btn-purple,
.hero-buttons .btn-outline {
    font-weight: 600; /* Valores disponibles según tu Google Font Poppins: 300, 400, 600, 800 */
}

/* PALABRA "DISEÑADOR": TIPOGRAFÍA NUTTY NOISSES */
.hero-title {
    font-family: 'Nutty Noisses', cursive, sans-serif !important;
    font-size: 10rem !important;
    color: #53088E !important;
    line-height: 0.7 !important;
    margin-bottom: 4px !important;
    font-weight: normal !important;
    margin-left: -44px !important;
    text-indent: 20px !important;
    
    
}

/* PALABRA "GRÁFICO": POPPINS EXTRABOLD (PESO 800) */
.hero-title .highlight-purple {
    font-family: 'Poppins', sans-serif !important;
    font-size: 6rem !important;
    font-weight: 800 !important; 
    color: #53088E !important;  
    display: inline-block !important;
    margin-left: -44px !important;
    margin-left: 0 !important;
    text-indent: 0 !important;
    
}

/* REGLA MÓVIL UNIFICADA (HASTA 768px) */
@media (max-width: 768px) {

    /* 1. PALABRA "DISEÑADOR" */
    .hero-title {
        font-size: 8rem !important;      /* Tamaño para "Diseñador" en móvil */
        text-align: center !important;
        margin-left: 0 !important;
        text-indent: 0 !important;
        width: 100% !important;
    }

    /* 2. PALABRA "GRÁFICO" (Aquí cambias el tamaño de Gráfico) */
    .hero-title .highlight-purple {
        font-size: 5rem !important;        /* Cambia este valor si quieres "GRÁFICO" más pequeño */
        text-align: center !important;
        margin-left: 0 !important;
        text-indent: 0 !important;
        display: block !important;
        width: 100% !important;
    }

}

/* ESTILO Y CONTROL DEL CUADRO DE TEXTO DE HERO DESCRIPTION */
.hero-description {
    color: #444444 !important;          /* Color del texto (gris oscuro para buen contraste) */
    text-align: justify !important;     /* Justifica el texto de borde a borde */
    
    /* Control del cuadro de texto */
    max-width: 450px !important;        /* Ancho máximo del recuadro para que no se extienda demasiado */
    margin: 0 auto 24px -50px !important;/* Centra el recuadro en la página y da espacio abajo */
    padding: 0 15px !important;         /* Espacio interno a los lados para pantallas móviles */
    line-height: 1.6 !important;        /* Interlineado cómodo para lectura */
}
@media (max-width: 768px) {
    .hero-description {
        margin-top: 20px !important;     /* Separa el texto hacia abajo del título */
        margin-left: 0 !important;      /* Anula el -50px para que NO se vaya a la izquierda */
        margin-right: 0 !important;     /* Evita que el cuadro se comprima */
        margin-bottom: 24px !important;  /* Mantiene el espacio con los botones */
        
        width: 100% !important;          /* Ocupa el ancho disponible sin estrujarse */
        text-align: center !important;   /* Centra la lectura en celular */
    }
}

/* ==========================================================================
   BOTONES EN PC (Alineados y centrados con el cuadro de texto)
   ========================================================================== */
.hero-buttons {
    display: flex !important;
    gap: 15px !important;
    flex-wrap: wrap !important;
    
    /* Mismas dimensiones y margen que la descripción en PC */
    max-width: 450px !important;        
    margin-left: 20px !important;  /* Mantiene el desplazamiento de -50px de la descripción */
    justify-content: center !important; /* Centra los botones DENTRO del ancho del texto */
}


/* ==========================================================================
   BOTONES EN CELULAR (Centrado total en pantalla)
   ========================================================================== */
@media (max-width: 768px) {
    .hero-buttons {
        max-width: 100% !important;     /* Libera el ancho de 450px en móvil */
        margin: 0 auto !important;      /* Elimina el -50px y centra en pantalla */
        justify-content: center !important;
        align-items: center !important;
    }
}

/* CONTENEDOR DE LA IMAGEN */
.hero-image-box {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 120% !important;
    max-width: none !important;
    overflow: visible !important;
    transform: translate(5px, 30px) !important;
}

.hero-img {
    /* 1. ANULAMOS LOS LÍMITES DE TAMAÑO */
    max-width: none !important;
    
    /* 2. AUMENTAMOS EL ANCHO (Ajusta este número para verla más grande) */
    width: 900px !important;     /* Puedes probar con 500px, 600px, 650px, etc. */
    height: auto !important;

    /* 3. DESPLAZAMIENTO (A la derecha, Hacia abajo) */
    transform: translate(100px, 30px) !important;
}

/* IMAGEN HERO RESPONSIVA */
@media (max-width: 768px) {
    .hero-image-box {
        width: 100% !important;
        margin-top: -85px !important; /* Espacio con el contenido de arriba */
    }

    .hero-img {
        transform: translate(0, 30px) !important;
        max-width: 100% !important;   /* Reduce ligeramente el tamaño para pantallas pequeñas */
        margin: 0 auto !important;
        
    }
}

/* 1. ASEGURAR QUE EL CONTENEDOR SEA LA REFERENCIA */
.hero-container {
    position: relative;
}
/* 2. ESTILO Y POSICIÓN DE ESTRELAS */
.floating-img {
    position: absolute;
    /* TAMAÑO DE LA IMAGEN */
    width: 850px;    
    height: auto;
    /* === POSICIONAMIENTO EXACTO === */
    top: 50px;         
    left: -200px;       
    z-index: 10;
}

@media (max-width: 768px) {
    .floating-img {
        display: none !important;
    }
}

/* BOTONES GENERALES */
.btn {
    display: inline-block;
    padding: 8px 28px;
    font-weight: 700;
    text-decoration: none;
    border-radius: 6px;
    transition: all 0.3s ease;
    cursor: pointer;
    border: none;
    text-align: center;
}

.btn-purple {
    background-color: var(--color-purple-bright);
    color: var(--color-white);
}

/* ESTADO NORMAL: Relleno morado #53088E y texto centrado */
.btn-purple {
    background-color: #53088E !important;
    color: #ffffff !important;
    border: 2px solid #53088E !important;
    display: inline-flex !important;      /* Activa caja flexible */
    justify-content: center !important;   /* Centra horizontalmente */
    align-items: center !important;       /* Centra verticalmente */
    text-align: center !important;        /* Centra el texto */
    transition: all 0.3s ease;
}

/* ESTADO AL PASAR EL MOUSE O TOCAR EN CELULAR */
.btn-purple:hover,
.btn-purple:active,
.btn-purple.pressed {
    background-color: #ffffff !important; /* Tono morado un poco más oscuro al interactuar */
    border-color: #ffffff !important;
    color: #53088E !important;
    transform: translateY(-2px);
}

/* ESTADO NORMAL: Borde y texto morado #53088E */
.btn-outline {
    border: 3px solid #53088E !important;
    color: #53088E !important;
    background: transparent !important;
    transition: all 0.3s ease;
}

/* ESTADO INTERACTIVO: Relleno morado #53088E y texto blanco */
.btn-outline:hover,
.btn-outline:active,
.btn-outline.pressed {
    background-color: #53088E !important; /* Fuerza el fondo morado en vez de blanco */
    color: #ffffff !important;            /* Texto blanco */
    border-color: #53088E !important;
}

.btn-outline:hover {
    background-color: var(--color-white);
    color: var(--color-bg-dark);
}

.btn-pink {
    background-color: var(--color-pink-accent);
    color: var(--color-white);
    
}

.btn-pink:hover {
    background-color: #ff2ad2;
    transform: translateY(-2px);
}

.btn-pink-sm {
    background-color: var(--color-pink-accent);
    color: var(--color-white);
    padding: 8px 18px;
    font-size: 0.85rem;
    font-weight: 600;
}

.btn-purple-lg {
    background-color: var(--color-purple-bright);
    color: var(--color-white);
    font-size: 1.1rem;
    padding: 14px 35px;
}

/* ==========================================================================
   5. CINTAS Y BANNER DECORATIVOS (TICKER)
   ========================================================================== */
.ticker-banner {
    background-color: #353535;
    color: #a1a0a0;
    padding: 12px 0;
    text-align: center;
    font-weight: 600;
    letter-spacing: 2px;
    font-size: 0.9rem;
    white-space: nowrap;
    overflow: hidden;
}

/* CONTENEDOR DE CINTAS */
.tape-container {
    position: relative;
    z-index: 10 !important;         /* Capa superior a la sección de servicios */
    width: 100%;
    height: 100px;
    margin-top: -30px;              /* Controla qué tanto se monta sobre la sección superior */
    margin-bottom: 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: visible;
}

/* CINTA DE ADELANTE */
.tape-banner {
    position: absolute;
    width: 108%;
    left: -4%;
    top: 30%;                       /* Centra ambas cintas dentro del contenedor */
    transform: translateY(-50%) rotate(-1deg);
    background-color: #F2C156;
    color: #5E3926;
    padding: 10px 0;
    text-align: center;
    font-weight: 600;
    letter-spacing: 2px;
    font-size: 1.1rem;
    white-space: nowrap;
    overflow: hidden;
    z-index: 2;                     /* Se mantiene al frente del cruce */
}

/* CINTA DE ATRÁS */
.tape-banner.tape-back {
    background-color: #EBA307;  
    color: #4A2B1C;
    transform: translateY(-50%) rotate(7deg); /* Mismo centrado, rotación opuesta */
    z-index: 1;                     /* Detrás de la primera cinta, pero sobre el degradado */
}

.yellow-banner {
    background-color: var(--color-yellow-accent);
    color: #000;
}

/* MEDIA QUERY CELULAR */
@media (max-width: 768px) {
    .tape-container {
        position: relative;
        z-index: 10 !important;
        overflow: visible;
        width: 100%;
        height: 80px;
    }

    .tape-banner {
        width: 120%;
        left: -10%;
        font-size: 0.85rem;
        padding: 8px 0;
        transform: translateY(-50%) rotate(-2deg);
    }

    .tape-banner.tape-back {
        transform: translateY(-50%) rotate(2deg);
    }
}

/* TITULOS DE SECCIÓN */
.section-title {
    font-family: 'Nutty Noisses', cursive, sans-serif !important;
    font-size: 7rem !important;
    text-align: center;
    font-weight: normal !important;
    text-shadow: none !important;
    filter: none !important;
    margin-top: -60px !important;
}

.graffiti-title {
    font-family: var(--font-graffiti);
    color: var(--color-white);
    text-shadow: 3px 3px 0px var(--color-purple-bright);
}

.graffiti-title-lg {
    font-family: 'Nutty Noisses', cursive, sans-serif !important;
    font-size: 9rem !important;
    margin-bottom: 15px;
    font-weight: normal !important;
    text-shadow: none !important;
    filter: none !important;
}

.section-subtitle {
    text-align: center;
    color: var(--color-yellow-accent);
    font-weight: 700;
    letter-spacing: 2px;
    margin-bottom: 40px;
    margin-top: -48px;
    font-size: 25px;
}

.faq-section .section-subtitle {
    transform: translate(110px, -15px); /* Ajusta los números a tu gusto */
}

@media (max-width: 768px) {
    .faq-section .section-subtitle {
        transform: translate(170px, -8px); 
        font-size: 20px;
        max-width: 50%;
    }
}

.center-btn {
    text-align: center;
    margin-top: 40px;
}

/* ==========================================================================
   6. SERVICIOS (CORREGIDO PARA EVITAR SOBREPOSICIÓN)
   ========================================================================== */
.servicios-section {
    position: relative;
    z-index: 1 !important;          /* <--- CORRECCIÓN CLAVE: Mantiene la sección por debajo de las cintas */
    padding: 140px 5%;
    overflow: hidden;
    background: linear-gradient(#53088E, var(--color-purple-dark) 0%, #1F0044 100%) !important;
}

.servicios-section::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url(img/Recurso\ 2.png);
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    opacity: 0.30;
}

.servicios-section::after {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url(img/barra\ con\ estrellas.png);
    background-size: contain;
    background-position: 0px 140px;
    background-repeat: no-repeat;
}

@media (max-width: 768px) {
    .servicios-section::after {
        background-position: -280px 160px;
        background-size: 250% auto;
    }
}

.servicios-section * {
    position: relative;
    z-index: 2;
}

.servicios-grid {
    max-width: 1200px;
    margin: 40px auto 0;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 20px;
}

.servicio-card {
    background-color: rgba(255, 255, 255, 0.05);
    border: 2px solid rgba(255, 255, 255, 0.1);
    border-radius: 6px;
    padding: 25px 15px;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    transition: transform 0.3s, background-color 0.3s;
}

.servicio-card:hover {
    transform: translateY(-8px);
    background-color: rgba(255, 255, 255, 0.1);
    border-color: var(--color-pink-accent);
}

.card-icon {
    margin-bottom: 15px;
}

.card-icon img,
.servicio-card .card-icon img {
    width: 60px !important;
    height: 60px !important;
    object-fit: contain !important;
    display: block !important;
    margin: 0 auto !important;
}

.servicio-card h3 {
    font-size: 1rem;
    margin-bottom: 10px;
    color: var(--color-yellow-accent);
}

.servicio-card p {
    font-size: 0.8rem;
    color: var(--color-text-gray);
    margin-bottom: 20px;
}

.btn-card {
    display: inline-block;
    padding: 6px 30px;
    background-color: #802BEE !important;
    color: var(--color-white);
    text-decoration: none;
    border-radius: 6px;
    font-size: 0.75rem;
    font-weight: 600;
}

.center-btn {
    text-align: center;
    margin-top: 40px;
}

.center-btn .btn-pink {
    display: inline-block;
    background-color: #d400ff !important;
    color: #ffffff !important;
    padding: 12px 30px;
    border-radius: 6px;
    font-weight: 601;
    text-decoration: none;
    transition: all 0.3s ease;
}

.center-btn .btn-pink:hover {
    background-color: #FFFFFF !important;
    color: #d400ff !important;
}
.tape-container {
    margin-top: -40px;                 /* Sube la cinta sobre la sección anterior */
    margin-bottom: -60px;              /* Permite que la siguiente sección se pegue sin dejar hueco */
}
/* ==========================================================================
   7. PORTAFOLIO & GALERÍA
   ========================================================================== */
.portafolio-section {
    padding: 80px 5%;
    background: linear-gradient(to bottom, #1F0044 0%, #390466 50%, #53088E 100%) !important;
    position: relative;
    overflow: hidden;
}

/* 2. LA IMAGEN DE FONDO DE LA SECCIÓN */
.portafolio-section::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url('img/Recurso 16.png');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    opacity: 0.30;
    pointer-events: none;
    z-index: 0;
}

/* 3. EL CONTENIDO DEL PORTAFOLIO */
.portafolio-section > * {
    position: relative;
    z-index: 1;
}

.portfolio-grid {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.item-large {
    grid-column: span 2;
}

/* ESTILOS DE LOS ENLACES Y TARJETAS */
.portfolio-item {
    text-decoration: none;
    display: block;
    color: inherit;
    height: 100%;
}

.img-placeholder {
    width: 100%;
    height: 300px; /* Altura base para las tarjetas */
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    border-radius: 8px;
    transition: transform 0.3s ease;
}

.portfolio-item:hover .img-placeholder {
    transform: scale(1.02);
}

/* IMÁGENES DE FONDO INDIVIDUALES PARA CADA PROYECTO */
.img-port-1 { background-image: url(img/logos.jpg); }
.img-port-2 { background-image: url(img/emotesboceto.jpg); }
.img-port-3 { background-image: url(img/Nuevo\ Portafolio\ Goda_Mesa\ de\ trabajo\ 1\ copia\ 5.jpg); }
.img-port-4 { background-image: url(img/Nuevo\ Portafolio\ Goda_Mesa\ de\ trabajo\ 1\ copia\ 8.jpg); }
.img-port-5 { background-image: url(img/BehanceBanner.jpg); }
.img-port-6 { background-image: url(img/micti.jpg); }
/* 1. Aseguramos que el contenedor recorte lo que sobresalga */
.img-placeholder {
    width: 100%;
    height: 300px;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    border-radius: 6px;
    transition: transform 0.3s ease;
    border-radius: 15px;
    overflow: hidden; /* <--- OBLIGATORIO: Corta las esquinas del video para que mantenga los bordes redondeados */
}

/* 2. Hacemos que el video ocupe todo el recuadro sin deformarse */
.portfolio-video {
    width: 100%;
    height: 68%;
    object-fit: cover; /* Funciona exacto como background-size: cover */
    display: block;
    object-position: center 10%;
    border-radius: 15px;
}

/* RESTO DE TU CSS */
.galeria-section {
    padding: 40px 5% 80px;
    background-color: #32332d;
    padding: 40px 5% 80px;
    background-color: #32332d; /* Funciona como color de respaldo mientras carga la imagen */
    
    /* Imagen de fondo */
    background-image: url(img/Recurso\ 14.png); /* Reemplaza por la ruta de tu archivo */
    background-size: cover;       /* Llena toda la sección sin deformarse */
    background-position: center;  /* Centra la imagen */
    background-repeat: no-repeat; /* Evita que se repita como mosaico */
}

.galeria-title {
    text-align: center;
    color: var(--color-yellow-accent);
    font-weight: 700;
    letter-spacing: 2px;
    font-size: 25px;
    margin-top: -10px;
    margin-bottom: 40px;
}

/* brosor de texto */
.center-btn #loadMoreBtn,
.center-btn .btn-pink {
    font-weight: 600 !important; /* Cambia a 700, 800 o 900 según el grosor deseado */
}

.galeria-grid {
    max-width: 2000px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
}

.galeria-grid .galeria-box {
    width: 100%;
    height: auto;           /* Anulamos los 300px fijos si venían de .img-placeholder */
    aspect-ratio: 1 / 1;    /* Fuerza la proporción 1:1 (cuadrado perfecto) */
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    border-radius: 15px;    /* Mantiene las esquinas redondeadas */
    overflow: hidden;
}

.img-gal-1 { background-image: url(img/Colombia\ Condor\ img4.jpg); }
.img-gal-2 { background-image: url(img/6dab5f93637891.6114536a387c3.jpg); }
.img-gal-3 { background-image: url(img/b8d8ac93637891.610cdf6a8c831.jpg); }
.img-gal-4 { background-image: url(img/vive.jpg); }
.img-gal-5 { background-image: url(img/presen\ overlay2343_Mesa\ de\ trabajo\ 1.jpg); }
.img-gal-6 { background-image: url(img/965926.jpg); }

/* Opcional: Si quieres ocultar o quitar el texto "ILUSTRACIÓN X" sobre la imagen */
.galeria-box span {
    display: none; /* Cambia a 'block' si sí quieres ver el texto encimado */
}

/* Estilos solo para celulares video (menos de 768px) */
@media (max-width: 768px) {
    
    /* Afecta únicamente al video con la clase .portfolio-video */
    .portfolio-video {
        width: 100%;
        height: auto;
        aspect-ratio: 1 / 1; /* Lo fuerza a ser un cuadrado perfecto (1:1) */
        object-fit: cover;
        object-position: center 20%; /* Mantiene la toma que configuraste */
        border-radius: 15px;
    }
    
}

/* COMPORTAMIENTO DE DESPLAZAMIENTO SUAVE */
html {
    scroll-padding-top: 100px;
    scroll-behavior: smooth;
}

#hero { scroll-margin-top: 0px !important; }
#servicios { scroll-margin-top: -120px !important; }
#portafolio { scroll-margin-top: -45px !important; }
#quien-soy { scroll-margin-top: -45px !important; }
#precios { scroll-margin-top: -45px !important; }
#preguntas { scroll-margin-top: -55px !important; }
#contacto { scroll-margin-top: -120px !important; }

.yellow-banner {
    /* COLORES */
    background-color: #F2C156; /* Fondo amarillo */
    color: #5E3926;            /* Texto café oscuro */

    /* TIPOGRAFÍA Y ESTILO DE TEXTO */
    font-size: 1.1rem;         /* Tamaño de letra */
    font-weight: 600;          /* Grosor (seminegrita) */
    letter-spacing: 2px;       /* Espaciado entre letras */
}

/* ==========================================================================
   8. QUIÉN SOY
   ========================================================================== */

   .quien-soy-tercera-imagen {
    content: '';
    position: absolute;
    
    /* 1. ARCHIVO DE IMAGEN */
    background-image: url(img/Recurso\ 27.png); 
    background-size: contain; 
    background-repeat: no-repeat;
    background-position: center;

    /* 2. TAMAÑO DE LA IMAGEN */
    width: 300px; 
    height: 300px; 
    top: 60%;   
    right: 6%;  
    z-index: 3;  
    pointer-events: none; 
}

/* RECUADRO DE FONDO INDEPENDIENTE (Modifícalo aquí) */
.quien-soy-recuadro {
    position: absolute;
    
    /* 1. POSICIÓN (Ajusta la ubicación en la pantalla) */
    top: 270px;                 /* Sube o baja el recuadro */
    left: 55%;                  /* Desplaza horizontalmente */
    transform: translateX(-50%);
    
    /* 2. TAMAÑO (Ancho y Alto) */
    width: 1500px;               
    height: 480px;              
    
    /* 3. COLOR Y BORDES */
    background-color: #2F2D33;  /* Cambia el color o usa rgba(0, 0, 0, 0.5) para transparencia */
    border-radius: 20px;        /* Redondeado de esquinas */
    
    /* 4. CAPA AL FONDO DE TODO */
    z-index: 0;                 /* Queda por detrás de ::before (z-index: 1) y ::after (z-index: 2) */
    pointer-events: none;
}

.bio-avatar {
    width: 100%;
    max-width: 400px;
    height: auto;
    display: block;
    margin: 0 auto;
}

.quien-soy-section::after {
    content: '';
    position: absolute;
    
    /* 1. POSICIÓN (Ajusta la ubicación) */
    top: 180px;                        /* Distancia desde arriba */
    left: 50%;
    transform: translateX(-25%);      /* Centra la imagen */
    
    /* 2. TAMAÑO DE LA NUEVA IMAGEN */
    width: 800px;                     /* Ajusta el ancho que quieras */
    height: 250px;                    /* Ajusta el alto */
    
    /* 3. ARCHIVO DE IMAGEN */
    background-image: url(img/Recurso\ 20.png);
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    z-index: 2; 
    pointer-events: none;
}

/* 1. Permitir que la imagen sobresalga de los bordes de la sección */
.quien-soy-section {
    overflow: hidden; 
    position: relative;
    padding: 80px 5%;
    background: linear-gradient(180deg, #FFFFFF 0%, #FFFFFF 100%);
}

/* 2. Le damos más prioridad a la columna de la imagen */
.quien-soy-img {
    flex: 1;
    position: relative;
}

/* 3. HACER LA IMAGEN GIGANTE Y PEGARLA A LA IZQUIERDA */
.quien-soy-img img,
.quien-soy-img .img-bio {
    width: 170% !important;        /* Forzamos a que sea más grande que su columna */
    max-width: none !important;    /* Eliminamos cualquier tope de tamaño */
    
    margin-left: -125%;             /* Empuja la imagen hacia la izquierda rompiendo el margen del contenedor */
    margin-top: -40px;             /* (Opcional) Hace que sobresalga hacia arriba */
    margin-bottom: -40px;          /* (Opcional) Hace que sobresalga hacia abajo */
    
    height: auto;
    display: block;
}

.quien-soy-container {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 50px;
    position: relative;
    z-index: 3;                   /* Texto e imágenes quedan por encima de todo */
}

.quien-soy-info {
    flex: 1.8;
    margin-top: 25%;
    transform: translate(-10px);
}

.quien-soy-info p {
    color: #ffffff;
    margin-bottom: 20px;
    font-size: 1rem;
    margin-top: -30px;
    text-align: justify;
    font-weight: 200;
}

.social-links {
    justify-content: center;
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-top: 25px;
}

.social-btn {
    padding: 8px 18px;
    background-color: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.2);
    color: var(--color-white);
    text-decoration: none;
    border-radius: 6px;
    font-size: 0.85rem;
    font-weight: 600;
    transition: all 0.3s;
}

.social-btn:hover {
    background-color: var(--color-pink-accent);
    border-color: var(--color-pink-accent);
}

.quien-soy-section::before {
    content: '';
    position: absolute;
    top: 150px;
    left: 50%;
    transform: translateX(-50%);    /* Centra la imagen perfectamente */
    
    width: 100%;                     /* O un ancho fijo como 1200px */
    height: 300px;                   /* Ajusta la altura que quieres que ocupe el banner arriba */
    
    background-image: url('img/Recurso\ 26.png'); /* Tu archivo */
    background-size: contain;        /* Usa 'cover' si quieres que llene todo el ancho */
    background-position: center top;
    background-repeat: no-repeat;
    
    z-index: 1;                      /* Se coloca detrás del texto pero sobre el recuadro del fondo */
    pointer-events: none;
}

@media (max-width: 768px) {

    .quien-soy-info p {
    text-align: center;
    font-weight: 200;
}
    
    .quien-soy-container {
        flex-direction: column;
        text-align: center; 
        gap: 30px;
    }

    /* Ocultar o reajustar el recuadro independiente en celulares si es necesario */
    .quien-soy-recuadro {
        width: 96%;
        height: 900px;
        top: 120px;
        left: 50%;
    }

    /* 1. CAMBIAR EL ORDEN: Texto arriba, Imagen abajo */
    .quien-soy-info {
        
        margin-top: 150px;
        transform: none !important;
        order: 1; /* Pone el Título, Texto y Botones en la parte SUPERIOR */
    }

    .quien-soy-img {
        order: 2; /* Pasa la columna de la Imagen a la parte INFERIOR */
        width: 100%;
        display: flex;
        justify-content: flex-start;
    }

    .social-links {
        justify-content: center;
    }

    /* 2. AJUSTAR LA IMAGEN DE TU PERSONAJE (AHORA ABAJO) */
    .bio-avatar,
    .quien-soy-img img,
    .quien-soy-img .img-bio {
        width: 120% !important;        
        max-width: 450px !important;   

        margin-left: -17% !important;  
        margin-right: auto !important; 
        
        /* Eliminamos empujes para que el texto no se mueva */
        margin-top: 0px !important;
        transform: none !important;
        
        margin-bottom: 0px !important;
        height: auto;
        display: block;
    }

    /* 3. BANNER DE FONDO */
    .quien-soy-section::before {
        top: 40px;                
        height: 250px;              
        background-size: 250% auto; 
        background-position: center top;
    }

    /* AJUSTAR SEGUNDA IMAGEN (::after) EN CELULAR */
    .quien-soy-section::after {
        left: 50%;
        transform: translateX(-50%);
        width: 360px;        
        height: 100px;       
        top: 65px;           
    }
}



/* ==========================================================================
   ESTILOS BASE DE ACORDEÓN (RESTAURA LA TIPOGRAFÍA EN PRECIOS Y FAQ)
   ========================================================================== */
.accordion-header {
    width: 100%;
    padding: 18px 20px;
    background: none;
    border: none;
    color: var(--color-yellow-accent, #FFE600);
    font-family: var(--font-body);
    font-weight: 600;
    font-size: 0.95rem;
    text-align: left;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

.accordion-header:hover {
    background-color: rgba(255, 255, 255, 0.05);
}

/* ==========================================================================
   9. PREGUNTAS FRECUENTES (FONDO DINÁMICO + TEXTO 100% VISIBLE)
   ========================================================================== */
.faq-section {
    position: relative;
    padding: 80px 5%;
    background-color: var(--color-bg-dark);
}

/* Fondo dinámico en PC (se estira con top/bottom) */
.faq-section::before {
    content: '';
    position: absolute;
    z-index: 0;
    background-color: #2F2D33;
    background-image: url(img/preguntasfondotexto.png);
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
    border-radius: 20px;
    border: 1px solid rgba(255, 255, 255, 0.08);

    width: 89%;
    top: 40px;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    pointer-events: none;
    transition: all 0.3s ease;
}

.faq-section .graffiti-title,
.faq-section .section-subtitle,
.faq-section .accordion-container {
    position: relative;
    z-index: 1;
}

.faq-section .accordion-container {
    max-width: 800px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.faq-section .accordion-item {
    background-color: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    overflow: hidden;
}

.faq-section .accordion-header .icon {
    font-size: 1.4rem;
    color: #ffffff;
    font-weight: bold;
}

/* Desplegable de respuestas */
.faq-section .accordion-content {
    max-height: 0;
    overflow: hidden;
    padding: 0 20px;
    color: #FFFFFF !important; /* Texto blanco de alto contraste */
    font-size: 0.95rem;
    line-height: 1.6;
    transition: max-height 0.4s ease, padding 0.3s ease;
}

/* Estado abierto en FAQ */
.faq-section .accordion-item.open .accordion-content {
    max-height: 500px; /* Espacio suficiente para la respuesta */
    padding: 10px 20px 20px;
}

/* Forzar visibilidad directa para cualquier elemento interno (p, span, div) */
.faq-section .accordion-content,
.faq-section .accordion-content * {
    color: #b4b4b4 !important;
    opacity: 1 !important;
}

/* Decoración superior */
.faq-section::after {
    content: '';
    position: absolute;
    background-image: url(img/Recurso\ 28.png);
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    width: 110px;
    height: 140px;
    bottom: 74%;
    right: 54%;
    z-index: 10;
    pointer-events: none;
}

/* Ajustes móvil */
@media (max-width: 768px) {
    .faq-section::before {
        width: 94%;
        top: 20px;
        bottom: 20px;
    }
    .faq-section::after {
        display: none;
    }
}



/* ==========================================================================
   10. PRECIOS Y SERVICIOS
   ========================================================================== */
/* 1. Contenedor principal con el degradado de arriba a abajo */
.precios-section {
    position: relative;
    padding: 80px 5%;
    background: linear-gradient(to bottom, #53088E 100%, var(--color-purple-dark) 100%, #1F0044 100%) !important;
    overflow: hidden; /* Evita que la imagen se salga si es grande */
}

/* 2. Capa de la imagen de fondo superpuesta */
.precios-section::after {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url(img/fondoprecios.png);
    background-size: cover; /* o 'contain' según cómo quieras que se adapte */
    background-position: center;
    background-repeat: no-repeat;
    opacity: 1.25; /* Puedes subir o bajar la transparencia de la imagen aquí */
    pointer-events: none; /* Permite hacer clic a través de la imagen sin bloquear nada */
    z-index: 1;
}

/* 3. Aseguramos que el texto y los acordeones queden por ENCIMA de la imagen */
.precios-section .section-title,
.precios-section .section-subtitle,
.precios-section .precios-accordion {
    position: relative;
    z-index: 2;
}

.precios-accordion {
    max-width: 900px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

/* Item contenedor con el mismo diseño exacto que tenías */
.precio-accordion-item {
    background-color: rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    overflow: hidden;
    transition: border-color 0.3s ease;
}

.precio-accordion-item.active {
    border-color: rgba(255, 255, 255, 0.3);
}

/* Botón de la barra con la tipografía y pesos exactos de tu CSS previo */
.accordion-header {
    width: 100%;
    padding: 20px 25px;
    background: none;
    border: none;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    text-align: left;
    gap: 20px;
}

.header-info h3 {
    color: var(--color-white);
    font-size: 1.1rem;
    margin-bottom: 5px;
    font-weight: inherit; /* Mantiene la fuente y grosor original de tus H3 */
}

.header-info p {
    color: #FFFFFF;
    font-size: 0.85rem;
    margin: 0;
    font-weight: 500;
}

.accordion-icon {
    font-size: 1.5rem;
    font-weight: 800;
    color: var(--color-yellow-accent);
    flex-shrink: 0;
}

/* Envoltorio con animación suave de apertura */
.accordion-wrapper {
    display: grid;
    grid-template-rows: 0fr;
    transition: grid-template-rows 0.4s ease;
}

.precio-accordion-item.active .accordion-wrapper {
    grid-template-rows: 1fr;
}

.accordion-content {
    overflow: hidden;
    padding: 0 25px;
    opacity: 0;
    transition: opacity 0.3s ease, padding 0.3s ease;
}

.precio-accordion-item.active .accordion-content {
    padding: 0 25px 25px 25px;
    opacity: 1;
}

/* Subcategorías / Botones de filtro */
.subcategories-bar {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 20px;
    padding-top: 15px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.subcat-btn {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.15);
    color: var(--color-white);
    padding: 8px 16px;
    border-radius: 20px;
    font-size: 0.85rem;
    cursor: pointer;
    transition: all 0.3s ease;
    font-family: inherit;
}

.subcat-btn.active, 
.subcat-btn:hover {
    background: var(--color-pink-accent, #ff007f);
    border-color: var(--color-pink-accent, #ff007f);
}

/* Grupos y Tarjetas internas */
.pricing-cards-group {
    display: none;
    
}

.pricing-cards-group.active {
    display: block;
}

.pricing-cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 15px;
}

.pricing-card {
    background: rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    padding: 20px;
    display: flex;
    flex-direction: column;
    position: relative;
    transition: transform 0.3s ease;
}

.pricing-card:hover {
    transform: translateY(-3px);
}

.pricing-card.featured {
    border-color: var(--color-yellow-accent);
}

.card-badge {
    position: absolute;
    top: 12px;
    right: 12px;
    font-size: 0.75rem;
    padding: 3px 8px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 6px;
    color: var(--color-yellow-accent);
}

.pricing-card h3 {
    color: var(--color-white);
    font-size: 1.1rem;
    margin-bottom: 8px;
    text-align: center;
    font-weight: 600;
}

.card-price {
    font-size: 1.3rem;
    font-weight: 600;
    color: var(--color-yellow-accent);
    margin-bottom: 8px;
    text-align: center;
}

.card-price span {
    font-size: 0.85rem;
    color: var(--color-text-gray);
    font-weight: 400;
}

.card-desc {
    font-size: 0.85rem;
    color: var(--color-text-gray);
    margin-bottom: 15px;
    flex-grow: 1;
}

/* Adaptabilidad a celular */
@media (max-width: 768px) {
    .accordion-header {
        padding: 18px 20px;
    }
    .accordion-content {
        padding: 0 20px;
    }
    .precio-accordion-item.active .accordion-content {
        padding: 0 20px 20px 20px;
    }
    .pricing-cards-grid {
        grid-template-columns: 1fr;
    }
}
/* ==========================================================================
   11. CONTACTO Y FOOTER
   ========================================================================== */
.contacto-section {
    padding: 80px 5%;
}

.contacto-card {
    max-width: 900px;
    margin: 0 auto;
    background-color: #ffffff;
    border-radius: 20px;
    padding: 40px;
    display: flex;
    align-items: center;
    gap: 40px;
    
}

.contacto-img {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
}

.contacto-body {
    flex: 1.5;
}

.contacto-body h2 {
    font-weight: 700;
    font-family: 'Poppins', sans-serif;
    font-size: 25px;
    margin-bottom: 15px;
    color: var(--color-yellow-accent);
}

.contacto-body p {
    color: #32332d;
    margin-bottom: 25px;
    text-align: justify;
    
}

.contacto-body .btn {
    background-color: #661ec5; /* Cambia este valor por el color que quieras (ej: #FF007A, #111111, etc.) */
    color: #ffffff;                               /* Color de las letras */
    font-weight: 500;                             /* Grosor del texto (400 normal, 700 bold, 800 extra bold) */
    transition: all 0.15s ease;
}

.contacto-body .btn:hover,
.contacto-body .btn.pressed {
    background-color: #802BEE !important;
    color: #ffffff !important;
}

/* EL RECUADRO (Reemplaza al recuadro celeste) */
.recuadro-avatar {
    /* 1. Cambia el color del recuadro aquí */
    background-color: #F2C156; 
    
    /* 2. Redondeado de esquinas */
    border-radius: 20px;
    
    /* 3. Tamaño del recuadro */
    width: 280px;
    height: 280px;
    
    /* Centrado de la imagen dentro del recuadro */
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0px;
    box-sizing: border-box;

    /* 4. MOVER EL RECUADRO (Margen para moverlo donde quieras) */
    margin: 0; /* Modifica esto: ej. margin-left: 20px; o margin-top: -10px; */
}

/* LA IMAGEN GIF DENTRO DEL RECUADRO */
.img-avatar {
    width: 100%;
    height: 100%;
    object-fit: contain; /* Mantiene la proporción del GIF */
    display: block;
}


.footer {
    background-color: #32332d;
    padding: 40px 5% 20px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    text-align: center;
}

.footer-container {
    max-width: 1000px;
    margin: 0 auto;
}

.footer-links, .footer-socials {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
    margin-bottom: 20px;
}

.footer-links a, .footer-socials a {
    color: var(--color-text-gray);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 600;
}

.footer-links a:hover, .footer-socials a:hover {
    color: var(--color-yellow-accent);
}

.footer-copy {
    color: #666;
    font-size: 0.8rem;
    margin-top: 20px;
}

/* ==========================================================================
   12. RESPONSIVE DESIGN (ADAPTABILIDAD CELULARES Y TABLETS)
   ========================================================================== */
@media (max-width: 992px) {
    .portfolio-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    .item-large {
        grid-column: span 2;
    }
    .quien-soy-container {
        flex-direction: column;
        text-align: center;
    }
    .contacto-card {
        flex-direction: column;
        text-align: center;
    }
}

@media (max-width: 768px) {
    /* Navbar móvil */
    .hamburger {
        display: flex;
    }

    .nav-links {
        position: absolute;
        top: 100%;
        left: 0;
        width: 100%;
        background-color: rgba(18, 11, 24, 0.95);
        flex-direction: column;
        padding: 20px;
        gap: 15px;
        display: none;
        border-bottom: 2px solid var(--color-purple-bright);
    }

    .nav-links.active {
        display: flex;
    }

    /* Hero móvil */
    .hero-container {
        flex-direction: column;
        text-align: center;
    }

    .hero-title {
        font-size: 2.5rem;
    }

    .hero-buttons {
        justify-content: center;
    }

    /* Grid portafolio móvil */
    .portfolio-grid {
        grid-template-columns: 1fr;
    }

    .item-large {
        grid-column: span 1;
    }

    /* Precios móvil */
    .precio-item {
        flex-direction: column;
        text-align: center;
    }

    .precio-action {
        width: 100%;
        justify-content: space-between;
    }
}

/* ==========================================================================
   13. AJUSTE EXCLUSIVO PARA MEDIDAS INTERMEDIAS (426px A 1440px)
       No modifica móvil L (<= 425px) ni pantalla completa (> 1440px)
   ========================================================================== */

/* Portátil L y pantallas medianas (1025px a 1440px) */
@media (min-width: 426px) and (max-width: 1440px) {
    .hero-title {
        font-size: clamp(5.5rem, 8.2vw, 9.2rem) !important;
        margin-left: clamp(-20px, -2vw, 0px) !important;
    }

    .hero-title .highlight-purple {
        font-size: clamp(3.4rem, 5vw, 5.6rem) !important;
    }

    .hero-description {
        margin-left: clamp(-20px, -2vw, 0px) !important;
    }

    .hero-image-box {
        width: 100% !important;
        max-width: 100% !important;
        transform: translate(0, 20px) !important;
    }

    .hero-img {
        width: 100% !important;
        max-width: 720px !important;
        transform: translate(clamp(0px, 3vw, 50px), 40px) !important;
    }

    .floating-img {
        width: min(760px, 65vw);
        left: clamp(-140px, -10vw, -40px);
    }

    .quien-soy-recuadro {
        width: min(1320px, 94%);
        left: 50%;
    }

    .quien-soy-img img,
    .quien-soy-img .img-bio {
        width: 145% !important;
        max-width: 560px !important;
        margin-left: -45%;
    }

    .quien-soy-section::after {
        width: min(720px, 58vw);
        left: 52%;
        transform: translateX(-25%);
    }

    .quien-soy-tercera-imagen {
        width: min(240px, 20vw);
        height: min(240px, 20vw);
        right: 3%;
    }
}

/* Portátil estándar y tablet grande (769px a 1024px) */
@media (min-width: 769px) and (max-width: 1024px) {
    .nav-links {
        gap: 12px;
    }

    .nav-links a {
        font-size: 0.78rem;
    }

    .hero-container {
        gap: 24px;
    }

    .hero-title {
        font-size: 5.5rem !important;
        margin-left: 0 !important;
        text-indent: 0 !important;
    }

    .hero-title .highlight-purple {
        font-size: 3.4rem !important;
    }

    .hero-description {
        margin: 12px 0 20px 0 !important;
        padding: 0 !important;
    }

    .hero-buttons {
        margin-left: 0 !important;
        justify-content: flex-start !important;
    }

    .hero-img {
        width: 100% !important;
        max-width: 460px !important;
        transform: translate(0, 40px) !important;
    }

    .floating-img {
        width: 520px;
        left: -60px;
        top: 20px;
    }

    .quien-soy-container {
        flex-direction: column;
        text-align: center;
        gap: 25px;
    }

    .quien-soy-recuadro {
        width: 94%;
        height: auto;
        top: 170px;
        bottom: 30px;
        left: 50%;
    }

    .quien-soy-info {
        order: 1;
        margin-top: 210px;
        transform: none !important;
    }

    .quien-soy-info p {
        text-align: center;
        margin-top: 0;
    }

    .quien-soy-img {
        order: 2;
        width: 100%;
        display: flex;
        justify-content: center;
    }

    .quien-soy-img img,
    .quien-soy-img .img-bio {
        width: 100% !important;
        max-width: 380px !important;
        margin: 0 auto !important;
    }

    .quien-soy-section::after {
        left: 50%;
        transform: translateX(-50%);
        width: 560px;
        top: 120px;
    }

    .quien-soy-tercera-imagen {
        width: 180px;
        height: 180px;
        top: auto;
        bottom: 40px;
        right: 4%;
    }

    .faq-section::after {
        right: auto;
        left: 24%;
        bottom: auto;
        top: 25px;
        width: 90px;
        height: 115px;
    }
}

/* Tablet vertical y móvil grande (426px a 768px) */
@media (min-width: 426px) and (max-width: 768px) {
    .hero-title {
        font-size: clamp(5.5rem, 13vw, 8rem) !important;
    }

    .hero-title .highlight-purple {
        font-size: clamp(3.4rem, 8vw, 5rem) !important;
    }

    .hero-image-box {
        margin-top: -30px !important;
    }

    .hero-img {
        max-width: 460px !important;
        transform: translate(0, 40px) !important;
    }

    .quien-soy-recuadro {
        width: 94%;
        height: auto;
        top: 120px;
        bottom: 20px;
        left: 50%;
    }

    .quien-soy-img {
        justify-content: center;
    }

    .bio-avatar,
    .quien-soy-img img,
    .quien-soy-img .img-bio {
        width: 90% !important;
        max-width: 380px !important;
        margin-left: auto !important;
        margin-right: auto !important;
    }

    .faq-section .section-subtitle {
        transform: translate(0, -8px);
        max-width: 100%;
    }

    .contacto-card {
        padding: 30px 24px;
    }

    .contacto-body p {
        text-align: center;
    }
}
