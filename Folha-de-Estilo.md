[1. Declaração](#1-declaração)   
[2. Comentários](#2-comentários)    
[3. Formatação](#3-formatação)    
[4. Imports](#4-imports)    
[5. Estilo do Template](#5-estilo-do-template)   
[6. Estilo da View](#6-estilo-da-view)     
[7. Estilo da Model](#7-estilo-da-model)    
[8. Uso do django.conf.settings](#8-uso-do-django.conf.settings)


------------------------------------------------------------------------
## 1. Declaração
* Deve-se evitar a declaração de atributos com nomes inexpressivos. Os atributos, classes e métodos devem ter nomes significativos e claros.

**Não recomendado**
```py
n
```
**Recomendado**
```py
nome
```

* Cada atributo deve ser nomeado em caixa baixa, e quando necessário o uso de mais de uma palavra, deve-se separá-las utilizando um _underscore_.

**Exemplo** 
```py
nome_do_atributo
```
* Classes devem ser nomeadas com a primeira letra em caixa alta, e não deve-se utilizar _underscore_ para separar classes com mais de uma palavra. Não se deve separar o nome da classe do parênteses com espaço.

**Exemplo** 
```py
class NomeClasse():
```
* Classes devem conter substantivos em seu nome, e não se deve utilizar verbos no nome delas.

**Não recomendado**
```py
class RegistraCliente():
```
**Recomendado**
```py
class Cliente():
```
* Assim como as variáveis, os métodos e parâmetros dele devem ser nomeados em caixa baixa, com cada palavra separada com um _underscore_. Não se deve separar o nome do método dos parâmetros utilizando espaços.

**Exemplo**
```py
def cadastra_cliente():
```
* O nome do método deve representar claramente o que ele faz, e deve-se utilizar verbos no titulo.

## 2. Comentários
* Os comentários devem começar com letra maiúscula.

* Os comentários devem estar no mesmo idioma do código.

* Os comentários devem terminar com um ponto final.

* Para comentários curtos de até uma linha, deve-se utilizar #. Para comentários com mais de uma linha, o comentário deve estar entre as aspas.

**Exemplos**
```py
def cadastra_cliente():
    """
    Método para cadastrar clientes.
    Mais alguma descrição aqui
    """                  
```
```py
def remove_cliente():
#Exclui clientes.
```
* Em cada método e classe, deve-se adicionar um comentário descrevendo a funcionalidade que ele implementa.


## 3. Formatação
* O código deve ser identado com _tabs_, utilizando um _tab_ (tamanho 4) para cada nível de identação ou 4 espaços. 

* O espaço entre dois blocos de código deve ser de apenas uma linha em branco (um _enter_).

## 4. Imports
* Os _imports_ devem estar organizados na seguinte ordem:
  * Future	                 ( futuro )
  * Standard Library	         ( biblioteca padrão)
  * Third-Party Libraries          ( bibliotecas de terceiros)
  * Django 		         ( outros componentes do Django )
  * Local Django    	         ( componentes locais do Django )
  * try/except

* Os _imports_ de mesmo grupo devem estar organizado em ordem alfabética.

* Utilize importações absolutas para outros componentes do Django e importações relativas para componentes locais.

* _Imports_ que ultrapassam uma linha devem ser quebrados usando parênteses e linhas de continuação separadas por um _tab_. 

* Use uma única linha em branco entre a última importação e qualquer código de nível de módulo.

* Use duas linhas em branco acima da primeira função ou classe. 

* Utilize importações de conveniência sempre que possível. 

**Exemplo que engloba o descrito**
```py
# future
from __future__ import unicode_literals

# standard library
import json
from itertools import chain

# third-party
import bcrypt

# Django
from django.http import Http404
from django.http.response import (
    Http404, HttpResponse, HttpResponseNotAllowed, StreamingHttpResponse,
    cookie,
)

# local Django
from .models import LogEntry

# try/except
try:
    import yaml
except ImportError:
    yaml = None

CONSTANT = 'foo'


class Example:
    # ...
```


**Não Recomendado**
```py
from django.views.generic.base import View
```

**Recomendado**
```py
from django.views import View
```

## 5. Estilo do template
* Coloque somente um espaço entre os colchetes e a informação presente.

**Não Recomendado**
```py
{{information}}
```

**Recomendado**
```py
{{ information }}
```


## 6. Estilo da View
* O primeiro parâmetro em uma função de exibição deve ser chamado de _request_.

**Não Recomendado**
```py
def my_view(req, foo):
    # ...
```
**Recomendado**
```py
def my_view(request, foo):
    # ...
```


## 7. Estilo da Model
* Nomes dos campos devem ser minúsculos, usando _underscores_ em vez de _camelCase_.

**Não Recomendado**
```py
class Person(models.Model):
    First_name = models.CharField(max_length=20)
    Last_name = models.CharField(max_length=40)
```
**Recomendado**
```py
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
```


* A **classe Meta** deve aparecer após a definição dos campos, com uma única linha em branco separando os campos e a definição de classe.

**Não Recomendado**
```py
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
    class Meta:
        verbose_name_plural = 'people'
```
**Não Recomendado**
```python
class Person(models.Model):
    class Meta:
        verbose_name_plural = 'people'


    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)
```
**Recomendado**
```py
class Person(models.Model):
    first_name = models.CharField(max_length=20)
    last_name = models.CharField(max_length=40)


    class Meta:
        verbose_name_plural = 'people'
```

*  A ordem de _model inner classes_ e s_tandard methods_ deve ser a seguinte (observando que estes não são todos necessários):
  - Todos os campos de banco de dados
  - Atributos de gerenciador customizados
  - **class Meta**
  - **def __str__()**
  - **def save()**
  - **def get_absolute_url()**
  - Qualquer método customizado


* Se as escolhas forem definidas para um determinado campo de modelo, defina cada escolha como uma tupla de tuplas, com um nome totalmente em maiúscula como um atributo de classe na model.
**Exemplo**
```py
class MyModel(models.Model):
    DIRECTION_UP = 'U'
    DIRECTION_DOWN = 'D'
    DIRECTION_CHOICES = (
        (DIRECTION_UP, 'Up'),
        (DIRECTION_DOWN, 'Down'),
    )
```


## 8. Uso do `django.conf.settings`
* Os módulos não devem, em geral, usar configurações armazenadas no **django.conf.settings** no nível superior (ou seja, avaliado quando o módulo é importado).


### REFERÊNCIAS
  * [1]: [Coding style](https://docs.djangoproject.com/ja/2.1/internals/contributing/writing-code/coding-style/)

