<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xen's Art Space</title>

<style>

body {
    margin: 0;
    font-family: "Courier New", Courier, monospace;
    background-color: #f6edff;
    color: #2d1b36;
}

/* SIDEBAR */

.sidebar {
    position: fixed;
    left: 0;
    top: 0;
    width: 240px;
    height: 100%;
    background: linear-gradient(to bottom, #4a1d63, #2f1240);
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
}

.hero {
    text-align: center;
    margin-bottom: 50px;
}

.hero h1 {
    color: #4a1d63;
    font-size: 3.5rem;
    margin-bottom: 15px;
}

.hero p {
    font-size: 1.1rem;
    max-width: 700px;
    margin: auto;
    line-height: 1.8;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 30px;
}

.card {
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0px 4px 15px rgba(0,0,0,0.12);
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
}

.card-content h2 {
    color: #4a1d63;
    margin-top: 0;
}

.card-content p {
    line-height: 1.7;
}

.button {
    display: inline-block;
    margin-top: 10px;
    padding: 10px 16px;
    background-color: #4a1d63;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    transition: 0.3s;
}

.button:hover {
    background-color: #6f2f94;
}

/* FOOTER */

footer {
    margin-top: 50px;
    text-align: center;
    color: #5c4a66;
    font-size: 0.9rem;
}

</style>
</head>

<body>

<nav class="sidebar">

    <h2>Xen's Art Space</h2>

    <ul>
        <li><a href="index.html">🏠 Home</a></li>
        <li>writing.html📖 Writing</a></li>
        <li>photography.html📷 Photography</a></li>
        <li>drawings.html✏️ Drawings</a></li>
        <li><a href="poetry.html">📝 Poetry</a></li>
        <li><a href="about.html">🌙 About</a></li>
        <li><a href="contact.html">📧 Contact</a></li>
    </ul>

</nav>

<div class="main-content">

    <section class="hero">

        <h1>Xen's Art Space</h1>

        <p>
            A collection of drawings, photography, short fiction,
            poetry, and creative experiments. Every piece is a
            reflection of observation, imagination, and the stories
            hidden within everyday life.
        </p>

    </section>

    <section class="gallery">

        <div class="card">
            images/drawing1.jpg
            <div class="card-content">
                <h2>Pencil Drawing</h2>
                <p>
                    Exploring light, shadow, and emotion through
                    traditional sketching techniques.
                </p>
                <a class="button" href="drawing1.html">View Piece</a>
            </div>
        </div>

        <div class="card">
            images/photo1.jpg
            <div class="card-content">
                <h2>Photography</h2>
                <p>
                    Capturing quiet moments and perspectives often
                    overlooked in everyday life.
                </p>
                <a class="button" href="photo1.html">View Gallery</a>
            </div>
        </div>

        <div class="card">
            images/story1.jpg
            <div class="card-content">
                <h2>Short Story</h2>
                <p>
                    Fiction inspired by memory, emotion,
                    and observation.
                </p>
                <a class="button" href="story1.html">Read Story</a>
            </div>
        </div>

        <div class="card">
            images/poetry1.jpg
            <div class="card-content">
                <h2>Poetry Collection</h2>
                <p>
                    Thoughts, reflections, and fragments
                    of imagination captured in verse.
                </p>
                <a class="button" href="poetry.html">Read Poems</a>
            </div>
        </div>

    </section>

    <footer>
        © 2026 Xen's Art Space • Writer • Artist • Photographer
    </footer>

</div>

</body>
</html>
    </footer>

</div>

</body>
</html>
