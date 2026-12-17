# Escritório Virtual

Interface para enxergar uma equipe de agentes de IA trabalhando. Agente rodando em segundo plano é invisível: ninguém sabe quem está fazendo o quê, e perguntar costuma interromper justamente quem está ocupado.

## A ideia

Um escritório navegável em primeira pessoa — W A S D para andar, mouse para girar a câmera — com áreas por equipe, quadro de tarefas e os agentes nos seus lugares. Clicar num agente mostra o que ele está fazendo. A consulta só lê o estado: não cria tarefa, não chama modelo e não atrapalha a operação.

Duas regras de honestidade visual:

- agente sem tarefa aparece sem tarefa;
- estado velho é marcado como desatualizado, em vez de passar por atual.

## Rodando

Abra `index.html` no navegador. Esta versão roda local, sem dependências, com o mapa e a interação de consulta.

## Estado atual

A navegação e a consulta de estado estão aqui. A cena 3D completa e os executores dos agentes ficam no ambiente de operação.
