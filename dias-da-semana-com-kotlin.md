### fun main() {
    println("Digite um número de 1 a 7:")
### Crie uma variável




    var num = readLine()!!.toInt()
### Crie a variável when

    val result = when (num) {
        1 -> "Segunda-feira"
        2 -> "Terça-feira"
        3 -> "Quarta-feira"
        4 -> "Quinta-feira"
        5 -> "Sexta-feira"
        6 -> "Sábado"
        7 -> "Domingo"

### Use "else" se o numero desejado for invalido
        else -> "Número inválido. Digite um número de 1 a 7."
    }

### O comando println em seguida mostra o resultado
    println("O número $num representa: $result")
}

### link funcional: https://replit.com/@MarcosAndre35/ifelse#main.kt