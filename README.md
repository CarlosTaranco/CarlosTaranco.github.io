<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio de Carlos Taranco Delgado</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            background-color: #f4f4f4;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
        }
        header {
            background-color: #003366;
            color: white;
            padding: 1rem;
            text-align: center;
            position: relative;
        }
        nav {
            background-color: #333;
            position: fixed;
            top: 0;
            left: -200px;
            width: 200px;
            height: 100%;
            transition: left 0.3s;
            z-index: 1000;
        }
        nav.open {
            left: 0;
        }
        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100%;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            padding: 1rem;
            display: block;
            border-bottom: 1px solid #444;
            transition: background-color 0.3s;
        }
        nav a:hover {
            background-color: #444;
        }
        section {
            margin: 2rem 0;
            padding: 0 1rem;
        }
        .project {
            margin-bottom: 1rem;
            border: 1px solid #ddd;
            padding: 1rem;
        }
        .project img {
            max-width: 100%;
            height: auto;
        }
        footer {
            background-color: #003366;
            color: white;
            text-align: center;
            padding: 1rem;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        .button {
            display: inline-block;
            background-color: #007bff;
            color: white;
            padding: 0.5rem 1rem;
            text-decoration: none;
            border-radius: 5px;
            transition: background-color 0.3s;
        }
        .button:hover {
            background-color: #0056b3;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .fadeIn { animation: fadeIn 2s ease-in-out forwards; }
        .hamburger {
            cursor: pointer;
            position: absolute;
            top: 1rem;
            right: 1rem;
        }
        .hamburger div {
            width: 25px;
            height: 3px;
            background-color: white;
            margin: 5px 0;
            transition: transform 0.3s;
        }
        .hamburger:hover div {
            background-color: #ddd;
        }
    </style>
</head>
<body>
    <header>
        <h1 class="fadeIn">Carlos Taranco Delgado</h1>
        <p class="fadeIn">Generalista 3D especializado en simulaciones militares</p>
        <div class="hamburger" onclick="toggleNav()">
            <div></div>
            <div></div>
            <div></div>
        </div>
    </header>
    <nav id="menu">
        <ul>
            <li><a href="#sobre-mi">Sobre mí</a></li>
            <li><a href="#experiencia">Experiencia</a></li>
            <li><a href="#proyectos">Proyectos</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
    </nav>
    <section id="sobre-mi">
        <h2>Sobre mí</h2>
        <p>Soy un experto en creación de contenido 3D para simulaciones militares, con una formación sólida y una pasión por la tecnología y el detalle.</p>
    </section>
    <section id="experiencia">
        <h2>Experiencia laboral</h2>
        <div>
            <h3>Escribano Mechanical & Engineering</h3>
            <p>Generalista 3D en Simulación Militar (abril 2018 - actualidad)</p>
            <ul>
                <li>Creación de modelos 3D realistas y aplicación de texturas para torres y sistemas de armamento.</li>
                <li>Diseño de movimientos y operaciones realistas para las simulaciones.</li>
                <li>Presentaciones ejecutivas: Realización de demostraciones interactivas para proyectos nacionales e internacionales.</li>
                <li>Diseño de escenarios: Creación de entornos virtuales precisos para simulaciones.</li>
                <li>Investigación Continua: Mantenimiento al día de las últimas tecnologías en simulación y armamento militar.</li>
            </ul>
        </div>
    </section>
    <section id="proyectos">
        <h2>Proyectos destacados</h2>
        <!-- Proyectos van aquí -->
    </section>
    <section id="contacto">
        <h2>Contacto</h2>
        <p>¿Quieres colaborar en un proyecto o necesitas más información? No dudes en ponerte en contacto:</p>
        <a href="https://www.linkedin.com/in/carlostaranco/" class="button fadeIn" target="_blank">Mi LinkedIn</a>
        <a href="mailto:tarancodelgadocarlos@gmail.com" class="button fadeIn">Enviar correo</a>
    </section>
    <footer>
        <p>&copy; 2025 Carlos Taranco Delgado. Todos los derechos reservados.</p>
    </footer>
    <script>
        function toggleNav() {
            document.getElementById('menu').classList.toggle('open');
        }
    </script>
</body>
</html>

