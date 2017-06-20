


Após a instalação, você estará pronto para utilizar o framework.

### Pagamento com cartão de crédito via PagSeguro

São fornecidadas várias serviços, tais como criar requisições de pagamento, consultar transações por código, consultar transações por intervalos de datas, consultar transações abandonadas, receber notificações, enviar estorno de transações e cancelar transações.

Para ter acesso a essas funcionalidades, você deve primeiramente executar o comando:

```ruby
rake pagseguro["seu_token", "seu_email"]
```

Como resultado, serão criados os arquivos:

pagseguro.rb
CheckoutController.rb
NotificationsController.rb


No caso, seu token e email estão associados a sua conta
[PagSeguro](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml#rmcl)

