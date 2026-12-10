laptop wallapaper.jfif

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xendyle's Portfolio</title>

<style>

body {
    margin: 0;
    font-family: "Courier New", Courier, monospace;
    color: #1f3d1f;

    background-image: url("Laptop Paper.jfif");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    background-attachment: fixed;
}

/* SIDEBAR */

.sidebar {
    position: fixed;
    left: 0;
    top: 0;
    width: 240px;
    height: 100%;
    background: linear-gradient(to bottom, #2e6b3e, #1b4d2a);
    overflow-y: auto;
    box-shadow: 4px 0px 15px rgba(0,0,0,0.2);
}

.sidebar h2 {
    color: white;
    text-align: center;
    padding: 25px 15px;
    margin: 0;
    border-bottom: 1px solid rgba(255,255,255,0.2);
    font-size: 1.2rem;
}

.sidebar ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

.sidebar li {
    border-bottom: 1px solid rgba(255,255,255,0.08);
}

.sidebar a {
    display: block;
    padding: 16px 20px;
    color: white;
    text-decoration: none;
    transition: 0.3s;
}

.sidebar a:hover {
    background-color: rgba(255,255,255,0.15);
    padding-left: 28px;
}

/* MAIN CONTENT */

.main-content {
    margin-left: 240px;
    padding: 50px;
    background: rgba(255,255,255,0.15);
    min-height: 100vh;
}

.hero {
    text-align: center;
    margin-bottom: 50px;
}

.hero h1 {
    color: #2e6b3e;
    font-size: 3.5rem;
    margin-bottom: 15px;
}

.hero p {
    font-size: 1.1rem;
    max-width: 700px;
    margin: auto;
    line-height: 1.8;
    background: rgba(255,255,255,0.85);
    padding: 20px;
    border-radius: 15px;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 30px;
}

.card {
    background: rgba(255,255,255,0.92);
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0px 4px 15px rgba(0,0,0,0.12);
    border: 2px solid #cfe6cf;
    transition: transform 0.3s ease;
}

.card:hover {
    transform: translateY(-8px);
}

.card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
    text-align: center;
}

.card-content h2 {
    color: #2e6b3e;
    margin-top: 0;
}

.button {
    display: inline-block;
    margin-top: 10px;
    padding: 10px 16px;
    background-color: #2e6b3e;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    transition: 0.3s;
}

.button:hover {
    background-color: #3f8a52;
}

/* FOOTER */

footer {
    margin-top: 50px;
    text-align: center;
    color: #4a6f4a;
    font-size: 0.9rem;
}

</style>
</head>

<body>

<nav class="sidebar">

    <h2>Xen's Art Space</h2>

    <ul>
        <li><a href="Xendyle's Portfolio.html">🏠 Home</a></li>
        <li><a href="writing.html">📖 Writing</a></li>
        <li><a href="photography.html">📷 Photography</a></li>
        <li><a href="drawings.html">✏️ Drawings</a></li>
        <li><a href="poetry.html">📝 Poetry</a></li>
        <li><a href="about.html">🌙 About</a></li>
        <li><a href="contact.html">📧 Contact</a></li>
    </ul>

</nav>

<div class="main-content">

    <section class="hero">

        <h1>Xendyle's Portfolio</h1>

        <p>
            A collection of drawings, photography, short fiction,
            poetry, creative experiments, blogs, and everything in between.
            Every piece is a reflection of observation, imagination,
            and the stories hidden within everyday life.
        </p>

    </section>

    <section class="gallery">

        <div class="card">
            <img src="images/drawing1.jpg" alt="Art">
            <div class="card-content">
                <h2>Art</h2>
                <a class="button" href="drawing1.html">View Piece</a>
            </div>
        </div>

        <div class="card">
            <img src="images/photo1.jpg" alt="Photography">
            <div class="card-content">
                <h2>Photography</h2>
                <a class="button" href="photo1.html">View Gallery</a>
            </div>
        </div>

        <div class="card">
            <img src="images/story1.jpg" alt="Short Stories">
            <div class="card-content">
                <h2>Short Stories</h2>
                <a class="button" href="story1.html">Read Story</a>
            </div>
        </div>

        <div class="card">
            <img src="images/poetry1.jpg" alt="Poetry">
            <div class="card-content">
                <h2>Poetry</h2>
                <a class="button" href="poetry.html">Read Poems</a>
            </div>
        </div>

    </section>

    <footer>
        © 2026-2027 Xendyle Chua • Writer • Artist • Photographer
    </footer>

</div>

</body>
</html>
