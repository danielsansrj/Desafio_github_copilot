# Desafio_github_copilot

## 1 - Concatenando Dados 🐾

```python
 def main():
    # Recebe o primeiro dado do usuário
    primeiro_dado = input("Digite o primeiro dado: ")
    
    # Recebe o segundo dado do usuário
    segundo_dado = input("Digite o segundo dado: ")
    
    # Concatena os dois dados em uma única string
    resultado = primeiro_dado + segundo_dado
    
    # Exibe o resultado
    print(f"\nResultado da concatenação: {resultado}")
    
    # Exemplo com espaço entre os dados
    resultado_com_espaco = primeiro_dado + " " + segundo_dado
    print(f"Resultado com espaço: {resultado_com_espaco}")


if __name__ == "__main__":
    main()
```

## 2 - Repetindo Textos ✏️

```python
def main():
    # Recebe uma string do usuário
    texto = input("Digite uma string: ")
    
    # Recebe um número inteiro do usuário
    numero = int(input("Digite um número inteiro: "))
    
    # Repete a string o número de vezes informado
    resultado = texto * numero
    
    # Exibe o resultado
    print(f"\nResultado: {resultado}")



if __name__ == "__main__":
    main()
```
## 3 - Operações Matemáticas Simples 📐

```python
def main():
    # Recebe o primeiro número do usuário
    numero1 = float(input("Digite o primeiro número: "))
    
    # Recebe o segundo número do usuário
    numero2 = float(input("Digite o segundo número: "))
    
    # Realiza operações simples entre os números
    soma = numero1 + numero2
    subtracao = numero1 - numero2
    multiplicacao = numero1 * numero2
    divisao = numero1 / numero2 if numero2 != 0 else "Impossível dividir por zero"
    
    # Exibe os resultados
    print(f"\nResultados:")
    print(f"Soma: {numero1} + {numero2} = {soma}")
    print(f"Subtração: {numero1} - {numero2} = {subtracao}")
    print(f"Multiplicação: {numero1} × {numero2} = {multiplicacao}")
    print(f"Divisão: {numero1} ÷ {numero2} = {divisao}")


if __name__ == "__main__":
    main()
```

## 4 - Verificando Números Pares e Ímpares 🧮
```python 
def main():
    # Recebe um número inteiro do usuário
    numero = int(input("Digite um número inteiro: "))
    
    # Verifica se o número é par ou ímpar usando operador ternário
    resultado = "par" if numero % 2 == 0 else "ímpar"
    
    # Exibe o resultado
    print(f"\nO número {numero} é {resultado}.")


if __name__ == "__main__":
    main()
```
## 5 - Calculando Média de Notas 📚
```python 
def main():
    # Recebe três notas do usuário
    nota1 = float(input("Digite a primeira nota: "))
    nota2 = float(input("Digite a segunda nota: "))
    nota3 = float(input("Digite a terceira nota: "))
    
    # Calcula a média utilizando operadores aritméticos
    media = (nota1 + nota2 + nota3) / 3
    
    # Exibe o resultado
    print(f"\nAs notas digitadas foram: {nota1}, {nota2}, {nota3}")
    print(f"A média das notas é: {media:.2f}")


if __name__ == "__main__":
    main()
```
## 6 - Verificando Palíndromos 🔄
```python 
def main():
    # Recebe uma palavra do usuário
    palavra = input("Digite uma palavra: ").lower().strip()
    
    # Inverte a palavra usando slicing
    palavra_invertida = palavra[::-1]
    
    # Verifica se a palavra é um palíndromo
    if palavra == palavra_invertida:
        print(f"\nA palavra '{palavra}' é um palíndromo!")
    else:
        print(f"\nA palavra '{palavra}' não é um palíndromo.")
        print(f"Invertida fica: '{palavra_invertida}'")


if __name__ == "__main__":
    main()
```