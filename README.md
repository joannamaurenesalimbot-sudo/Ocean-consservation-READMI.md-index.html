<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ocean Conservation</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#e0f7fa;
    color:#03396c;
    line-height:1.6;
}

header{
    background:linear-gradient(to right, #0077b6, #00b4d8);
    color:white;
    text-align:center;
    padding:60px 20px;
}

header h1{
    font-size:3rem;
}

nav{
    background:#023e8a;
    text-align:center;
    padding:15px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:bold;
}

nav a:hover{
    color:#90e0ef;
}

section{
    padding:50px 10%;
}

h2{
    color:#0077b6;
    margin-bottom:20px;
}

.hero-image{
    width:100%;
    border-radius:15px;
    margin-top:20px;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 4px 10px rgba(0,0,0,0.2);
}

.card img{
    width:100%;
    height:200px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

.team{
    background:#caf0f8;
    border-radius:15px;
    padding:30px;
}

.team ul{
    list-style:none;
}

.team li{
    padding:8px 0;
    font-size:18px;
}

footer{
    background:#023e8a;
    color:white;
    text-align:center;
    padding:20px;
}
</style>

</head>
<body>

<header>
    <h1>🌊 Ocean Conservation</h1>
    <p>Protecting Our Oceans for Future Generations</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#threats">Threats</a>
    <a href="#solutions">Solutions</a>
    <a href="#team">Members</a>
</nav>

<section id="about">
    <h2>About Ocean Conservation</h2>
    <p>
        Ocean conservation is the protection and preservation of marine ecosystems,
        wildlife, and natural resources. Oceans cover more than 70% of the Earth
        and provide food, oxygen, transportation, and livelihood to billions of people.
        Conserving our oceans ensures a healthy environment for future generations.
    </p>

    <img class="hero-image"
    src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21?auto=format&fit=crop&w=1200&q=80"
    alt="Ocean View">
</section>

<section id="threats">
    <h2>Major Threats to Oceans</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1621451537084-482c73073a0f?auto=format&fit=crop&w=800&q=80" alt="">
            <div class="card-content">
                <h3>Plastic Pollution</h3>
                <p>
                    Millions of tons of plastic enter oceans every year, harming marine animals and ecosystems.
                </p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1546026423-cc4642628d2b?auto=format&fit=crop&w=800&q=80" alt="">
            <div class="card-content">
                <h3>Overfishing</h3>
                <p>
                    Excessive fishing disrupts marine food chains and threatens fish populations.
                </p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1569163139394-de44cb5894c8?auto=format&fit=crop&w=800&q=80" alt="">
            <div class="card-content">
                <h3>Climate Change</h3>
                <p>
                    Rising temperatures and ocean acidification damage coral reefs and marine habitats.
                </p>
            </div>
        </div>
    </div>
</section>

<section id="solutions">
    <h2>How We Can Help</h2>

    <div class="cards">

        <div class="card">
            <div class="card-content">
                <h3>♻ Reduce Plastic Use</h3>
                <p>
                    Use reusable bags, bottles, and containers to reduce ocean waste.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-content">
                <h3>🐠 Support Marine Protected Areas</h3>
                <p>
                    Protected zones help marine species recover and thrive.
                </p>
            </div>
        </div>

        <div class="card">
            <div class="card-content">
                <h3>🌎 Join Coastal Cleanups</h3>
                <p>
                    Community cleanups remove trash and raise awareness about ocean pollution.
                </p>
            </div>
        </div>

    </div>
</section>

<section id="team">
    <h2>Project Members</h2>

    <div class="team">
        <ul>
            <li>👤 Salimbot</li>
            <li>👤 Tesaluna</li>
            <li>👤 Emperado</li>
            <li>👤 Magno</li>
            <li>👤 Mancao</li>
            <li>👤 Carillo</li>
        </ul>
    </div>
</section>

<footer>
    <p>🌊 Ocean Conservation Project | Protect Our Oceans, Protect Our Future</p>
</footer>

</body>
</html>
