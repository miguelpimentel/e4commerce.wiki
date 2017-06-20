| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Inserindo versão 1.0|Miguel Pimentel|


## Versão 1.0

Após a instalação, você estará pronto para utilizar o framework.

### Pagamento com cartão de crédito via PagSeguro

São fornecidadas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

```ruby
rake pagseguro["seu_token", "seu_email"]
```

Como resultado, será cria criados os arquivos:

pagseguro.rb

No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

#### Pagamentos

Para realizar um requisão de pagamento, é necessário instanciar a classe PagSeguro. Para boas práticas, isso deverá ser feito em sua controller de checkout.



```ruby
class CheckoutController < ApplicationController
  def create
    # O modo como você irá armazenar os produtos que estão sendo comprados
    # depende de você. Neste caso, temos um modelo Order que referência os
    # produtos que estão sendo comprados.
    order = Order.find(params[:id])

    payment = PagSeguro::PaymentRequest.new

    # Você também pode fazer o request de pagamento usando credenciais
    # diferentes, como no exemplo abaixo

    payment = PagSeguro::PaymentRequest.new(email: 'abc@email', token: 'token')

    payment.reference = order.id
    payment.notification_url = notifications_url
    payment.redirect_url = processing_url

    order.products.each do |product|
      payment.items << {
        id: product.id,
        description: product.title,
        amount: product.price,
        weight: product.weight
      }
    end

    # Caso você precise passar parâmetros para a api que ainda não foram
    # mapeados na gem, você pode fazer de maneira dinâmica utilizando um
    # simples hash.
    payment.extra_params << { paramName: 'paramValue' }
    payment.extra_params << { senderBirthDate: '07/05/1981' }
    payment.extra_params << { extraAmount: '-15.00' }

    response = payment.register

    # Caso o processo de checkout tenha dado errado, lança uma exceção.
    # Assim, um serviço de rastreamento de exceções ou até mesmo a gem
    # exception_notification poderá notificar sobre o ocorrido.
    #
    # Se estiver tudo certo, redireciona o comprador para o PagSeguro.
    if response.errors.any?
      raise response.errors.join("\n")
    else
      redirect_to response.url
    end
  end
end
```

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
```ruby