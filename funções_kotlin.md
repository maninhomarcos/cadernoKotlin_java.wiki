### //criação da minha função olá mundo
 `Esta é uma função que não aceita nenhum parâmetro e imprime "olá Mundo" quando chamada.`





_fun olaMundo(){_
  




_println("olá Mundo")_





_}_
### //função passando parametros
 `Esta função aceita um parâmetro "nome" do tipo String e imprime uma saudação com o nome fornecido.`





_fun bemV(nome: String) {_






  _println("bem Vindo "+ nome)_






_}_
### //função com varios paramentros
`Esta função aceita dois parâmetros, nome do tipo String e idade do tipo Int, e imprime uma mensagem contendo o nome e a idade`




_fun idade(nome:String,idade:Int){_





  _println(nome + " tem "+idade+" anos ")_
  
}





`Esta função aceita dois parâmetros inteiros, n1 e n2, e imprime a soma deles.`





_fun soma(n1:Int,n2:Int){_





  _println(n1+n2)_
  
}
### //passando parametro e obtendo retorno





`Esta função aceita um parâmetro inteiro x e retorna o valor de x incrementado em 1.`





_fun incremento(x: Int): Int {_





  _return (x + 1)_





_}_

### //soma com retorno




`Esta função aceita dois parâmetros inteiros, num1 e num2, e retorna a soma deles como um valor inteiro.`





_fun soma2(num1:Int,num2:Int):Int{_





  _return (num1+num2)_
  
_}_

### //divide()dois numeros reais




`Esta função aceita dois parâmetros do tipo Double, numero1 e numero2, e retorna o resultado da divisão de numero1 por numero2 como um valor Double.`





_fun dividir(numero1:Double,numero2:Double): Double{_





  _return (numero1/numero2)_





_}_



### //aqui a função principal do programa kotlin




`função principal do programa Kotlin. Aqui, várias funções são chamadas:`





_fun main(){_





  _olaMundo()_





  _olaMundo()_





  _olaMundo()_





### //chamar bemV() com parametro
  _bemV("Marcos")_





### //chamar a função idade()
  _idade("Marcos",17)_





### //chamar função soma()
  _soma(2,2)_





  _soma(5,7)_





### //criar variavel para armazenar o retorno
  _var resultado=incremento(40)_





  _println(resultado)_





### //soma com retorno
  _var result=soma2(20,30)_





 `resultado é armazenado na variável "result", que é então impressa.`





  _println(result)_





### //resultado divisão
  _var divresultado=dividir(100.0,2.0)_




`foi chamado para calcular a divisão e exibir`





  _println (divresultado)_





_}_

Link funcional: https://replit.com/@MarcosAndre35/funcoes#main.kt