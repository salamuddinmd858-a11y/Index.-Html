<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Md Salamuddin | Salam Developer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            backdrop-filter: blur(10px);
        }

        header {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            text-align: center;
            padding: 60px 30px;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .title {
            font-size: 1.3rem;
            opacity: 0.9;
            margin-bottom: 15px;
        }

        .tagline {
            font-size: 1.1rem;
            font-style: italic;
            opacity: 0.8;
        }

        .github-btn {
            display: inline-block;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            margin-top: 20px;
            transition: all 0.3s ease;
            border: 2px solid rgba(255, 255, 255, 0.3);
        }

        .github-btn:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        section {
            padding: 60px 40px;
            text-align: center;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 30px;
            color: #4facfe;
            position: relative;
        }

        h2::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: linear-gradient(135deg, #4facfe, #00f2fe);
            margin: 15px auto;
            border-radius: 2px;
        }

        .about-text {
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
            color: #555;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 30px;
            margin-top: 40px;
        }

        .project-card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .project-card:hover {
            transform: translateY(-5px);
        }

        .project-title {
            font-size: 1.4rem;
            color: #4facfe;
            margin-bottom: 15px;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .skill {
            background: linear-gradient(135deg, #4facfe, #00f2fe);
            color: white;
            padding: 20px;
            border-radius: 12px;
            font-weight: 600;
            font-size: 1.1rem;
            transition: transform 0.3s ease;
        }

        .skill:hover {
            transform: scale(1.05);
        }

        .contact-link {
            display: inline-block;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            margin-top: 20px;
            transition: all 0.3s ease;
        }

        .contact-link:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 25px;
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            body {
                padding: 10px;
            }

            h1 {
                font-size: 2rem;
            }

            .title {
                font-size: 1.1rem;
            }

            section {
                padding: 40px 25px;
            }

            h2 {
                font-size: 1.6rem;
            }

            .about-text {
                font-size: 1rem;
            }
        }

        @media (max-width: 480px) {
            h1 {
                font-size: 1.8rem;
            }

            section {
                padding: 30px 20px;
            }

            .projects-grid {
                gap: 20px;
            }

            .project-card {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Md Salamuddin</h1>
            <div class="title">Salam Developer</div>
            <div class="tagline">Beginner to Pro Web Developer</div>
            <a href="https://github.com/salamuddinmd858-a11y" class="github-btn" target="_blank">
                Visit My GitHub
            </a>
        </header>

        <section id="about">
            <h2>About Me</h2>
            <p class="about-text">
                Hi, I am Md Salamuddin. I am a beginner web developer learning HTML and building my first projects on GitHub.
            </p>
        </section>

        <section id="projects">
            <h2>Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <h3 class="project-title">My First Website</h3>
                    <p>This is my first website created using HTML and hosted on GitHub.</p>
                </div>
            </div>
        </section>

        <section id="skills">
            <h2>Skills</h2>
            <div class="skills-grid">
                <div class="skill">HTML</div>
                <div class="skill">Basic CSS</div>
                <div class="skill">GitHub</div>
            </div>
        </section>

        <section id="contact">
            <h2>Contact</h2>
            <p style="margin-bottom: 20px; color: #555; font-size: 1.1rem;">
                Let's connect on GitHub!
            </p>
            <a href="https://github.com/salamuddinmd858-a11y" class="contact-link" target="_blank">
                GitHub: salamuddinmd858-a11y
            </a>
        </section>

        <footer>
            © 2026 Md Salamuddin | Salam Developer
        </footer>
    </div>
</body>
</html>