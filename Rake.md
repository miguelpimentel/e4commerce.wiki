
| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Inserindo documento sobre Rake|Miguel Pimentel|


### 1. O que é rake ?

Rake significa Ruby Make, é um uma utilidade standalone do ruby que substitui a utilidade 'make' do unity, e utiliza um arquivo 'Rakefile' e outro .rake para construir/executar uma lista de tarefas. Em rails, rake é normalmente utilizado para tarefas de administração, principalmente aquelas sofisticadas.

### 2. Rakes para tarefas customizadas ?
 

Rakes customizados apresentam um extensão .rake que está localiza em Rails.root/lib/tasks. Pode-se criar tarefas 
rake com o bin/rails generate.

    desc "I am short, but comprehensive description for my cool task"
    task task_name: [:prerequisite_task, :another_task_we_depend_on] do
      # All your magic here
      # Any valid Ruby code is allowed
    end

Para passar argumentos para a tarefa rake:

    task :task_name, [:arg_1] => [:prerequisite_1, :prerequisite_2] do |task, args|
      argument_1 = args.arg_1
    end


Pode agrupar tarefas substituindo elas no namespace:
   
    namespace :db do
      desc "This task does nothing"
      task :nothing do
        # Seriously, nothing
      end
    end


Para chamaria tarefa:
    
    $ bin/rails task_name 
    $ bin/rails "task_name[value 1]" # entire argument string should be quoted
    $ bin/rails db:nothing


### 3. Referências

* [RailsGuide](http://guides.rubyonrails.org/command_line.html#rake)





