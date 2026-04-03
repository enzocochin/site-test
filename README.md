<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nom de votre Entreprise | Solutions Professionnelles</title>
    <style>
        /* --- Variables et Reset --- */
        :root {
            --primary-color: #0f172a; /* Bleu nuit professionnel */
            --accent-color: #2563eb; /* Bleu vif pour les actions */
            --text-dark: #334155;
            --text-light: #94a3b8;
            --bg-light: #f8fafc;
            --white: #ffffff;
            --max-width: 1200px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--white);
        }

        a { text-decoration: none; color: inherit; transition: 0.3s; }
        ul { list-style: none; }

        /* --- Composants --- */
        .container {
            max-width: var(--max-width);
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            padding: 12px 24px;
            background-color: var(--accent-color);
            color: var(--white);
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
        }
        .btn:hover { background-color: #1d4ed8; transform: translateY(-2px); }
        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--accent-color);
            color: var(--accent-color);
        }
        .btn-outline:hover { background-color: var(--accent-color); color: var(--white); }

        h1, h2, h3 { color: var(--primary-color); margin-bottom: 1rem; }
        p { margin-bottom: 1rem; color: var(--text-dark); }

        /* --- Header --- */
        header {
            background: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        .nav-links { display: flex; gap: 30px; }
        .nav-links a { font-weight: 500; color: var(--text-dark); }
        .nav-links a:hover { color: var(--accent-color); }

        /* --- Hero Section --- */
        .hero {
            background: linear-gradient(135deg, var(--primary-color) 0%, #1e293b 100%);
            color: var(--white);
            padding: 100px 0;
            text-align: center;
        }

        .hero h1 { color: var(--white); font-size: 3rem; margin-bottom: 20px; }
        .hero p { color: #cbd5e1; font-size: 1.2rem; max-width: 700px; margin: 0 auto 30px; }
        .hero-buttons { display: flex; gap: 15px; justify-content: center; }
        .hero .btn-outline { border-color: var(--white); color: var(--white); }
        .hero .btn-outline:hover { background: var(--white); color: var(--primary-color); }

        /* --- Services --- */
        .services { padding: 80px 0; background: var(--bg-light); }
        .section-title { text-align: center; margin-bottom: 60px; }
        .section-title h2 { font-size: 2.5rem; }
        
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .card {
            background: var(--white);
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            transition: 0.3s;
        }
        .card:hover { transform: translateY(-5px); box-shadow: 0 10px 15px rgba(0,0,0,0.1); }
        .card h3 { font-size: 1.5rem; }
        .icon { font-size: 2rem; color: var(--accent-color); margin-bottom: 15px; display: block; }

        /* --- À Propos --- */
        .about { padding: 80px 0; }
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }
        .about-img {
            background: #e2e8f0;
            height: 300px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-light);
        }

        /* --- Contact --- */
        .contact { padding: 80px 0; background: var(--primary-color); color: var(--white); }
        .contact h2 { color: var(--white); }
        .contact p { color: #cbd5e1; }
        
        form {
            background: var(--white);
            padding: 40px;
            border-radius: 8px;
            max-width: 600px;
            margin: 0 auto;
            color: var(--text-dark);
        }
        
        .form-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 8px; font-weight: 600; }
        input, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            font-family: inherit;
        }
        input:focus, textarea:focus { outline: 2px solid var(--accent-color); border-color: transparent; }

        /* --- Footer --- */
        footer {
            background: #0f172a;
            color: #94a3b8;
            padding: 40px 0;
            text-align: center;
            border-top: 1px solid #1e293b;
        }
        .footer-links { margin-bottom: 20px; }
        .footer-links a { margin: 0 15px; font-size: 0.9rem; }
        .footer-links a:hover { color: var(--white); }

        /* --- Responsive --- */
        @media (max-width: 768px) {
            .nav-links { display: none; } /* Menu burger à implémenter pour mobile */
            .hero h1 { font-size: 2rem; }
            .about-content { grid-template-columns: 1fr; }
            .hero-buttons { flex-direction: column; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">VotreEntreprise</div>
                <ul class="nav-links">
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#apropos">À propos</a></li>
                    <li><a href="#contact" class="btn">Contactez-nous</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="accueil" class="hero">
        <div class="container">
            <h1>Propulsez votre activité vers de nouveaux sommets</h1>
            <p>Nous offrons des solutions stratégiques pour aider les entreprises à grandir, innover et réussir dans un marché compétitif.</p>
            <div class="hero-buttons">
                <a href="#contact" class="btn">Demander un devis</a>
                <a href="#services" class="btn btn-outline">Découvrir nos services</a>
            </div>
        </div>
    </section>

    <!-- Services -->
    <section id="services" class="services">
        <div class="container">
            <div class="section-title">
                <h2>Nos Expertises</h2>
                <p>Des solutions sur mesure adaptées à vos besoins spécifiques.</p>
            </div>
            <div class="grid-3">
                <div class="card">
                    <span class="icon">📊</span>
                    <h3>Stratégie Digitale</h3>
                    <p>Analyse de marché, audit et élaboration de stratégies pour maximiser votre visibilité en ligne.</p>
                </div>
                <div class="card">
                    <span class="icon">💻</span>
                    <h3>Développement Web</h3>
                    <p>Création de sites vitrines, e-commerce et applications web performantes et sécurisées.</p>
                </div>
                <div class="card">
                    <span class="icon">📈</span>
                    <h3>Marketing & SEO</h3>
                    <p>Optimisation de votre référencement naturel et campagnes publicitaires ciblées pour convertir.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- À Propos -->
    <section id="apropos" class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>Qui sommes-nous ?</h2>
                    <p>Fondée en 2020, <strong>VotreEntreprise</strong> accompagne les PME et grandes entreprises dans leur transformation numérique.</p>
                    <p>Notre équipe d'experts passionnés combine créativité et rigueur technique pour livrer des projets qui dépassent vos attentes. Nous croyons en une relation de partenariat durable.</p>
                    <a href="#contact" class="btn btn-outline" style="margin-top: 10px;">Rencontrer l'équipe</a>
                </div>
                <div class="about-img">
                    <!-- Placeholder pour une image d'équipe ou de bureau -->
                    <p>[Image de l'équipe ou du bureau]</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="contact">
        <div class="container">
            <div class="section-title">
                <h2>Discutons de votre projet</h2>
                <p>Remplissez le formulaire ci-dessous et nous vous répondrons sous 24h.</p>
            </div>
            <form>
                <div class="form-group">
                    <label for="nom">Nom complet</label>
                    <input type="text" id="nom" placeholder="Jean Dupont" required>
                </div>
                <div class="form-group">
                    <label for="email">Email professionnel</label>
                    <input type="email" id="email" placeholder="jean@entreprise.com" required>
                </div>
                <div class="form-group">
                    <label for="message">Votre message</label>
                    <textarea id="message" rows="5" placeholder="Décrivez brièvement votre projet..." required></textarea>
                </div>
                <button type="submit" class="btn" style="width: 100%;">Envoyer le message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-links">
                <a href="#">Mentions légales</a>
                <a href="#">Politique de confidentialité</a>
                <a href="#">CGV</a>
                <a href="#">LinkedIn</a>
                <a href="#">Twitter</a>
            </div>
            <p>&copy; 2026 VotreEntreprise. Tous droits réservés.</p>
        </div>
    </footer>

</body>
</html>
