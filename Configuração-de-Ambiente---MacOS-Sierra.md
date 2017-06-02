| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/05/2017|1.0|Inserindo configuração de ambiente para MacOS|Miguel Pimentel|


# Configurando ambiente no MacSierra:

## Instale o Homebrew

O Homebrew facilita a compilação e instalação de pacotes, para fazer uso desta tecnologia insira o seguinte comando no terminal:

    #  ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Instalando Ruby 2.3.3 

    brew install rbenv ruby-build

    # Add rbenv to bash so that it loads every time you open a terminal 
    echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
    source ~/.bash_profile

    # Install Ruby 
    rbenv install 2.3.3
    rbenv global 2.3.3
   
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

Instale o rails

    gem install rails -v 5.0.1

Integre o rails com o rbenv

    rbenv rehash

Verifique se a instalação foi concluída

    rails -v
    # Rails 5.0.1

## Configurando o Banco de Dados

## MySQL

Instale o mySQL

    brew install mysql

E finalize, com este comando 

    # To have launchd start mysql at login:
    ln -sfv /usr/local/opt/mysql/*plist ~/Library/LaunchAgents

    # Then to load mysql now:
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist

A configuração padrão define o usuário como root e sem senha.


## PostgreeSQL

Instale o PostgreeSQL

    brew install postgresql

E finalize com este comando

    # To have launchd start postgresql at login:
    ln -sfv /usr/local/opt/postgresql/*plist ~/Library/LaunchAgents

    # Then to load postgresql now:
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist

Por padrão o nome do usuário é o mesmo que o do Sistema Operacional(SO), e sem senha.

## Guia rápido

    rails new myapp
 
    #### If you want to use MySQL
    rails new myapp -d mysql
 
    #### If you want to use Postgres
    # Note you will need to change config/database.yml's username to be
    # the same as your OSX user account. (for example, mine is 'chris')
    rails new myapp -d postgresql

    # Move into the application directory
    cd myapp

    # If you setup MySQL or Postgres with a username/password, modify the
    # config/database.yml file to contain the username/password that you specified

    # Create the database
    rake db:create

    rails server
