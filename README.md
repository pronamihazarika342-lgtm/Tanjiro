<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tanjiro Kamado - Demon Slayer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 50%, #16213e 100%);
            color: #e0e0e0;
            line-height: 1.6;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            text-align: center;
            padding: 60px 20px;
            background: rgba(0,0,0,0.4);
            border-bottom: 3px solid #ff6b6b;
            margin-bottom: 40px;
        }
        
        h1 {
            font-size: 3.5em;
            color: #ff6b6b;
            text-shadow: 0 0 20px rgba(255,107,107,0.5);
            margin-bottom: 10px;
            font-weight: 700;
        }
        
        .subtitle {
            font-size: 1.4em;
            color: #4ecdc4;
            font-weight: 300;
        }
        
        .character-hero {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 40px;
            margin-bottom: 50px;
            align-items: center;
        }
        
        .character-image {
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            border-radius: 20px;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4em;
            color: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }
        
        .character-info h2 {
            color: #ff6b6b;
            font-size: 2.2em;
            margin-bottom: 20px;
            border-bottom: 2px solid #ff6b6b;
            padding-bottom: 10px;
        }
        
        .info-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }
        
        .info-item {
            background: rgba(255,255,255,0.05);
            padding: 15px;
            border-radius: 10px;
            border-left: 4px solid #4ecdc4;
        }
        
        .info-item strong {
            color: #4ecdc4;
            display: block;
            margin-bottom: 5px;
        }
        
        section {
            margin-bottom: 50px;
        }
        
        .section-title {
            font-size: 2.2em;
            color: #ff6b6b;
            text-align: center;
            margin-bottom: 30px;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            display: block;
            width: 100px;
            height: 3px;
            background: linear-gradient(90deg, #ff6b6b, #4ecdc4);
            margin: 15px auto;
            border-radius: 2px;
        }
        
        .breathing-techniques {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .technique-card {
            background: rgba(255,255,255,0.08);
            border-radius: 15px;
            padding: 25px;
            transition: all 0.3s ease;
            border: 1px solid rgba(255,255,255,0.1);
        }
        
        .technique-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            border-color: #ff6b6b;
        }
        
        .technique-card h3 {
            color: #4ecdc4;
            font-size: 1.4em;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .technique-card ul {
            list-style: none;
        }
        
        .technique-card li {
            padding: 8px 0;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            position: relative;
            padding-left: 20px;
        }
        
        .technique-card li:before {
            content: '▹';
            color: #ff6b6b;
            position: absolute;
            left: 0;
        }
        
        .quotes-section {
            background: rgba(0,0,0,0.3);
            padding: 40px;
            border-radius: 20px;
            margin-bottom: 50px;
        }
        
        .quote-card {
            background: rgba(255,255,255,0.05);
            border-left: 4px solid #ff6b6b;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 0 10px 10px 0;
            font-style: italic;
            position: relative;
        }
        
        .quote-card:before {
            content: '"';
            font-size: 4em;
            color: rgba(255,107,107,0.2);
            position: absolute;
            top: -10px;
            left: 10px;
            font-family: Georgia, serif;
        }
        
        .quote-text {
            font-size: 1.1em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
        }
        
        .quote-source {
            color: #4ecdc4;
            font-size: 0.9em;
            text-align: right;
        }
        
        .abilities-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        
        .ability-card {
            background: linear-gradient(135deg, rgba(255,107,107,0.1), rgba(78,205,196,0.1));
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s ease;
        }
        
        .ability-card:hover {
            background: linear-gradient(135deg, rgba(255,107,107,0.2), rgba(78,205,196,0.2));
        }
        
        .ability-card h3 {
            color: #ff6b6b;
            margin-bottom: 10px;
        }
        
        footer {
            text-align: center;
            padding: 40px;
            background: rgba(0,0,0,0.4);
            border-top: 3px solid #4ecdc4;
            margin-top: 50px;
        }
        
        footer p {
            margin-bottom: 10px;
        }
        
        .footer-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }
        
        .footer-links a {
            color: #4ecdc4;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: #ff6b6b;
        }
        
        @media (max-width: 768px) {
            .character-hero {
                grid-template-columns: 1fr;
            }
            
            .character-image {
                height: 300px;
            }
            
            h1 {
                font-size: 2.5em;
            }
            
            .info-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Tanjiro Kamado</h1>
            <p class="subtitle">Demon Slayer: Kimetsu no Yaiba</p>
        </header>

        <section class="character-hero">
            <div class="character-image">🔥</div>
            <div class="character-info">
                <h2>Character Profile</h2>
                <div class="info-grid">
                    <div class="info-item">
                        <strong>Full Name</strong>
                        Kamado Tanjiro (竈門炭治郎)
                    </div>
                    <div class="info-item">
                        <strong>Age</strong>
                        13-16 (throughout series)
                    </div>
                    <div class="info-item">
                        <strong>Birthday</strong>
                        July 14th
                    </div>
                    <div class="info-item">
                        <strong>Height</strong>
                        165 cm (5'5")
                    </div>
                    <div class="info-item">
                        <strong>Affiliation</strong>
                        Demon Slayer Corps
                    </div>
                    <div class="info-item">
                        <strong>Weapon</strong>
                        Nichirin Sword (Black blade)
                    </div>
                </div>
            </div>
        </section>

        <section>
            <h2 class="section-title">Breathing Techniques</h2>
            <div class="breathing-techniques">
                <div class="technique-card">
                    <h3>💧 Water Breathing</h3>
                    <ul>
                        <li>Ichi no Kata: Suiheigi (Water Surface Slash)</li>
                        <li>Ni no Kata: Mizuguruma (Water Wheel)</li>
                        <li>San no Kata: Ryūryū no Mai (Flowing Dance)</li>
                        <li>Ju no Kata: Seisei Ruten (Constant Flux)</li>
                        <li>Juichi no Kata: Nagi (Dead Calm)</li>
                    </ul>
                </div>
                
                <div class="technique-card">
                    <h3>☀️ Sun Breathing (Hinokami Kagura)</h3>
                    <ul>
                        <li>Ichi no Kata: Enbu (Round Dance)</li>
                        <li>Ni no Kata: Hiraten (Pure Sky)</li>
                        <li>San no Kata: Retsujitsu Kōkyō (Sunset Red Mirror)</li>
                        <li>Juichi no Kata: Hinokami Kagura: Nichiun no Ryū Kami (Dragon Sun Halo Head Dance)</li>
                        <li>Juusan no Kata: Enbu Rengoku (Blazing Sun)</li>
                    </ul>
                </div>
            </div>
        </section>

        <section>
            <h2 class="section-title">Character Abilities</h2>
            <div class="abilities-grid">
                <div class="ability-card">
                    <h3>Enhanced Sense of Smell</h3>
                    <p>Tanjiro possesses an extraordinary sense of smell that allows him to track demons, detect danger, and understand people's true emotions.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Incredible Skull Strength</h3>
                    <p>His exceptionally hard head has been used as a weapon and has saved him from fatal attacks multiple times.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Total Concentration Breathing</h3>
                    <p>Mastered the advanced breathing technique that enhances physical capabilities to superhuman levels.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Selfless State</h3>
                    <p>Achieved the state of no fighting spirit, making him undetectable to demons.</p>
                </div>
            </div>
        </section>

        <section class="quotes-section">
            <h2 class="section-title">Memorable Quotes</h2>
            
            <div class="quote-card">
                <p class="quote-text">No matter how many people you may lose, you have no choice but to go on living. No matter how devastating the blows, you must keep on fighting.</p>
                <p class="quote-source">— Episode 7</p>
            </div>
            
            <div class="quote-card">
                <p class="quote-text">I will save you, Nezuko! I absolutely will! I'll save you, no matter what!</p>
                <p class="quote-source">— Episode 1</p>
            </div>
            
            <div class="quote-card">
                <p class="quote-text">Demons are not ugly monsters. They are empty beings, pitiful creatures.</p>
                <p class="quote-source">— Episode 21</p>
            </div>
            
            <div class="quote-card">
                <p class="quote-text">Muzan Kibutsuji! No matter where you go, I will find you! I will never forgive you!</p>
                <p class="quote-source">— Episode 7</p>
            </div>
            
            <div class="quote-card">
                <p class="quote-text">The human heart is the source of our power. The heart can become infinitely strong!</p>
                <p class="quote-source">— Episode 19</p>
            </div>
        </section>

        <section>
            <h2 class="section-title">Personality Traits</h2>
            <div class="abilities-grid">
                <div class="ability-card">
                    <h3>Compassionate</h3>
                    <p>Shows empathy even towards demons, understanding their tragic nature while still fulfilling his duty.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Determined</h3>
                    <p>Never gives up despite overwhelming odds, always pushing beyond his limits to protect others.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Protective</h3>
                    <p>Fiercely protective of his sister Nezuko and his friends, willing to sacrifice himself for their safety.</p>
                </div>
                
                <div class="ability-card">
                    <h3>Optimistic</h3>
                    <p>Maintains hope and positivity even in the darkest situations, inspiring those around him.</p>
                </div>
            </div>
        </section>

        <footer>
            <p>Fan-made website dedicated to Tanjiro Kamado from Demon Slayer: Kimetsu no Yaiba</p>
            <p>© 2024 Fan Creation | All rights belong to Koyoharu Gotouge</p>
            <div class="footer-links">
                <a href="https://kimetsu-no-yaiba.fandom.com/wiki/Tanjiro_Kamado" target="_blank">Official Wiki</a>
                <a href="https://www.bilibili.com/read/cv3753046/" target="_blank">Breathing Techniques Guide</a>
            </div>
        </footer>
    </div>
</body>
</html>
