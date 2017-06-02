| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|08/05/2017|1.0|Inserindo configuração de ambiente para o Ubuntu 16.04|Miguel Pimentel|

# Configurando ambiente no Ubuntu 16.04

## Instale as dependências do Ruby

    sudo apt-get update
    sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev nodejs

## Instalando Ruby 2.3.3 

     cd
     git clone https://github.com/rbenv/rbenv.git ~/.rbenv
     echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
     echo 'eval "$(rbenv init -)"' >> ~/.bashrc
     exec $SHELL

    git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
    exec $SHELL

    rbenv install 2.3.3
    rbenv global 2.3.3
    ruby -v
 
## Configurando o Git 

Como etapa complementar, pode se configurar o git a partir das etapas abaixo. No caso, substitua o email abaixo com os referentes a sua conta do GitHub.

    git config --global color.ui true
    git config --global user.name "YOUR NAME"
    git config --global user.email "YOUR@EMAIL.com"
    ssh-keygen -t rsa -C "YOUR@EMAIL.com"

Caso opte por uma chave SSH, crie uma a partir do comando abaixo e [cole aqui](https://github.com/settings/keys)

    cat ~/.ssh/id_rsa.pub

Para checar se tudo funcionou conforme o esperado

    ssh -T git@github.com

Você deve receber esta mensagem como resposta

    Hi excid3! You've successfully authenticated, but GitHub does not provide shell access.


## Instalando o Rails 5.0.1

Adicionando o NodeJS

    curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
    sudo apt-get install -y nodejs

Instalando o rails 5.0.1

    gem install rails -v 5.0.1

## Configurando o Banco de Dados

## MySQL

Instale o mySQL

    sudo apt-get install mysql-server mysql-client libmysqlclient-dev


A configuração padrão define o usuário como root e sem senha.


## PostgreeSQL

Instale o PostgreeSQL

    sudo sh -c "echo 'deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
    wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install postgresql-common
    sudo apt-get install postgresql-9.5 libpq-dev

## Configurando PostgeeSQL

O exemplo abaixo apresenta a criação de um usuário Chris com senha Chris. No caso, substitua para o usuário e senha desejados.

    sudo -u postgres createuser chris -s

    # If you would like to set a password for the user, you can do the following
    sudo -u postgres psql
    postgres=# \password chris

## Guia Rápido

    #### If you want to use SQLite (not recommended)
    rails new myapp
  
    #### If you want to use MySQL
    rails new myapp -d mysql

    #### If you want to use Postgres
    # Note that this will expect a postgres user with the same username
    # as your app, you may need to edit config/database.yml to match the
    # user you created earlier
    rails new myapp -d postgresql

    # Move into the application directory
    cd myapp

    # If you setup MySQL or Postgres with a username/password, modify the
    # config/database.yml file to contain the username/password that you specified

    # Create the database
    rake db:create

    rails server
