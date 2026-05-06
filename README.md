<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Salman Mangalgiri | Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}body{ background:#050816; color:white; overflow-x:hidden; }

html{ scroll-behavior:smooth; }

header{ min-height:100vh; background:linear-gradient(135deg,#050816,#0f172a,#111827); display:flex; justify-content:center; align-items:center; position:relative; overflow:hidden; }

header::before{ content:''; position:absolute; width:600px; height:600px; background:radial-gradient(circle,#7c3aed55,transparent 70%); top:-200px; right:-100px; }

header::after{ content:''; position:absolute; width:500px; height:500px; background:radial-gradient(circle,#06b6d455,transparent 70%); bottom:-150px; left:-100px; }

.hero{ text-align:center; z-index:2; padding:20px; }

.hero h1{ font-size:4rem; font-weight:800; background:linear-gradient(to right,#60a5fa,#a855f7); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }

.hero h2{ font-size:1.5rem; margin-top:15px; color:#cbd5e1; font-weight:400; }

.hero p{ max-width:700px; margin:25px auto; color:#94a3b8; line-height:1.8; }

.btns{ display:flex; justify-content:center; gap:20px; flex-wrap:wrap; }

.btn{ padding:14px 30px; border-radius:50px; text-decoration:none; color:white; font-weight:600; transition:0.4s ease; }

.primary{ background:linear-gradient(to right,#2563eb,#7c3aed); }

.secondary{ border:1px solid #475569; }

.btn:hover{ transform:translateY(-5px) scale(1.03); }

nav{ position:fixed; top:0; width:100%; padding:20px 8%; display:flex; justify-content:space-between; align-items:center; background:rgba(0,0,0,0.3); backdrop-filter:blur(10px); z-index:999; }

nav h1{ font-size:1.4rem; color:white; }

nav ul{ display:flex; gap:25px; list-style:none; }

nav a{ color:#cbd5e1; text-decoration:none; transition:0.3s; }

nav a:hover{ color:#60a5fa; }

section{ padding:100px 10%; }

.section-title{ font-size:2.5rem; margin-bottom:20px; text-align:center; background:linear-gradient(to right,#60a5fa,#a855f7); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }

.about{ display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:40px; align-items:center; }

.about-card{ background:#111827; border:1px solid #1e293b; border-radius:25px; padding:35px; box-shadow:0 10px 30px rgba(0,0,0,0.4); }

.about-card p{ color:#cbd5e1; line-height:1.9; }

.skills{ display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:25px; margin-top:50px; }

.skill-box{ background:linear-gradient(145deg,#111827,#0f172a); border:1px solid #1e293b; border-radius:25px; padding:30px; transition:0.4s; }

.skill-box:hover{ transform:translateY(-10px); border-color:#7c3aed; }

.skill-box h3{ margin-bottom:10px; }

.skill-box p{ color:#94a3b8; line-height:1.7; }

.certificates{ display:grid; grid-template-columns:repeat(auto-fit,minmax(350px,1fr)); gap:40px; margin-top:50px; }

.certificate-card{ background:#111827; border-radius:25px; overflow:hidden; border:1px solid #1e293b; transition:0.4s; }

.certificate-card:hover{ transform:translateY(-10px); box-shadow:0 20px 40px rgba(124,58,237,0.25); }

.certificate-card img{ width:100%; display:block; }

.certificate-content{ padding:25px; }

.certificate-content h3{ margin-bottom:10px; }

.certificate-content p{ color:#94a3b8; line-height:1.7; }

.contact{ text-align:center; }

.contact-box{ max-width:700px; margin:auto; background:#111827; padding:40px; border-radius:25px; border:1px solid #1e293b; }

.contact-box p{ color:#cbd5e1; margin:15px 0; line-height:1.8; }

footer{ text-align:center; padding:30px; color:#94a3b8; border-top:1px solid #1e293b; }

.glow{ position:absolute; width:250px; height:250px; background:#7c3aed; filter:blur(150px); opacity:0.2; }

.glow.one{ top:20%; left:10%; }

.glow.two{ bottom:10%; right:10%; }

@media(max-width:768px){ nav{ flex-direction:column; gap:15px; }

nav ul{
    flex-wrap:wrap;
    justify-content:center;
}

.hero h1{
    font-size:2.7rem;
}

.hero h2{
    font-size:1.1rem;
}

} </style>

</head>
<body><nav>
    <h1>Salman Mangalgiri</h1>
    <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#certificates">Certificates</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav><header>
    <div class="glow one"></div>
    <div class="glow two"></div><div class="hero">
    <h1>Salman Mangalgiri</h1>
    <h2>BBA Fintech Student • AI Enthusiast • Future CFA Candidate</h2>
    <p>
        Passionate about finance, technology, artificial intelligence, and business innovation. 
        Currently pursuing BBA in Fintech while building skills in AI, leadership, business management, 
        and future-focused technologies.
    </p>

    <div class="btns">
        <a href="#certificates" class="btn primary">View Certificates</a>
        <a href="#contact" class="btn secondary">Contact Me</a>
    </div>
</div>

</header><section id="about">
    <h2 class="section-title">About Me</h2><div class="about">
    <div class="about-card">
        <p>
            Hello! I'm Salman Mangalgiri, a student at MIT Vishwaprayag University pursuing a BBA in Fintech. 
            I have a strong interest in Artificial Intelligence, Finance, Business Management, and modern technologies.
            
            My goal is to build a successful career combining finance and technology while continuously learning 
            and improving my skills.
        </p>
    </div>

    <div class="about-card">
        <p>
            I enjoy learning through certifications, online courses, projects, and practical experiences.
            I am currently focusing on AI, leadership, business strategy, and preparing for future CFA studies.
            
            I believe in continuous growth, discipline, and building impactful solutions.
        </p>
    </div>
</div>

</section><section id="skills">
    <h2 class="section-title">Skills & Interests</h2><div class="skills">
    <div class="skill-box">
        <h3>Artificial Intelligence</h3>
        <p>Exploring modern AI technologies, machine learning concepts, and AI-powered solutions.</p>
    </div>

    <div class="skill-box">
        <h3>Finance & Fintech</h3>
        <p>Interested in investment analysis, fintech innovation, and future CFA preparation.</p>
    </div>

    <div class="skill-box">
        <h3>Business Management</h3>
        <p>Learning leadership, organizational behavior, and strategic business decision-making.</p>
    </div>

    <div class="skill-box">
        <h3>Web & Technology</h3>
        <p>Creating modern websites and learning digital technologies for future projects.</p>
    </div>
</div>

</section><section id="certificates">
    <h2 class="section-title">My Certificates</h2><div class="certificates">

    <div class="certificate-card">
        <img src="/mnt/data/file_00000000ad607208909f7665cda5682b" alt="Cisco AI Certificate">
        <div class="certificate-content">
            <h3>Introduction to Modern AI</h3>
            <p>
                Successfully completed the Introduction to Modern AI certification through Cisco Networking Academy 
                offered by MIT Vishwaprayag University.
            </p>
        </div>
    </div>

    <div class="certificate-card">
        <img src="/mnt/data/file_0000000078bc720895e083320a9d6b78" alt="Coursera Certificate">
        <div class="certificate-content">
            <h3>Organizational Behavior: How to Manage People</h3>
            <p>
                Completed an online course authorized by IESE Business School through Coursera focused on leadership, 
                management, and organizational behavior.
            </p>
        </div>
    </div>

</div>

</section><section id="contact" class="contact">
    <h2 class="section-title">Contact Me</h2><div class="contact-box">
    <p><strong>Name:</strong> Salman Mangalgiri</p>
    <p><strong>Education:</strong> BBA Fintech Student at MIT Vishwaprayag University</p>
    <p><strong>Interests:</strong> AI • Finance • Technology • Business</p>
    <p>
        Open to collaborations, learning opportunities, networking, and exciting future projects.
    </p>
</div>

</section><footer>
    © 2026 Salman Mangalgiri • Personal Portfolio Website
</footer></body>
</html>
