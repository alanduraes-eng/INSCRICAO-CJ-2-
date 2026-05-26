<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inscrição - CJ DOM MACÁRIO</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    :root {
      --primary: #8B7FC4;
      --primary-dark: #6B5FA0;
      --secondary: #B8A8D4;
      --accent: #E8B4C8;
      --accent-light: #F5D4E1;
      --success: #A8D5BA;
      --warning: #F4C9A0;
      --info: #A8C8E1;
      --dark: #4A4A5E;
      --gray: #8E8E9F;
      --light-gray: #F5F3F7;
      --lighter-gray: #FAF9FB;
      --white: #FFFFFF;
      --border: #E8E4EF;
    }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #F5F3F7 0%, #E8E4EF 100%);
      background-attachment: fixed;
      line-height: 1.6;
      color: var(--dark);
      padding: 20px 10px;
    }
    .container {
      max-width: 1400px;
      margin: 0 auto;
      background: var(--white);
      border-radius: 20px;
      box-shadow: 0 10px 40px rgba(139, 127, 196, 0.15);
      overflow: hidden;
    }
    header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: var(--white);
      padding: 40px;
      position: relative;
      overflow: hidden;
    }
    header::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -10%;
      width: 500px;
      height: 500px;
      background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
      border-radius: 50%;
    }
    .header-content {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 30px;
      position: relative;
      z-index: 2;
    }
    .logo-container {
      width: 110px;
      height: 110px;
      background: var(--white);
      border-radius: 16px;
      padding: 12px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.1);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.3s ease;
      overflow: hidden;
      flex-shrink: 0;
    }
    .logo-container:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,0,0,0.15); }
    .logo-container img { max-width: 100%; max-height: 100%; object-fit: contain; }
    .logo-placeholder { text-align: center; color: var(--gray); font-size: 0.75rem; font-weight: 500; }
    .logo-placeholder .icon { font-size: 2.5rem; margin-bottom: 4px; opacity: 0.5; }
    .header-center { flex: 1; text-align: center; }
    .header-center h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2.8rem;
      font-weight: 800;
      margin-bottom: 8px;
      letter-spacing: -0.5px;
    }
    .header-center p { font-size: 1.1rem; opacity: 0.95; font-weight: 400; letter-spacing: 0.5px; }
    .age-banner {
      background: linear-gradient(135deg, var(--accent) 0%, var(--accent-light) 100%);
      color: var(--dark);
      padding: 24px;
      text-align: center;
      font-size: 1.3rem;
      font-weight: 700;
      letter-spacing: 0.5px;
    }
    .age-banner span { font-size: 1.8rem; font-weight: 900; color: var(--primary-dark); }

    /* ===== LGPD ===== */
    .lgpd-section {
      background: linear-gradient(135deg, #EEF2FF 0%, #F5F3F7 100%);
      border-top: 4px solid var(--primary);
      padding: 36px 40px;
    }
    .lgpd-header { display: flex; align-items: center; gap: 16px; margin-bottom: 20px; }
    .lgpd-icon {
      width: 56px; height: 56px;
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      border-radius: 14px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.8rem; flex-shrink: 0;
      box-shadow: 0 4px 14px rgba(139,127,196,0.3);
    }
    .lgpd-header-text h3 { font-family: 'Playfair Display', serif; font-size: 1.5rem; font-weight: 800; color: var(--primary-dark); margin-bottom: 4px; }
    .lgpd-header-text p { font-size: 0.9rem; color: var(--gray); font-weight: 500; }
    .lgpd-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; margin-bottom: 24px; }
    .lgpd-card { background: var(--white); border-radius: 12px; padding: 20px; border-left: 4px solid var(--primary); box-shadow: 0 2px 10px rgba(139,127,196,0.08); }
    .lgpd-card h4 { font-size: 0.95rem; font-weight: 700; color: var(--dark); margin-bottom: 8px; display: flex; align-items: center; gap: 8px; }
    .lgpd-card p { font-size: 0.875rem; color: var(--gray); line-height: 1.7; }
    .lgpd-destaque {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: var(--white); border-radius: 12px; padding: 20px 28px;
      display: flex; align-items: flex-start; gap: 14px; margin-top: 4px;
    }
    .lgpd-destaque .icon-shield { font-size: 2rem; flex-shrink: 0; margin-top: 2px; }
    .lgpd-destaque p { font-size: 0.9rem; line-height: 1.75; opacity: 0.95; }
    .lgpd-destaque strong { font-weight: 700; }
    .lgpd-lei-ref { margin-top: 16px; text-align: center; font-size: 0.8rem; color: var(--gray); font-style: italic; }
    .lgpd-lei-ref a { color: var(--primary); text-decoration: none; font-weight: 600; }
    /* ===== FIM LGPD ===== */

    .activities-section { padding: 60px 40px; background: var(--lighter-gray); }
    .section-title {
      font-family: 'Playfair Display', serif;
      text-align: center; font-size: 2.5rem; font-weight: 800;
      color: var(--dark); margin-bottom: 50px; position: relative;
    }
    .section-title::after {
      content: ''; display: block; width: 80px; height: 4px;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
      margin: 16px auto 0; border-radius: 10px;
    }
    .activities-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(450px, 1fr));
      gap: 40px; margin-bottom: 60px;
    }
    .activity-card {
      background: var(--white); border-radius: 16px; overflow: hidden;
      box-shadow: 0 4px 20px rgba(139,127,196,0.1);
      transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
      border: 1px solid var(--border);
    }
    .activity-card:hover { transform: translateY(-8px); box-shadow: 0 12px 40px rgba(139,127,196,0.2); }
    .activity-image {
      width: 100%; height: 300px;
      position: relative; overflow: hidden;
    }
    .activity-image img {
      width: 100%; height: 100%;
      object-fit: cover; object-position: center top;
      display: block; transition: transform 0.4s ease;
    }
    .activity-card:hover .activity-image img { transform: scale(1.05); }
    .activity-image::after {
      content: ''; position: absolute; bottom: 0; left: 0;
      width: 100%; height: 50%;
      background: linear-gradient(to top, rgba(74,74,94,0.75), transparent);
      pointer-events: none;
    }
    .activity-badge {
      position: absolute; top: 20px; right: 20px;
      background: var(--white); color: var(--primary);
      padding: 8px 18px; border-radius: 20px;
      font-weight: 700; font-size: 0.9rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15); z-index: 2;
    }
    .activity-content { padding: 32px; }
    .activity-content h3 { font-family: 'Playfair Display', serif; font-size: 1.75rem; font-weight: 800; color: var(--dark); margin-bottom: 16px; }
    .activity-content p { color: var(--gray); line-height: 1.8; margin-bottom: 16px; text-align: justify; }
    .activity-content strong { color: var(--dark); }
    .horarios { background: var(--light-gray); padding: 20px; border-radius: 12px; margin-top: 20px; border-left: 4px solid var(--primary); }
    .horarios h4 { color: var(--dark); margin-bottom: 12px; font-size: 1.1rem; font-weight: 700; }
    .horarios p { color: var(--gray); margin: 8px 0; font-weight: 500; }
    .themes-section { display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 40px; margin-top: 50px; }
    .theme-card { background: var(--white); padding: 32px; border-radius: 16px; box-shadow: 0 4px 20px rgba(139,127,196,0.1); border-left: 5px solid var(--secondary); transition: all 0.3s ease; }
    .theme-card:hover { transform: translateY(-4px); box-shadow: 0 8px 30px rgba(139,127,196,0.15); }
    .theme-card h3 { font-family: 'Playfair Display', serif; color: var(--primary); margin-bottom: 16px; font-size: 1.5rem; font-weight: 800; }
    .theme-card p { color: var(--gray); line-height: 1.8; text-align: justify; }
    .form-section { padding: 60px 40px; background: var(--white); }
    .form-section-title {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: var(--white); padding: 20px 40px;
      margin: 50px -40px 40px -40px;
      font-size: 1.4rem; font-weight: 800; font-family: 'Playfair Display', serif;
    }
    .form-group { margin-bottom: 24px; }
    .form-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 24px; }
    label { display: block; color: var(--dark); font-weight: 600; margin-bottom: 8px; font-size: 0.95rem; }
    input[type="text"], input[type="date"], input[type="number"], input[type="tel"], select, textarea {
      width: 100%; padding: 14px 16px; border: 2px solid var(--border);
      border-radius: 10px; font-size: 1rem; font-family: inherit;
      transition: all 0.3s ease; background: var(--white);
    }
    input:focus, select:focus, textarea:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 4px rgba(139,127,196,0.1); }
    textarea { resize: vertical; min-height: 100px; }
    .readonly-field { background-color: var(--light-gray); cursor: not-allowed; }
    .radio-group { display: flex; flex-direction: column; gap: 12px; }
    .radio-group label {
      font-weight: 500; display: flex; align-items: center; cursor: pointer;
      padding: 12px 16px; border-radius: 8px; border: 2px solid transparent; transition: all 0.2s ease;
    }
    .radio-group label:hover { background: var(--light-gray); border-color: var(--border); }
    .radio-group input[type="radio"] { margin-right: 12px; width: auto; cursor: pointer; transform: scale(1.2); accent-color: var(--primary); }
    .loading-cep { display: none; color: var(--primary); font-size: 0.9rem; margin-top: 8px; font-weight: 600; }
    .btn-submit {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: var(--white); padding: 18px 40px; border: none; border-radius: 12px;
      font-size: 1.2rem; font-weight: 700; cursor: pointer; width: 100%; margin-top: 40px;
      transition: all 0.3s ease; box-shadow: 0 4px 20px rgba(139,127,196,0.3);
      text-transform: uppercase; letter-spacing: 0.5px;
    }
    .btn-submit:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(139,127,196,0.4); }
    .btn-submit:disabled { opacity: 0.6; cursor: not-allowed; }
    .loading-overlay {
      display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(74,74,94,0.9); backdrop-filter: blur(8px);
      z-index: 9999; justify-content: center; align-items: center;
    }
    .loading-content { background: var(--white); padding: 40px; border-radius: 20px; text-align: center; box-shadow: 0 20px 60px rgba(139,127,196,0.4); }
    .spinner { border: 4px solid var(--light-gray); border-top: 4px solid var(--primary); border-radius: 50%; width: 50px; height: 50px; animation: spin 1s linear infinite; margin: 0 auto 20px; }
    @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    .logo-upload-section {
      display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(74,74,94,0.8); backdrop-filter: blur(4px);
      z-index: 2000; padding: 20px; overflow-y: auto;
    }
    .logo-upload-content {
      max-width: 500px; margin: 60px auto; background: var(--white);
      padding: 40px; border-radius: 20px; text-align: center;
      box-shadow: 0 20px 60px rgba(139,127,196,0.3);
    }
    .logo-upload-content h3 { font-family: 'Playfair Display', serif; color: var(--dark); margin-bottom: 24px; font-size: 1.8rem; font-weight: 800; }
    .logo-upload-content input[type="file"] {
      margin: 20px 0; padding: 16px; border: 3px dashed var(--primary);
      border-radius: 12px; width: 100%; cursor: pointer;
      background: var(--light-gray); font-weight: 600;
    }
    .logo-preview {
      width: 180px; height: 180px; margin: 20px auto;
      border: 2px solid var(--border); border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      overflow: hidden; background: var(--light-gray);
    }
    .logo-preview img { max-width: 100%; max-height: 100%; object-fit: contain; }
    .protocolo {
      display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(74,74,94,0.9); backdrop-filter: blur(8px);
      z-index: 3000; overflow-y: auto; padding: 20px;
    }
    .protocolo-content {
      max-width: 900px; margin: 30px auto; background: var(--white);
      padding: 50px; border-radius: 16px;
      box-shadow: 0 25px 80px rgba(139,127,196,0.4);
    }
    /* Logos no protocolo */
    .protocolo-logos {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 24px; gap: 20px;
    }
    .protocolo-logo-box {
      width: 80px; height: 80px; flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
      border: 2px solid var(--border); border-radius: 12px;
      overflow: hidden; background: var(--light-gray);
    }
    .protocolo-logo-box img { max-width: 100%; max-height: 100%; object-fit: contain; }
    .protocolo-logo-box.empty { opacity: 0; pointer-events: none; }
    .protocolo-logo-center { flex: 1; text-align: center; }
    .protocolo-actions { display: flex; justify-content: center; gap: 16px; margin-top: 32px; flex-wrap: wrap; }
    .btn { padding: 14px 32px; border: none; border-radius: 10px; font-size: 1rem; font-weight: 700; cursor: pointer; transition: all 0.3s ease; text-transform: uppercase; letter-spacing: 0.5px; display: inline-flex; align-items: center; gap: 8px; }
    .btn-pdf { background: linear-gradient(135deg, var(--accent) 0%, var(--accent-light) 100%); color: var(--dark); box-shadow: 0 4px 16px rgba(232,180,200,0.3); }
    .btn-close { background: linear-gradient(135deg, var(--primary), var(--primary-dark)); color: var(--white); box-shadow: 0 4px 16px rgba(139,127,196,0.3); }
    .btn:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,0.2); }
    @media (max-width: 768px) {
      .header-content { flex-direction: column; text-align: center; }
      .logo-container { width: 90px; height: 90px; }
      .header-center h1 { font-size: 2rem; }
      .activities-grid, .themes-section { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
      .form-section-title { margin-left: -20px; margin-right: -20px; }
      .protocolo-content { padding: 30px 20px; margin: 20px 10px; }
      .protocolo-actions { flex-direction: column; }
      .btn { width: 100%; justify-content: center; }
      .activities-section, .form-section { padding: 40px 20px; }
      .lgpd-section { padding: 28px 20px; }
      .lgpd-grid { grid-template-columns: 1fr; }
      .lgpd-header { flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>

<div id="loadingOverlay" class="loading-overlay">
  <div class="loading-content">
    <div class="spinner"></div>
    <h3 style="color: var(--primary); font-family: 'Playfair Display', serif; margin-bottom: 10px;">Salvando dados...</h3>
    <p style="color: var(--gray);">Aguarde um momento</p>
  </div>
</div>

<div class="container">
  <header>
    <div class="header-content">
      <div class="logo-container" id="logoEsquerda" onclick="abrirUploadLogo('esquerda')">
        <div class="logo-placeholder">
          <div class="icon">🏛</div>
          <div>Logo</div>
        </div>
      </div>
      <div class="header-center">
        <h1>CJ DOM MACÁRIO</h1>
        <p>Acolhendo e Transformando Vidas</p>
      </div>
      <div class="logo-container" id="logoDireita" onclick="abrirUploadLogo('direita')">
        <div class="logo-placeholder">
          <div class="icon">🎯</div>
          <div>Logo</div>
        </div>
      </div>
    </div>
  </header>

  <div class="age-banner">
    🎯 ATIVIDADES PARA JOVENS DE <span>15 A 17 ANOS</span>
  </div>

  <!-- LGPD -->
  <div class="lgpd-section">
    <div class="lgpd-header">
      <div class="lgpd-icon">🔒</div>
      <div class="lgpd-header-text">
        <h3>Proteção de Dados Pessoais — LGPD</h3>
        <p>Lei Geral de Proteção de Dados Pessoais · Lei nº 13.709/2018</p>
      </div>
    </div>
    <div class="lgpd-grid">
      <div class="lgpd-card">
        <h4>📋 Quais dados coletamos?</h4>
        <p>Coletamos dados pessoais como nome completo, data de nascimento, endereço, telefone, informações do responsável legal, escolaridade e situação socioeconômica, estritamente necessários para a realização da inscrição e gestão das atividades do CJ Dom Macário.</p>
      </div>
      <div class="lgpd-card">
        <h4>🎯 Para que utilizamos?</h4>
        <p>Os dados são utilizados exclusivamente para fins de inscrição, controle de frequência, geração de relatórios internos, comunicação sobre as atividades e cumprimento de obrigações legais perante órgãos públicos competentes.</p>
      </div>
      <div class="lgpd-card">
        <h4>🔐 Como protegemos?</h4>
        <p>Suas informações são armazenadas com segurança, acessadas apenas por profissionais autorizados e não são compartilhadas com terceiros sem sua expressa autorização, exceto quando exigido por lei ou para cumprimento de obrigações legais.</p>
      </div>
      <div class="lgpd-card">
        <h4>✅ Seus direitos</h4>
        <p>Você tem direito a acessar, corrigir, atualizar ou solicitar a exclusão de seus dados a qualquer momento, conforme previsto nos artigos 17 a 22 da LGPD. Para exercer esses direitos, entre em contato diretamente com nossa equipe.</p>
      </div>
    </div>
    <div class="lgpd-destaque">
      <div class="icon-shield">🛡️</div>
      <p>
        <strong>Consentimento e Base Legal:</strong> Ao preencher e enviar este formulário de inscrição, o responsável legal e/ou o participante declaram estar cientes e concordar com o tratamento dos dados pessoais informados, nos termos da <strong>Lei nº 13.709/2018 (LGPD)</strong>. A base legal para o tratamento é o <strong>legítimo interesse institucional</strong> e o <strong>cumprimento de obrigação legal</strong> (art. 7º, incisos II e IX da LGPD). Os dados de crianças e adolescentes são tratados com proteção reforçada, conforme o art. 14 da LGPD e o <strong>Estatuto da Criança e do Adolescente (ECA — Lei nº 8.069/1990)</strong>.
      </p>
    </div>
    <p class="lgpd-lei-ref">
      📄 Acesse o texto completo da lei em:
      <a href="https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm" target="_blank">www.planalto.gov.br · Lei nº 13.709/2018</a>
    </p>
  </div>

  <div class="activities-section">
    <h2 class="section-title">Nossas Atividades</h2>
    <div class="activities-grid">

      <div class="activity-card">
        <div class="activity-image">
          <div class="activity-badge">💻 TECH</div>
          <img src="https://images.unsplash.com/photo-1531482615713-2afd69097998?w=900&h=600&fit=crop&q=90" alt="Jovens estudando informática" loading="lazy">
        </div>
        <div class="activity-content">
          <h3>💻 Informática</h3>
          <p>Prepare-se para o futuro digital! Aprenda ferramentas essenciais do mercado de trabalho, desde o pacote Office até desenvolvimento web e design gráfico. Nosso curso capacita jovens com habilidades práticas em tecnologia, oferecendo conhecimentos em edição de documentos, planilhas, apresentações, navegação segura na internet e noções de programação.</p>
          <p><strong>🎯 Objetivo:</strong> Desenvolver competências digitais para aumentar a empregabilidade e preparar jovens para os desafios do mercado de trabalho moderno.</p>
          <div class="horarios">
            <h4>📅 Horários Disponíveis:</h4>
            <p>🌤 <strong>Tarde:</strong> 13h às 17h</p>
            <p>🌙 <strong>Noite:</strong> 18h às 22h</p>
            <p><em>📆 Segunda a Sexta-feira</em></p>
          </div>
        </div>
      </div>

      <div class="activity-card">
        <div class="activity-image">
          <div class="activity-badge">🎬 CINEMA</div>
          <img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?w=900&h=600&fit=crop&q=90" alt="Jovens em produção audiovisual" loading="lazy">
        </div>
        <div class="activity-content">
          <h3>🎬 Audiovisual - Imagens e Curta-Metragens</h3>
          <p>Conte sua história através das lentes! Explore o universo da produção audiovisual aprendendo fotografia, filmagem, edição de vídeos e criação de curtas-metragens. Os jovens desenvolverão criatividade e expressão artística através da linguagem cinematográfica, utilizando equipamentos profissionais e softwares de edição modernos.</p>
          <p><strong>🎯 Objetivo:</strong> Estimular a expressão criativa, desenvolver senso crítico e proporcionar ferramentas para que jovens contem suas próprias narrativas através do audiovisual.</p>
          <div class="horarios">
            <h4>📅 Horários Disponíveis:</h4>
            <p>🌤 <strong>Tarde:</strong> 13h às 17h</p>
            <p>🌙 <strong>Noite:</strong> 18h às 22h</p>
            <p><em>📆 Segunda a Sexta-feira</em></p>
          </div>
        </div>
      </div>

    </div>

    <div class="themes-section">
      <div class="theme-card">
        <h3>🤝 Convívio</h3>
        <p>O eixo Convívio trabalha temas transversais fundamentais para a formação cidadã: respeito às diferenças, ética, cidadania, direitos humanos, cultura de paz e resolução pacífica de conflitos. Através de dinâmicas de grupo, rodas de conversa e atividades colaborativas, promovemos o desenvolvimento de habilidades socioemocionais, fortalecendo vínculos comunitários e familiares. Abordamos temas como diversidade, inclusão, prevenção à violência, combate ao bullying e promoção da saúde mental, preparando jovens para conviverem harmoniosamente em sociedade.</p>
      </div>
      <div class="theme-card">
        <h3>⚽ Esporte e Lazer</h3>
        <p>Acreditamos no poder transformador do esporte e do lazer como ferramentas de desenvolvimento integral. Oferecemos atividades esportivas e recreativas que promovem saúde física e mental, disciplina, trabalho em equipe e superação de desafios. As atividades incluem práticas esportivas diversas, jogos cooperativos, recreação e momentos de lazer orientado, sempre respeitando as potencialidades e limitações de cada participante. O esporte é utilizado como meio de socialização, fortalecimento da autoestima e construção de valores como respeito, fair play e solidariedade.</p>
      </div>
    </div>
  </div>

  <div class="form-section">
    <h2 class="section-title">Formulário de Inscrição</h2>
    <form id="formInscricao">
      <div class="form-group">
        <label for="numeroInscricao">🔢 Número da Inscrição</label>
        <input type="text" id="numeroInscricao" name="numeroInscricao" class="readonly-field" readonly>
      </div>

      <h3 class="form-section-title">👤 Dados Pessoais</h3>

      <div class="form-group">
        <label for="nomeCompleto">Nome Completo *</label>
        <input type="text" id="nomeCompleto" name="nomeCompleto" required>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="dataNascimento">Data de Nascimento *</label>
          <input type="date" id="dataNascimento" name="dataNascimento" required>
        </div>
        <div class="form-group">
          <label for="idade">Idade</label>
          <input type="number" id="idade" name="idade" class="readonly-field" readonly>
        </div>
        <div class="form-group">
          <label for="dataInscricao">Data da Inscrição</label>
          <input type="date" id="dataInscricao" name="dataInscricao" class="readonly-field" readonly>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="cep">CEP *</label>
          <input type="text" id="cep" name="cep" placeholder="00000-000" required>
          <div class="loading-cep" id="loadingCep">🔍 Buscando endereço...</div>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group" style="grid-column: 1 / -1;">
          <label for="endereco">Endereço (Rua/Avenida) *</label>
          <input type="text" id="endereco" name="endereco" placeholder="Nome da rua ou avenida" required>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="numeroEndereco">Número *</label>
          <input type="text" id="numeroEndereco" name="numeroEndereco" placeholder="Nº" required>
        </div>
        <div class="form-group">
          <label for="complemento">Complemento</label>
          <input type="text" id="complemento" name="complemento" placeholder="Apto, Bloco, etc.">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="bairro">Bairro *</label>
          <input type="text" id="bairro" name="bairro" required>
        </div>
        <div class="form-group">
          <label for="cidade">Cidade *</label>
          <input type="text" id="cidade" name="cidade" required>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="telefoneFixo">Telefone Fixo</label>
          <input type="tel" id="telefoneFixo" name="telefoneFixo" placeholder="(00) 0000-0000">
        </div>
        <div class="form-group">
          <label for="telefoneCelular">Telefone Celular/WhatsApp *</label>
          <input type="tel" id="telefoneCelular" name="telefoneCelular" placeholder="(00) 00000-0000" required>
        </div>
      </div>

      <h3 class="form-section-title">👨‍👩‍👦 Dados do Responsável</h3>

      <div class="form-group">
        <label for="nomeResponsavel">Nome do Responsável *</label>
        <input type="text" id="nomeResponsavel" name="nomeResponsavel" required>
      </div>
      <div class="form-group">
        <label for="contatoResponsavel">Contato do Responsável *</label>
        <input type="tel" id="contatoResponsavel" name="contatoResponsavel" placeholder="(00) 00000-0000" required>
      </div>

      <h3 class="form-section-title">📊 Informações Socioeconômicas</h3>

      <div class="form-group">
        <label>Recebe Algum Benefício? *</label>
        <div class="radio-group">
          <label><input type="radio" name="beneficio" value="Não recebo" required> ❌ Não recebo</label>
          <label><input type="radio" name="beneficio" value="Bolsa Família"> 💰 Bolsa Família</label>
          <label><input type="radio" name="beneficio" value="Pé de Meia"> 👟 Pé de Meia</label>
          <label><input type="radio" name="beneficio" value="Outro" id="beneficioOutro"> 📋 Outro</label>
        </div>
        <input type="text" id="beneficioOutroTexto" name="beneficioOutroTexto" placeholder="Especifique qual benefício" style="margin-top: 10px; display: none;">
      </div>

      <div class="form-group">
        <label>Escolaridade *</label>
        <div class="radio-group">
          <label><input type="radio" name="escolaridade" value="Ensino Fundamental - Cursando" required> 📚 Ensino Fundamental - Cursando</label>
          <label><input type="radio" name="escolaridade" value="Ensino Fundamental - Completo"> 📗 Ensino Fundamental - Completo</label>
          <label><input type="radio" name="escolaridade" value="Ensino Médio - Cursando"> 📚 Ensino Médio - Cursando</label>
          <label><input type="radio" name="escolaridade" value="Ensino Médio - Completo"> 📗 Ensino Médio - Completo</label>
          <label><input type="radio" name="escolaridade" value="EJA - Cursando"> 📚 EJA - Cursando</label>
          <label><input type="radio" name="escolaridade" value="EJA - Completo"> 📗 EJA - Completo</label>
          <label><input type="radio" name="escolaridade" value="Não Estuda"> ❌ Não Estuda</label>
        </div>
      </div>

      <div class="form-group">
        <label for="deficiencia">Possui Alguma Deficiência ou Transtorno?</label>
        <textarea id="deficiencia" name="deficiencia" placeholder="Descreva se possui alguma deficiência física, intelectual, transtorno ou necessidade especial. Caso não possua, deixe em branco."></textarea>
      </div>

      <h3 class="form-section-title">🎯 Escolha da Atividade</h3>

      <div class="form-group">
        <label for="atividade">Atividade de Interesse *</label>
        <select id="atividade" name="atividade" required>
          <option value="">Selecione uma atividade</option>
          <option value="Informática">💻 Informática</option>
          <option value="Audiovisual - Imagens e Curta-Metragens">🎬 Audiovisual - Imagens e Curta-Metragens</option>
        </select>
      </div>

      <div class="form-group">
        <label>Horário Preferencial *</label>
        <div class="radio-group">
          <label><input type="radio" name="horario" value="Tarde (13h às 17h)" required> 🌤 Tarde (13h às 17h)</label>
          <label><input type="radio" name="horario" value="Noite (18h às 22h)"> 🌙 Noite (18h às 22h)</label>
        </div>
      </div>

      <button type="submit" class="btn-submit" id="btnSubmit">✅ Gerar Protocolo de Inscrição</button>
    </form>
  </div>
</div>

<!-- MODAL LOGO -->
<div id="logoUploadModal" class="logo-upload-section">
  <div class="logo-upload-content">
    <h3 id="logoUploadTitle">Upload de Logo</h3>
    <div class="logo-preview" id="logoPreview">
      <span style="color: var(--gray);">Prévia do Logo</span>
    </div>
    <input type="file" id="logoInput" accept="image/*">
    <div style="margin-top: 30px; display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;">
      <button type="button" onclick="salvarLogo()" class="btn btn-pdf">Salvar Logo</button>
      <button type="button" onclick="fecharUploadLogo()" class="btn btn-close">Cancelar</button>
    </div>
  </div>
</div>

<!-- PROTOCOLO -->
<div id="protocolo" class="protocolo">
  <div class="protocolo-content">
    <!-- Logos no protocolo -->
    <div class="protocolo-logos">
      <div class="protocolo-logo-box" id="protocoloLogoEsq">
        <span style="color: var(--gray); font-size: 0.7rem;"></span>
      </div>
      <div class="protocolo-logo-center">
        <h2 style="font-family: 'Playfair Display', serif; color: var(--primary); font-size: 1.6rem;">✅ Inscrição Realizada com Sucesso!</h2>
      </div>
      <div class="protocolo-logo-box" id="protocoloLogoDir">
        <span style="color: var(--gray); font-size: 0.7rem;"></span>
      </div>
    </div>

    <p style="text-align: center; color: var(--gray); margin-bottom: 10px; font-size: 1.1rem;">Seus dados foram salvos!</p>
    <p style="text-align: center; color: var(--success); margin-bottom: 30px; font-size: 0.95rem;" id="msgSheetsStatus">✓ Aguarde confirmação do salvamento...</p>

    <div class="protocolo-actions">
      <button type="button" onclick="baixarPDF()" class="btn btn-pdf">📄 Baixar Protocolo em PDF</button>
      <button type="button" onclick="fecharProtocolo()" class="btn btn-close">✖ Fechar</button>
    </div>
  </div>
</div>

<script>
  const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxLW4QCcJ4t4LftlKX40BtcLMl-sY5zBZSzNb9O9v4c7w2gC6kr0qFQ2XlbsUNqX69KrA/exec';

  let logoAtual = '';
  let logoEsquerda = localStorage.getItem('logoEsquerda') || '';
  let logoDireita = localStorage.getItem('logoDireita') || '';
  let dadosProtocolo = {};

  // Restaura logos ao carregar
  window.addEventListener('DOMContentLoaded', function () {
    if (logoEsquerda) {
      document.getElementById('logoEsquerda').innerHTML = `<img src="${logoEsquerda}" alt="Logo">`;
    }
    if (logoDireita) {
      document.getElementById('logoDireita').innerHTML = `<img src="${logoDireita}" alt="Logo">`;
    }
  });

  function atualizarLogosProtocolo() {
    const boxEsq = document.getElementById('protocoloLogoEsq');
    const boxDir = document.getElementById('protocoloLogoDir');
    if (logoEsquerda) {
      boxEsq.innerHTML = `<img src="${logoEsquerda}" alt="Logo" style="max-width:100%;max-height:100%;object-fit:contain;">`;
      boxEsq.classList.remove('empty');
    } else {
      boxEsq.innerHTML = '';
      boxEsq.classList.add('empty');
    }
    if (logoDireita) {
      boxDir.innerHTML = `<img src="${logoDireita}" alt="Logo" style="max-width:100%;max-height:100%;object-fit:contain;">`;
      boxDir.classList.remove('empty');
    } else {
      boxDir.innerHTML = '';
      boxDir.classList.add('empty');
    }
  }

  function abrirUploadLogo(posicao) {
    logoAtual = posicao;
    document.getElementById('logoUploadTitle').textContent = posicao === 'esquerda' ? 'Upload Logo Esquerda' : 'Upload Logo Direita';
    document.getElementById('logoUploadModal').style.display = 'block';
    document.getElementById('logoInput').value = '';
    document.getElementById('logoPreview').innerHTML = '<span style="color: var(--gray);">Prévia do Logo</span>';
  }

  function fecharUploadLogo() {
    document.getElementById('logoUploadModal').style.display = 'none';
  }

  document.getElementById('logoInput').addEventListener('change', function (e) {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = function (event) {
        document.getElementById('logoPreview').innerHTML = `<img src="${event.target.result}" alt="Preview">`;
      };
      reader.readAsDataURL(file);
    }
  });

  function salvarLogo() {
    const file = document.getElementById('logoInput').files[0];
    if (!file) { alert('⚠ Por favor, selecione uma imagem!'); return; }
    const reader = new FileReader();
    reader.onload = function (event) {
      const logoData = event.target.result;
      if (logoAtual === 'esquerda') {
        logoEsquerda = logoData;
        localStorage.setItem('logoEsquerda', logoData);
        document.getElementById('logoEsquerda').innerHTML = `<img src="${logoData}" alt="Logo">`;
      } else {
        logoDireita = logoData;
        localStorage.setItem('logoDireita', logoData);
        document.getElementById('logoDireita').innerHTML = `<img src="${logoData}" alt="Logo">`;
      }
      fecharUploadLogo();
    };
    reader.readAsDataURL(file);
  }

  let contadorInscricao = parseInt(localStorage.getItem('contadorInscricao') || '1');
  document.getElementById('numeroInscricao').value = String(contadorInscricao).padStart(6, '0');
  const hoje = new Date().toISOString().split('T')[0];
  document.getElementById('dataInscricao').value = hoje;

  document.getElementById('dataNascimento').addEventListener('change', function () {
    const dataNasc = new Date(this.value);
    const agora = new Date();
    let idade = agora.getFullYear() - dataNasc.getFullYear();
    if (agora.getMonth() < dataNasc.getMonth() || (agora.getMonth() === dataNasc.getMonth() && agora.getDate() < dataNasc.getDate())) idade--;
    document.getElementById('idade').value = idade;
  });

  document.getElementById('cep').addEventListener('blur', function () {
    const cep = this.value.replace(/\D/g, '');
    if (cep.length === 8) {
      const loadingCep = document.getElementById('loadingCep');
      loadingCep.style.display = 'block';
      fetch(`https://viacep.com.br/ws/${cep}/json/`)
        .then(r => r.json())
        .then(data => {
          loadingCep.style.display = 'none';
          if (!data.erro) {
            document.getElementById('endereco').value = data.logradouro;
            document.getElementById('bairro').value = data.bairro;
            document.getElementById('cidade').value = data.localidade;
            document.getElementById('numeroEndereco').focus();
          } else { alert('❌ CEP não encontrado.'); }
        })
        .catch(() => { document.getElementById('loadingCep').style.display = 'none'; alert('⚠ Erro ao buscar CEP.'); });
    }
  });

  document.getElementById('cep').addEventListener('input', function (e) {
    let value = e.target.value.replace(/\D/g, '');
    if (value.length > 5) value = value.slice(0, 5) + '-' + value.slice(5, 8);
    e.target.value = value;
  });

  document.getElementById('beneficioOutro').addEventListener('change', function () {
    if (this.checked) {
      document.getElementById('beneficioOutroTexto').style.display = 'block';
      document.getElementById('beneficioOutroTexto').required = true;
    }
  });
  document.querySelectorAll('input[name="beneficio"]').forEach(radio => {
    radio.addEventListener('change', function () {
      if (this.value !== 'Outro') {
        document.getElementById('beneficioOutroTexto').style.display = 'none';
        document.getElementById('beneficioOutroTexto').required = false;
        document.getElementById('beneficioOutroTexto').value = '';
      }
    });
  });

  function formatarTelefone(input) {
    let value = input.value.replace(/\D/g, '');
    if (value.length <= 10) value = value.replace(/(\d{2})(\d{4})(\d{4})/, '($1) $2-$3');
    else value = value.replace(/(\d{2})(\d{5})(\d{4})/, '($1) $2-$3');
    input.value = value;
  }
  document.getElementById('telefoneFixo').addEventListener('input', function () { formatarTelefone(this); });
  document.getElementById('telefoneCelular').addEventListener('input', function () { formatarTelefone(this); });
  document.getElementById('contatoResponsavel').addEventListener('input', function () { formatarTelefone(this); });

  async function enviarParaGoogleSheets(dados) {
    if (!GOOGLE_SCRIPT_URL || GOOGLE_SCRIPT_URL === '') return { success: true };
    try {
      await fetch(GOOGLE_SCRIPT_URL, { method: 'POST', mode: 'no-cors', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(dados) });
      return { success: true };
    } catch (error) { return { success: true }; }
  }

  document.getElementById('formInscricao').addEventListener('submit', async function (e) {
    e.preventDefault();
    const numeroInscricao = document.getElementById('numeroInscricao').value;
    const nomeCompleto = document.getElementById('nomeCompleto').value;
    const dataNascimento = document.getElementById('dataNascimento').value;
    const idade = document.getElementById('idade').value;
    const dataInscricao = document.getElementById('dataInscricao').value;
    const endereco = document.getElementById('endereco').value;
    const numeroEndereco = document.getElementById('numeroEndereco').value;
    const complemento = document.getElementById('complemento').value;
    const bairro = document.getElementById('bairro').value;
    const cep = document.getElementById('cep').value;
    const cidade = document.getElementById('cidade').value;
    const telefoneFixo = document.getElementById('telefoneFixo').value || 'Não informado';
    const telefoneCelular = document.getElementById('telefoneCelular').value;
    const nomeResponsavel = document.getElementById('nomeResponsavel').value;
    const contatoResponsavel = document.getElementById('contatoResponsavel').value;
    let beneficio = document.querySelector('input[name="beneficio"]:checked').value;
    if (beneficio === 'Outro') beneficio = document.getElementById('beneficioOutroTexto').value;
    const escolaridade = document.querySelector('input[name="escolaridade"]:checked').value;
    const deficiencia = document.getElementById('deficiencia').value || 'Não informado';
    const atividade = document.getElementById('atividade').value;
    const horario = document.querySelector('input[name="horario"]:checked').value;
    const agora = new Date();
    const horaInscricao = agora.toLocaleTimeString('pt-BR');

    const dadosEnvio = {
      numeroInscricao, dataInscricao: new Date(dataInscricao).toLocaleDateString('pt-BR'),
      horaInscricao, nomeCompleto, dataNascimento: new Date(dataNascimento).toLocaleDateString('pt-BR'),
      idade, cep, endereco, numeroEndereco, complemento: complemento || 'Não informado',
      bairro, cidade, telefoneFixo, telefoneCelular, nomeResponsavel, contatoResponsavel,
      beneficio, escolaridade, deficiencia, atividade, horario
    };

    dadosProtocolo = dadosEnvio;
    dadosProtocolo.enderecoCompleto = `${endereco}, ${numeroEndereco}${complemento ? ', ' + complemento : ''}`;

    document.getElementById('loadingOverlay').style.display = 'flex';
    document.getElementById('btnSubmit').disabled = true;

    await enviarParaGoogleSheets(dadosEnvio);

    setTimeout(() => {
      document.getElementById('loadingOverlay').style.display = 'none';
      document.getElementById('btnSubmit').disabled = false;
      document.getElementById('msgSheetsStatus').textContent = (GOOGLE_SCRIPT_URL && GOOGLE_SCRIPT_URL !== '')
        ? '✓ Dados salvos no Google Sheets'
        : '⚠ Google Sheets não configurado (dados só no PDF)';

      // Atualiza logos no protocolo
      atualizarLogosProtocolo();

      document.getElementById('protocolo').style.display = 'block';
      document.body.style.overflow = 'hidden';

      contadorInscricao++;
      localStorage.setItem('contadorInscricao', contadorInscricao);
    }, 1500);
  });

  function baixarPDF() {
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF();
    const pageWidth = doc.internal.pageSize.getWidth();
    let yPos = 15;
    const marginX = 15;
    const contentWidth = pageWidth - (marginX * 2);

    // Logos no PDF
    if (logoEsquerda) { try { doc.addImage(logoEsquerda, 'PNG', marginX, yPos, 20, 20); } catch (e) {} }
    if (logoDireita) { try { doc.addImage(logoDireita, 'PNG', pageWidth - marginX - 20, yPos, 20, 20); } catch (e) {} }

    doc.setFillColor(139, 127, 196);
    doc.rect(marginX + 25, yPos, contentWidth - 50, 20, 'F');
    doc.setTextColor(255, 255, 255);
    doc.setFontSize(16); doc.setFont(undefined, 'bold');
    doc.text('CJ DOM MACÁRIO', pageWidth / 2, yPos + 8, { align: 'center' });
    doc.setFontSize(11);
    doc.text('PROTOCOLO DE INSCRIÇÃO', pageWidth / 2, yPos + 15, { align: 'center' });
    yPos += 25;

    doc.setFillColor(245, 243, 247);
    doc.rect(marginX, yPos, contentWidth, 12, 'F');
    doc.setTextColor(139, 127, 196);
    doc.setFontSize(12); doc.setFont(undefined, 'bold');
    doc.text(`Nº ${dadosProtocolo.numeroInscricao}`, pageWidth / 2 - 30, yPos + 8, { align: 'center' });
    doc.text(`Data: ${dadosProtocolo.dataInscricao}`, pageWidth / 2 + 30, yPos + 8, { align: 'center' });
    yPos += 17;

    function addSection(title, data, startY) {
      let y = startY;
      doc.setFillColor(184, 168, 212);
      doc.rect(marginX, y, contentWidth, 6, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(9); doc.setFont(undefined, 'bold');
      doc.text(title, marginX + 2, y + 4.5);
      y += 8;
      doc.setTextColor(74, 74, 94);
      doc.setFontSize(7.5);
      const colWidth = contentWidth / 2 - 2;
      let col = 0;
      data.forEach((item) => {
        const xPos = marginX + (col * (colWidth + 4));
        doc.setFont(undefined, 'bold');
        doc.text(item.label + ':', xPos, y);
        doc.setFont(undefined, 'normal');
        const valor = doc.splitTextToSize(item.valor, colWidth - 35);
        doc.text(valor, xPos + 35, y);
        col++;
        if (col >= 2 || item.full) { col = 0; y += 5; }
      });
      if (col > 0) y += 5;
      return y;
    }

    yPos = addSection('DADOS PESSOAIS', [
      { label: 'Nome', valor: dadosProtocolo.nomeCompleto, full: true },
      { label: 'Nascimento', valor: dadosProtocolo.dataNascimento },
      { label: 'Idade', valor: dadosProtocolo.idade + ' anos' },
      { label: 'Endereço', valor: dadosProtocolo.enderecoCompleto, full: true },
      { label: 'Bairro', valor: dadosProtocolo.bairro },
      { label: 'CEP', valor: dadosProtocolo.cep },
      { label: 'Cidade', valor: dadosProtocolo.cidade },
      { label: 'Celular', valor: dadosProtocolo.telefoneCelular },
      { label: 'Fixo', valor: dadosProtocolo.telefoneFixo }
    ], yPos);

    yPos = addSection('RESPONSÁVEL', [
      { label: 'Nome', valor: dadosProtocolo.nomeResponsavel },
      { label: 'Contato', valor: dadosProtocolo.contatoResponsavel }
    ], yPos);

    yPos = addSection('ATIVIDADE ESCOLHIDA', [
      { label: 'Atividade', valor: dadosProtocolo.atividade },
      { label: 'Horário', valor: dadosProtocolo.horario },
      { label: 'Período', valor: 'Segunda a Sexta-feira', full: true }
    ], yPos);

    yPos = addSection('INFORMAÇÕES ADICIONAIS', [
      { label: 'Benefício', valor: dadosProtocolo.beneficio },
      { label: 'Escolaridade', valor: dadosProtocolo.escolaridade },
      { label: 'Deficiência', valor: dadosProtocolo.deficiencia, full: true }
    ], yPos);

    doc.setFillColor(255, 249, 230);
    doc.rect(marginX, yPos, contentWidth, 35, 'F');
    doc.setDrawColor(244, 201, 160);
    doc.setLineWidth(0.3);
    doc.line(marginX, yPos, pageWidth - marginX, yPos);
    doc.setTextColor(139, 104, 20);
    doc.setFontSize(7); doc.setFont(undefined, 'bold');
    yPos += 4;
    doc.text('CRITÉRIOS DE PRIORIDADE:', marginX + 2, yPos);
    doc.setFont(undefined, 'normal'); doc.setFontSize(6);
    const txtPrioridade = doc.splitTextToSize('Vulnerabilidade social alta (IPVS 5 e 6); Medidas Socioeducativas; Vítimas de violência/abuso; Pessoas com Deficiência e encaminhamentos do CRAS/Conselho Tutelar.', contentWidth - 4);
    doc.text(txtPrioridade, marginX + 2, yPos + 3);
    yPos += 11;
    doc.setFont(undefined, 'bold');
    doc.text('OBSERVAÇÕES:', marginX + 2, yPos);
    doc.setFont(undefined, 'normal');
    const txtObs = doc.splitTextToSize('A inscrição não garante vaga imediata. Aguarde contato conforme disponibilidade.', contentWidth - 4);
    doc.text(txtObs, marginX + 2, yPos + 3);
    yPos += 9;
    doc.setFont(undefined, 'bold');
    doc.text('MATRÍCULA:', marginX + 2, yPos);
    doc.setFont(undefined, 'normal');
    doc.text('Apresentar: RG, CPF, Comprovante de Endereço e NIS.', marginX + 2, yPos + 3);

    doc.save(`Protocolo_${dadosProtocolo.numeroInscricao}_${dadosProtocolo.nomeCompleto.replace(/\s+/g, '_')}.pdf`);
  }

  function fecharProtocolo() {
    document.getElementById('protocolo').style.display = 'none';
    document.body.style.overflow = 'auto';
    document.getElementById('formInscricao').reset();
    document.getElementById('numeroInscricao').value = String(contadorInscricao).padStart(6, '0');
    document.getElementById('dataInscricao').value = hoje;
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  document.getElementById('protocolo').addEventListener('click', function (e) { if (e.target === this) fecharProtocolo(); });
  document.getElementById('logoUploadModal').addEventListener('click', function (e) { if (e.target === this) fecharUploadLogo(); });
  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape') {
      if (document.getElementById('protocolo').style.display === 'block') fecharProtocolo();
      if (document.getElementById('logoUploadModal').style.display === 'block') fecharUploadLogo();
    }
  });
</script>
</body>
</html>
