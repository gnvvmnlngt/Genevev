<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Genevev Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#0f172a;
    color:#fff;
}

/* Background */

body::before{
    content:"";
    position:fixed;
    inset:0;
    background:
    radial-gradient(circle at top left,#8b5cf640,transparent 30%),
    radial-gradient(circle at bottom right,#06b6d440,transparent 30%);
    z-index:-1;
}

/* Navbar */

nav{
    position:fixed;
    top:0;
    width:100%;
    backdrop-filter:blur(20px);
    background:rgba(255,255,255,.05);
    border-bottom:1px solid rgba(255,255,255,.1);
    z-index:1000;
}

.nav-container{
    max-width:1200px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 20px;
}

.logo{
    font-size:1.3rem;
    font-weight:700;
}

.nav-links{
    display:flex;
    gap:25px;
}

.nav-links a{
    color:white;
    text-decoration:none;
}

/* General */

section{
    max-width:1200px;
    margin:auto;
    padding:120px 25px 80px;
}

.title{
    font-size:2.5rem;
    margin-bottom:40px;
}

.glass{
    background:rgba(255,255,255,.06);
    backdrop-filter:blur(18px);
    border:1px solid rgba(255,255,255,.1);
    border-radius:20px;
}

/* HOME */

.home{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
}

.home-card{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
    padding:50px;
}

.home img{
    width:320px;
    height:320px;
    object-fit:cover;
    border-radius:50%;
    margin:auto;
}

.home-text h1{
    font-size: 6rem;
    margin-top:50px;
    line-height: 0.90;
}

.home-text span{
    color:#8b5cf6;
}

.home-text p{
    margin-top:20px;
    color:#d1d5db;
    text-align: justify;
}

/* ABOUT */

.education-item{
    display:flex;
    align-items:center;
    gap:20px;
    margin-bottom:25px;
}

.education-item img{
    width:80px;
    height:80px;
    object-fit:cover;
    border-radius:50%;
    background:white;
    padding:5px;
    border:2px solid rgba(255,255,255,.2);
}

.education-item div{
    display:flex;
    flex-direction:column;
}

.education-item h4{
    margin:0;
    font-size:20px;
}

.education-item p{
    margin:5px 0 0;
}

.education-card{
    padding:50px;
}

/* SKILLS */

.skills{
    display:flex;
    flex-wrap:wrap;
    gap:15px;
}

.skill{
    padding:12px 20px;
    background:rgba(255,255,255,.08);
    border-radius:30px;
}

/* PROJECTS */

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.card{
    overflow:hidden;
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

/* CERTIFICATES */

.certificate-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.certificate{
    cursor:pointer;
    transition:.3s;
}

.certificate:hover{
    transform:translateY(-5px);
}

.certificate img{
    width:100%;
    height:220px;
    object-fit:cover;
}

/* CONTACT */

.contact-card{
    padding:30px;
    line-height:2;
}

/* MODAL */

.modal{
    display:none;
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.9);
    z-index:9999;
    justify-content:center;
    align-items:center;
}

.modal img{
    max-width:90%;
    max-height:90%;
}

.modal span{
    position:absolute;
    top:20px;
    right:30px;
    font-size:40px;
    cursor:pointer;
    color:white;
}

@media(max-width:768px){

.home-card{
    grid-template-columns:1fr;
    text-align:center;
}

.home-text h1{
    font-size:2.8rem;
}

.home img{
    width:250px;
    height:250px;
}
}

</style>
</head>
<body>

<!-- NAVIGATION -->

<nav>
    <div class="nav-container">
        <div class="logo">Genevev Manlangit</div>

        <div class="nav-links">
            <a href="#home">Home</a>
            <a href="#about">Education</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#certificates">Certificates</a>
            <a href="#contact">Contact</a>
        </div>
    </div>
</nav>

<!-- HOME -->

<section id="home" class="home">

<div class="glass home-card">

    <div class="home-text">
        <h1>Hello, I'm <span>Genevev</span></h1>

        <p>
            I am a<b><i>Bachelor of Science in Information Systems (BSIS)</i></b> student from <b><i>Davao
            del Norte State College (DNSC) – Panabo Campus</i></b>. I have a strong interest in <b><i>web development</i></b>, <b><i>graphic
            design</i></b>, and <b><i>information systems</i></b> that help improve business processes and user experiences. Through
            <b><i>academic projects</i></b>, <b><i>leadership experiences</i></b>, and <b><i>internships</i></b>, I continue to develop my 
            <b><i>technical and creative skills</i></b>. I am committed to lifelong learning and aspire to create innovative solutions that make a positive
            impact on organizations and communities.
            
        </p>
    </div>

    <img src="Profile.jpg" alt="Profile">

</div>

</section>

<!-- ABOUT -->

<section id="about">

<h2 class="title">Education</h2>

<div class="glass education-card">

<br>

<div class="education-item">
    <img src="dnsc_logo.png" alt="DNSC Logo">

    <div>
        <h4>Davao del Norte State College</h4>
        <p><i>Bachelor of Science in Information Systems </i></p>
    </div>
</div>

<div class="education-item">
    <img src="TNTS.png" alt="">
    <div>
        <h4>Tagum National Trade Shool</h4>
        <p >ICT Major in Computer Programming (.Net) Oracle</p>
    </div>
</div>

<div class="education-item">
    <img src="TCNHS.png" alt="">
    <div>
        <h4>Tagum City National High School</h4>
        <p>Information, Communication, and Technology (ICT)</p>
    </div>
</div>

<div class="education-item">
    <img src="MES.png" alt="">
    <div>
        <h4>Mangga Elementary School</h4>
        <p>Elementary</p>
    </div>
</div>

</div>

</section>

<!-- SKILLS -->

<section id="skills">

<h2 class="title">Skills</h2>

<div class="skills">

<div class="skill">HTML</div>
<div class="skill">CSS</div>
<div class="skill">JavaScript</div>
<div class="skill">Figma</div>
<div class="skill">UI/UX Design</div>
<div class="skill">Adobe Photoshop</div>
<div class="skill">Adobe Illustrator</div>


</div>

</section>

<!-- PROJECTS -->

<section id="projects">

<h2 class="title">Projects</h2>

<div class="grid">

<div class="glass card">
    <img src="projects/project1.jpg">
    <div class="card-content">
        <h3>JBGO System</h3>
        <p>Web-Based Gym and Court Management System with QR Code.</p>
    </div>
</div>

<div class="glass card">
    <img src="projects/project2.jpg">
    <div class="card-content">
        <h3>Portfolio Website</h3>
        <p>Modern Glassmorphism Personal Portfolio.</p>
    </div>
</div>

<div class="glass card">
    <img src="projects/project3.jpg">
    <div class="card-content">
        <h3>Academic Project</h3>
        <p>Student Information Management System.</p>
    </div>
</div>

</div>

</section>

<!-- CERTIFICATES -->

<section id="certificates">

<h2 class="title">Certificates & Achievements</h2>

<div class="certificate-grid">

<div class="glass certificate">
    <img src="1.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="2.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="3.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="4.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="5.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="6.jpg" onclick="preview(this.src)">
</div>

<div class="glass certificate">
    <img src="7.jpg" onclick="preview(this.src)">
</div>


</div>

</section>

<!-- CONTACT -->

<section id="contact">

<h2 class="title">Contact</h2>

<div class="glass contact-card">

<p>📧 genevev@email.com</p>
<p>📱 +63 XXX XXX XXXX</p>
<p>🌐 github.com/yourusername</p>
<p>📍 Davao del Norte, Philippines</p>

</div>

</section>

<!-- CERTIFICATE PREVIEW MODAL -->

<div class="modal" id="modal">
    <span onclick="closeModal()">&times;</span>
    <img id="modalImage">
</div>

<script>

function preview(src){
    document.getElementById("modal").style.display="flex";
    document.getElementById("modalImage").src=src;
}

function closeModal(){
    document.getElementById("modal").style.display="none";
}

document.getElementById("modal").addEventListener("click", function(e){
    if(e.target === this){
        closeModal();
    }
});

</script>

</body>
</html>
