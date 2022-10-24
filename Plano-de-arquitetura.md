## Frameworks

Foram usados os frameworks nativos, oferecidos pela apple, segue a tabela:

| Caso                    |      Framework      |
|-------------------------|:-------------------:|
| Testes unitários        |       XCTest        |
| Construção de interface |       UIKit         |

## Rotas/Endpoints API

Base: https://rickandmortyapi.com/api

### [GET] - /characters
Retorna todos os personagens, de maneira paginada, também é possível adicionar queries de filtro

obs: os personagens filtrados também são retornados de forma paginada

sem filtro:
```
https://rickandmortyapi.com/api/character
```

com filtro:
```
https://rickandmortyapi.com/api/character/?name=rick&status=alive
```

### Métodos de requisição
URLSession com completion handler

## Persistência com core data
A lista inicial de personagens da primeira requisição de sucesso vai persistir no core data, para funcionar como cache, caso o usuário abra o aplicativo sem internet

### Entidade do core data:
<img width="568" alt="Screen Shot 2022-10-23 at 21 06 17" src="https://user-images.githubusercontent.com/84297648/197425005-987875da-6782-4657-9e78-0053bcab3cf4.png">


## Design Pattern Arquitetural: VIP - Arquitetura limpa
<img width="714" alt="197085829-789447b5-14de-4b9a-8761-083099549ec9" src="https://user-images.githubusercontent.com/84297648/197425608-e1954bfc-f182-4cca-995e-d326bd3781ca.png">

por que VIP? porque era um pattern que estava estudando a teoria já faz um tempo, então me desafiar a colocar o VIP em prática foi um dos motivos. Além disso, o VIP separa praticamente todas as responsabilidades e não exige uma dependência de framework para reatividade, como `combine`, isso acabou facilitando o processo de desenvolvimento.

### Comunicação entre classes: Delegate (injeção de dependência e inversão de controle)

O padrão delegate, junto com a prática de injeção de dependência e inversão de controle, ajudou bastante no entendimento do código e também na testabilidade, praticamente tudo poderia ter um `mock`, `stub` ou `spy`, tornando o `sut` totalmente testável.

## Estrutura de pastas

### produção:
<img width="270" alt="Screen Shot 2022-10-23 at 21 04 04" src="https://user-images.githubusercontent.com/84297648/197424937-b08db287-60bf-4379-822e-e136358450fe.png">

### testes:

<img width="270" alt="Screen Shot 2022-10-23 at 21 04 35" src="https://user-images.githubusercontent.com/84297648/197424956-fb125a64-9b78-46cc-9eb5-64c139510ef8.png">

