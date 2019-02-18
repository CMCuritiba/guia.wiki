# Desenvolvimento com python

A linguagem de programação Python possui algumas características peculiares.
Algumas dessas características foram projetadas especialmente para favorecer a leitura de código, aumentando a legibilidade.
Um sinal disso é a obrigatoriedade de delimitar blocos de código com identação, outro sinal, a oitava proposta de melhoria na linguagem foi um guia de estilos, conhecido como PEP 8.

## PEP 8

O desenvolvimento da linguagem Python consiste em um processo conhecido como PEP.
PEP em inglês significa *Python Enhancement Proposal*, podemos traduzir para português como Proposta de Melhoria para Python.
Dentre as propostas, uma das mais famosas é a PEP 8, um guia de estilos para código escrito em Python.
Na PEP 8 são descritas recomendações para quase tudo, layout de código, espaços em branco nas expressões, comentários e nomenclatura de variáveis por exemplo.

Salvo raras exceções, as recomendações da PEP 8 devem ser seguidas a risca. Isto mostra profissionalismo e qualquer programador python que precisar ler o código verá sua preocupação em manter a legibilidade.

Artigo com exemplos (https://realpython.com/python-pep8/ "link para artigo sobre a PEP8").

Leia na integra a [PEP 8](https://www.python.org/dev/peps/pep-0008/ "PEP 8").

## Comentários

O fato da linguagem Python ter sido criada para ser fácil de aprender, escrever e ler acabou tendo um efeito colateral.
Os programadores Python tendem a refletir sobre a legibilidade do código, mais ainda, são preocupados com as outras pessoas que eventualmente irão ler o código.
Dentre outras práticas, uma das maneiras de tornar o código legível e fácil de compreender é através de comentários.
Entretanto, excesso de comentários pode prejudicar a leitura e compreenção do código.
Por isso, é importante seguir algumas recomendações ao escrever comentários.
Na PEP 8 existe uma seção inteira sobre comentários, no artigo [Writing Comments in Python](https://realpython.com/python-comments-guide/ "artigo guia de comentários python") existem mais algumas boas recomendações com exemplos no próprio artigo, destaque para:

  - Evitar repetições, ou seja explicar o que pode ser lido no próprio código.
  - Muitos comentários podem ser sinal de código a ser melhorado.
  - Sem comentários rudes.

## Ferramentas

Seguir todas as recomendações de estilo para a linguagem Python é uma tarefa que requer prática.
Além disso, é inviável para algum iniciante ficar consultando a PEP 8 ou outras PEPs parecidas o tempo todo.
Para isso servem as ferramentas chamadas linters.
A grande maioria dos editores de texto possuem a capacidade de utilizar linters de forma integrada.

No artigo [Python Code Quality: Tools & Best Practices](https://realpython.com/python-code-quality/ "Python code quality") são apresentadas diversas opções de linters e alguns editores muito usados por programadores python.

## Documentação de código

Para documentar código escrito em Python temos diversas técnicas, comentários, documentação de pacotes, módulos, classes, métodos e funções bem como documentação do projeto.
Cada qual tem suas peculiaridades e importância.

O artigo [Documenting Python Code: A Complete Guide]("https://realpython.com/documenting-python-code/") contém uma coletânia boa de ferramentas e explicações sobre as melhores maneiras de documentação existentes no ecosistema da linguagem Python. 

## Formatação de strings

Ao longo dos anos a interpolação/substituição de valores em strings na linguagem Python sofreu mudanças.
Os programadores Python foram percebendo necessidades e outras opções, comparando a outras linguagens e então os desenvolvedores da linguagem Python elaboraram alternativas.
Hoje em dia existem basicamente quatro formas para formatar strings em Python, interpolação com o operador '%' é a mais antiga, utilizando Template Srings, utilizando o método str.format e o mais moderno f-strings.

No artigo [Python String Formatting Best Practices]("https://realpython.com/python-string-formatting/") são explicadas as quatro formas e é apresentado um info gráfico útil para decidir qual maneira utilizar.

## Ambiente virtual

## Anti-padrões

## Referências

  - https://realpython.com/tutorials/best-practices/
  - https://www.python.org/dev/peps/pep-0008/
  - https://docs.python-guide.org/
