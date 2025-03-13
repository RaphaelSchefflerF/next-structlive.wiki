## 1 O que é o Clean Code?
Por que estamos falando tanto sobre código limpo (Clean Code) e por que isto é tão importante para nós? De fato a manutenção de um software é tão importante quanto sua construção.

As empresas investem milhões em softwares todo ano, mas com tantas mudanças no time e nas tecnologias, como fazer este investimento durar? Como garantir uma boa manutenção, durabilidade, vida ao software? Segundo Uncle Bob, pensando nisto para auxiliar o seu dia a dia DEV criamos esse documento sobre as práticas que você deverá utilizar na hora de codar neste projeto.

## 2 Regras gerais para o cotidiano
Aqui estará listada nossas convenções, por favor siga-as!

### 2.1 KISS
Mantenha as coisas simples! Normalmente tendemos a complicar as coisas que poderiam ser muito mais simples, foque em entregar seus melhores resultados possíveis.

Então, Keep It Stupid Simple (Mantenha isto estupidamente simples - KISS)!

### 2.2 Regra do escoteiro
_"Deixe sempre o acamapamento mais limpo do que você encontrou!"_ O mesmo vale para nosso código. Devolva (Check in) sempre o código melhor do que você o obteve. Se todo desenvolvedor no time tiver esta visão, e devolver um pedacinho de código melhor do que estava antes, em pouco temos teremos uma grande mudança.

### 2.3 Resolva o problema como um todo
Sempre procure a causa raiz do problema, nunca resolva as coisas superficialmente. No dia-a-dia, na correria, tendemos a corrigir os problemas superficialmente e não adentrar neles, o que muitas vezes causa o re-trabalho!

Tente sempre procurar a causa raiz e resolver assim o problema de uma vez por todas!


## 3 Regras de boas práticas

### 3.1 Padronização de escrita
Por padrão para que sejamos consistente, neste projeto foi definido que todas as Class e/ou Fuctions deverá ter sua nomeclatura em primeira letra maiúscula, para casos de nome composto seguir o padrão [UpperCamelCase](https://pt.wikipedia.org/wiki/CamelCase#:~:text=CamelCase%20%C3%A9%20a%20denomina%C3%A7%C3%A3o%20em,defini%C3%A7%C3%B5es%20de%20classes%20e%20objetos.)

Priorize a escrita em **inglês** em suas Functions, Class e variáveis. Nos casos dos comentários, é possível a escrita em Português-Br _(idioma nativo)_. Caso tenha dúvida sobre alguma palavra ou a melhor aplicação, montamos [aqui](https://www.google.com/search?q=google&rlz=1C5CHFA_enBR993BR993&oq=google+&aqs=chrome..69i57j69i59j69i60j69i65j69i60j69i65l2j69i60.3796j0j7&sourceid=chrome&ie=UTF-8) um dicionário com algumas palavras mais reservadas do nosso nicho de atuação.

Opte por variáveis concisas, mesmo que resultem em um nome maior. Elas devem ser auto-explicativas, sem a necessidade de comentários ou informações adicionais.

* Exemplo:
```js
// Total do que?
const total = 0;
// Total de arquivos
const filesTotal = 0;
```

Não utilize prefixos com o tipo da variável, classe ou método e **NUNCA** use espaços ou caracteres especiais nestes itens.

### 3.2 Declarando variáveis
Você pode declarar uma variável de três formas:

|Tipo|Descrição|Exemplo|
|---|----|---|
|var|Essa sintaxe pode ser usada para declarar tanto variáveis locais como variáveis globais,opcionalmente, inicializando-a com um valor|var idDomain = 42;|
|let|Essa sintaxe pode ser usada para declarar uma variável local de escopo de bloco,opcionalmente, inicializando-a com um valor| let idDomain = 42;|
|const|Essa sintaxe pode ser usada para declarar uma variável local de escopo de bloco, usada apenas para leitura|const idDomain;|

Não crie todas as variáveis juntas no começo da class ou método, defina-as próximas de onde serão utilizadas. Você pode buscar entender melhor sobre sua aplicabilidade [aqui](https://www.alura.com.br/artigos/entenda-diferenca-entre-var-let-e-const-no-javascript?gclid=Cj0KCQjwnbmaBhD-ARIsAGTPcfVU0sgVaLGCSqRM0ml0tvZB2KcsPhrZpvqicfIXg3NM7I6LLWgrNxwaAs0REALw_wcB).

### 3.3 Design e entendimento do código
Utilize [polimorfismo](https://www.devmedia.com.br/conceitos-e-exemplos-polimorfismo-programacao-orientada-a-objetos/18701#:~:text=Definimos%20Polimorfismo%20como%20um%20princ%C3%ADpio,cada%20uma%20das%20classes%20derivadas.) no lugarde IFs, Um IF ou condicional, como o nome diz, traz uma tomada de decisão a nossa aplicação, o que implica no aumento da complexidade da mesma. No geral devemos evitar o uso excessivo destes. Em casos mais simples, opte usar [switch case ](https://www.w3schools.com/js/js_switch.asp). 

**_Caso utilize um **IF**, lembre-se de criar a condição **ELSE**. Lembre-se de criar as tratativas dos retornos de erros para o mesmo._

Sempre que necessário utilize processamento em Threads separadas, o próprio Async/Await já ajudam nisso. E se um método é assíncrono, utilize sempre o sufixo async para identificá-lo.

Em hipótese alguma faça configurações no projeto que não será utilizada. Isto polui o código e traz uma complexidade desnecessária.

Sempre que possível utilize [injeção de dependência](https://balta.io/blog/dependency-injection), ele vai tornar seu código mais limpo e desacoplado.

Evite dependências lógicas, não escreva métodos cujo funcionamento correto dependa de algo contido em sua classe, ou que necessite de informações de funções não ligada a aplicação desnvolvida.


### 3.4 Trabalhando com funções e métodos
Mantenha suas funções ou métodos o menor possível. É mais fácil ter métodos menores e reutilizáveis do que tudo dentro de um método só.

A mesma regra dos nomes anteriormente vista aqui se aplica para este cenário. Mantenha nomes concisos, sem caracteres especiais.

Evite que uma função altere valores de outra classe sem ser a dela. Isto é chamado de efeito colateral.
* Exemplo:
```js
// Utilize
export default function OrderTotalCattle
{
    async functionTotal { get; private set; }

    function CalculateTotal() { ... }
}

var order = new OrderTotalCattle();

// Total é privado, ninguém de fora consegue 
// modificá-lo, evitando efeitos colaterais
order.Total = 250; // ERRO
```

### 3.5 Padrão de comentários
Teoricamente, se você precisa comentar uma parte do seu código, é por que algo está errado com ele, ele não está expressivo o suficiente. Desta forma, evite comentários que não fazem sentido algum ao contexto ou cenário e remova códigos que não serão utilizados no momento. Caso haja necessidade de buscar um código antigo, use o versionamento para "voltar no tempo".

Não há necessidade de fechar os comentários.
* Exemplo:

```js
// Comentário // <- Desnecessário
export default function Main() { ... }
```

Siga o padrão abaixo quado for criar um novo método, classe ou alguma variável específica:

```js
///////////////////////////////////////////////////////////////////////////////////////////////////
//DESCRIÇÃO: Função para aparecer teste do comentário
//DATA CRIAÇÃO: 25/01/2021.          //RESPONSÁVEL CRIAÇÃO: nomeDesenvolvedor
///////////////////////////////////////////////////////////////////////////////////////////////////
export default function ListLinks() { 
    ...
}
````
Faça sempre uma descrição interessante em seus comentários esclarecendo sobre o código. Caso for dar manuntenção em um código siga o padrão abaixo:

```js
///////////////////////////////////////////////////////////////////////////////////////////////////
//DESCRIÇÃO: Função para aparecer teste do comentário
//DATA CRIAÇÃO: 25/01/2021                //RESPONSÁVEL CRIAÇÃO: nomeDesenvolvedor

//DATA ÚLTIMA ALTERAÇÃO: 25/01/2021      //RESPONSÁVEL ÚLTIMA ALTERAÇÃO: nomeDesenvolvedor
///////////////////////////////////////////////////////////////////////////////////////////////////
export default function ListLinks() { 
    ...
}
````

Podemos utilizar comentários para alertar sobre trechos do código que podem ter consequências mais sérias. Neste caso recomendamos o uso de um comentário em XML mais elaborado.

* Exemplo:
```js
///////////////////////////////////////////////////////////////////////////////////////////////////
/// <summary>
//DESCRIÇÃO: Atenção!! Essa função exclui todos os cadastros de usuários
//DATA CRIAÇÃO: 25/01/2021                //RESPONSÁVEL CRIAÇÃO: nomeDesenvolvedor
/// </summary>
///////////////////////////////////////////////////////////////////////////////////////////////////
export default function ListLinks() { 
    ...
}
````

### 3.6 Estrutura do código
Se uma função pertence a um grupo dentro de um objeto, mantenha-as sempre por perto.

* Exemplo:
```js
function CreateCustomer() { ... } 
function UpdateCustomer() { ... }
```

Evite funções com linhas longas ou muitas linhas. Não existe um número correto, mas com certeza quanto mais código em uma função, mais difícil de mantê-la será.

Lembre-se sempre de indentar seu código, utilize espaço em branco para associar ou não itens relacionados.


### 3.7 Padronização de Imports
Para organizar e deixar de forma mais intuitiva a forma de como fazer a importação dos dependências dentro de cada arquivo segue um modelo padrão para as mesmas:

Imports de bibliotecas externas, como React e outras bibliotecas que você esteja usando em seu projeto.

Imports de arquivos locais, começando com os mais próximos ao arquivo que você está trabalhando e seguindo para os mais distantes.

Imports de arquivos CSS ou outros estilos.

Imports de componentes

* Exemplo:
```js
//Bibliotecas externas 
import React from ‘react’;
import { useEffect, useState } from 'react'
import { useTranslation } from 'react-i18next'

//Bibliotecas locais
import { listProducersHistory ,producersList, searchProducer } from '../../_config/request'

//Arquivos de CSS
import './ProducersList.css'

//Componentes
import { ToggleButton } from '../../containers/ToggleButton/ToggleButton'
import { TableListProducers } from './components/TableListProducers'
```
Assim ao observar o exemplo, 

1º as bibliotecas externas

2º as bibliotecas locais

3º arquivo de estilo

4º os componentes.

Isso irá ajudar a manter o código organizado e fácil de navegar sabendo que esse padrãoirá orientar a onde cada elemento de importação estará.