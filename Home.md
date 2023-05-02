1

// Define as variáveis com os números a serem calculados
const num1 = 10;
const num2 = 20;
const num3 = 30;
const num4 = 40;
const num5 = 50;
const num6 = 60;

// Calcula a média dos primeiros três números
const media1 = (num1 + num2 + num3) / 3;

// Calcula a média dos próximos três números
const media2 = (num4 + num5 + num6) / 3;

// Calcula a média das duas médias anteriores
const mediaFinal = (media1 + media2) / 2;

// Exibe as três médias calculadas no console
console.log(`A média aritmética dos números ${num1}, ${num2} e ${num3} é ${media1}`);
console.log(`A média aritmética dos números ${num4}, ${num5} e ${num6} é ${media2}`);
console.log(`A média aritmética das médias anteriores é ${mediaFinal}`);



2


// Define as variáveis com o valor do produto e a quantidade comprada
const valorUnitario = 50; // valor unitário do produto
const quantidade = 15; // quantidade de itens comprados

// Calcula o valor total sem desconto
const valorTotalSemDesconto = valorUnitario * quantidade;

// Verifica se a quantidade comprada é maior que 10 para aplicar o desconto
if (quantidade > 10) {
  // Calcula o valor do desconto
  const desconto = valorTotalSemDesconto * 0.1;

  // Calcula o valor total com desconto
  const valorTotalComDesconto = valorTotalSemDesconto - desconto;

  // Exibe o valor total com desconto no console
  console.log(`O valor total a ser pago é de R$${valorTotalComDesconto.toFixed(2)}`);
} else {
  // Exibe o valor total sem desconto no console
  console.log(`O valor total a ser pago é de R$${valorTotalSemDesconto.toFixed(2)}`);
}


3


// Lê o valor do salário mínimo e do salário do usuário
const salarioMinimo = Number(prompt('Digite o valor do salário mínimo:'));
const salarioUsuario = Number(prompt('Digite o valor do seu salário:'));

// Calcula a quantidade de salários mínimos que o usuário ganha
const quantidadeSalariosMinimos = salarioUsuario / salarioMinimo;

// Exibe o resultado no console
console.log(`O seu salário equivale a ${quantidadeSalariosMinimos.toFixed(2)} salários mínimos.`);



4

/ Lê um número inteiro
const numero = Number(prompt('Digite um número inteiro:'));

// Calcula o antecessor e sucessor do número
const antecessor = numero - 1;
const sucessor = numero + 1;

// Exibe o resultado no console
console.log(`O antecessor de ${numero} é ${antecessor} e o seu sucessor é ${sucessor}.`);



5

// Lê dois valores para as variáveis A e B
let a = Number(prompt('Digite o valor de A:'));
let b = Number(prompt('Digite o valor de B:'));

// Efetua a troca dos valores de A e B
let temp = a;
a = b;
b = temp;

// Apresenta os valores trocados
console.log(`Os valores trocados são: A=${a} e B=${b}`);



6

// Lê o valor da compra
const valorCompra = Number(prompt('Digite o valor da compra:'));

// Calcula o valor de cada prestação
const valorPrestacao = valorCompra / 5;

// Exibe o valor das prestações no console
console.log(`O valor de cada prestação é de R$${valorPrestacao.toFixed(2)}.`);



7


// Lê o preço de custo do produto e o percentual de acréscimo
const precoCusto = Number(prompt('Digite o preço de custo do produto:'));
const percentualAcrescimo = Number(prompt('Digite o percentual de acréscimo desejado:'));

// Calcula o valor de venda
const precoVenda = precoCusto * (1 + percentualAcrescimo / 100);

// Exibe o valor de venda no console
console.log(`O preço de venda do produto é de R$${precoVenda.toFixed(2)}.`);