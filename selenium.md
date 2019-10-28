# Selenium IDE e Side Runner

## Criação de testes com o Selenium IDE

* Acesse: https://www.seleniumhq.org/selenium-ide/
* Instale o plugin do Selenium para Chrome ou Firefox
* No Chrome o Selenium será disponibilizado como um ícone no final da barra de endereço, como mostra a Figura 1

![Acesso ao Selenium IDE no Chrome](https://github.com/rodrigoprestesmachado/vvs/blob/master/selenium/img/seleniumExtension.png)
 
Figura 1 - Acesso ao Selenium IDE no Chrome

* Depois de acessar, escolha a opção “Record a new test in a new Project” para criar um caso de teste
* Informe um nome para o projeto, como exemplo, informe “IFRS”
* Logo, informe a URL do sistema que será testado, por exemplo "http://www.poa.ifrs.edu.br
* Como botão de gravação ligado, navegue pela página no IFRS até chegar no curso de sistemas para internet
* Utilizando o comando `assert text` verifique se a página do curso possui a informação de "Carga horária"
* Logo, atribua e salve o caso de teste com a extensão `.side`. Um exemplo, de um caso de teste para a página do curso de sistemas para a internet pode ser encontrado [aqui](https://github.com/rodrigoprestesmachado/vvs/blob/master/selenium/ifrs.side)

## Instalação do Selenium-side-runner

O Selenium Side Runner é uma aplicação que permite chamar a execução de um navegador na linha de comando e, assim, executar casos de testes no formato `.side`

### Instalação do nodejs no Ubuntu
`sudo apt update`

`sudo apt install nodejs`
 
### Instalação do npm no Ubuntu
`sudo apt install npm`

### Instalação do Selenium Side Runner no Ubuntu
`sudo npm install -g selenium-side-runner`

### Instalação do driver para Firefox ou Chrome
Firefox: `sudo npm install -g geckodriver`

Chrome: `sudo npm install -g chromedriver`

### Finalmente para executar o Side Runner no Firefox ou Chrome
`selenium-side-runner -c "browserName=firefox"` [IFRS.side](https://github.com/rodrigoprestesmachado/vvs/blob/master/selenium/ifrs.side)

`selenium-side-runner -c "browserName=chrome"` [IFRS.side](https://github.com/rodrigoprestesmachado/vvs/blob/master/selenium/ifrs.side)

**NOTA:** não execute o selenium-side-runner com o sudo!


