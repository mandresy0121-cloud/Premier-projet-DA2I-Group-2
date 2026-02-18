
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Projet METU groupe 2</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Segoe UI', sans-serif;
    background:#0f0f1b;
    color:white;
    overflow-x:hidden;
}

/* Background animation */
body::before{
    content:"";
    position:fixed;
    width:200%;
    height:200%;
    background:radial-gradient(circle at 20% 30%, #00f7ff, transparent 25%),
               radial-gradient(circle at 80% 70%, #ff00c8, transparent 25%);
    animation: moveBg 10s linear infinite alternate;
    z-index:-1;
}

@keyframes moveBg{
    from{transform:translate(-10%,-10%);}
    to{transform:translate(10%,10%);}
}

/* HEADER */
header{
    text-align:center;
    padding:80px 20px;
}

header h1{
    font-size:50px;
    text-transform:uppercase;
    letter-spacing:3px;
    color:#00f7ff;
    text-shadow:0 0 10px #00f7ff,
                0 0 20px #00f7ff,
                0 0 40px #00f7ff;
}

header p{
    margin-top:15px;
    opacity:0.8;
}

/* NAV */
nav{
    text-align:center;
    padding:20px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 20px;
    font-weight:bold;
    position:relative;
    transition:0.3s;
}

nav a::after{
    content:"";
    position:absolute;
    width:0%;
    height:2px;
    background:#ff00c8;
    left:0;
    bottom:-5px;
    transition:0.3s;
}

nav a:hover{
    color:#ff00c8;
}

nav a:hover::after{
    width:100%;
}

/* SECTION */
section{
    padding:80px 20px;
    text-align:center;
}

/* CARDS */
.container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:30px;
    margin-top:40px;
}

.card{
    width:250px;
    padding:40px 20px;
    border-radius:20px;
    background:rgba(255,255,255,0.05);
    backdrop-filter:blur(10px);
    border:1px solid rgba(255,255,255,0.2);
    transition:0.4s;
}

.card:hover{
    transform:translateY(-15px) scale(1.05);
    box-shadow:0 0 20px #00f7ff,
               0 0 40px #ff00c8;
}

/* CONTACT */
.contact{
    background:rgba(255,255,255,0.05);
    border-top:1px solid rgba(255,255,255,0.2);
    border-bottom:1px solid rgba(255,255,255,0.2);
}

/* FOOTER */
footer{
    text-align:center;
    padding:30px;
    font-size:14px;
    opacity:0.7;
}

/* RESPONSIVE */
@media(max-width:768px){
    header h1{
        font-size:30px;
    }
    .card{
        width:90%;
    }
}

</style>
</head>
<body>

<header>
    <h1>Groupe 2 projet metu</h1>
    <p>Licence 1 - DA2I</p>
</header>

<nav>
    <a href="#accueil">Accueil</a>
    <a href="#apropos">À propos</a>
    <a href="#membres">Membres</a>
    <a href="#contact">Contact</a>
</nav>

<section id="accueil">
    <h2>Bienvenue</h2>
    <p>Prpjet Groupe 2</p>
</section>

<section id="apropos">
    <h2>À propos</h2>
    <p>Nous somme le groupe de 2 dans le groupe DA2I dans le projet METU</p>
</section>

<section id="membres">
    <h2>Nos Membres</h2>

    <div class="container">
        <div class="card">Conné</div>
        <div class="card">Mandresy</div>
        <div class="card">Antsa</div>
        <div class="card">Hasina</div>
        <div class="card">Albert</div>
        <div class="card">José</div>
        <div class="card">Andry</div>
        <div class="card">Fifa</div>
        <div class="card">Jerry</div>
    </div>

</section>

<section id="contact" class="contact">
    <h2>Contact</h2>
    <p>Téléphone : 0334229948</p>
    <p>E-mail : mandresy0121@gmail.com</p>
</section>

<footer>
    © 2026 Groupe 2 DA2I| Design by DA2I
</footer>

</body>
</html>
