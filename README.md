# Myprofil
Laura's Profil
<!DOCTYPE html>
<html>
<head>
	<title>Laura Patrelle's profile</title>
	<meta name="description"content="This is the profile of Laura">
	<meta charset="utf-8">
	<script src="https://kit.fontawesome.com/1fb2fd5bf8.js" crossorigin="anonymous"></script>
	<link rel="stylesheet" type="text/css" href="style.css">

</head>


<body>

	<div class="container">
		
		<div class="card-white" id="introduction">
			<h1>Hello, I’m Laura</h1>
			<img src="images/Laura.png" class="img-circle" width=“100” alt="Laura Patrelle">
			<p>
				I am a first-year student at IÉSEG School of Management in Paris, currently pursuing a Bachelor in International Business.I am particularly interested in marketing, finance, and international trade.
				For my LeWagon project i created a greate app call UniMealMate that create personalised low-cost meal plan and grocery list for student.
			</p>
			<a href=“#” class="btn-blue">Discover UniMealMate</a>
		</div>

		<div class="card-white">
			<h2>Discover the World 🌎</h2>
			<p>
				I'm passionate about <strong>discorvering the world</strong> and new culture
			</p>
		</div>

		<div class="card-white">
			<h2>Food & cooking 🥘</h2>
			<p>
				I'm passionate about <strong>making meals</strong>
			</p>
		</div>

		<div class="card-white">
			<h2>Learning new skill 🛠️</h2>
			<p>
				I'm passionate about <strong>learning new skills</strong>
			</p>
		</div>

		<div class="card-white">
			<h2>Follow me</h2>
			<ul class="list-inline">
				<li>
					<a href="https://www.linkedin.com/in/laura-patrelle-340298384/" target="-blank"> <i class="fa-brands fa-square-linkedin"></i>
				</a>
				</li>
					<li>
					<a href="https://www.microsoft.com/fr-fr/microsoft-365/outlook/email-and-calendar-software-microsoft-outlook?deeplink=%2Fmail%2F&sdf=0" target="-blank"> <i class="fa-solid fa-envelopes-bulk"></i>
					</a>
				</li>
					<li>
					<a href="" target="-blank">UniMealMate</a>
				</li>
			</ul>
		</div>

	</div>
</body>
</html>

/* Colors and fonts */
body {
  background: #FFF1E5;
  color: #000000;
  font-family: Helvetica;
  font-size: 17px;
  font-weight: lighter;
}
h1, h2, h3 {
  font-family: Courier;
}
h1 {
  color:#780116;
  font-size: 32px;
  font-weight: 900;
}
h2 {
  color:#61A967;
  font-size: 24px;
  font-weight: lighter;
  font-weight: 500;
}
a{
  font font-family: Roboto;
  text-decoration: none;
  color:#9F031F;
  font-weight: 600;
  font-size: 16px;
}
a: hover {
  color: black;
}

/* Custom design with class */

.container {
  width: 700px;
  margin: 40px auto;
}
@media (max-width:500px) {
  .container {
    width: 90%;
  }
}
.card-white {
  background-color: white;
  padding: 40px;
  box-shadow: 0px 10px 30px rgba(0,0,0,0,1);
  border-radius: 4px;
  text-align: center;
  margin-bottom: 20px;
}
.img-circle {
  border-radius: 50%;
}
.btn-blue {
  background-color: #9F031F;
  color: white;
  padding: 15px 20px;
  border-radius: 4px;
}
.btn-blue:hover {
  background-color: black;
  color: white;
  padding-left:Opx;
}
.list-inline li {
  display: inline;
  padding: 10px;
  list style: none;
}
.list-inline i {
  font-size: 50px;
  color: rgb(230,230,230);
}
.list-inline i:hover {
  color: black;
}
#introduction p {
  margin-bottom: 40px;
}
