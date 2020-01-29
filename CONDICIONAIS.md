

void main() {
  
double nota = 4.0;
  
  if(nota < 5.0) {   // se a nota for menor que 5....
    
   print("Exame! :(");   /// ....imprimir carinha triste :(

***

double nota = 8.0;
  
  if(nota < 5.0) {    // se a nota for menor que 5....

   print("Não Aprovado!"); // ....imprimir Não Aprovado! 
    
   } else if (nota == 10.0) {  // se a nota for = 10....

   print("Sucesso Total!");    // ....imprimir Sucesso total! 
   
   } else if (nota == 9.0) {  // se a nota for = 9.0....

   print("Excelente!");  // ....imprimir Excelente!

  } else {

    print("Aprovado. Parabéns!!!"); // se não for < 5 imprimir Aprovado Parabéns.

  // "if" e "else" só podemos colocar 1 de cada, porém "elese if" podemos colocar quantos forem necessários.

***
bool aprovado = true;   //define se é falso ou verdadeiro.

  String info;  
 
  // if(aprovado){

  //info = "Aprovado!!!";
    
  //  }else {

  //   info = "Reprovado!!!";    
  
  info = aprovado ? "Aprovado!" : "Reprovado..."; // se for true informa a primeira "Aprovado" e se for false informa a segunda "Reprovado...".

  print(info);