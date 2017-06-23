## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Criação da estrutura do documento|Eduardo Gomes, Miguel Pimentel, Mateus Andrade, Daniel Moura, Geovanni Oliveira, Harrison Pedro, Felipe Osório, e Gustavo Lopes|
|23/06/2017|2.0|Re-organização do documento seguindo o diagrama de classes|Gustavo Lopes, Harrison Pedro, Mateus Andrade|
|23/06/2017|3.0|Adicionando padrões GRAP's do projeto|Miguel Pimentel e Harrison Pedro|


## Introdução

Este documento visa apresentar os padrões GOF existentes no diagrama de classes do projeto, tal como as justificativas para o uso dos mesmos.

# Padrões GOF's 

### Strategy

Pode-se enxergar nas imagens abaixo que o Strategy é o padrão mais aparente no projeto, já que os hot-spots basicamente utilizam desse padrão, a fim de permitir que o usuário adapte as classes do jeito que ele bem entender.

![Strategy para produtos](http://i.imgur.com/5lHGUHI.png)

![Strategy para tipos de pagamento](http://i.imgur.com/crt54mH.png)

![Strategy para vários boletos](link)


# Padrões GRAP's

* Polimorfismo - (Polymorphism)

O Polimorfimo foi aplicado duas vezes, sempre relacionado com o padrão GoF strategy. No caso, pode ser encontrado em BacnkBillet e suas classes filhas e também em E4CPayment.
Caminho: lib/e4commerce


* Alta coesão - (High Cohesion)

A alata coesão foi aplicada principalmente em relação aos boleto, no qual, as classes específicas de cada boleto podem ser vistas dessas forma. Além disso, essas classes funcionam diferente uma das outras, no caso implementam o boleto de forma diferente. Por este motivo, foi utilizado o strategy.
Caminho: lib/e4commerce

* Baixo acoplamento - (Low Coupling)

O alto acoplamento pode ser pelas classes que sobrescever os métodos abstratos da classe E4CPayment.
Caminho: lib/e4commerce


* Especialista -(Information Expert)

Pode se obsservar este padrão nas classes filhas de BankBillet e PagSeguroPayment, no qual, as classe possuem as informações necessárias.

