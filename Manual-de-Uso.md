| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Inserindo versão 1.0|Miguel Pimentel|
|22/06/2017|1.1|Inserindo funções do PagSeguro|Daniel Moura e Gustavo Lopes|
|23/06/2017|1.2|Inserindo funções de geração de models|Eduardo Gomes e Mateus Andrade|
|23/06/2017|1.3|Atualizando funcionamento da Models dos Produtos|Miguel Pimentel|
|23/06/2017|1.4|Atualizando parte do PagSeguro| Gustavo Lopes, Daniel Moura, Harrison Pedro|


## Versão 1.0

Após a instalação, você estará pronto para utilizar o framework.

### Pagamento com cartão de crédito via PagSeguro

São fornecidadas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

'''ruby
rake pagseguro["seu_token", "seu_email"]
'''

Como resultado, será cria criados os arquivos:

pagseguro.rb

No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

### Pagamento com cartão de crédito via PagSeguro

São fornecidadas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

'''ruby
rake pagseguro["seu_token", "seu_email"]
'''

Como resultado, será cria criados os arquivos:

pagseguro.rb

No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

#### Pagamentos

Para realizar um requisão de pagamento, é necessário instanciar a classe PagSeguroPayment em sua controller de checkout.

'''ruby

module E4commerce

require "pagseguro"
require "e4commerce"

    class PagSeguroPayment < E4commerce::E4CPayment

        # Email and token for different profiles to authenticate paymeny
        # e4c_payment, class must inheritate from E4commerce::E4CPayment
        def create_payment(e4c_payment, email, token)
            
            payment = PagSeguro::PaymentRequest.new

            payment = PagSeguro::PaymentRequest.new(email: email, token: token)

            payment.reference = order.id
            payment.notification_url = notifications_url
            payment.redirect_url = processing_url

            e4c_payment.product_list.each do |product|
              payment.items << {
                description: product.title,
                id: product.serial_number,
                amount: product.unit_price
              }
            end

            response = payment.register

            if response.errors.any?
              raise response.errors.join("\n")
            else
              redirect_to response.url
            end
        end

        def calculate_total(product_list)
          total = 0
          product_list.each do |product|
             total += product.unit_price
          end

          total
        end
    
        def add_product(product)
           self.product_list << product
        end

        def create_notification(notification_code_param)
            transaction = PagSeguro::Transaction.find_by_notification_code(params[:notification_code_param])

            if transaction.errors.empty?
              # Processa a notificação. A melhor maneira de se fazer isso é realizar
              # o processamento em background. Uma boa alternativa para isso é a
              # biblioteca Sidekiq.
            end

            render nothing: true, status: 200
        end

    end

end

```

O usuário ao instalar a gem precisa utilizar a classe PagSeguroPayment e instanciar um objeto e seguir os passos: 

'''ruby

pagamento = E4Commerce::PagSeguroPayment.new
pagamento.add_product(product)
pagamento.calculate_total(pagamento.product_list)
pagamento.create_payment("pagamento herdado","email","token")

```

#### Notificações

O PagSeguro irá notificar a URL presente no processo de checkout. Isso acontecerá por meio PagSeguro::PaymentRequest#notification_url. Esta URL irá receber o código da notificação e tipo de notificação, e partir disso pode-se ter informações mais detalhadas sobre o pagamento. 


''' ruby

  def create_notification(notification_code)
    transaction = PagSeguro::Transaction.find_by_notification_code(notification_code)

    if transaction.errors.empty?
      # Processa a notificação. A melhor maneira de se fazer isso é realizar
      # o processamento em background. Uma boa alternativa para isso é a
      # biblioteca Sidekiq.
    end

    render nothing: true, status: 200
  end

```

#### Models de Produtos

O E4Commerce possui a funcionalidade criar Models que Herdam de Classes como o E4CProduct, que é uma classe abstrata criada na aplicação. A partir de rake é possível definir tasks que geram uma model com quantos atributos o usuário precisar, ainda validando entradas de nomes de classes.

A classe E4CProduct apresenta uma interface genérica para produtos, ele contém os seguintes atributos

```ruby 
	attr_accessor :title
	attr_accessor :serial_number
	attr_accessor :brand
	attr_accessor :unit_price
```

Para criar uma classe com propriedades específicas você precisa herdar da classe E4CProduct

```ruby
       your_product_class < E4commerce::E4CProduct 
```

Outra forma, pode ser a partir da utização do rake: 

###### Utilização

No console, para gerar uma model de Sapatos, digite:

```shell
      rake product:generate_model[Sapato,E4CProduct,cor,tamanho]
```

Também é possível criar outras models a partir de outros tipos de produtos e adicionar quantos atributos for necessário para a model.

```shell
     rake product:generate_model[Camiseta,AnotherProduct,listras,tamanho,gola]
```

você pode realizar a sobreescrita do método initialize, por exemplo

```ruby
	attr_accessor :color
	attr_accessor :size


   def initialize(title, serial_number, brand, unit_price, color, size)
        @title = title
	@serial_number = serial_number
	@brand = brand
	@unit_price = unit_price
	@color = color
	@size = size
   end
```