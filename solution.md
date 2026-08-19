---
title: "HTML & CSS 1 : Bienvenue à bord - Solution"
description: "Intégrer la maquette d'une page d'accueil basique en version mobile et ordinateur."
parent: "HTML & CSS 1 : Bienvenue à bord"
show_toc: true
---

## Une solution possible

Regarde les onglets `index.html` et `style.css` ci-dessous pour lire la solution qui t'est proposée.
Tu peux aussi ouvrir le code sur Codesanbox pour plus de lisibilité.
Pour des raisons techniques, les images ont été remplacées par des png générés dynamiquement. À toi d'adapter avec les vrais fichiers.

{% capture html %}
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome on board</title>
    <link rel="stylesheet" href="style.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&family=Source+Sans+3:ital,wght@0,200..900;1,200..900&display=swap"
        rel="stylesheet">
</head>

<body>
    <header>
        <nav>
            <a href="#">
                <img class="logo" src="https://fakeimg.pl/200x200/?text=logo.svg" alt="">
            </a>
            <ul>
                <li><a href="#">Articles</a></li>
                <li><a href="#">About</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
        <div class="container">
            <h1>Welcome on board!</h1>
            <img src="https://fakeimg.pl/800x800/?text=avatar.png" alt="">
        </div>
    </header>
    <main>
        <section class="container">
            <h2>Recent articles</h2>
            <div class="articles">
                <article>
                    <img src="https://fakeimg.pl/800x533/?text=responsive.png" alt="">
                    <h3>Responsive</h3>
                    <a href="#">Read</a>
                </article>
                <article>
                    <img src="https://fakeimg.pl/800x800/?text=scalable.png" alt="">
                    <h3>Scalable</h3>
                    <a href="#">Read</a>
                </article>
                <article>
                    <img src="https://fakeimg.pl/800x590/?text=inclusive.png" alt="">
                    <h3>Inclusive</h3>
                    <a href="#">Read</a>
                </article>
            </div>
        </section>
        <section class="container">
            <h2>About</h2>
            <p>
                Lorem, ipsum dolor sit amet consectetur adipisicing elit. Animi rerum debitis fugit similique laborum,
                eveniet nam ratione sed, itaque, minus in hic dolores suscipit molestias quis quibusdam error blanditiis
                sapiente.
                Laborum laudantium aut, consequuntur voluptatum animi eaque mollitia? Saepe neque facilis minima
                laborum, provident numquam ipsum laudantium totam porro placeat exercitationem voluptates quia explicabo
                temporibus sapiente non. Quo, repellat corrupti.
            </p>
            <p>
                Excepturi dolore saepe, temporibus est voluptate necessitatibus molestiae sit minima eum quisquam et qui
                quaerat nemo nam, consequuntur nisi alias in praesentium. Fuga amet esse nam doloremque ut nemo nostrum.
            </p>
        </section>
    </main>
    <footer>
        <p>&copy; 2024 Wild Code School</p>
        <p>Made with ❤️ by wilders</p>
        <p>Images <a href="#">freepick</a></p>
    </footer>
</body>

</html>
{% endcapture %}

{% capture css %}
:root {
    --primary-color: #A306B6;
    --primary-color-inverse: #fff;
    --grey: #D9D9D9;

    --spacing: 1rem;
    --spacing-2: calc(var(--spacing) * 2);
    --spacing-3: calc(var(--spacing) * 3);
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    line-height: 1.5;
    background-color: #fff;
    font-family: "Source Sans 3", Verdana, Geneva, Tahoma, sans-serif;
}

h1, h2, h3 {
    font-family: "Montserrat", Verdana, Geneva, Tahoma, sans-serif;
}

h2 {
    color: var(--primary-color);
    text-align: center;
}

a {
    color: var(--primary-color);
}

img {
    max-width: 100%;
    height: auto;
}

.container {
    max-width: 800px;
    margin: auto;
    padding: 0 var(--spacing);
}

/* Style the header */
header {
    display: flex;
    flex-direction: column;
    background-color: var(--primary-color);
    color: #fff;
    text-align: center;
    min-height: 50vh;
}

header h1 {
    max-width: 8ch;
}

header .container {
    display: flex;
    flex-direction: column-reverse;
    align-items: center;
}

@media screen and (min-width: 992px) {
    header .container {
        width: 800px;
        flex-direction: row;
        justify-content: space-around;
    }

}

header .container img {
    max-width: 130px;
    border-radius: 50%;
    box-shadow: inset 0 0px 0px 4px var(--primary-color-inverse);
}

@media screen and (min-width: 992px) {
    header .container img {
        max-width: 250px;
    }

}

/* Style the navigation menu */
nav {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: var(--primary-color);
    padding: 1rem;
}

@media screen and (min-width: 992px) {
    nav {
        flex-direction: row;
        justify-content: space-between;
    }

}

nav .logo {
    width: 60px;
}

nav>ul {
    display: flex;
    list-style: none;
    padding: 0;
}

nav>ul>li>a {
    padding: 1rem;
    color: var(--primary-color-inverse);
    text-decoration: none;
}



/* Style the main section */
section.container {
    margin-top: var(--spacing-2);
    margin-bottom: var(--spacing-3);
}

section p {
    max-width: 60ch;
    margin-inline: auto;
}

/* Style section articles */
.articles {
    display: grid;
    grid-template-columns: 1fr;
    gap: var(--spacing);
}

@media screen and (min-width: 992px) {
    .articles {
        grid-template-columns: repeat(3, 1fr);
    }

}

article {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 1rem;
    background-color: var(--grey);
    border-radius: 5px;
}

article h3 {
    margin-top: auto;
}

article a {
    padding: .25rem 1.75rem;
    background-color: var(--primary-color);
    color: var(--primary-color-inverse);
    border-radius: 1rem;
    text-decoration: none;
    text-transform: uppercase;
}

article img {
    max-height: 150px;
}

/* Style the footer */
footer {
    padding: var(--spacing);
    background-color: var(--grey);
    text-align: center;
    font-size: .875rem;
}

footer p {
    margin: 0;
}
{% endcapture %}

{% include playground.html
    id="solution"
    initial_html=html 
    initial_css=css 
%}
