# Evolucao do Projeto — Checkpoint 1 para Checkpoint 2

## 1. O que evoluiu desde o Checkpoint 1
- **De proposta conceitual para prototipo funcional em 3D:** Implementacao completa em `index.html` com renderizacao 3D em `Three.js`, fluxo navegavel de ponta a ponta e persistencia de progresso/premios em `localStorage`.
- **Estrutura em Trilha Completa e Fases Separadas:** Adicao do modo **Trilha Completa** (Fase 1 -> Fase 2 -> Fase 3 -> Celebracao Final) e dos botoes independentes para jogar cada fase separadamente.
- **Percurso anatomico e diferenciacao da circulacao:** Inclusao do modelo 3D do corpo humano com coracao de 4 camaras, pulmoes, vasos sanguineos e tecidos, seguindo o trajeto das veias cavas ate os tecidos e destacando que arterias saem do coracao e veias chegam ao coracao.

## 2. Ajustes incorporados a partir do feedback e testes
- **Paradas educativas com desenho e audio sincronizado (Fase 1):** Cada etapa exibe desenho ilustrado e audio antes de liberar o avanco, com ajuste na barra de progresso para concluir em 100% ao termino da fala e botao de **Pausa** sempre acessivel.
- **Tunel das 3 passagens com pergunta previa (Fase 2):** Exibicao da pergunta e do desenho antes do deslocamento nas 3 pistas, com feedback claro ao escolher o caminho certo ou tentar novamente.
- **Quiz visual separado com opcoes aleatorias e leitura completa (Fase 3):** Tres quadrados ilustrados lado a lado com ordem embaralhada e leitura sequencial da pergunta e das opcoes, sem tempo e sem punicao.
- **Menu de pausa e acessibilidade TEA:** Abas de **Jogo** e **Acessibilidade TEA** com controle de som, voz, musica, brilho, contraste, alto contraste, reducao de movimento e texto ampliado.