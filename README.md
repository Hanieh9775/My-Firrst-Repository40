<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Developer Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "Segoe UI", sans-serif;
}

body {
    background: linear-gradient(120deg, #0f2027, #203a43, #2c5364);
    color: #ffffff;
    scroll-behavior: smooth;
}

header {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h1 {
    font-size: 3rem;
    margin-bottom: 10px;
}

.hero p {
    opacity: 0.8;
    margin-bottom: 25px;
}

.hero button {
    padding: 12px 25px;
    background: #38bdf8;
    border: none;
    border-radius: 30px;
    color: #000;
    cursor: pointer;
    transition: 0.3s;
}

.hero button:hover {
    transform: scale(1.1);
    background: #0ea5e9;
}

section {
    padding: 80px 10%;
}

.section-title {
    font-size: 2rem;
    margin-bottom: 40px;
    text-align: center;
}

.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
    gap: 20px;
}

.card {
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    padding: 20px;
    transition: 0.4s;
}

.card:hover {
    transform: translateY(-10px);
    background: rgba(255,255,255,0.1);
}

footer {
    text-align: center;
    padding: 30px;
    opacity: 0.6;
}

.contact input, .contact textarea {
    width: 100%;
    padding: 12px;
    margin-bottom: 15px;
    border: none;
    border-radius: 10px;
}

.contact button {
    padding: 12px 20px;
    background: #22c55e;
    border: none;
    border-radius: 20px;
    cursor: pointer;
    font-weight: bold;
}
</style>
</head>

<body>

<header>
    <div class="hero">
        <h1>John Developer</h1>
        <p>Creative Web Designer & Frontend Engineer</p>
        <button onclick="document.getElementById('projects').scrollIntoView()">View Projects</button>
    </div>
</header>

<section id="projects">
    <h2 class="section-title">My Projects</h2>
    <div class="projects">
        <div class="card">
            <h3>Weather App</h3>
            <p>Real-time weather dashboard using modern UI principles.</p>
        </div>
        <div class="card">
            <h3>Task Manager</h3>
            <p>Advanced productivity tool with local storage sync.</p>
        </div>
        <div class="card">
            <h3>AI Chat Interface</h3>
            <p>Minimal chat UI with real-time message animations.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2 class="section-title">Contact Me</h2>
    <div class="contact">
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <textarea rows="5" placeholder="Your Message"></textarea>
        <button onclick="sendMessage()">Send Message</button>
    </div>
</section>

<footer>
    © 2025 John Developer | All Rights Reserved
</footer>

<script>
function sendMessage() {
    alert("Message sent successfully!");
}
</script>

</body>
</html>
