<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xendyle's Portfolio</title>

<style>

body {
    margin: 0;
    font-family: "Courier New", Courier, monospace;
    background-color: #eef8ee;
    color: #1f3d1f;
}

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
}

.sidebar a:hover {
    background-color: rgba(255,255,255,0.15);
    padding-left: 28px;
}

.hero h1 {
    color: #2e6b3e;
    font-size: 3.5rem;
    margin-bottom: 15px;
}

.card {
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0px 4px 15px rgba(0,0,0,0.12);
    border: 2px solid #cfe6cf;
}

.card-content h2 {
    color: #2e6b3e;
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
        <li><a href="Xen's Artspace.html">🏠 Home</a></li>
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
