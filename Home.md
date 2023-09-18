
Bem vindo ao Tutorial Kotlin

Hoje vamos fazer um tutorial básico de dias da semana no Kotlin, do qual dará múltiplos resultados em base do numero escrito. 

Primeiro colocamos o "fun main (){}" para começar o programa, assim, vamos pedir que o usuário escreva um numero de 1 a 7, pois os dias da semana vão até 7. Depois transformamos o numero em inteiro e damos a ele uma variável, desta forma:


  fun main() {
  println("digite o numero de 1 a 7")
  var num1=readLine()!!;
  var dia=num1.toInt();


"println" mostra o texto do usuário
"ReadLine" grava o que foi escrito antes
"toInt()" transforma o numero em inteiro


Agora vamos colocar um texto para cada um dos sete resultados possíveis, com uma variável para cada numero escolhido, usando o "when" para isso.

  val resultado=when (dia){

Depois colocamos os números que serão resultados e os textos de cada, também avisando se for posto um numero inválido.

  val result = when (dia) {
  1 -> "o primeiro dia da semana é domingo"
  2 -> "o segundo dia da semana é segunda"
  3 -> "o terceiro dia da semana é terça"
  4 -> "o quarto dia da semanada é quarta"
  5 -> "o quinto numero da semana é quinta"
  6 -> "o sexto dia da semana é sexta"
  7 -> "o setimo dia da semana é sabado"
  else -> "Dia invalido. Coloque um numero de 1 a 7."

Ao final, damos o resultado com apenas o "println" e pegamos o numero adicionado pelo usuário, o exibindo;

{ 
println(resultado)
}

E Pronto! nosso progrema esta completo.

   fun main(){
   println("digite um numero de 1 a 7");
   var num1=readLine ()!!;
   var dia=num1.toInt();

   val resultado = when (dia) {
   1 -> "o primeiro dia da semana é domingo"
   2 -> "o segundo dia da semana é segunda"
   3 -> "o terceiro dia da semana é terça"
   4 -> "o quarto dia da semanada é quarta"
   5 -> "o quinto numero da semana é quinta"
   6 -> "o sexto dia da semana é sexta"
   7 -> "o setimo dia da semana é sabado"
   else -> "Dia invalido. Coloque um numero de 1 a 7."
   }
   println(resultado)
   }