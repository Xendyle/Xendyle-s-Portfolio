# Xen-s-Art-Space
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Art Space | Xendyle.media150</title>

<style>

body {
    margin: 0;
    font-family: Typewriter, serif;
    background-color: #f8e6fa;
    color: #333333;
}

/* SIDEBAR */

.sidebar {
    position: fixed;
    left: 0;
    top: 0;
    width: 220px;
    height: 100%;
    background-color: #400d4f;
    overflow-y: auto;
}

.sidebar h2 {
    color: white;
    text-align: center;
    padding: 20px 10px;
    border-bottom: 1px solid rgba(255,255,255,0.2);
}

.sidebar ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.sidebar li {
    border-bottom: 1px solid rgba(255,255,255,0.1);
}

.sidebar a {
    display: block;
    padding: 15px 20px;
    color: white;
    text-decoration: none;
    font-weight: bold;
}

.sidebar a:hover {
    background-color: #67267a;
}

/* MAIN CONTENT */

.main-content {
    margin-left: 220px;
    padding: 40px;
}

.hero {
    text-align: center;
    margin-bottom: 40px;
}

.hero h1 {
    color: #1a0066;
    font-size: 3rem;
    margin-bottom: 10px;
}

.hero p {
    font-size: 1.2rem;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 25px;
}

.card {
    background-color: #F8F4FF;
    border-radius: 15px;
    box-shadow: 0px 3px 12px rgba(0,0,0,0.15);
    overflow: hidden;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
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
    color: #003366;
    margin-top: 0;
}

.card-content p {
    line-height: 1.6;
}

.button {
    display: inline-block;
    margin-top: 10px;
    padding: 10px 18px;
    background-color: #003366;
    color: white;
    text-decoration: none;
    border-radius: 8px;
}

.button:hover {
    background-color: #1f4b8f;
}

/* FOOTER */

footer {
    text-align: center;
    margin-top: 50px;
    padding: 20px;
    color: #555;
}

</style>
</head>

<body>

<!-- SIDEBAR -->

<nav class="sidebar">
    <h2>Xendyle.media150</h2>

    <ul>
        <li><a href="index.html">🏠 Home</a></li>
        <li><a href="articles.html">📚 Articles</a></li>
        <li><a href="artwork.html">🎨 Art Space</a></li>
        <li><a href="about.html">✍ About</a></li>
        <li><a href="contact.html">📧 Contact</a></li>
    </ul>
</nav>

<!-- MAIN CONTENT -->

<div class="main-content">

    <div class="hero">
        <h1>Art Space</h1>
        <p>
            A home for drawings, photography, fiction, poetry,
            and creative projects.
        </p>
    </div>

    <div class="gallery">

        <div class="card">
            <img src="images/drawing1.jpg" alt="Drawing">
            <div class="card-content">
                <h2>Pencil Drawing</h2>
                <p>
                    A study of light, shadow, and expression created
                    through traditional sketching.
                </p>
                <a class="button" href="drawing1.html">View Piece</a>
            </div>
        </div>

        <div class="card">
            <img src="images/photo1.jpg" alt="Photography">
            <div class="card-content">
                <h2>Photography</h2>
                <p>
                    Capturing everyday moments and perspectives that
                    often go unnoticed.
                </p>
                <a class="button" href="photo1.html">View Gallery</a>
            </div>
        </div>

        <div class="card">
            <img src="images/story1.jpg" alt="Writing">
            <div class="card-content">
                <h2>Short Story</h2>
                <p>
                    Fiction inspired by real emotions, experiences,
                    and observations.
                </p>
                <a class="button" href="story1.html">Read Story</a>
            </div>
        </div>

        <div class="card">
            <img src="images/poetry1.jpg" alt="Poetry">
            <div class="card-content">
                <h2>Poetry Collection</h2>
                <p>
                    Reflections on life, memory, creativity,
                    and the world around us.
                </p>
                <a class="button" href="poetry.html">Read Poems</a>
            </div>
        </div>

    </div>

    <footer>
        © 2026 Xendyle Chua • Writer • Artist • Storyteller
    </footer>

</div>

</body>
</html>
