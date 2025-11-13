<template>
  <div id="app">
    <!-- Header -->
    <header>
      <div class="container">
        <div class="header-content">
          <div class="logo">
        <div class="logo-bg"></div>
        <span> Blum Personal</span>
      </div>
            <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
          <nav>
            <ul>
              <li><a href="#methodology" @click="scrollToSection('methodology')">Metodologia</a></li>
              <li><a href="#differentials" @click="scrollToSection('differentials')">Diferenciais</a></li>
              <li><a href="#results" @click="scrollToSection('results')">Resultados</a></li>
              <li><a href="#faq" @click="scrollToSection('faq')">Perguntas</a></li>
             
            </ul>
          </nav>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
  <div class="container">
    <h1>Treinos pensados para você. Resultados que transformam sua rotina e seu corpo.</h1>
    <p>No nosso estúdio, cada treino é planejado de forma personalizada para respeitar seus limites, aliviar suas dores e conquistar resultados reais.</p>
    <a href="https://api.whatsapp.com/send/?phone=5542984267222&text=Ola+Bruna%2C+preenchi+o+formul%C3%A1rio+e+gostaria+de+agendar+minha+aula+experimental.+&type=phone_number&app_absent=0" 
       target="_blank" 
       class="btn">
      Agende sua aula experimental
    </a>
  </div>
</section>

    <!-- Intro Section -->
    <section class="section section-light">
      <div class="container">
        <div class="intro-content">
          <p class="intro-text">Com segurança, acompanhamento de perto e um ambiente exclusivo, feito para quem busca bem-estar de verdade.</p>
          
          <h2 class="section-title">Por que muitas pessoas não atingem resultados nas academias convencionais?</h2>
          
          <div class="problems-container">
            <div class="problem-card">
              <h3>Falta de acompanhamento individualizado</h3>
              <p>Treinar sozinha, sem ajustes corretos, pode gerar estagnação ou até lesões.</p>
            </div>
            <div class="problem-card">
              <h3>Ambiente lotado e impessoal</h3>
              <p>A falta de atenção e suporte desmotiva e faz você desistir antes de ver mudanças.</p>
            </div>
            <div class="problem-card">
              <h3>Exercícios genéricos</h3>
              <p>Programas prontos não consideram dores, limitações e objetivos específicos.</p>
            </div>
            <div class="problem-card">
              <h3>Inconsistência</h3>
              <p>Sem acompanhamento próximo, é fácil perder o ritmo e parar de treinar.</p>
            </div>
          </div>
          
          <div class="different-approach">
            <p>Aqui, fazemos diferente.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Methodology Section -->
    <section class="section section-gray" id="methodology">
      <div class="container">
        <h2 class="section-title">Nossa metodologia</h2>
        <div class="methodology-content">
          <div class="methodology-text">
            <p>Com base em avaliações físicas trimestrais, montamos um plano de treino totalmente personalizado.</p>
            <p>Cada sessão é pensada para corrigir desequilíbrios musculares, fortalecer o corpo, melhorar a postura e eliminar dores, especialmente nas regiões mais comuns entre mulheres: joelhos, lombar e ombros.</p>
            <p>Utilizamos o melhor da musculação, treinamento funcional e mobilização fascial, combinando força, mobilidade e controle corporal para gerar evolução constante — dentro e fora do treino.</p>
          </div>
          <div class="methodology-image">
            <img src='@/assets/imgs/img2.png' alt="Metodologia de treino personalizado">
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="section section-light" id="differentials">
      <div class="container">
        <h2 class="section-title">Nossos diferenciais</h2>
        <div class="features-grid">
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-users"></i>
            </div>
            <h3>Atendimento personalizado</h3>
            <p>No máximo 3 pessoas por horário</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-user-check"></i>
            </div>
            <h3>Acompanhamento individualizado</h3>
            <p>Do início ao fim do treino</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-chart-line"></i>
            </div>
            <h3>Avaliações físicas trimestrais</h3>
            <p>Para medir sua evolução real</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-home"></i>
            </div>
            <h3>Ambiente exclusivo</h3>
            <p>Confortável e com banheiro privativo</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-heartbeat"></i>
            </div>
            <h3>Treinos voltados à saúde</h3>
            <p>Estética e qualidade de vida</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">
              <i class="fas fa-flask"></i>
            </div>
            <h3>Metodologia baseada em ciência</h3>
            <p>Atenção e resultados</p>
          </div>
        </div>
      </div>
    </section>

    <!-- How It Works Section -->
    <section class="section section-gray">
      <div class="container">
        <h2 class="section-title">Como funcionam nossos treinos</h2>
        <div class="steps-container">
          <div class="step">
            <div class="step-number">1</div>
            <h3>Agendamento personalizado</h3>
            <p>Você escolhe o melhor horário para seus treinos.</p>
          </div>
          <div class="step">
            <div class="step-number">2</div>
            <h3>Avaliação inicial completa</h3>
            <p>Entendemos suas dores, histórico e objetivos.</p>
          </div>
          <div class="step">
            <div class="step-number">3</div>
            <h3>Planejamento do treino</h3>
            <p>Criamos uma rotina feita sob medida para você.</p>
          </div>
          <div class="step">
            <div class="step-number">4</div>
            <h3>Acompanhamento constante</h3>
            <p>Ajustamos cargas e exercícios a cada sessão.</p>
          </div>
          <div class="step">
            <div class="step-number">5</div>
            <h3>Evolução mensurável</h3>
            <p>A cada 3 meses, você vê na prática o quanto evoluiu!</p>
          </div>
        </div>
      </div>
    </section>

<!-- Results Section - Com Carrossel -->
<section class="section section-light" id="results">
  <div class="container">
    <h2 class="section-title">Confira resultados reais</h2>
    <p class="intro-text" style="text-align: center; margin-bottom: 40px;">Transformações reais dos nossos alunos</p>
    
    <div class="results-carousel">
      <div class="carousel-container" :style="{ transform: `translateX(-${currentSlide * 100}%)` }">
        
        <!-- Slide 1 - Redução de Dores COM VÍDEOS -->
<div class="carousel-slide">
  <div class="result-card">
    <div class="result-header">
      <i class="fas fa-running result-icon"></i>
      <h3 class="result-title">Redução significativa de dores</h3>
      <p class="result-subtitle">Lombares e nos joelhos</p>
    </div>
    
    <div class="comparison-grid">
      <div class="comparison-column before">
        <div class="comparison-header">ANTES</div>
        <div class="comparison-visual">
          <video class="comparison-media" controls muted playsinline>
            <source src="@/assets/videos/dores-antes.mp4" type="video/mp4">
            Seu navegador não suporta o elemento de vídeo.
          </video>
          <div class="media-overlay">Dores Constantes</div>
        </div>
        <ul class="comparison-list">
          <li>Dificuldade para atividades diárias</li>
          <li>Limitação nos movimentos</li>
          <li>Uso frequente de analgésicos</li>
          <li>Postura comprometida</li>
          <li>Noite de sono prejudicada</li>
        </ul>
      </div>
      
      <div class="comparison-column after">
        <div class="comparison-header">DEPOIS</div>
        <div class="comparison-visual">
          <video class="comparison-media" controls muted playsinline>
            <source src="@/assets/videos/dores-depois.mp4" type="video/mp4">
            Seu navegador não suporta o elemento de vídeo.
          </video>
          <div class="media-overlay">Liberdade de Movimento</div>
        </div>
        <ul class="comparison-list">
          <li>Atividades sem desconforto</li>
          <li>Amplitude completa de movimento</li>
          <li>Independência de medicamentos</li>
          <li>Postura corrigida</li>
          <li>Sono restaurador</li>
        </ul>
      </div>
    </div>
  </div>
</div>
      <!-- Slide 2 - Melhora na Postura -->
<div class="carousel-slide">
  <div class="result-card">
    <div class="result-header">
      <i class="fas fa-user-check result-icon"></i>
      <h3 class="result-title">Melhora na postura</h3>
      <p class="result-subtitle">E disposição diária</p>
    </div>
    
    <div class="comparison-grid">
      <div class="comparison-column before">
        <div class="comparison-header">ANTES</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/postura-antes.png" alt="Postura comprometida" class="comparison-media">
          <div class="media-overlay">Postura Comprometida</div>
        </div>
        <ul class="comparison-list">
          <li>Ombros curvados para frente</li>
          <li>Dores nas costas constantes</li>
          <li>Cabeça projetada à frente</li>
          <li>Respiração limitada</li>
          <li>Autoestima baixa</li>
        </ul>
      </div>
      
      <div class="comparison-column after">
        <div class="comparison-header">DEPOIS</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/postura-depois.png" alt="Postura alinhada" class="comparison-media">
          <div class="media-overlay">Postura Alinhada</div>
        </div>
        <ul class="comparison-list">
          <li>Coluna ereta naturalmente</li>
          <li>Ombros alinhados</li>
          <li>Confiança na aparência</li>
          <li>Respiração ampla</li>
          <li>Autoestima elevada</li>
        </ul>
      </div>
    </div>
  </div>
</div>

        <!-- Slide 3 - Definição Corporal -->
<div class="carousel-slide">
  <div class="result-card">
    <div class="result-header">
      <i class="fas fa-chart-bar result-icon"></i>
      <h3 class="result-title">Definição corporal visível</h3>
      <p class="result-subtitle">Em poucas semanas</p>
    </div>
    
    <div class="comparison-grid">
      <div class="comparison-column before">
        <div class="comparison-header">ANTES</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/definicao-antes.png" alt="Pouca definição muscular" class="comparison-media">
          <div class="media-overlay">Pouca Definição</div>
        </div>
        <ul class="comparison-list">
          <li>Músculos pouco desenvolvidos</li>
          <li>Falta de tonificação</li>
          <li>Baixa autoestima corporal</li>
          <li>Roupas não ajustadas</li>
          <li>Falta de confiança</li>
        </ul>
      </div>
      
      <div class="comparison-column after">
        <div class="comparison-header">DEPOIS</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/definicao-depois.png" alt="Corpo definido" class="comparison-media">
          <div class="media-overlay">Corpo Definido</div>
        </div>
        <ul class="comparison-list">
          <li>Músculos tonificados</li>
          <li>Contornos corporais visíveis</li>
          <li>Autoestima elevada</li>
          <li>Roupas com caimento perfeito</li>
          <li>Confiança renovada</li>
        </ul>
      </div>
    </div>
  </div>
</div>
        <!-- Slide 4 - Mais Energia -->
<div class="carousel-slide">
  <div class="result-card">
    <div class="result-header">
      <i class="fas fa-smile result-icon"></i>
      <h3 class="result-title">Mais energia e confiança</h3>
      <p class="result-subtitle">Autoestima renovada</p>
    </div>
    
    <div class="comparison-grid">
      <div class="comparison-column before">
        <div class="comparison-header">ANTES</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/energia-antes.png" alt="Baixa energia" class="comparison-media">
          <div class="media-overlay">Baixa Energia</div>
        </div>
        <ul class="comparison-list">
          <li>Cansaço constante</li>
          <li>Falta de motivação</li>
          <li>Insegurança pessoal</li>
          <li>Estresse frequente</li>
          <li>Vida social limitada</li>
        </ul>
      </div>
      
      <div class="comparison-column after">
        <div class="comparison-header">DEPOIS</div>
        <div class="comparison-visual">
          <img src="@/assets/imgs/energia-depois.png" alt="Energia renovada" class="comparison-media">
          <div class="media-overlay">Energia Renovada</div>
        </div>
        <ul class="comparison-list">
          <li>Disposição para atividades</li>
          <li>Confiança elevada</li>
          <li>Bem-estar geral</li>
          <li>Controle do estresse</li>
          <li>Vida social ativa</li>
        </ul>
      </div>
    </div>
  </div>
</div>
      </div>

      <!-- Navigation Buttons -->
      <button class="carousel-nav carousel-prev" @click="prevSlide">
        <i class="fas fa-chevron-left"></i>
      </button>
      <button class="carousel-nav carousel-next" @click="nextSlide">
        <i class="fas fa-chevron-right"></i>
      </button>

      <!-- Espaçamento extra entre botões e dots -->
      <div class="carousel-spacing"></div>
      
      <!-- Dots Indicator -->
      <div class="carousel-dots">
        <button 
          v-for="(slide, index) in 4" 
          :key="index"
          class="carousel-dot"
          :class="{ active: currentSlide === index }"
          @click="goToSlide(index)"
        ></button>
      </div>
    </div>

   
  </div>
</section>
    <!-- FAQ Section -->
    <section class="section section-gray" id="faq">
      <div class="container">
        <h2 class="section-title">Perguntas Frequentes</h2>
        <div class="faq-container">
          <div class="faq-item" v-for="(faq, index) in faqs" :key="index">
            <div class="faq-question" @click="toggleFaq(index)">
              {{ faq.question }}
              <i class="fas" :class="faq.open ? 'fa-chevron-up' : 'fa-chevron-down'"></i>
            </div>
            <div class="faq-answer" :class="{ open: faq.open }">
              <p>{{ faq.answer }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- For You Section -->
    <section class="section section-light">
      <div class="container">
        <h2 class="section-title">Nosso estúdio é para você que:</h2>
        <div class="for-you-container">
          <div class="for-you-item">
            <i class="fas fa-times-circle"></i>
            <h3>Já tentou academias</h3>
            <p>Mas não se adaptou</p>
          </div>
        <div class="for-you-item">
  <i class="fas fa-user-injured"></i>
  <h3>Sente dores</h3>
  <p>No joelho, costas ou ombros</p>
</div>
          <div class="for-you-item">
            <i class="fas fa-shield-alt"></i>
            <h3>Quer treinar com segurança</h3>
            <p>E resultados reais</p>
          </div>
          <div class="for-you-item">
            <i class="fas fa-couch"></i>
            <h3>Busca um ambiente reservado</h3>
            <p>Com atenção total e conforto</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Benefits Section -->
    <section class="section section-dark">
      <div class="container">
        <h2 class="section-title">O que você vai sentir após algumas semanas</h2>
        <div class="benefits-container">
          <div class="benefit-item">
            <i class="fas fa-battery-full"></i>
            <h3>Mais disposição</h3>
            <p>No dia a dia</p>
          </div>
          <div class="benefit-item">
            <i class="fas fa-heartbeat"></i>
            <h3>Dores reduzidas</h3>
            <p>Ou eliminadas</p>
          </div>
          <div class="benefit-item">
            <i class="fas fa-user"></i>
            <h3>Corpo mais firme</h3>
            <p>E alinhado</p>
          </div>
          <div class="benefit-item">
            <i class="fas fa-star"></i>
            <h3>Autoestima renovada</h3>
            <p>E energia renovadas</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
<section class="cta-section">
  <div class="container">
    <h2>Pronto para transformar seu corpo e sua saúde?</h2>
    <p>Agende sua aula experimental e venha conhecer nossa metodologia</p>
    <a href="https://api.whatsapp.com/send/?phone=5542984267222&text=Ola+Bruna%2C+preenchi+o+formul%C3%A1rio+e+gostaria+de+agendar+minha+aula+experimental.+&type=phone_number&app_absent=0" 
       target="_blank" 
       class="btn">
      Quero meu treino personalizado
    </a>
  </div>
</section>
    

    <!-- Footer -->
    <footer>
      <div class="container">
        <div class="footer-content">
          <div class="footer-column">
            <h3>Estúdio Personalizado</h3>
            <p>Treinos pensados para você. Resultados que transformam sua rotina e seu corpo.</p>
            <div class="social-icons">
              <a href="https://www.instagram.com/blumpersonal/"><i class="fab fa-instagram"></i></a>
              <a href="https://api.whatsapp.com/send/?phone=5542984267222&text=Ola+Bruna%2C+preenchi+o+formul%C3%A1rio+e+gostaria+de+agendar+minha+aula+experimental.+&type=phone_number&app_absent=0"><i class="fab fa-whatsapp"></i></a>
            </div>
          </div>
          <div class="footer-column">
            <h3>Contato</h3>
            <p><i class="fas fa-map-marker-alt"></i>R. Cel. Lustosa, 756 - Guarapuava, PR</p>
            <p><i class="fas fa-phone"></i> (42) 98426-7222</p>
          </div>
          <div class="footer-column">
            <h3>Horários</h3>
            <p>Segunda a Sexta: 6h às 22h</p>
            <p>Sábado: 8h às 12h</p>
            <p>Domingo: Fechado</p>
          </div>
        </div>
        <div class="copyright">
          <p>&copy; 2025 Blum Personal Studio. Todos os direitos reservados.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      currentSlide: 0,
    totalSlides: 4,
      form: {
        name: '',
        email: '',
        phone: '',
        goal: ''
      },
      faqs: [
        {
          question: "1. Preciso ter experiência com treino?",
          answer: "Não! Nossos treinos são adaptados para qualquer nível — do iniciante ao avançado.",
          open: false
        },
        {
          question: "2. Como funciona a aula experimental?",
          answer: "Você agenda um horário, conhece o espaço e experimenta um treino completo, com acompanhamento individual.",
          open: false
        },
        {
          question: "3. Quantas pessoas treinam juntas?",
          answer: "No máximo três alunas por profissional, garantindo atenção total do treinador.",
          open: false
        },
        {
          question: "4. Posso treinar mesmo com dor ou lesão?",
          answer: "Sim. Nosso foco é justamente te ajudar a eliminar dores e fortalecer o corpo de forma segura.",
          open: false
        },
        {
          question: "5. Onde fica o estúdio?",
          answer: "📍 Localizado em Guarapuava, PR — com ambiente reservado, tranquilo e exclusivo.",
          open: false
        }
      ]
    }
  },
  methods: {
    nextSlide() {
    this.currentSlide = (this.currentSlide + 1) % this.totalSlides;
  },
  prevSlide() {
    this.currentSlide = (this.currentSlide - 1 + this.totalSlides) % this.totalSlides;
  },
  goToSlide(index) {
    this.currentSlide = index;
  },
    scrollToSection(sectionId) {
      const element = document.getElementById(sectionId);
      if (element) {
        element.scrollIntoView({ 
          behavior: 'smooth' 
        });
      }
    },
    submitForm() {
      // Aqui você implementaria a lógica de envio do formulário
      alert('Formulário enviado com sucesso! Em breve entraremos em contato para agendar sua aula experimental.');
      
      // Reset do formulário
      this.form = {
        name: '',
        email: '',
        phone: '',
        goal: ''
      };
    },
    toggleFaq(index) {
      this.faqs[index].open = !this.faqs[index].open;
    }
  }
}
</script>

<style>
:root {
  --primary-color: #722f37;    /* Bordeaux principal */
  --secondary-color: #8d3b46;  /* Bordeaux mais claro */
  --accent-color: #5a2329;     /* Bordeaux mais escuro */
  --light-color: #f9f6f7;      /* Rosa muito claro */
  --dark-color: #4a1c21;       /* Bordeaux escuro */
  --text-color: #333333;
  --success-color: #27ae60;
  --gray-light: #f5f0f1;       /* Rosa claro para fundos */
  --gray-medium: #e8dfe1;      /* Rosa médio */
  --gold-accent: #d4af37;      /* Dourado para detalhes */
  --before-color: #ff6b6b;     /* Vermelho para estado "Antes" */
  --after-color: #722f37;      /* Bordeaux para estado "Depois" */
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: var(--light-color);
  color: var(--text-color);
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.btn {
  display: inline-block;
  background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
  color: white;
  padding: 15px 35px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
  text-transform: uppercase;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
  letter-spacing: 0.5px;
  box-shadow: 0 4px 15px rgba(114, 47, 55, 0.3);
}

.btn:hover {
  background: linear-gradient(135deg, var(--accent-color), var(--dark-color));
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(114, 47, 55, 0.4);
}

.btn-full {
  width: 100%;
}

.section {
  padding: 80px 0;
}

.section-title {
  text-align: center;
  margin-bottom: 50px;
  font-size: 2.5rem;
  color: var(--primary-color);
  position: relative;
}

.section-title:after {
  content: '';
  display: block;
  width: 80px;
  height: 4px;
  background: linear-gradient(90deg, var(--primary-color), var(--gold-accent));
  margin: 15px auto;
  border-radius: 2px;
}

.section-light {
  background-color: white;
}

.section-gray {
  background-color: var(--gray-light);
}

.section-dark {
  background: linear-gradient(135deg, var(--dark-color), var(--accent-color));
  color: white;
}

/* Header */
header {
  background: linear-gradient(135deg, var(--dark-color), var(--primary-color));
  color: white;
  padding: 20px 0;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 20px rgba(114, 47, 55, 0.3);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.8rem;
  font-weight: bold;
  display: flex;
  align-items: center;
}
.logo-bg {
  width: 40px;
  height: 40px;
  background-image: url('@/assets/imgs/logo.png');
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
}

.logo i {
  margin-right: 10px;
  color: var(--gold-accent);
}

nav ul {
  display: flex;
  list-style: none;
}

nav li {
  margin-left: 30px;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s;
  cursor: pointer;
  position: relative;
}

nav a:hover {
  color: var(--gold-accent);
}

nav a:after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: -5px;
  left: 0;
  background-color: var(--gold-accent);
  transition: width 0.3s;
}

nav a:hover:after {
  width: 100%;
}

/* Hero Section */
.hero {
  background: linear-gradient(rgba(90, 35, 41, 0.85), rgba(74, 28, 33, 0.9)), url('@/assets/imgs/img1.png');
  background-size: cover;
  background-position: center;
  color: white;
  padding: 120px 0;
  text-align: center;
}

.hero h1 {
  font-size: 3rem;
  margin-bottom: 20px;
  line-height: 1.2;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.hero p {
  font-size: 1.3rem;
  max-width: 800px;
  margin: 0 auto 30px;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

/* Intro Section */
.intro-content {
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
}

.intro-text {
  font-size: 1.2rem;
  line-height: 1.8;
  margin-bottom: 40px;
  color: var(--text-color);
}

/* Problems Section */
.problems-container {
  display: flex;
  flex-wrap: wrap;
  gap: 30px;
  margin-bottom: 50px;
}

.problem-card {
  flex: 1;
  min-width: 300px;
  background: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 5px 20px rgba(114, 47, 55, 0.1);
  border-left: 4px solid var(--primary-color);
  transition: transform 0.3s, box-shadow 0.3s;
}

.problem-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(114, 47, 55, 0.15);
}

.problem-card h3 {
  color: var(--primary-color);
  margin-bottom: 15px;
  font-size: 1.3rem;
}

.different-approach {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--primary-color);
  padding: 30px;
  background: linear-gradient(135deg, #f9f6f7, #e8dfe1);
  border-radius: 10px;
  border: 2px solid var(--primary-color);
}

/* Methodology Section */
.methodology-content {
  display: flex;
  flex-wrap: wrap;
  gap: 40px;
  align-items: center;
}

.methodology-text {
  flex: 1;
  min-width: 300px;
}

.methodology-text p {
  margin-bottom: 20px;
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--text-color);
}

.methodology-image {
  flex: 1;
  min-width: 300px;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(114, 47, 55, 0.2);
  border: 3px solid var(--primary-color);
}

.methodology-image img {
  width: 100%;
  height: auto;
  display: block;
  transition: transform 0.3s;
}

.methodology-image:hover img {
  transform: scale(1.05);
}

/* Features Section */
.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.feature-card {
  background: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 5px 20px rgba(114, 47, 55, 0.1);
  text-align: center;
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid var(--gray-medium);
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(114, 47, 55, 0.15);
}

.feature-icon {
  font-size: 2.5rem;
  color: var(--primary-color);
  margin-bottom: 20px;
}

.feature-card h3 {
  margin-bottom: 15px;
  color: var(--primary-color);
}

/* How It Works Section */
.steps-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 30px;
  margin-top: 50px;
}

.step {
  flex: 1;
  min-width: 200px;
  text-align: center;
  padding: 20px;
}

.step-number {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0 auto 20px;
  box-shadow: 0 4px 10px rgba(114, 47, 55, 0.3);
}

/* Results Section - CARROSSEL */

/* Results Section - CARROSSEL */
.results-carousel {
  position: relative;
  max-width: 1000px;
  margin: 50px auto;
  overflow: hidden;
  border-radius: 20px;
  box-shadow: 0 20px 50px rgba(114, 47, 55, 0.2);
  padding-bottom: 550px; /* Adicionado: Espaço extra na parte inferior para os dots */
}

.carousel-container {
  display: flex;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  height: 600px;
  padding-bottom: 20px;
}

.carousel-slide {
  min-width: 100%;
  padding: 40px;
  background: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.result-card {
  text-align: center;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding-bottom: 20px;
}

.result-header {
  margin-bottom: 0px;
}

.result-icon {
  font-size: 4rem;
  color: var(--primary-color);
  margin-bottom: 20px;
}

.result-title {
  font-size: 2rem;
  color: var(--primary-color);
  margin-bottom: 10px;
}

.result-subtitle {
  font-size: 1.2rem;
  color: var(--text-color);
  opacity: 0.8;
  margin-bottom: 40px;
}

.comparison-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px; /* Espaço entre as colunas */
  margin-top: 30px;
  padding: 0 10px; /* Adiciona padding nas laterais */
}

.comparison-column {
  text-align: center;

}

.comparison-header {
  font-weight: bold;
  font-size: 1.3rem;
  margin-bottom: 20px;
  padding: 12px 20px;
  border-radius: 25px;
  display: inline-block;
}

.comparison-column.before .comparison-header {
  background: linear-gradient(135deg, var(--before-color), #ee5a52);
  color: white;
}

.comparison-column.after .comparison-header {
  background: linear-gradient(135deg, var(--primary-color), var(--accent-color));
  color: white;
}

.comparison-visual {
  position: relative;
  width: 100%;
  height: 0;
  padding-bottom: 56.25%; /* 16:9 aspect ratio (9/16 = 0.5625) */
  border-radius: 15px;
  overflow: hidden;
  margin-bottom: 15px;
  border: 3px dashed var(--gray-medium);
}
.comparison-column.before .comparison-visual {
  border: 3px dashed var(--before-color);
}

.comparison-column.after .comparison-visual {
  border: 3px dashed var(--primary-color);
}

.comparison-icon {
  font-size: 3rem;
  margin-bottom: 15px;
}

.comparison-column.before .comparison-icon {
  color: var(--before-color);
}

.comparison-column.after .comparison-icon {
  color: var(--primary-color);
}

.comparison-label {
  font-weight: 600;
  font-size: 1.1rem;
}

.comparison-column.before .comparison-label {
  color: var(--before-color);
}

.comparison-column.after .comparison-label {
  color: var(--primary-color);
}

.comparison-list {
  list-style: none;
  text-align: left;
}

.comparison-list li {
  padding: 12px 0;
  position: relative;
  padding-left: 25px;
  font-size: 1rem;
  border-bottom: 1px solid var(--gray-medium);
}

.comparison-media {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
}
.media-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(transparent, rgba(0,0,0,0.8));
  color: white;
  padding: 12px;
  font-weight: 600;
  text-align: center;
  z-index: 2;
}
.comparison-list li:last-child {
  border-bottom: none;
}

.comparison-list li:before {
  content: "•";
  font-weight: bold;
  position: absolute;
  left: 0;
  font-size: 1.5rem;
}

.comparison-column.before .comparison-list li:before {
  color: var(--before-color);
}

.comparison-column.after .comparison-list li:before {
  color: var(--primary-color);
}

/* Carousel Navigation */
.carousel-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(114, 47, 55, 0.9);
  color: white;
  border: none;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  transition: all 0.3s ease;
  z-index: 10;
}

.carousel-nav:hover {
  background: var(--primary-color);
  transform: translateY(-50%) scale(1.1);
}

.carousel-prev {
  left: 20px;
}

.carousel-next {
  right: 20px;
}

.carousel-dots {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 30px; /* Ajustado: Reduzido para 30px para evitar sobreposição */
  padding: 20px 0;
  position: absolute; /* Adicionado: Posiciona os dots de forma absoluta na parte inferior */
  bottom: 20px; /* Adicionado: Fixa os dots na parte inferior do carrossel */
  left: 50%;
  transform: translateX(-50%); /* Centraliza horizontalmente */
  z-index: 5; /* Garante que fiquem acima do fundo, mas abaixo dos nav buttons */
}

.carousel-dot {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--gray-medium);
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.carousel-dot.active {
  background: var(--primary-color);
  transform: scale(1.3);
}

.carousel-dot:hover {
  background: var(--secondary-color);
  transform: scale(1.2);
}

.carousel-dot.active::after {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  right: -4px;
  bottom: -4px;
  border: 2px solid var(--primary-color);
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.7;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

/* Espaçamento adicional para o carrossel */
.carousel-spacing {
  height: 10px;
  width: 100%;
}

/* Responsive Design */
@media (max-width: 768px) {
  .results-carousel {
    padding-bottom: 100px; /* Aumentado para mobile */
  }
  
  .carousel-container {
    height: auto;
    min-height: 700px;
  }
  
  .carousel-slide {
    padding: 20px;
  }
  
  .result-icon {
    font-size: 3rem;
  }
  
  .result-title {
    font-size: 1.5rem;
  }
  
  .carousel-nav {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }
  
  .carousel-dots {
    margin-top: 20px; /* Ajustado para mobile */
    bottom: 60px; /* Ajustado para mobile */
  }
}


/* Real Results Section */
.real-results {
  margin-top: 80px;
  text-align: center;
}

.real-results-title {
  font-size: 2rem;
  color: var(--primary-color);
  margin-bottom: 40px;
  position: relative;
}

.real-results-title:after {
  content: '';
  display: block;
  width: 100px;
  height: 3px;
  background: linear-gradient(90deg, var(--primary-color), var(--gold-accent));
  margin: 15px auto;
  border-radius: 2px;
}

.photos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 40px;
  margin-top: 30px;
}

.photo-card {
  background: white;
  border-radius: 15px;
  padding: 25px;
  box-shadow: 0 8px 30px rgba(114, 47, 55, 0.1);
  border: 1px solid var(--gray-medium);
  transition: transform 0.3s;
}

.photo-card:hover {
  transform: translateY(-5px);
}

.photo-comparison {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.photo-side {
  text-align: center;
}

.photo-label {
  font-weight: bold;
  margin-bottom: 10px;
  color: var(--text-color);
}

.photo-placeholder {
  height: 150px;
  background: var(--gray-light);
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--gray-medium);
}

.photo-placeholder.success {
  background: linear-gradient(135deg, #f0f9ff, #e6f7ff);
  border: 2px solid var(--primary-color);
}

.photo-placeholder i {
  font-size: 2rem;
  margin-bottom: 10px;
  color: var(--text-color);
}

.photo-placeholder.success i {
  color: var(--primary-color);
}

.photo-info h4 {
  color: var(--primary-color);
  margin-bottom: 10px;
  font-size: 1.2rem;
}

.photo-info p {
  color: var(--text-color);
  font-style: italic;
  opacity: 0.9;
}

/* FAQ Section */
.faq-container {
  max-width: 800px;
  margin: 0 auto;
}

.faq-item {
  margin-bottom: 20px;
  border: 1px solid var(--gray-medium);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 3px 10px rgba(114, 47, 55, 0.1);
}

.faq-question {
  padding: 20px;
  background: white;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
  color: var(--primary-color);
  transition: background-color 0.3s;
}

.faq-question:hover {
  background-color: var(--gray-light);
}

.faq-answer {
  padding: 0 20px;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease, padding 0.3s ease;
  background: white;
}

.faq-answer.open {
  padding: 20px;
  max-height: 500px;
}

/* For You Section */
.for-you-container {
  display: flex;
  flex-wrap: wrap;
  gap: 30px;
  margin-top: 50px;
}

.for-you-item {
  flex: 1;
  min-width: 250px;
  background: white;
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(114, 47, 55, 0.1);
  text-align: center;
  border: 1px solid var(--gray-medium);
  transition: transform 0.3s;
}

.for-you-item:hover {
  transform: translateY(-5px);
}

.for-you-item i {
  font-size: 2rem;
  color: var(--primary-color);
  margin-bottom: 15px;
}

/* Benefits Section */
.benefits-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  margin-top: 50px;
}

.benefit-item {
  background: rgba(255, 255, 255, 0.1);
  padding: 25px;
  border-radius: 10px;
  text-align: center;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.benefit-item i {
  font-size: 2rem;
  color: var(--gold-accent);
  margin-bottom: 15px;
}

/* CTA Section */
.cta-section {
  text-align: center;
  padding: 100px 0;
  background: linear-gradient(rgba(90, 35, 41, 0.9), rgba(74, 28, 33, 0.95)), url('https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
  background-size: cover;
  background-position: center;
  color: white;
}

.cta-section h2 {
  font-size: 2.5rem;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.cta-section p {
  font-size: 1.2rem;
  max-width: 700px;
  margin: 0 auto 30px;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

/* Form Container */
.form-container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  padding: 40px;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(114, 47, 55, 0.2);
  border: 1px solid var(--gray-medium);
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: var(--primary-color);
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid var(--gray-medium);
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(114, 47, 55, 0.1);
}

/* Footer */
footer {
  background: linear-gradient(135deg, var(--dark-color), var(--accent-color));
  color: white;
  padding: 50px 0 20px;
}

.footer-content {
  display: flex;
  flex-wrap: wrap;
  gap: 40px;
  margin-bottom: 40px;
}

.footer-column {
  flex: 1;
  min-width: 250px;
}

.footer-column h3 {
  margin-bottom: 20px;
  font-size: 1.3rem;
  color: var(--gold-accent);
}

.footer-column p, .footer-column a {
  margin-bottom: 10px;
  display: block;
  color: #e8dfe1;
  text-decoration: none;
}

.footer-column a:hover {
  color: var(--gold-accent);
}

.social-icons {
  display: flex;
  gap: 15px;
  margin-top: 20px;
}

.social-icons a {
  width: 40px;
  height: 40px;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s, transform 0.3s;
}

.social-icons a:hover {
  background-color: var(--gold-accent);
  transform: translateY(-3px);
}

.copyright {
  text-align: center;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  color: #c8b7ba;
  font-size: 0.9rem;
}

/* Responsive Design */
@media (max-width: 768px) {
  .hero h1 {
    font-size: 2.2rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  nav ul {
    display: none;
  }
  
  .problem-card, .for-you-item, .benefit-item {
    min-width: 100%;
  }
  
  .form-container {
    padding: 20px;
  }
  
  .methodology-content {
    flex-direction: column;
  }
  
  .comparison-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .photos-grid {
    grid-template-columns: 1fr;
  }
  
  .photo-comparison {
    grid-template-columns: 1fr;
    gap: 15px;
  }
  
  .features-grid {
    grid-template-columns: 1fr;
  }
  
  .steps-container {
    flex-direction: column;
  }
  
  .footer-content {
    flex-direction: column;
  }
  
  .carousel-container {
    height: auto;
    min-height: 700px;
  }
  
  .carousel-slide {
    padding: 20px;
  }
  
  .result-icon {
    font-size: 3rem;
  }
  
  .result-title {
    font-size: 1.5rem;
  }
  
  .carousel-nav {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }
  
  .carousel-dots {
    margin-top: 40px;
    padding: 15px 0;
  }
}

/* Animações */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.carousel-slide {
  animation: fadeIn 0.5s ease-out;
}

/* Scroll suave */
html {
  scroll-behavior: smooth;
}

/* Estados de hover melhorados */
.problem-card, .feature-card, .for-you-item, .photo-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Efeitos de foco para acessibilidade */
.btn:focus, 
nav a:focus,
.form-group input:focus,
.form-group select:focus,
.carousel-nav:focus,
.carousel-dot:focus {
  outline: 2px solid var(--gold-accent);
  outline-offset: 2px;
}

/* Espaçamento adicional para o carrossel */
.carousel-spacing {
  height: 30px;
  width: 100%;
}

.comparison-visual {
  height: 400px;
  border-radius: 15px;
  overflow: hidden;
  margin-bottom: 25px;
  border: 3px dashed var(--gray-medium);
  transition: all 0.3s ease;
  position: relative;
  background: var(--gray-light);
  display: flex;
  align-items: center;
  justify-content: center;
}

.comparison-column.before .comparison-visual {
  border: 3px dashed var(--before-color);
  background: linear-gradient(45deg, var(--gray-light) 25%, transparent 25%),
              linear-gradient(-45deg, var(--gray-light) 25%, transparent 25%),
              linear-gradient(45deg, transparent 75%, var(--gray-light) 75%),
              linear-gradient(-45deg, transparent 75%, var(--gray-light) 75%);
  background-size: 20px 20px;
  background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
}

.comparison-column.after .comparison-visual {
  border: 3px dashed var(--primary-color);
  background: linear-gradient(45deg, #f8f9ff 25%, transparent 25%),
              linear-gradient(-45deg, #f8f9ff 25%, transparent 25%),
              linear-gradient(45deg, transparent 75%, #f8f9ff 75%),
              linear-gradient(-45deg, transparent 75%, #f8f9ff 75%);
  background-size: 20px 20px;
  background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
}

.comparison-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.3s ease;
}

.comparison-visual:hover .comparison-photo {
  transform: scale(1.05);
}

.photo-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(transparent, rgba(0,0,0,0.8));
  color: white;
  padding: 12px;
  font-weight: 600;
  text-align: center;
  font-size: 1rem;
}

/* Efeito de loading enquanto a imagem carrega */
.comparison-photo:not([src]) {
  display: none;
}

.comparison-visual:not(:has(.comparison-photo[src]))::before {
  content: 'Carregando...';
  color: var(--text-color);
  font-size: 0.9rem;
}

/* Responsivo */
@media (max-width: 768px) {
  .comparison-visual {
    height: 160px;
  }
  
  .photo-overlay {
    padding: 8px;
    font-size: 0.9rem;
  }
}
</style>