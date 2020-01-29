void main() {
  // Opções de exibição

String conta = "Comercial";  // Escolher uma categoria
      
    switch(conta) {
    
    case "Pessoal":
      print("Conta Pessoal");
      break;
     
    case "Comercial":
      print("Conta Comercial");
      break;
      
    case "Prime":
      print("Conta Prime");
      break;
        
      default:
      print("Conta Pessoal"); // Defini um padrão.