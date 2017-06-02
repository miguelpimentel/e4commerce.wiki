| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Adição da folha de estilo|Miguel Pimentel|

# Introdução 

Em rails, existem convenções de código que foram utilizados no programa.

# Convenções de nomes em Rails #

## Convenções gerais do ruby ##

Classes estão em `CamelCase`.

Métodos e variáveis estão em `snake_case`.

Métodos com  `?` retornam um booleano.

Na documentação, `::method_name` denota um *método de classe*, enquanto `#nome do método` denota um *método de instância*.

## Banco de dados ##

*Tabelas do banco de dados* usam `snake_case`. Nomes de tabelas estão no **plural**.

*Nomes de Colunas* no banco de dados usam `snake_case`, mas geralmente estão no **singular**.

Exemplo:

```
+--------------------------+
| bigfoot_sightings        |
+------------+-------------+
| id         | ID          |
| sighted_at | DATETIME    |
| location   | STRING      |
| profile_id | FOREIGN KEY |
+------------+-------------+

+------------------------------+
| profiles                     |
+---------------------+--------+
| id                  | ID     |
| name                | STRING |
| years_of_experience | INT    |
+---------------------+--------+
```

## Model ##

Os nomes de models usam `CamelCase`. Estão no **singular**,  e mapeiam automaticamente os bancos de dados no plural das tabelas do banco de dados.

Os *atributos* da model e seus *métodos* utilizam `snake_case` e referenciam os nomes de suas colunas no banco de dados.

Os arquivos models se encontram em `app/models/#{singular_model_name}.rb`.

Exemplo:

```ruby
# app/models/bigfoot_sighting.rb
class BigfootSighting < ActiveRecord::Base
  # This class will have these attributes: id, sighted_at, location
end
```
```ruby
# app/models/profile.rb
class Profile < ActiveRecord::Base
  # Methods follow the same conventions as attributes
  def veteran_hunter?
    years_of_experience > 2
  end
end
```

### Relacionamentos das Models ###

Relacionamentos utilizam `snake_case` e seguem os tipos de relações, `has_one` e `belongs_to` estão no singular enquanto 'has_many' está no plural.  

O Rails espera chaves estrangeiras no banco de dados para ter um sufixo "id", e mapeiam relações para estas chaves automaticamente se os nomes estão alinhados.

Exemplo:

```ruby
# app/models/bigfoot_sighting.rb
class BigfootSighting < ActiveRecord::Base
  # This knows to use the profile_id field in the database
  belongs_to :profile
end
```
```ruby
# app/models/profile.rb
class Profile < ActiveRecord::Base
  # This knows to look at the BigfootSighting class and find the foreign key in that table
  has_many :bigfoot_sightings
end
```

## Controllers ##

Os nomes das controllers utilizam `CamelCase` e possuem `Controller` como sufixo. O sufixo `Controller` está sempre no singular. Os nomes dos resources estão normalmente no **plural**>   

Controller *actions* utilizam `snake_case` e normalmente estão relacionadas a nomes de rotas padrões em Rails definidas em (`index`, `show`, `new`, `create`, `edit`, `update`, `delete`).


Os arquivos das controllers se localizam em `app/controllers/#{resource_name}_controller.rb`.

Exemplo:

```ruby
# app/controllers/bigfoot_sightings_controller.rb
BigfootSightingsController < ApplicationController
  def index
    # ...
  end
  def show
    # ...
  end
  # etc
end
```

```ruby
# app/controllers/profiles_controller.rb
ProfilesController < ApplicationController
  def show
    # ...
  end
  # etc
end
```

## Rotas ##

Os nomes das rotas estão em `snake_case`, e normalmente estão relacionados a uma controller específica. Quase sempre as rotas estão no plural e utilizam `resources`. no plural


[Singular routes](http://edgeguides.rubyonrails.org/routing.html#singular-resources) é um caso especial . Estes utilizam o `resource` no singular. Entretanto, eles continuando mapeando a controller para o plural por padrão.
Exemplo:

```ruby
resources :bigfoot_sightings
# Users can only see their own profiles, so we'll use `/profile` instead
# of putting an id in the URL.
resource :profile
```

## Views ##

Os arquivos view, por padrão, referenciam a controller e a ação a qual elas estão interligadas.

Arquivos view se encontram em `app/views/#{resource_name}/#{action_name}.html.erb`.

Exemplos:

 * `app/views/bigfoot_sightings/index.html.erb`
 * `app/views/bigfoot_sightings/show.html.erb`
 * `app/views/profile/show.html.erb`