# TesteFuncionalCARENGS — Suíte de Testes Funcionais (TypeScript + Jest)

Projeto acadêmico voltado para **Qualidade de Software (QA)** e testes funcionais automatizados em TypeScript utilizando **Jest** e **ts-jest**.

## 🧪 Cobertura da Suíte

- **`Calculadora` (`src/Calculadora.spec.ts`):**
  - Testes parametrizados com `test.each` e *dataset fixtures* para `soma`, `subtracao`, `multiplicacao`, `divisao`, `potenciacao` e `radiciacao`.
  - Testes de exceção para divisão por zero e validação do tratamento interno para entradas inválidas (raiz de número negativo e `0` elevado a expoente `<= 0` retornando `null`).
- **`ListaNumerica` (`src/ListaNumerica.spec.ts`):**
  - Testes de **Análise de Valor Limite (AVL)** para cardinalidade (`0`, `1`, `5` e `6` elementos).
  - Testes de faixa de valores permitidos (`-1`, `0`, `10`, `11`) e validação composta (`isListaTotalmenteValida`).

## 🛠️ Stack

- TypeScript
- Jest + `ts-jest`
- `ts-node`

## 🚀 Como Executar

```bash
npm install
npm test    # executa npx jest --verbose
```
