| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Inserindo versão 1.0|Miguel Pimentel|
|22/06/2017|1.1|Inserindo funções do PagSeguro|Daniel Moura e Gustavo Lopes|
|23/06/2017|1.2|Inserindo funções de geração de models|Eduardo Gomes e Mateus Andrade|
|23/06/2017|1.3|Atualizando funcionamento da Models dos Produtos|Miguel Pimentel|
|23/06/2017|1.4|Atualizando parte do PagSeguro| Gustavo Lopes, Daniel Moura, Harrison Pedro|
|23/06/2017|1.5|Inserindo funções do boleto|Harrison Pedro|


## Versão 1.0

Após a instalação, você estará pronto para utilizar o framework.

### Pagamento com cartão de crédito via PagSeguro

<p align="justify">São fornecidadas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

<p align="justify">Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

```ruby
rake pagseguro["seu_token", "seu_email"]
```

Como resultado, será cria criados os arquivos:

pagseguro.rb

No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

### Pagamento com cartão de crédito via PagSeguro

<p align="justify">São fornecidas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

<p align="justify">Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

```ruby
rake pagseguro["seu_token", "seu_email"]
```

Como resultado, será cria criados os arquivos:

pagseguro.rb

No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

### Pagamento via boleto bancário
<p align="justify">Para realizar um requisição de pagamento, é necessário instanciar uma das classes filhas[ItauBillet, BradescoBillet...] da classe BankBilet em sua controller de checkout, e também instanciar um objeto da classe Client provendo todas as informações requeridas ao inicializa-lo.

<p align="justify">As informações necessárias ao instanciar um objeto cliente são:
cedente, documento_cedente, sacado, sacado_documento, valor, agencia, conta_corrente, convenio, numero_documento, data_vencimento, data_documento, instrucao1, instrucao2, instrucao3 e sacado_endereco.

O usuário ao instalar a gem e instanciar um objeto e seguir os passos: 

```ruby
# user's checkout controller code
cliente = E4Commerce::Client.new(cedente, documento_cedente, sacado...)
pagamento = E4Commerce::ItauBillet.new
pagamento.add_product(product)
pagamento.calculate_total(pagamento.product_list)
pagamento.create_payment(cliente)

```
#### Pagamentos

<p align="justify">Para realizar um requisição de pagamento, é necessário instanciar a classe PagSeguroPayment em sua controller de checkout.

<p align="justify">O usuário ao instalar a gem precisa utilizar a classe PagSeguroPayment e instanciar um objeto e seguir os passos: 

```ruby
# user's checkout controller code
pagamento = E4Commerce::PagSeguroPayment.new
pagamento.add_product(product)
pagamento.calculate_total(pagamento.product_list)
pagamento.create_payment("pagamento herdado","email","token")

```

<p align="justify">Ou ele pode personalizar seu pagamento herdando da classe abstrata E4CPayment, que é uma classe abstrata com alguns métodos e não usando diretamente o PagSeguro.

#### Notificações

<p align="justify">O PagSeguro irá notificar a URL presente no processo de checkout. Isso acontecerá por meio PagSeguro::PaymentRequest#notification_url. Esta URL irá receber o código da notificação e tipo de notificação, e partir disso pode-se ter informações mais detalhadas sobre o pagamento. 


``` ruby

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

<p align="justify">O E4Commerce possui a funcionalidade criar Models que Herdam de Classes como o E4CProduct, que é uma classe abstrata criada na aplicação. A partir de rake é possível definir tasks que geram uma model com quantos atributos o usuário precisar, ainda validando entradas de nomes de classes.

<p align="justify">A classe E4CProduct apresenta uma interface genérica para produtos, ele contém os seguintes atributos

```ruby 
	attr_accessor :title
	attr_accessor :serial_number
	attr_accessor :brand
	attr_accessor :unit_price
```

<p align="justify">Para criar uma classe com propriedades específicas você precisa herdar da classe E4CProduct

```ruby
       your_product_class < E4commerce::E4CProduct 
```

Outra forma, pode ser a partir da utização do rake: 

###### Utilização

No console, para gerar uma model de Sapatos, digite:

```shell
      rake product:generate_model[Sapato,E4CProduct,cor,tamanho]
```

<p align="justify">Também é possível criar outras models a partir de outros tipos de produtos e adicionar quantos atributos for necessário para a model.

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