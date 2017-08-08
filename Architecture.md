# Modelos do server ao cliente

## No server:
1. Os modelos (e.g. Sequence.java) com atributos, getters e setters
2. Um Controller com métodos que fazem alguma lógica sobre os modelos (e.g. getSequences que devolve uma lista com todas as sequências daquele caregiver
3. No ficheiro das routes, vais ter uma rota que aponta para esse método nesse controller

## Do lado do cliente:
4. Fazemos a chamada ao método do servidor via HTTP utilizando essa rota nos serviços. Esta chamada é feita na camada de serviços, ficheiro something.service.ts (e.g. sequences.service.ts).
5. Para facilitar a vida, usamos modelos do lado do cliente (para não estarmos a “adivinhar” os campos, podemos olhar para a resposta da chamada que fizemos no ponto 4). Um exemplo de ficheiro de modelo seria o sequence.ts
6. Fazemos a chamada ao serviço no something.component.ts (e.g. sequences.component.ts)
7. E usamos o resultado no something.component.html (e.g. sequences.component.html) que pode ter estilos associados (e.g. sequences.component.css)
