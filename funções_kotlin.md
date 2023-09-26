### //criação da minha função olá mundo
_fun olaMundo(){_
  




_println("olá Mundo")_





_}_
### //função passando parametros
_fun bemV(nome: String) {_






  _println("bem Vindo "+ nome)_






_}_
### //função com varios paramentros





_fun idade(nome:String,idade:Int){_





  _println(nome + " tem "+idade+" anos ")_
  
}
_fun soma(n1:Int,n2:Int){_





  _println(n1+n2)_
  
}
### //passando parametro e obtendo retorno
_fun incremento(x: Int): Int {_





  _return (x + 1)_





_}_

### //soma com retorno
_fun soma2(num1:Int,num2:Int):Int{_





  _return (num1+num2)_
  
_}_

### //divide()dois numeros reais
_fun dividir(numero1:Double,numero2:Double): Double{_





  _return (numero1/numero2)_





_}_



### //aqui a função principal do programa kotlin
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





  _println(result)_





### //resultado divisão
  _var divresultado=dividir(100.0,2.0)_





  _println (divresultado)_





_}_

Link funcional: https://replit.com/@MarcosAndre35/funcoes#main.kt