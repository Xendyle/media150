<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xendyle Media150</title>

<style>
body {
    margin: 20px;
    font-family: Arial, sans-serif;
    color: #2c2350;
    background-image: url("Estrella.jfif");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    background-attachment: fixed;
}

.container {
    max-width: 1200px;
    margin: 20px auto;
    padding: 40px;
    background: rgba(255,255,255,0.92);
    border: 3px solid #b19cd9;
    border-radius: 25px;
    box-shadow:
        0 0 10px white,
        0 0 20px #c8a2ff,
        0 0 35px #9370db;
}

.main-title {
    text-align: center;
    font-size: 3rem;
    color: white;
    margin-bottom: 40px;
    text-shadow:
        0 0 10px white,
        0 0 20px #c8a2ff,
        0 0 35px #9370db,
        0 0 50px #9370db;
}

.profile-layout {
    display: flex;
    gap: 30px;
    align-items: flex-start;
    flex-wrap: wrap;
}

.left-column {
    flex: 3;
    min-width: 300px;
    line-height: 1.7;
}

.right-column {
    width: 280px;
}

.profile-pic {
    width: 100%;
    border-radius: 20px;
    border: 3px solid white;
    margin-bottom: 20px;
    box-shadow:
        0 0 10px white,
        0 0 20px #c8a2ff,
        0 0 35px #9370db;
}

.sidebar-box {
    background: rgba(255,255,255,0.85);
    padding: 15px;
    border-radius: 15px;
    border: 2px solid #c8a2ff;
    margin-bottom: 20px;
}

.sidebar-box h3 {
    text-align: center;
    margin-top: 0;
    color: #4b3f72;
}

h2 {
    color: #4b3f72;
}

a {
    color: navy;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

footer {
    text-align: center;
    margin-top: 30px;
    padding-top: 20px;
    border-top: 2px solid #c8a2ff;
    color: #4b3f72;
}

@media (max-width: 900px) {
    .profile-layout {
        flex-direction: column;
    }

    .right-column {
        width: 100%;
    }

    .main-title {
        font-size: 2rem;
    }
}
    .gallery {
    margin-top: 50px;
    text-align: center;
}

.gallery h2 {
    color: #4b3f72;
    margin-bottom: 25px;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.gallery-grid img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    border-radius: 20px;
    border: 3px solid white;
    box-shadow:
        0 0 10px white,
        0 0 20px #c8a2ff,
        0 0 35px #9370db;
}
</style>
</head>

<body>

<h1 class="main-title">
    ✨ Xendyle Media150 ✨
</h1>

<div class="container">

    <div class="profile-layout">

        <div class="left-column">

            <h2>About This Page</h2>

            <p>
                My page explores the intersection of personal experience, storytelling with little to no words, and the search for belonging. In art, I find myself fascinated by how narratives shape our understanding of identity, communities, and the wider world we all share.
            </p>

            <p>
                Through these projects, I examine themes of movement, aspiration, and human connection. I am particularly interested in how ordinary experiences can reveal larger social and emotional truths.
            </p>

            <p>
                By blending observation with imagination, I try to create work that encourages empathy, curiosity, and conversation.
            </p>

        </div>

        <div class="right-column">

            <img src="ME.jpeg" alt="Photo of Me" class="profile-pic">

            <div class="sidebar-box">
                <h3>♥ Homework ♥</h3>

                <ol>
                    <li><a href="homework1.html">Homework 1</a></li>
                    <li><a href="homework2.html">Homework 2</a></li>
                    <li><a href="homework3.html">Homework 3</a></li>
                    <li><a href="homework4.html">Homework 4</a></li>
                    <li><a href="homework5.html">Homework 5</a></li>
                    <li><a href="homework6.html">Homework 6</a></li>
                    <li><a href="homework7.html">Homework 7</a></li>
                </ol>
            </div>

            <div class="sidebar-box">
                <h3>📚 Reading Reflections</h3>

                <ol>
                    <li><a href="reading-reflection-1.html">Reading Reflection 1</a></li>
                    <li><a href="reading-reflection-2.html">Reading Reflection 2</a></li>
                    <li><a href="reading-reflection-3.html">Reading Reflection 3</a></li>
                    <li><a href="reading-reflection-4.html">Reading Reflection 4</a></li>
                </ol>
            </div>

            <div class="sidebar-box">
                <h3>🎮 Story Game</h3>

                <ul>
                    <li><a href="Picnic-Panic.html">Picnic Panic</a></li>
                </ul>
            </div>

        </div>

    </div>

 <div class="gallery">

    <h2>✨ My Gallery ✨</h2>

    <div class="gallery-grid">

        <img src="Cielo pixelado.jfif" alt="Gallery Image 1">

        <img src="Clouds.jfif" alt="Gallery Image 2">



    </div>

</div>

<footer>
    © 2026 Xendyle Media150
</footer>

</div>

</body>
</html>
