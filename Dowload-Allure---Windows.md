Welcome to the AllureReport_Cypress wiki!

# Instalação do allure no Windows

* Em algumas situações ao tentar executar o comandos do allure como, `allure --version` `allure serve`... Uma mensagem indesejada de `allure command not found` é apresentada, mesmo seguindo os passos de instalação e configuração, isso ainda é possível acontecer... Mas fique tranquilo podemos resolver isso de forma rápida e objetiva seguindo os seguintes passos:

**1º Passo**: Fazer o download do allure - Para facilitar nossa busca, eu encontrei este conteúdo com algumas versões de releases do allure, mas você também pode encontrar buscando no google por `allure download`: 

```
https://github.com/allure-framework/allure2/releases
```

**2º Passo**: Após o acesso, basta baixar o arquivo em .zip e descompactar onde desejar.

Após descompactar o arquivo, siga os seguintes passos: 

**3º Passo**: Abrir a pasta bin e copiar todo o diretório como o exemplo a seguir >> `C:\Users\felip\Downloads\allure-2.17.2\bin`

Feito isso, vamos adicionar o caminho dentro do path nas variáveis de ambiente, seguindo os passos abaixo: 

**4º Passo**: windows >> Configurações >> busca por variáveis de ambiente >> Selecionar a opção Editar as variáveis de ambiente do sistema >> Detro de propriedades do sistema >> Selecionar variáveis de ambiente >> Em variáveis do sistema procurar por Path e clicar em editar >> Ao abrir colar o caminho do diretório onde se encontra o allure.

Feito isso, basta executar os comandos que apresentaram not found, importante dizer também que em alguns casos se faz necessário reiniciar o terminal para que seja carregado novamente as variáveis de ambiente do sistema.

Fim !!!
 


