| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Inserindo versão 1.0|Miguel Pimentel|
|22/06/2017|1.1|Inserindo funções do PagSeguro|Daniel Moura e Gustavo Lopes|
|23/06/2017|1.2|Inserindo funções de geração de models|Eduardo Gomes e Mateus Andrade|
|23/06/2017|1.3|Atualizando funcionamento da Models dos Produtos|Miguel Pimentel|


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

#### Pagamentos

Para realizar um requisão de pagamento, é necessário instanciar a classe PagSeguro. Para boas práticas, isso deverá ser feito em sua controller de checkout.



'''ruby
module E4commerce

require "pagseguro"

    class PagSeguroPayment

        # Email and token for different profiles to authenticate paymeny
        # e4c_payment, class must inheritate from E4commerce::E4CPayment
        def self.create_payment(e4c_payment, email, token)
            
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
    
        def self.create_notification(notification_code_param)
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

O usuário ao implementar a gem precisa utilizar a classe PagSeguroPayment como E4Commerce::PagSeguroPayment.create_payment("pagamento herdado","email","token")

#### Notificações

O PagSeguro irá notificar a URL presente no processo de checkout. Isso acontecerá por meio PagSeguro::PaymentRequest#notification_url. Esta URL irá receber o código da notificação e tipo de notificação, e partir disso pode-se ter informações mais detalhadas sobre o pagamento. 


```ruby
class NotificationsController < ApplicationController
  skip_before_filter :verify_authenticity_token, only: :create

  def create
    transaction = PagSeguro::Transaction.find_by_notification_code(params[:notificationCode])

    if transaction.errors.empty?
      # Processa a notificação. A melhor maneira de se fazer isso é realizar
      # o processamento em background. Uma boa alternativa para isso é a
      # biblioteca Sidekiq.
    end

    render nothing: true, status: 200
  end
end
```
### Consultas


* Transações abandonadas

Para ter acesso ao número de transações, e o histórico de transações abandonadas

report = PagSeguro::Transaction.find_abandoned

while report.next_page?
  report.next_page!
  puts "=> Page #{report.page}"

  abort "=> Errors: #{report.errors.join("\n")}" unless report.valid?

  puts "=> Report was created at: #{report.created_at}"
  puts

  report.transactions.each do |transaction|
    puts "=> Abandoned transaction"
    puts "   created at: #{transaction.created_at}"
    puts "   code: #{transaction.code}"
    puts "   type_id: #{transaction.type_id}"
    puts "   gross amount: #{transaction.gross_amount}"
    puts
  end
end

* Histórico de transações

Para ter acesso ao histórico de transações

```ruby
report = PagSeguro::Transaction.find_by_date

while report.next_page?
  report.next_page!
  puts "== Page #{report.page}"
  abort "=> Errors: #{report.errors.join("\n")}" unless report.valid?
  puts "Report created on #{report.created_at}"
  puts

  report.transactions.each do |transaction|
    puts "=> Transaction"
    puts "   created_at: #{transaction.created_at}"
    puts "   code: #{transaction.code}"
    puts "   cancellation_source: #{transaction.cancellation_source}"
    puts "   payment method: #{transaction.payment_method.type}"
    puts "   gross amount: #{transaction.gross_amount}"
    puts "   updated at: #{transaction.updated_at}"
    puts
  end
end
```


* Histórico de status de Transações

Histórico de mudança de status em transações

```ruby
response = PagSeguro::Transaction.find_status_history("transaction_code")

response.each do |status|
  puts "STATUS:"
  puts "  code: #{status.code}"
  puts "  date: #{status.date}"
  puts "  notification_code: #{status.notification_code}"
end
```

* Opções de Parcelamento

As opções de parcelamento para um valor específico

```ruby
installments = PagSeguro::Installment.find("100.00")

puts "=> INSTALLMENTS"
puts
installments.each do |installment|
  puts installment.inspect
end

visa_installments = PagSeguro::Installment.find("100.00", "visa")

puts
puts "=> VISA INSTALLMENTS"
puts
visa_installments.each do |installment|
  puts installment.inspect
end
```

#### Modelos de Aplicações

* Estorno de Transações

É possível estornar o clientes para os seguintes casos: Produto Pago(3), Disponível(4) e Em disputa(5)

```ruby
  refund = PagSeguro::Refund.new
  refund.transaction_code = "D5D5BE444148407891E497B421975599"

  response = refund.register

  if response.errors.any?
    puts response.errors.join("\n")
  else
    puts "=> REFUND RESPONSE"
    puts response.result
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