# my-first-code
My first HTML coding project

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cristan Kadusale Antalan</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #101827;
  color: white;
  line-height: 1.7;
}

header {
  padding: 25px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #293548;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #7dd3fc;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 15px;
  font-size: 14px;
}

.hero {
  min-height: 75vh;
  padding: 100px 8%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background: linear-gradient(135deg, #101827, #17365a);
}

.tag {
  color: #7dd3fc;
  letter-spacing: 3px;
  font-size: 12px;
  margin-bottom: 20px;
}

h1 {
  font-size: clamp(38px, 8vw, 65px);
  line-height: 1.15;
  margin-bottom: 15px;
}

h2 {
  color: #7dd3fc;
  margin-bottom: 15px;
}

.description {
  max-width: 550px;
  color: #cbd5e1;
  margin: 15px 0 25px;
}

.button {
  display: inline-block;
  background: #38bdf8;
  color: #101827;
  padding: 12px 25px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
  width: fit-content;
}

section {
  padding: 75px 8%;
}

.about {
  background: #172235;
}

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 20px;
}

.skills span {
  background: #263a54;
  padding: 10px 18px;
  border-radius: 20px;
  color: #7dd3fc;
}

.project {
  background: #172235;
  padding: 25px;
  border-radius: 12px;
  margin-top: 20px;
  border: 1px solid #34445b;
}

footer {
  text-align: center;
  padding: 25px;
  color: #94a3b8;
  border-top: 1px solid #293548;
}

@media (max-width: 500px) {
  nav a {
    margin-left: 7px;
    font-size: 12px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">CKA.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
  </nav>
</header>

<div class="hero" id="home">
  <div class="tag">WELCOME TO MY PORTFOLIO</div>

  <h1>Hello, I'm<br>Cristan.</h1>

  <h2>Future Engineer & Developer.</h2>

  <p class="description">
    Welcome to my personal website.
    I'm exploring engineering, technology,
    creativity, and the world of coding.
  </p>

  <a href="#about" class="button">Discover More</a>
</div>

<section class="about" id="about">
  <h2>About Me</h2>

  <p>
    I'm Cristan Kadusale Antalan, a student
    with big ambitions, a passion for learning,
    and a vision beyond boundaries.
  </p>

  <div class="skills">
    <span>Engineering</span>
    <span>Technology</span>
    <span>HTML</span>
    <span>Creativity</span>
  </div>
</section>

<section id="projects">
  <h2>My First Project</h2>

  <div class="project">
    <h3>My First Code</h3>
    <p>
      Every expert starts as a beginner.
      This is where my coding journey begins.
    </p>
  </div>
</section>

<footer>
  © 2026 Cristan Kadusale Antalan
  <br>
  Vision Beyond Boundaries.
</footer>

</body>
</html>
