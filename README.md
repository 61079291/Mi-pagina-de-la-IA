[Index.html](https://github.com/user-attachments/files/27453086/Index.html)
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Explorando Juntos la IA - Tecnología del presente y Futuro</title>
    <link rel="stylesheet" href="styles.css">

</head>

<body>

    <header>
        <h1> EL MUNDO ABIERTO AL ABANZO DE LA IA</h1>
        <p>Descubramos la Inteligencia Artificial en el mundo real</p>
    </header>

    <nav>
        <ul>
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#tecnologia">Tecnología</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
    </nav>

    <main>
        <section id="inicio">
            <h2> Te preguntas ¿Qué es la Inteligencia Artificial?</h2>
            <p>La IA es la simulación de procesos de inteligencia humana por parte de máquinas, especialmente sistemas
                informáticos. Estos procesos incluyen el aprendizaje, el razonamiento y la autocorrección.</p>
        </section>

        <section id="tecnologia">
            <h2>Avances Recientes en el mundo de la IA</h2>
            <p>Desde modelos de lenguaje como GPT hasta la generación de imágenes y conducción autónoma, la tecnología
                está transformando sectores como la medicina, la educación y el arte.</p>
            <ul>
                <li><strong>Machine Learning:</strong> Algoritmos que aprenden de datos.</li>
                <li><strong>Redes Neuronales:</strong> Sistemas inspirados en el cerebro humano.</li>
                <li><strong>Robótica:</strong> Autómatas capaces de interactuar con el entorno físico.</li>
            </ul>
        </section>

        <section id="contacto">
            <h2>Hablemos de Tecnología</h2>
            <p>¿Tienes dudas o quieres colaborar? Déjanos un mensaje (Este formulario no es funcional).</p>

            <form action="#">
                <label for="nombre">Nombre:</label>
                <input type="text" id="nombre" name="nombre" placeholder="Tu nombre..." required>

                <label for="email">Correo Electrónico:</label>
                <input type="email" id="email" name="email" placeholder="tu@email.com" required>

                <label for="mensaje">Mensaje:</label>
                <textarea id="mensaje" name="mensaje" rows="4"></textarea>

                <button type="submit">Enviar Información</button>
            </form>
        </section>
    </main>

    <footer>
        <p>Año 2026 - Proyecto de Evaluación Tecnológica. Creado con ❤️ para Codigo.</p>
    </footer>


    css


[styles.css](https://github.com/user-attachments/files/27453122/styles.css)


/* Configuración General */
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    background-color: #b0e6ea;
    color: hsla(252, 94%, 6%, 0.907);
}

/* Header */
header {
    background: #e468b1;
    color: rgb(38, 3, 40);
    padding: 2rem;
    text-align: center;
    border-bottom: 4px solid #1f9bf9;
}

/* Navegación */
nav {
    background: #333;
    position: sticky;
    top: 0;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    justify-content: center;


}

nav ul li a {
    color: white;
    text-decoration: none;
    padding: 1rem 2rem;
    display: block;
    background-color: #debb0b;
}

nav ul li a:hover {
    background: #555;
}

/* Main y Sections */
main {
    max-width: 900px;
    margin: 2rem auto;
    padding: 1rem;
    background: white;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

section {
    padding: 2rem 0;
    border-bottom: 1px solid #d21111;
}

/* Formulario */
form {
    display: flex;
    flex-direction: column;
}

label {
    margin-top: 1rem;
    font-weight: bold;
}

input,
textarea {
    padding: 0.8rem;
    margin-top: 0.5rem;
    border: 1px solid #b50808;
    border-radius: 4px;
}

button {
    margin-top: 1.5rem;
    padding: 1rem;
    background: #6c1a4d;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1rem;
}

button:hover {
    background: #be1d1d;
}

/* Footer */
footer {
    text-align: center;
    padding: 2rem;
    background: #6eb346;
    color: white;
    margin-top: 2rem;
}










   
