# Gramática

<big><pre>
Programa ::= Comando
Comando ::= Atribuicao
&nbsp;            | ComandoDeclaracao
&nbsp;            | While
&nbsp;            | IfThenElse
&nbsp;            | IO
&nbsp;            | Comando ";" Comando
&nbsp;            | Skip
&nbsp;            [**| Throw**](https://github.com/nandooliveira/Projeto-PLP-rbcs-bfao/blob/main/workspace/src/li1/plp/imperative1/command/Throw.java#L11)
&nbsp;            [**| TryCatch**](https://github.com/nandooliveira/Projeto-PLP-rbcs-bfao/blob/main/workspace/src/li1/plp/imperative1/command/TryCatch.java#L13)
Skip ::=
Atribuicao ::= Id ":=" Expressao
Expressao ::= Valor | ExpUnaria | ExpBinaria | Id
Valor ::= ValorConcreto
ValorConcreto ::= ValorInteiro | ValorBooleano | ValorString
ExpUnaria ::= "-" Expressao | "not" Expressao | "length" Expressao
ExpBinaria ::= Expressao "+" Expressao
&nbsp;            | Expressao "-" Expressao
&nbsp;            | Expressao "and" Expressao
&nbsp;            | Expressao "or" Expressao
&nbsp;            | Expressao "==" Expressao
&nbsp;            | Expressao "++" Expressao
&nbsp;            [**| Expressao "/" Expressao**](https://github.com/nandooliveira/Projeto-PLP-rbcs-bfao/blob/main/workspace/src/li1/plp/expressions2/expression/ExpDiv.java#L14)
ComandoDeclaracao :: = "{" Declaracao ";" Comando "}"
Declaracao ::= DeclaracaoVariavel |  DeclaracaoComposta
DeclaracaoVariavel ::= "var" Id "=" Expressao
DeclaracaoComposta ::= Declaracao "," Declaracao
While ::= "while" Expressao "do" Comando
IfThenElse ::= "if" Expressao "then" Comando "else" Comando
IO ::= "write" "(" Expressao ")" | "read" "(" Id ")“
[**TryCatch ::= "try" Comando "catch" Id Comando**](https://github.com/nandooliveira/Projeto-PLP-rbcs-bfao/blob/main/workspace/src/li1/plp/imperative1/command/TryCatch.java#L13)
[**Throw := "throw" valorString**](https://github.com/nandooliveira/Projeto-PLP-rbcs-bfao/blob/main/workspace/src/li1/plp/imperative1/command/Throw.java#L11)
</pre></big>