!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mentorias para Desenvolvimento Pessoal</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <div class="container">
            <h1>Mentorias para Desenvolvimento Pessoal</h1>
            <nav>
                <ul>
                    <li><a href="#about">Sobre</a></li>
                    <li><a href="#mentors">Nossos Mentores</a></li>
                    <li><a href="#pricing">Preços</a></li>
                    <li><a href="#subscribe">Assine Agora</a></li>
                    <li><a href="#contact">Contato</a></li>
                </ul>
            </nav>
        </div>
    </header>
    
    <section id="about">
        <div class="container">
            <h2>Sobre</h2>
            <p>Descubra o poder da transformação pessoal através de nossas mentorias especializadas. Seja qual for o seu objetivo, estamos aqui para ajudá-lo a alcançá-lo.</p>
        </div>
    </section>

    <section id="mentors">
        <div class="container">
            <h2>Nossos Mentores</h2>
            <!-- Mentor 1: Helena Ferreira Gonçalves -->
            <div class="mentor">
                <img src="helena.jpg" alt="Helena Ferreira Gonçalves">
                <h3>Helena Ferreira Gonçalves</h3>
                <p>"Desenvolvimento pessoal é uma jornada de autodescoberta e crescimento constante. Estou aqui para guiá-lo em cada passo do caminho."</p>
                <p>Atuação: 3 anos na área de desenvolvimento pessoal.</p>
            </div>
            <!-- Mentor 2: Antônio Carlos dos Santos -->
            <div class="mentor">
                <img src="antonio.jpg" alt="Antônio Carlos dos Santos">
                <h3>Antônio Carlos dos Santos</h3>
                <p>"O equilíbrio financeiro é essencial para o bem-estar pessoal. Vamos trabalhar juntos para alcançar sua liberdade financeira e prosperidade."</p>
                <p>Atuação: 5 anos na área de desenvolvimento pessoal financeiro.</p>
            </div>
        </div>
    </section>

    <section id="pricing">
        <div class="container">
            <h2>Preços</h2>
            <p>Nossas mentorias estão disponíveis em diferentes planos para atender às suas necessidades:</p>
            <ul>
                <li>Plano Básico: R$ 99,00/mês</li>
                <li>Plano Intermediário: R$ 149,00/mês</li>
                <li>Plano Premium: R$ 199,00/mês</li>
            </ul>
            <p>Escolha o plano que melhor se adapta a você e comece sua jornada de desenvolvimento pessoal hoje mesmo!</p>
        </div>
    </section>

    <section id="subscribe">
        <div class="container">
            <h2>Assine Agora</h2>
            <p>"Invista em si mesmo hoje e colha os frutos amanhã. Assine agora e inicie sua jornada de transformação pessoal!"</p>
            <p>Para assinar, entre em contato conosco pelo formulário abaixo ou envie um e-mail para assinaturas@mentorias.com.</p>
        </div>
    </section>

    <section id="contact">
        <div class="container">
            <h2>Contato</h2>
            <p>Para mais informações ou dúvidas sobre nossas mentorias, entre em contato conosco através do formulário abaixo ou envie um e-mail para contato@mentorias.com.</p>
            <form action="process_form.php" method="POST">
                <input type="text" name="name" placeholder="Nome" required>
                <input type="email" name="email" placeholder="Email" required>
                <textarea name="message" placeholder="Mensagem" required></textarea>
                <button type="submit">Enviar</button>
            </form>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2024 Mentorias para Desenvolvimento Pessoal. Todos os direitos reservados.</p>
        </div>
    </footer>

    <!-- JavaScript -->
    <script src="script.js"></script>
</body>
</html>