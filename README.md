# nota-nodejs-install

<h1>Comando instalação Node.js</h1>
<p>repositorio</p>

	curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
</br>
<p>Instala</p>

	sudo apt install -y nodejs
</br>
<p>rodar arquivo node de teste</p>

	node arquivo_node.js
</br>
<p>Iniciar arquivo node em segundo plano</p>

	pm2 start server.js
	pm2 save
	pm2 startup
</br>
<h1>Instalar Google Chrome (headless) no Ubuntu Server</h1>
<p>repositorio</p>

	wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
</br>
<p>permição</p>

	sudo chmod -R 777 google-chrome-stable_current_amd64.deb
</br>
<p>instalação</p>

	./google-chrome-stable_current_amd64.deb
</br>
<p>seder erro dedependencias</p>

	sudo apt --fix-broken install -y
</br>
<h1>Instalar ChromeDriver</h1>
<p>install</p>

	sudo apt install chromium-chromedriver -y
</br>
<h1>Instalar Selenium no Node.js</h1>
<p>entre na pasta do projeto</p>

	cd /sua_pasta_prjeto_node_js
</br>
<p>Instale o selenium no node:</p>

	npm install selenium-webdriver
</br>
<p>Modelo de arquivo NODE.js</p>

	const { Builder, By, Key } = require('selenium-webdriver');
	const chrome = require('selenium-webdriver/chrome');

	async function run() {

	const options = new chrome.Options();
	options.addArguments(
  		'--headless=new',
  		'--no-sandbox',
  		'--disable-dev-shm-usage',
  		'--disable-gpu'
	);

	let driver = await new Builder()
  	.forBrowser('chrome')
  	.setChromeOptions(options)
  	.build();

	try {
  		await driver.get('https://google.com');

  		const input = await driver.findElement(By.name('q'));
  		await input.sendKeys('teste no servidor', Key.RETURN);

  		console.log("👉 Teste OK! Selenium está funcionando headless.");
	} catch (e) {
  		console.log("Erro:", e);
	} finally {
  		await driver.quit();
	}
	}

	run();

</br>

<h1>Instalando XVFB</h1>
<p>para simularinterface</p>

	sudo apt install xvfb
</br>


