## OPERADOR "OR"
true or true -> true;

true or false -> true;

false or true -> true;

false or false > false;


bool testeOr = (true || false);
  
print("OR: $testeOr");

***
## OPERADOR "AND"
true && true - true;

true && false - false;

false && true - false;

false && false - false;

  bool testAnd = (true && true);  
  
  bool testAnd2 = (true && false); 
  
  print("AND: $testAnd");
  
  print("AND2: $testAnd2");

***

## COMPARADOR COMPLEXO

  bool complexo = (10 > 20) && ((30 < 20) || testAnd);  
  
  print("COMPLEXO: $complexo");
***
## OPERADOR "NOT"
Simplesmente inverte o resultado (Adicionar "!")
print(!false); 

//True vira False
