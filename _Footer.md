<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Finanças Seguras | Consórcio e Empréstimo com Garantia</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset e estilos gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            color: #333;
            line-height: 1.6;
            background-color: #f8f9fa;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        section {
            padding: 80px 0;
        }
        
        h1, h2, h3, h4 {
            margin-bottom: 20px;
            color: #1a365d;
        }
        
        h1 {
            font-size: 2.8rem;
            line-height: 1.2;
        }
        
        h2 {
            font-size: 2.2rem;
            text-align: center;
            position: relative;
            padding-bottom: 20px;
        }
        
        h2:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background-color: #2d7d46;
        }
        
        p {
            margin-bottom: 15px;
            font-size: 1.1rem;
        }
        
        .btn {
            display: inline-block;
            padding: 14px 32px;
            background-color: #2d7d46;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }
        
        .btn:hover {
            background-color: #1e5f32;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        /* Header */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: #1a365d;
        }
        
        .logo span {
            color: #2d7d46;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 30px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: #333;
            font-weight: 600;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: #2d7d46;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #1a365d;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1554224155-6726b3ff858f?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 150px 0 100px;
            text-align: center;
        }
        
        .hero h1 {
            color: white;
            margin-bottom: 25px;
        }
        
        .hero p {
            font-size: 1.3rem;
            max-width: 700px;
            margin: 0 auto 30px;
        }
        
        /* Serviços */
        .services {
            background-color: white;
        }
        
        .services-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            margin-top: 60px;
        }
        
        .service-card {
            background-color: #f8f9fa;
            border-radius: 10px;
            padding: 40px 30px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        
        .service-card:hover {
            transform: translateY(-10px);
        }
        
        .service-card i {
            font-size: 3rem;
            color: #2d7d46;
            margin-bottom: 25px;
        }
        
        .service-card h3 {
            font-size: 1.8rem;
        }
        
        /* Vantagens */
        .advantages {
            background-color: #f1f8e9;
        }
        
        .advantages-list {
            max-width: 800px;
            margin: 60px auto 0;
        }
        
        .advantage-item {
            display: flex;
            align-items: center;
            margin-bottom: 30px;
            background-color: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.05);
        }
        
        .advantage-item i {
            font-size: 2rem;
            color: #2d7d46;
            margin-right: 25px;
            min-width: 60px;
        }
        
        /* Formulário */
        .contact {
            background-color: white;
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 60px;
            margin-top: 60px;
        }
        
        .contact-info h3 {
            margin-bottom: 30px;
        }
        
        .contact-info p {
            margin-bottom: 25px;
            display: flex;
            align-items: center;
        }
        
        .contact-info i {
            margin-right: 15px;
            color: #2d7d46;
            font-size: 1.2rem;
        }
        
        .form-group {
            margin-bottom: 25px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }
        
        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        .form-group textarea {
            min-height: 150px;
            resize: vertical;
        }
        
        /* Footer */
        footer {
            background-color: #1a365d;
            color: white;
            padding: 60px 0 30px;
        }
        
        .footer-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            color: white;
            font-size: 1.4rem;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-column h3:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background-color: #2d7d46;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 12px;
        }
        
        .footer-links a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: #2d7d46;
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: #aaa;
        }
        
        /* Responsividade */
        @media (max-width: 992px) {
            h1 {
                font-size: 2.3rem;
            }
            
            h2 {
                font-size: 1.9rem;
            }
            
            section {
                padding: 60px 0;
            }
        }
        
        @media (max-width: 768px) {
            .header-container {
                padding: 15px 0;
            }
            
            nav {
                position: fixed;
                top: 70px;
                left: 0;
                width: 100%;
                background-color: white;
                box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
                padding: 20px;
                transform: translateY(-150%);
                transition: transform 0.3s ease;
            }
            
            nav.active {
                transform: translateY(0);
            }
            
            nav ul {
                flex-direction: column;
            }
            
            nav ul li {
                margin: 0 0 15px 0;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .hero {
                padding: 130px 0 80px;
            }
            
            .advantage-item {
                flex-direction: column;
                text-align: center;
            }
            
            .advantage-item i {
                margin-right: 0;
                margin-bottom: 15px;
            }
        }
        
        @media (max-width: 576px) {
            h1 {
                font-size: 2rem;
            }
            
            h2 {
                font-size: 1.7rem;
            }
            
            .btn {
                padding: 12px 25px;
            }
            
            .service-card {
                padding: 30px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">Finanças<span>Seguras</span></div>
            
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            
            <nav id="mainNav">
                <ul>
                    <li><a href="#inicio">Início</a></li>
                    <li><a href="#servicos">Serviços</a></li>
                    <li><a href="#vantagens">Vantagens</a></li>
                    <li><a href="#contato">Contato</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="inicio">
        <div class="container">
            <h1>Realize seus sonhos com Consórcio e Empréstimo com Garantia</h1>
            <p>Oferecemos as melhores soluções financeiras para você conquistar a casa própria, o carro dos sonhos ou realizar qualquer projeto com segurança e tranquilidade.</p>
            <a href="#contato" class="btn">Solicitar Proposta</a>
        </div>
    </section>

    <!-- Serviços -->
    <section class="services" id="servicos">
        <div class="container">
            <h2>Nossos Serviços</h2>
            <div class="services-container">
                <div class="service-card">
                    <i class="fas fa-home"></i>
                    <h3>Consórcio</h3>
                    <p>Adquira seu imóvel, veículo ou bem de forma planejada e sem juros abusivos. Com parcelas que cabem no seu bolso e a possibilidade de contemplação em sorteios ou lances.</p>
                </div>
                
                <div class="service-card">
                    <i class="fas fa-hand-holding-usd"></i>
                    <h3>Empréstimo com Garantia</h3>
                    <p>Obtenha crédito utilizando seu imóvel ou veículo como garantia. Taxas competitivas, prazos estendidos e liberação rápida do valor que você precisa.</p>
                </div>
                
                <div class="service-card">
                    <i class="fas fa-chart-line"></i>
                    <h3>Assessoria Financeira</h3>
                    <p>Nossos especialistas analisam seu perfil para indicar a melhor solução financeira, ajudando você a tomar a decisão mais acertada para suas necessidades.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Vantagens -->
    <section class="advantages" id="vantagens">
        <div class="container">
            <h2>Vantagens</h2>
            <div class="advantages-list">
                <div class="advantage-item">
                    <i class="fas fa-shield-alt"></i>
                    <div>
                        <h3>Segurança e Confiança</h3>
                        <p>Trabalhamos com instituições financeiras regulamentadas pelo Banco Central, garantindo transparência e segurança em todas as operações.</p>
                    </div>
                </div>
                
                <div class="advantage-item">
                    <i class="fas fa-clock"></i>
                    <div>
                        <h3>Processo Ágil</h3>
                        <p>Análise rápida e desburocratizada para liberação do crédito. Em alguns casos, o dinheiro pode estar disponível em até 48 horas.</p>
                    </div>
                </div>
                
                <div class="advantage-item">
                    <i class="fas fa-percentage"></i>
                    <div>
                        <h3>Taxas Competitivas</h3>
                        <p>Negociamos as melhores condições do mercado para você, com taxas de juros reduzidas e prazos que se adequam à sua realidade financeira.</p>
                    </div>
                </div>
                
                <div class="advantage-item">
                    <i class="fas fa-user-check"></i>
                    <div>
                        <h3>Atendimento Personalizado</h3>
                        <p>Cada cliente é único. Por isso, oferecemos um atendimento dedicado e personalizado para entender suas necessidades e encontrar a melhor solução.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contato -->
    <section class="contact" id="contato">
        <div class="container">
            <h2>Entre em Contato</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Solicite uma proposta sem compromisso</h3>
                    <p><i class="fas fa-phone-alt"></i> (65)98150-0917</p>
                    <p><i class="fas fa-envelope"></i> sateles.representacoes.com.br</p>
                    <p><i class="fas fa-map-marker-alt"></i> Cuiabá, 326 - Mato grosso, MT</p>
                    <p><i class="fas fa-clock"></i> Segunda a Sexta: 9h às 18h | Sábado: 9h às 13h</p>
                </div>
                
                <div class="contact-form">
                    <form id="proposalForm">
                        <div class="form-group">
                            <label for="name">Nome completo*</label>
                            <input type="text" id="name" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">E-mail*</label>
                            <input type="email" id="email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="phone">Telefone*</label>
                            <input type="tel" id="phone" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="service">Serviço de interesse*</label>
                            <select id="service" required>
                                <option value="">Selecione...</option>
                                <option value="consorcio">Consórcio</option>
                                <option value="emprestimo">Empréstimo com Garantia</option>
                                <option value="ambos">Ambos</option>
                                <option value="outro">Outro</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="message">Mensagem</label>
                            <textarea id="message" placeholder="Conte-nos sobre sua necessidade..."></textarea>
                        </div>
                        
                        <button type="submit" class="btn">Enviar Solicitação</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-container">
                <div class="footer-column">
                    <h3>Finanças Seguras</h3>
                    <p>Há mais de 15 anos ajudando pessoas a realizarem seus sonhos através de soluções financeiras seguras e transparentes.</p>
                </div>
                
                <div class="footer-column">
                    <h3>Links Rápidos</h3>
                    <ul class="footer-links">
                        <li><a href="#inicio">Início</a></li>
                        <li><a href="#servicos">Serviços</a></li>
                        <li><a href="#vantagens">Vantagens</a></li>
                        <li><a href="#contato">Contato</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Serviços</h3>
                    <ul class="footer-links">
                        <li><a href="#servicos">Consórcio</a></li>
                        <li><a href="#servicos">Empréstimo com Garantia</a></li>
                        <li><a href="#servicos">Assessoria Financeira</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Redes Sociais</h3>
                    <ul class="footer-links">
                        <li><a href="#"><i class="fab fa-facebook"></i> Facebook</a></li>
                        <li><a href="#"><i class="fab fa-instagram"></i> Instagram</a></li>
                        <li><a href="#"><i class="fab fa-linkedin"></i> LinkedIn</a></li>
                        <li><a href="#"><i class="fab fa-whatsapp"></i> WhatsApp</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 Finanças Seguras. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Menu mobile
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mainNav = document.getElementById('mainNav');
        
        mobileMenuBtn.addEventListener('click', () => {
            mainNav.classList.toggle('active');
            mobileMenuBtn.innerHTML = mainNav.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // Fechar menu ao clicar em um link
        document.querySelectorAll('nav a').forEach(link => {
            link.addEventListener('click', () => {
                mainNav.classList.remove('active');
                mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
            });
        });
        
        // Form submission
        const proposalForm = document.getElementById('proposalForm');
        
        proposalForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Coletar dados do formulário
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const service = document.getElementById('service').value;
            
            // Simular envio
            alert(`Obrigado, ${name}! Sua solicitação de ${service} foi recebida. Entraremos em contato em breve no e-mail ${email}.`);
            
            // Limpar formulário
            proposalForm.reset();
        });
        
        // Smooth scroll para links internos
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>