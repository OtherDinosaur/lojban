# Gramática Skamban 0.1

Este documento define a sintaxe de referência da versão 0.1. O lexer e o
parser devem seguir estas regras; a análise semântica valida nomes, tipos,
aridade e definições de predicados depois da análise sintática.

As regras abaixo descrevem os tokens emitidos pelo lexer. `IDENTIFIER("dunli")`
significa um token `IDENTIFIER` cujo texto é `dunli`; `NUMBER(v)` representa
um token numérico com valor `v`.

## Convenções léxicas relevantes

- Espaços separam tokens. Cada linha significativa produz `NEWLINE`.
- Linhas vazias e linhas de comentário não produzem tokens.
- A indentação gera `INDENT` e `DEDENT`. Um arquivo usa espaços ou tabs, sem
  misturar os dois estilos; cada tab vale quatro colunas.
- `#` inicia um comentário até o fim da linha.
- `.` é um token `DOT` que fecha referências escritas com identificador. Não
  termina uma sentença.
- `lu texto lu'o` é emitido pelo lexer como um único token `STRING(texto)`.
  Strings são de uma linha; `lu'o` encerra no primeiro delimitador e não há
  mecanismo de escape na versão 0.1.
- `pi` só ocorre dentro de um numeral decimal Lojban e não é emitido
  separadamente.
- Palavras reservadas são sensíveis a maiúsculas e minúsculas e devem ser
  escritas na forma minúscula mostrada neste documento.
- Palavras Lojban que não sejam palavras reservadas, incluindo nomes de
  predicados, são emitidas como `IDENTIFIER`.

## Gramática em EBNF

`NEWLINE`, `INDENT`, `DEDENT` e `EOF` são tokens estruturais. `{ X }` significa
zero ou mais repetições, `[ X ]` significa opcional e `|` indica alternativa.

```ebnf
program             = { (simple_statement, NEWLINE)
                      | predicate_definition
                      | conditional }, EOF ;

simple_statement    = import_statement | query | assignment | predicate_call ;

import_statement    = NERBEI, IDENTIFIER ;

predicate_definition
                    = BRIVLA, IDENTIFIER, NEWLINE,
                      INDENT, place_declaration, NEWLINE,
                      { place_declaration, NEWLINE },
                      { block_item },
                      DEDENT ;

place_declaration   = place, IDENTIFIER ;
place               = X1 | X2 | X3 | X4 | X5 ;

block_statement     = query | assignment | predicate_call ;
block_item          = (block_statement, NEWLINE) | conditional ;

conditional         = GANAI, condition, GI, NEWLINE,
                      block, [ GI_E, NEWLINE, block ] ;

block               = INDENT, block_item, { block_item }, DEDENT ;

condition           = query | predicate_call | expression ;

query               = XU, predicate_call
                    | MA, IDENTIFIER, [ term ], [ term ], [ term ], [ term ] ;

predicate_call      = term, IDENTIFIER, [ term ], [ term ], [ term ], [ term ] ;

assignment          = assignable, DU, expression ;
assignable          = numeric_reference | name_reference
                    | place_reference | IDENTIFIER ;

expression          = comparison ;
comparison          = additive, [ comparison_operator, additive ] ;
comparison_operator = IDENTIFIER("dunli")
                    | ZMADU, [ DU ]
                    | MLECA, [ DU ] ;

additive            = multiplicative, { (SU_I | VU_U), multiplicative } ;
multiplicative      = unary, { (PI_I | FE_I), unary } ;
unary               = [ NA ], primary ;

primary             = term
                    | place_reference
                    | BE, expression, BE_O ;

term                = numeric_literal
                    | numeric_reference
                    | name_reference
                    | STRING
                    | ZO_E
                    | IDENTIFIER, [ DOT ] ;

numeric_literal    = LI, NUMBER ;
numeric_reference  = LI, IDENTIFIER, DOT ;
name_reference     = LA, IDENTIFIER, DOT ;
place_reference    = place ;
```

Na consulta iniciada por `ma`, o parser interpreta `ma` como o valor
desconhecido no primeiro lugar da relação. Assim, `ma patfu la mark.` equivale
sintaticamente a uma chamada de `patfu` cujo x1 é uma incógnita.

As formas reconhecidas como `NUMBER` são inteiros e decimais em algarismos,
sequências de dígitos Lojban de 0 a 9 concatenados (por exemplo, `pano`) e
sequências Lojban com `pi` entre as partes inteira e fracionária (por exemplo,
`ci pi pa` ou `cipipa`). O sinal de menos não faz parte do literal; a versão
0.1 não define números negativos como forma lexical.

## Regras de estrutura

## Regras semânticas

O parser verifica a forma do programa. As regras desta seção devem ser
verificadas pela análise semântica e, quando envolverem resultados de
consultas, pelo runtime.

### Nomes e escopo

- Chamar um predicado sem definição prévia é erro. Um glossário importado pode
  fornecer definições antes do código do arquivo.
- Variáveis são globais, exceto termos dentro de uma definição de predicado,
  que pertencem ao escopo local daquela definição/invocação.
- `li nome.` e `la nome.` introduzem/referenciam variáveis numéricas e não
  numéricas, respectivamente. O tipo fixado na primeira atribuição não pode
  mudar em atribuições posteriores; atribuições incompatíveis são erro
  semântico.
- `la nome.` vincula uma variável não numérica chamada `nome`. Uma atribuição
  posterior com `du` atualiza essa variável e substitui seu valor anterior.
- Definições no escopo global podem ser substituídas por uma definição
  posterior com o mesmo nome; a nova definição substitui integralmente a
  anterior. Uma definição local no arquivo pode substituir uma definição
  importada.
- A resolução do nome usa a definição disponível no ponto em que o nome é
  executado. Chamadas antes de qualquer definição desse nome são inválidas.
- `le` não tem implementação concreta na versão 0.1. `la` introduz um valor
  não numérico, conforme a especificação de tipos.

### Predicados, lugares e aridade

- Um predicado declarado tem de um a cinco lugares: x1 é obrigatório e x2 a
  x5 são opcionais. Os nomes após `x1`–`x5` são rótulos documentais.
- `x1`–`x5` podem referenciar os lugares da definição somente dentro da
  expressão/regra que define aquele predicado. Fora dela, essas referências
  são inválidas nesta versão.
- Uma chamada pode fornecer menos lugares que a declaração, mas nunca mais
  de cinco. A aridade é o número de lugares/argumentos de uma chamada ou
  predicado. Os argumentos são posicionais: a sintaxe atual permite omitir
  apenas os argumentos finais. Para deixar um lugar intermediário vazio,
  use `zo'e` explicitamente.
- A chamada a um nome não definido é erro semântico. Se o nome existe, a
  chamada pode fornecer um prefixo dos lugares declarados; a semântica do
  predicado determina como os lugares omitidos participam da avaliação.

### Valores nulos e termos

- `zo'e` representa um valor nulo ou irrelevante. Em equações matemáticas,
  comporta-se como identidade da operação: vale `0` em soma e subtração, e
  `0` como dividendo e `1` como divisor. Em chamadas de predicado, representa
  um argumento irrelevante ou curinga (`*`), aceito pelo sistema sem
  restringir aquele lugar. Consultas `ma` sem resultados também retornam
  `zo'e`. Qualquer comparação envolvendo `zo'e` retorna `ietnu`.
- `la` marca um valor/variável não numérico. As regras de vínculo e de
  igualdade desses valores ainda precisam ser detalhadas.

### Consultas e condições

- `ma` consulta valores para o x1 desconhecido. Se não houver resultados,
  retorna `zo'e`; se houver vários, todos são retornados, inclusive valores
  repetidos, na ordem em que forem encontrados pela busca.
- `xu` consulta se uma relação é verdadeira. O resultado é `ietnu` quando
  houver sucesso e `iitfa` quando não houver. A convenção para múltiplas
  soluções é existencial: se pelo menos uma solução for encontrada, retorna
  `ietnu`; se nenhuma for encontrada, retorna `iitfa`.
- Uma condição de `ganai` pode ser uma expressão booleana ou uma consulta
  `xu`. Os valores booleanos são `ietnu` (verdadeiro) e `iitfa` (falso).
  Ainda é preciso definir se outros valores em posição de condição são erro
  ou recebem conversão implícita.

### Operadores

Os operadores mantêm os significados e a precedência descritos em
[Expressões](#expressões) e em `SKAMBAN_SPEC.md`. A análise semântica/runtime
precisa validar os tipos aceitos por cada operador e definir o comportamento
de divisão por zero. Comparações envolvendo `zo'e` retornam `ietnu`.

Expressões aritméticas devem ser resolvidas antes da busca por soluções, e
falhas devem ser reportadas antes de começar a busca. Isso é direto para
expressões constantes; para expressões que dependem de variáveis vinculadas
durante a busca, ainda é preciso definir como satisfazer essa regra sem
avaliar valores que ainda não foram encontrados.

### Módulos

`nerbei IDENTIFIER` declara uma importação sintaticamente. A intenção é manter
um glossário compartilhado, possivelmente em arquivos com extensão própria,
localizado em diretórios configurados. Um arquivo de código deve poder
importar apenas os predicados relevantes. A extensão do glossário, a sintaxe
para selecionar predicados e o formato das entradas ainda precisam ser
definidos.

A direção decidida é que o glossário seja obrigatório e contenha os nomes,
lugares e corpos dos predicados. A forma proposta para selecionar predicados
no início do script é:

```text
cukta be predicado1, predicado2, predicado3 be'o
```

Essa forma ainda é proposta, não parte da EBNF implementada: o lexer/parser
atuais não reconhecem `cukta` como palavra reservada nem a vírgula como
separador. A resolução do glossário será feita nos diretórios configurados.
Os predicados importados ficam disponíveis antes do código do script, e uma
definição local posterior pode substituí-los. Colisões entre nomes vindos de
imports diferentes são erro.

#### Decisões de módulos em aberto

1. **Localização:** definido que serão usados diretórios configurados. Falta
   decidir como esses diretórios são informados (por configuração do
   interpretador, variável de ambiente, arquivo de projeto ou combinação) e
   como o nome lógico do módulo corresponde ao nome do arquivo, incluindo a
   extensão.
2. **Nomes importados:** o script seleciona os predicados relevantes do
   glossário. Se dois glossários disponibilizarem o mesmo nome, isso é erro.
   Uma definição local posterior com esse nome substitui a definição
   importada.
3. **Aliases e `le`:** há uma possibilidade futura de usar `le` para dar um
   alias e acessar membros qualificados, numa forma análoga a
   `modulo.atributo`. Isso ainda é uma proposta: `le` continua sem
   implementação concreta na versão 0.1, e a sintaxe e o escopo desse recurso
   precisam ser definidos antes de incluí-lo na gramática normativa.
4. **Ciclos:** imports circulares são rejeitados. O diagnóstico deve indicar
   o ciclo de módulos encontrado.
5. **Repetição e falhas:** ainda é preciso decidir se importar duas vezes o
   mesmo glossário é ignorado ou erro e qual diagnóstico é dado quando ele
   não existe nos diretórios configurados.

## AST produzida pelo parser

- O programa contém suas declarações e sentenças em `Program.statements`.
- Uma atribuição `du` produz `Assignment(target, value)`.
- Uma chamada produz `PredicateCall`; o primeiro termo é `x1` e os termos
  seguintes ficam em `arguments`.
- Uma declaração produz `PredicateDef`. Seus rótulos ficam em `places` e as
  sentenças executáveis ficam em `body`.
- Consultas produzem `QueryStatement`. Na forma com `ma`, o x1 da relação é
  uma `VariableTerm` chamada `ma`.
- Operações produzem `UnaryOp` ou `BinaryOp`; grupos explícitos produzem
  `GroupedExpr`.
- Condicionais produzem `Conditional`, e importações produzem
  `ImportStatement`.

### Sentenças e chamadas

Uma quebra de linha significativa encerra uma sentença. Espaços não encerram
sentenças, e o ponto após uma referência apenas fecha o identificador daquela
referência. Uma chamada contém o valor de x1 antes do nome do predicado e de
zero a quatro argumentos depois dele:

```text
li media. cmadi li nota1. li nota2.
la djan. patfu la mark.
```

O limite de quatro argumentos depois do nome mantém o máximo de cinco lugares
da especificação. A existência e a aridade real do predicado são verificadas
semanticamente.

### Declarações de predicados

Uma declaração começa com `brivla` e tem um bloco indentado. As declarações
de lugar vêm antes das regras do bloco, começam obrigatoriamente em x1 e não
podem saltar ou repetir lugares. O identificador após cada lugar é um rótulo
documental; o corpo referencia os lugares por `x1`–`x5`. Referências `x1`–`x5`
só são válidas dentro do corpo de uma declaração `brivla`.

```text
brivla cmadi
    x1 jalge
    x2 pa_nota
    x3 re_nota
    x1 du be x2 su'i x3 be'o fe'i li re
```

Linhas vazias não separam a seção de lugares do corpo, pois são ignoradas pelo
lexer. A distinção é sintática: `xN IDENTIFIER` declara um rótulo; `xN du ...`
é uma atribuição no corpo.

### Expressões

Os operadores são avaliados nesta ordem, da maior para a menor precedência:

1. Agrupamento `be ... be'o` e referências/termos.
2. Negação prefixa `na`.
3. Multiplicação `pi'i` e divisão `fe'i`.
4. Adição `su'i` e subtração `vu'u`.
5. Comparações `dunli`, `zmadu`, `mleca`, `zmadu du` e `mleca du`.
6. Atribuição `du`, que só aparece como sentença e não como operador dentro
   de uma expressão.

Operadores aritméticos do mesmo nível associam à esquerda. Uma comparação por
expressão é permitida; comparações encadeadas devem ser agrupadas
explicitamente. `zmadu du` significa maior ou igual e `mleca du` significa
menor ou igual. `dunli` é um identificador comum lexicalmente e funciona como
igualdade quando aparece na posição de operador.

### Consultas

- `xu` inicia uma consulta booleana sobre uma chamada de predicado.
- `ma` inicia uma consulta que procura valores para o x1 desconhecido.
- Os resultados e a cardinalidade das consultas seguem as regras em
  [Consultas e condições](#consultas-e-condições).

```text
xu la djan. patfu la mark.
ma patfu la mark.
```

### Condicionais

`ganai` introduz a condição e `gi` inicia o bloco verdadeiro na mesma linha.
Opcionalmente, `gi'e` inicia o bloco alternativo no nível de indentação do
`ganai`. Um ramo pode conter outro condicional. Importações e declarações
`brivla` só são permitidas no nível superior.

```text
ganai xu la djan. patfu la mark. gi
    li resultado. du li pa
gi'e
    li resultado. du li no
```

## Exemplos cobertos

Todos os arquivos `.ban` diretamente em `examples/` são exemplos válidos e
devem ser aceitos pelo parser. Os arquivos em `examples/invalidos/` são
contraexemplos intencionais e devem gerar `ParseError`. Os testes do parser
validam ambos os grupos.

A gramática não define ainda a resolução de módulos, a inferência lógica,
tipos estáticos nem o comportamento de runtime.
