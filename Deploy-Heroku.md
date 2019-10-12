# Instalando _Heroku_
## MAC OS
`$ brew tap heroku/brew && brew install heroku`

Também existe a possibilidade de utilizar o instalador:

[Download](https://cli-assets.heroku.com/heroku.pkg)

## Windows
[Windows 64-bit](https://cli-assets.heroku.com/heroku-x64.exe)

[Windows 32-bit](https://cli-assets.heroku.com/heroku-x86.exe)

## Ubuntu
`$ sudo snap install --classic heroku`

# Criando um projeto no _Heroku_
Inicialmente, com sua conta logada, entre no seguinte link:
[App _Heroku_](https://dashboard.heroku.com/apps)



# Realizando _Deploy_ do Banco de dados

`$ heroku addons:create heroku-postgresql:hobby-dev -a <nome-projeto>`

`$ heroku addons`

`$ heroku pg:info -a <nome-projeto>`

`$ heroku pg:psql -a <nome-projeto>`

`$ heroku pg:psql -a <nome-projeto> < <ddl.sql>`