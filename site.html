<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CodeStudy — Aprenda Programação</title>
<style>
  /* ===== reset básico ===== */
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --bg: #0a0e27;
    --bg-2: #12172f;
    --primary: #6c5ce7;
    --secondary: #00d2ff;
    --accent: #ff6b9d;
    --green: #00ff88;
    --text: #e6e9f5;
    --muted: #8b92b8;
  }

  body {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    min-height: 100vh;
  }

  /* ===== fundo animado com bolhas ===== */
  .bg-anim {
    position: fixed;
    inset: 0;
    z-index: -1;
    overflow: hidden;
    background: radial-gradient(circle at 20% 50%, #1a1040 0%, var(--bg) 60%);
  }
  .blob {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.35;
    animation: float 18s infinite ease-in-out;
  }
  .blob:nth-child(1) { width: 400px; height: 400px; background: var(--primary); top: -100px; left: -100px; }
  .blob:nth-child(2) { width: 350px; height: 350px; background: var(--secondary); bottom: -100px; right: -100px; animation-delay: -6s; }
  .blob:nth-child(3) { width: 300px; height: 300px; background: var(--accent); top: 40%; left: 50%; animation-delay: -12s; }

  @keyframes float {
    0%, 100% { transform: translate(0, 0) scale(1); }
    33% { transform: translate(60px, -40px) scale(1.1); }
    66% { transform: translate(-40px, 60px) scale(0.9); }
  }

  /* ===== header ===== */
  header {
    position: sticky;
    top: 0;
    z-index: 100;
    padding: 18px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    backdrop-filter: blur(14px);
    background: rgba(10, 14, 39, 0.7);
    border-bottom: 1px solid rgba(108, 92, 231, 0.2);
  }
  .logo {
    font-size: 1.4rem;
    font-weight: 800;
    letter-spacing: -0.5px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .logo span {
    background: linear-gradient(135deg, var(--primary), var(--secondary));
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .logo-icon {
    width: 32px; height: 32px;
    background: linear-gradient(135deg, var(--primary), var(--secondary));
    border-radius: 8px;
    display: grid;
    place-items: center;
    font-size: 1rem;
    animation: spin 6s linear infinite;
  }
  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .progress-badge {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.85rem;
    color: var(--muted);
  }
  .progress-bar-mini {
    width: 120px; height: 6px;
    background: rgba(255,255,255,0.1);
    border-radius: 100px;
    overflow: hidden;
  }
  .progress-bar-mini > div {
    height: 100%;
    background: linear-gradient(90deg, var(--primary), var(--green));
    width: 0%;
    transition: width 0.6s ease;
  }

  /* ===== hero ===== */
  .hero {
    text-align: center;
    padding: 90px 20px 60px;
  }
  .hero h1 {
    font-size: clamp(2rem, 6vw, 4rem);
    font-weight: 900;
    letter-spacing: -2px;
    line-height: 1.1;
    margin-bottom: 20px;
  }
  .hero h1 .gradient {
    background: linear-gradient(135deg, var(--primary), var(--secondary), var(--accent));
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    background-size: 200% 200%;
    animation: shine 4s ease infinite;
  }
  @keyframes shine {
    0%, 100% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
  }

  .typewriter {
    font-size: clamp(1rem, 2.5vw, 1.4rem);
    color: var(--muted);
    height: 2em;
    margin-bottom: 30px;
  }
  .typewriter .cursor {
    display: inline-block;
    width: 3px;
    height: 1em;
    background: var(--green);
    margin-left: 3px;
    vertical-align: middle;
    animation: blink 0.8s steps(2) infinite;
  }
  @keyframes blink {
    50% { opacity: 0; }
  }

  .cta-btn {
    display: inline-block;
    padding: 14px 32px;
    border-radius: 100px;
    background: linear-gradient(135deg, var(--primary), var(--secondary));
    color: white;
    text-decoration: none;
    font-weight: 700;
    font-size: 1rem;
    border: none;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 8px 30px rgba(108, 92, 231, 0.4);
  }
  .cta-btn:hover {
    transform: translateY(-3px) scale(1.03);
    box-shadow: 0 15px 40px rgba(108, 92, 231, 0.6);
  }

  /* ===== seções ===== */
  section {
    padding: 60px 40px;
    max-width: 1200px;
    margin: 0 auto;
  }
  .section-title {
    font-size: 2rem;
    font-weight: 800;
    margin-bottom: 8px;
    letter-spacing: -1px;
  }
  .section-subtitle {
    color: var(--muted);
    margin-bottom: 40px;
  }

  /* ===== cards de linguagens ===== */
  .langs-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 22px;
  }
  .lang-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 18px;
    padding: 26px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, border-color 0.3s;
  }
  .lang-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(108,92,231,0.25), transparent 60%);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .lang-card:hover::before { opacity: 1; }
  .lang-card:hover {
    transform: translateY(-6px);
    border-color: rgba(108, 92, 231, 0.5);
  }
  .lang-icon {
    font-size: 2.6rem;
    margin-bottom: 12px;
    display: inline-block;
  }
  .lang-card:hover .lang-icon {
    animation: bounce 0.6s ease;
  }
  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }
  .lang-name {
    font-size: 1.2rem;
    font-weight: 700;
    margin-bottom: 6px;
  }
  .lang-desc {
    font-size: 0.88rem;
    color: var(--muted);
    line-height: 1.5;
    margin-bottom: 14px;
  }
  .lang-tag {
    display: inline-block;
    padding: 4px 10px;
    background: rgba(108, 92, 231, 0.2);
    color: #a99bff;
    border-radius: 100px;
    font-size: 0.72rem;
    font-weight: 600;
    margin-right: 6px;
  }

  /* ===== modal ===== */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    backdrop-filter: blur(6px);
    display: grid;
    place-items: center;
    z-index: 1000;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
    padding: 20px;
  }
  .modal-overlay.active {
    opacity: 1;
    pointer-events: auto;
  }
  .modal {
    background: var(--bg-2);
    border: 1px solid rgba(108, 92, 231, 0.4);
    border-radius: 22px;
    max-width: 640px;
    width: 100%;
    max-height: 85vh;
    overflow-y: auto;
    padding: 36px;
    transform: scale(0.9) translateY(20px);
    transition: transform 0.3s;
  }
  .modal-overlay.active .modal {
    transform: scale(1) translateY(0);
  }
  .modal-close {
    float: right;
    background: rgba(255,255,255,0.1);
    border: none;
    color: var(--text);
    width: 34px; height: 34px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.2rem;
    transition: background 0.2s;
  }
  .modal-close:hover { background: var(--accent); }
  .modal h2 {
    font-size: 1.8rem;
    margin-bottom: 6px;
  }
  .modal .subtitle {
    color: var(--muted);
    margin-bottom: 22px;
  }
  .modal h3 {
    font-size: 1rem;
    margin: 20px 0 8px;
    color: var(--secondary);
  }
  .modal p, .modal li {
    color: #c5cae0;
    line-height: 1.7;
    font-size: 0.92rem;
  }
  .modal ul { padding-left: 20px; }
  .modal code {
    background: rgba(0,0,0,0.4);
    padding: 2px 6px;
    border-radius: 4px;
    font-family: 'Courier New', monospace;
    color: var(--green);
    font-size: 0.88em;
  }
  .code-block {
    background: #05081a;
    border-radius: 12px;
    padding: 18px;
    font-family: 'Courier New', monospace;
    font-size: 0.85rem;
    color: #d4d8f0;
    margin: 12px 0;
    border-left: 3px solid var(--primary);
    overflow-x: auto;
  }
  .code-block .kw { color: #ff79c6; }
  .code-block .str { color: #f1fa8c; }
  .code-block .fn { color: #8be9fd; }
  .code-block .num { color: #bd93f9; }
  .code-block .cm { color: #6272a4; font-style: italic; }

  /* ===== flashcards ===== */
  .flashcard-area {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }
  .flashcard {
    width: 100%;
    max-width: 500px;
    height: 240px;
    perspective: 1200px;
    cursor: pointer;
  }
  .flashcard-inner {
    position: relative;
    width: 100%;
    height: 100%;
    transition: transform 0.7s;
    transform-style: preserve-3d;
  }
  .flashcard.flipped .flashcard-inner {
    transform: rotateY(180deg);
  }
  .flashcard-face {
    position: absolute;
    inset: 0;
    backface-visibility: hidden;
    border-radius: 18px;
    display: grid;
    place-items: center;
    padding: 30px;
    text-align: center;
    font-size: 1.15rem;
    font-weight: 600;
    border: 1px solid rgba(108, 92, 231, 0.4);
  }
  .flashcard-front {
    background: linear-gradient(135deg, rgba(108, 92, 231, 0.25), rgba(0, 210, 255, 0.15));
  }
  .flashcard-back {
    background: linear-gradient(135deg, rgba(0, 255, 136, 0.2), rgba(108, 92, 231, 0.25));
    transform: rotateY(180deg);
    font-weight: 400;
    font-size: 0.95rem;
    line-height: 1.6;
  }
  .flashcard-hint {
    color: var(--muted);
    font-size: 0.8rem;
    margin-top: -10px;
  }
  .flashcard-controls {
    display: flex;
    gap: 12px;
  }
  .btn-small {
    padding: 10px 22px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.15);
    color: var(--text);
    border-radius: 100px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.85rem;
    transition: all 0.2s;
  }
  .btn-small:hover {
    background: var(--primary);
    border-color: var(--primary);
    transform: translateY(-2px);
  }

  /* ===== quiz ===== */
  .quiz-container {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 20px;
    padding: 34px;
    max-width: 700px;
    margin: 0 auto;
  }
  .quiz-question {
    font-size: 1.15rem;
    font-weight: 700;
    margin-bottom: 22px;
    line-height: 1.5;
  }
  .quiz-options {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .quiz-option {
    padding: 14px 20px;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 0.95rem;
  }
  .quiz-option:hover {
    background: rgba(108, 92, 231, 0.15);
    border-color: var(--primary);
    transform: translateX(4px);
  }
  .quiz-option.correct {
    background: rgba(0, 255, 136, 0.2);
    border-color: var(--green);
    animation: pulse-correct 0.5s;
  }
  .quiz-option.wrong {
    background: rgba(255, 100, 100, 0.2);
    border-color: #ff6464;
    animation: shake 0.4s;
  }
  @keyframes pulse-correct {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.02); }
  }
  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-8px); }
    75% { transform: translateX(8px); }
  }
  .quiz-feedback {
    margin-top: 18px;
    padding: 14px;
    border-radius: 12px;
    font-size: 0.9rem;
    display: none;
  }
  .quiz-feedback.show { display: block; animation: fadeIn 0.3s; }
  .quiz-feedback.ok { background: rgba(0, 255, 136, 0.15); color: var(--green); }
  .quiz-feedback.nok { background: rgba(255, 100, 100, 0.15); color: #ff8080; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }

  /* ===== animação de entrada ao rolar ===== */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.8s, transform 0.8s;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ===== footer ===== */
  footer {
    text-align: center;
    padding: 40px;
    color: var(--muted);
    font-size: 0.85rem;
    border-top: 1px solid rgba(255,255,255,0.06);
    margin-top: 60px;
  }

  /* ===== responsivo ===== */
  @media (max-width: 600px) {
    header { padding: 14px 20px; }
    section { padding: 40px 20px; }
    .progress-badge { display: none; }
    .modal { padding: 24px; }
  }
</style>
</head>
<body>

<!-- fundo animado -->
<div class="bg-anim">
  <div class="blob"></div>
  <div class="blob"></div>
  <div class="blob"></div>
</div>

<!-- header -->
<header>
  <div class="logo">
    <div class="logo-icon">⚡</div>
    Code<span>Study</span>
  </div>
  <div class="progress-badge">
    <span>Progresso</span>
    <div class="progress-bar-mini"><div id="progressFill"></div></div>
    <span id="progressText">0%</span>
  </div>
</header>

<!-- hero -->
<div class="hero">
  <h1>Aprenda <span class="gradient">programação</span><br>de um jeito que gruda.</h1>
  <div class="typewriter">
    <span id="typed"></span><span class="cursor"></span>
  </div>
  <button class="cta-btn" onclick="document.getElementById('langs').scrollIntoView({behavior:'smooth'})">
    Começar agora 🚀
  </button>
</div>

<!-- seção linguagens -->
<section id="langs">
  <h2 class="section-title reveal">Linguagens pra explorar</h2>
  <p class="section-subtitle reveal">Clique em qualquer uma pra ver detalhes, exemplos de código e pra que serve.</p>
  <div class="langs-grid" id="langsGrid"></div>
</section>

<!-- seção flashcards -->
<section id="flashcards">
  <h2 class="section-title reveal">Flashcards de revisão</h2>
  <p class="section-subtitle reveal">Clique no card pra virar. Memorize os conceitos principais.</p>
  <div class="flashcard-area reveal">
    <div class="flashcard" id="flashcard">
      <div class="flashcard-inner">
        <div class="flashcard-face flashcard-front" id="fcFront">Clique em "Virar" pra começar</div>
        <div class="flashcard-face flashcard-back" id="fcBack"></div>
      </div>
    </div>
    <p class="flashcard-hint">Card <span id="fcCounter">1</span> de <span id="fcTotal">0</span></p>
    <div class="flashcard-controls">
      <button class="btn-small" onclick="prevFlashcard()">← Anterior</button>
      <button class="btn-small" onclick="flipFlashcard()">Virar</button>
      <button class="btn-small" onclick="nextFlashcard()">Próximo →</button>
    </div>
  </div>
</section>

<!-- seção quiz -->
<section id="quiz">
  <h2 class="section-title reveal">Teste seus conhecimentos</h2>
  <p class="section-subtitle reveal">Responda e veja se acertou na hora.</p>
  <div class="quiz-container reveal" id="quizContainer">
    <div class="quiz-question" id="quizQuestion"></div>
    <div class="quiz-options" id="quizOptions"></div>
    <div class="quiz-feedback" id="quizFeedback"></div>
    <button class="btn-small" style="margin-top:20px" onclick="nextQuiz()" id="quizNext" hidden>Próxima pergunta →</button>
  </div>
</section>

<!-- modal -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modalContent"></div>
</div>

<footer>
  Feito com 💜 pra estudar programação · CodeStudy © 2025
</footer>

<script>
/* ========== DADOS ========== */
const LINGUAGENS = [
  {
    id: 'js', nome: 'JavaScript', icone: '🟨', tags: ['Web', 'Front-end', 'Back-end'],
    desc: 'A linguagem da web. Roda no navegador e com Node.js também no servidor.',
    sobre: 'JavaScript é a única linguagem que roda nativamente em navegadores. Com ela você cria páginas interativas, aplicações web inteiras, APIs com Node.js, apps mobile com React Native e até games.',
    usos: ['Sites interativos', 'APIs e servidores (Node.js)', 'Apps mobile (React Native)', 'Games no navegador'],
    codigo: '<span class="kw">const</span> saudacao = <span class="str">"Olá"</span>;\n<span class="kw">function</span> <span class="fn">cumprimentar</span>(nome) {\n  <span class="kw">return</span> <span class="str">`${saudacao}, ${nome}!`</span>;\n}\nconsole.<span class="fn">log</span>(<span class="fn">cumprimentar</span>(<span class="str">"Mundo"</span>));'
  },
  {
    id: 'py', nome: 'Python', icone: '🐍', tags: ['Back-end', 'IA', 'Dados'],
    desc: 'Sintaxe limpa e legível. É a queridinha da ciência de dados e IA.',
    sobre: 'Python foi criada com foco em legibilidade. Hoje é a linguagem nº 1 pra machine learning, análise de dados, automação de tarefas e também roda ótimos servidores web.',
    usos: ['Inteligência Artificial', 'Análise de dados', 'Automação', 'Back-end (Django/Flask)'],
    codigo: '<span class="kw">def</span> <span class="fn">cumprimentar</span>(nome):\n    <span class="kw">return</span> <span class="str">f"Olá, {nome}!"</span>\n\n<span class="fn">print</span>(<span class="fn">cumprimentar</span>(<span class="str">"Mundo"</span>))'
  },
  {
    id: 'java', nome: 'Java', icone: '☕', tags: ['Back-end', 'Android'],
    desc: 'Robusta e usada em bancos, empresas grandes e Android.',
    sobre: 'Java é uma das linguagens mais usadas no mundo corporativo. Com "escreva uma vez, rode em qualquer lugar", domina o back-end de bancos e é base histórica do Android.',
    usos: ['Sistemas corporativos', 'Back-end (Spring)', 'Aplicativos Android', 'Big Data (Hadoop)'],
    codigo: '<span class="kw">public class</span> <span class="fn">Main</span> {\n  <span class="kw">public static void</span> <span class="fn">main</span>(String[] args) {\n    System.out.<span class="fn">println</span>(<span class="str">"Olá, Mundo!"</span>);\n  }\n}'
  },
  {
    id: 'cpp', nome: 'C++', icone: '⚙️', tags: ['Games', 'Sistemas'],
    desc: 'Alta performance. Motores de jogos, sistemas operacionais.',
    sobre: 'C++ é usada onde performance importa: motores de jogos (Unreal Engine), sistemas operacionais, softwares de simulação, navegadores e bibliotecas de alto desempenho.',
    usos: ['Motores de jogos', 'Sistemas operacionais', 'Softwares gráficos', 'Trading de alta frequência'],
    codigo: '<span class="kw">#include</span> <span class="str">&lt;iostream&gt;</span>\n<span class="kw">using namespace</span> std;\n\n<span class="kw">int</span> <span class="fn">main</span>() {\n  cout &lt;&lt; <span class="str">"Olá, Mundo!"</span>;\n  <span class="kw">return</span> <span class="num">0</span>;\n}'
  },
  {
    id: 'go', nome: 'Go', icone: '🐹', tags: ['Back-end', 'Cloud'],
    desc: 'Simples, rápida e feita pro mundo moderno de nuvem e microsserviços.',
    sobre: 'Go foi criada pelo Google pra ser simples e eficiente. Domina a infraestrutura em nuvem (Docker e Kubernetes foram escritos em Go) e é ótima pra APIs e concorrência.',
    usos: ['APIs de alta performance', 'Cloud e DevOps', 'Microsserviços', 'Ferramentas de infraestrutura'],
    codigo: '<span class="kw">package</span> main\n\n<span class="kw">import</span> <span class="str">"fmt"</span>\n\n<span class="kw">func</span> <span class="fn">main</span>() {\n  fmt.<span class="fn">Println</span>(<span class="str">"Olá, Mundo!"</span>)\n}'
  },
  {
    id: 'rust', nome: 'Rust', icone: '🦀', tags: ['Sistemas', 'Segurança'],
    desc: 'Tão rápida quanto C, mas com segurança de memória garantida.',
    sobre: 'Rust é famosa por evitar bugs de memória em tempo de compilação. Adotada pela Microsoft, Google e Mozilla em sistemas críticos. Elegida várias vezes a linguagem mais amada.',
    usos: ['Sistemas críticos', 'WebAssembly', 'Blockchain', 'Ferramentas de CLI'],
    codigo: '<span class="kw">fn</span> <span class="fn">main</span>() {\n  <span class="kw">let</span> nome = <span class="str">"Mundo"</span>;\n  <span class="fn">println!</span>(<span class="str">"Olá, {}!"</span>, nome);\n}'
  }
];

const FLASHCARDS = [
  { frente: 'O que é uma variável?', verso: 'Um espaço na memória com um nome, que guarda um valor que pode mudar durante o programa. Ex: <code>let idade = 25;</code>' },
  { frente: 'Diferença entre <code>let</code>, <code>const</code> e <code>var</code>?', verso: '<code>const</code>: valor não pode ser reatribuído. <code>let</code>: pode reatribuir. <code>var</code>: jeito antigo, tem escopo estranho (evite).' },
  { frente: 'O que é uma função?', verso: 'Um bloco de código que executa uma tarefa. Recebe parâmetros e pode retornar um valor. Ex: <code>function somar(a, b) { return a + b; }</code>' },
  { frente: 'O que é um array?', verso: 'Uma lista ordenada de valores. Acessa-se pela posição (índice), começando do 0. Ex: <code>[10, 20, 30]</code>' },
  { frente: 'O que é um loop (for)?', verso: 'Repete um bloco de código várias vezes. Ex: <code>for (let i = 0; i < 10; i++) { ... }</code> executa 10 vezes.' },
  { frente: 'O que é orientação a objetos?', verso: 'Paradigma onde organizamos o código em <strong>classes</strong> (modelos) que geram <strong>objetos</strong> (instâncias). Cada objeto tem atributos (dados) e métodos (ações).' },
  { frente: 'O que é herança?', verso: 'Quando uma classe "filha" herda atributos e métodos da classe "mãe". Serve pra reaproveitar código. Ex: <code>class Cachorro extends Animal</code>' },
  { frente: 'O que é polimorfismo?', verso: 'A capacidade de objetos de classes diferentes responderem ao mesmo método de formas diferentes. Mesmo nome, comportamentos distintos.' }
];

const QUIZ = [
  {
    q: 'Qual dessas linguagens é a principal do front-end web?',
    ops: ['Python', 'JavaScript', 'Java', 'C++'],
    correta: 1,
    exp: 'JavaScript é a única linguagem que roda nativamente em navegadores. HTML e CSS não são linguagens de programação.'
  },
  {
    q: 'O que a palavra-chave <code>const</code> faz em JavaScript?',
    ops: [
      'Deixa a variável global',
      'Impede reatribuição do valor',
      'Cria uma função',
      'Transforma em texto'
    ],
    correta: 1,
    exp: '<code>const</code> cria uma constante: o valor não pode ser reatribuído depois. (Mas objetos/arrays ainda podem ter conteúdo alterado.)'
  },
  {
    q: 'Qual linguagem foi criada pelo Google e é muito usada em cloud?',
    ops: ['Go', 'Rust', 'Ruby', 'Swift'],
    correta: 0,
    exp: 'Go (Golang) foi criada pelo Google em 2009. Docker e Kubernetes foram escritos nela.'
  },
  {
    q: 'O que é herança em programação orientada a objetos?',
    ops: [
      'Um bug comum em sistemas',
      'Copiar o código de outro projeto',
      'Quando uma classe filha reaproveita atributos/métodos da mãe',
      'Um tipo de variável'
    ],
    correta: 2,
    exp: 'Herança permite que uma classe filha estenda uma classe mãe, herdando seus atributos e métodos e podendo sobrescrevê-los.'
  },
  {
    q: 'Qual linguagem é mais usada em Inteligência Artificial e ciência de dados?',
    ops: ['Java', 'PHP', 'Python', 'C#'],
    correta: 2,
    exp: 'Python domina IA com bibliotecas como TensorFlow, PyTorch, Pandas e Scikit-learn.'
  }
];

/* ========== ESTADO ========== */
let visto = JSON.parse(localStorage.getItem('codestudy_visto') || '[]');
let flashIndex = 0;
let quizIndex = 0;
let quizRespondido = false;

/* ========== TYPEWRITER ========== */
const frases = [
  'console.log("Olá, mundo!")',
  'print("Olá, mundo!")',
  'System.out.println("Olá, mundo!");',
  'fmt.Println("Olá, mundo!")',
  'println!("Olá, mundo!");'
];
let fIdx = 0, cIdx = 0, apagando = false;
function typeWriter() {
  const frase = frases[fIdx];
  const el = document.getElementById('typed');
  if (!apagando) {
    el.textContent = frase.substring(0, cIdx + 1);
    cIdx++;
    if (cIdx === frase.length) {
      apagando = true;
      setTimeout(typeWriter, 1800);
      return;
    }
  } else {
    el.textContent = frase.substring(0, cIdx - 1);
    cIdx--;
    if (cIdx === 0) {
      apagando = false;
      fIdx = (fIdx + 1) % frases.length;
    }
  }
  setTimeout(typeWriter, apagando ? 40 : 80);
}
typeWriter();

/* ========== CARDS DE LINGUAGEM ========== */
function renderCards() {
  const grid = document.getElementById('langsGrid');
  grid.innerHTML = LINGUAGENS.map(l => `
    <div class="lang-card reveal" data-id="${l.id}">
      <div class="lang-icon">${l.icone}</div>
      <div class="lang-name">${l.nome}</div>
      <div class="lang-desc">${l.desc}</div>
      <div>${l.tags.map(t => `<span class="lang-tag">${t}</span>`).join('')}</div>
    </div>
  `).join('');

  grid.querySelectorAll('.lang-card').forEach(card => {
    card.addEventListener('mousemove', e => {
      const r = card.getBoundingClientRect();
      card.style.setProperty('--mx', (e.clientX - r.left) + 'px');
      card.style.setProperty('--my', (e.clientY - r.top) + 'px');
    });
    card.addEventListener('click', () => abrirModal(card.dataset.id));
  });

  aplicarReveal();
}

/* ========== MODAL ========== */
function abrirModal(id) {
  const l = LINGUAGENS.find(x => x.id === id);
  if (!l) return;
  if (!visto.includes(id)) {
    visto.push(id);
    localStorage.setItem('codestudy_visto', JSON.stringify(visto));
    atualizarProgresso();
  }
  const modal = document.getElementById('modalContent');
  modal.innerHTML = `
    <button class="modal-close" onclick="fecharModal()">✕</button>
    <h2>${l.icone} ${l.nome}</h2>
    <p class="subtitle">${l.desc}</p>
    <h3>Sobre a linguagem</h3>
    <p>${l.sobre}</p>
    <h3>Pra que é usada</h3>
    <ul>${l.usos.map(u => `<li>${u}</li>`).join('')}</ul>
    <h3>Exemplo de código</h3>
    <div class="code-block">${l.codigo.replace(/\n/g, '<br>').replace(/ /g, '&nbsp;')}</div>
  `;
  document.getElementById('modalOverlay').classList.add('active');
}
function fecharModal() {
  document.getElementById('modalOverlay').classList.remove('active');
}
document.getElementById('modalOverlay').addEventListener('click', e => {
  if (e.target.id === 'modalOverlay') fecharModal();
});
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') fecharModal();
});

/* ========== PROGRESSO ========== */
function atualizarProgresso() {
  const total = LINGUAGENS.length;
  const pct = Math.round((visto.length / total) * 100);
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressText').textContent = pct + '%';
}

/* ========== FLASHCARDS ========== */
function renderFlashcard() {
  const f = FLASHCARDS[flashIndex];
  document.getElementById('fcFront').innerHTML = f.frente;
  document.getElementById('fcBack').innerHTML = f.verso;
  document.getElementById('fcCounter').textContent = flashIndex + 1;
  document.getElementById('fcTotal').textContent = FLASHCARDS.length;
  document.getElementById('flashcard').classList.remove('flipped');
}
function flipFlashcard() {
  document.getElementById('flashcard').classList.toggle('flipped');
}
function nextFlashcard() {
  flashIndex = (flashIndex + 1) % FLASHCARDS.length;
  renderFlashcard();
}
function prevFlashcard() {
  flashIndex = (flashIndex - 1 + FLASHCARDS.length) % FLASHCARDS.length;
  renderFlashcard();
}
document.getElementById('flashcard').addEventListener('click', flipFlashcard);

/* ========== QUIZ ========== */
function renderQuiz() {
  quizRespondido = false;
  const q = QUIZ[quizIndex];
  document.getElementById('quizQuestion').innerHTML = q.q;
  const opsEl = document.getElementById('quizOptions');
  opsEl.innerHTML = q.ops.map((op, i) =>
    `<div class="quiz-option" data-i="${i}">${op}</div>`
  ).join('');
  document.getElementById('quizFeedback').className = 'quiz-feedback';
  document.getElementById('quizFeedback').textContent = '';
  document.getElementById('quizNext').hidden = true;

  opsEl.querySelectorAll('.quiz-option').forEach(el => {
    el.addEventListener('click', () => responderQuiz(parseInt(el.dataset.i), el));
  });
}
function responderQuiz(i, el) {
  if (quizRespondido) return;
  quizRespondido = true;
  const q = QUIZ[quizIndex];
  const fb = document.getElementById('quizFeedback');
  document.querySelectorAll('.quiz-option').forEach(o => o.style.pointerEvents = 'none');

  if (i === q.correta) {
    el.classList.add('correct');
    fb.className = 'quiz-feedback show ok';
    fb.innerHTML = '✅ Acertou! ' + q.exp;
  } else {
    el.classList.add('wrong');
    document.querySelector(`.quiz-option[data-i="${q.correta}"]`).classList.add('correct');
    fb.className = 'quiz-feedback show nok';
    fb.innerHTML = '❌ Errou. ' + q.exp;
  }
  document.getElementById('quizNext').hidden = false;
  document.getElementById('quizNext').textContent =
    quizIndex === QUIZ.length - 1 ? '🔄 Recomeçar quiz' : 'Próxima pergunta →';
}
function nextQuiz() {
  quizIndex = (quizIndex + 1) % QUIZ.length;
  renderQuiz();
}

/* ========== ANIMAÇÃO AO ROLAR ========== */
function aplicarReveal() {
  const els = document.querySelectorAll('.reveal:not(.visible)');
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        obs.unobserve(e.target);
      }
    });
  }, { threshold: 0.1 });
  els.forEach(el => obs.observe(el));
}

/* ========== INICIAR ========== */
renderCards();
renderFlashcard();
renderQuiz();
atualizarProgresso();
aplicarReveal();
</script>
</body>
</html>
