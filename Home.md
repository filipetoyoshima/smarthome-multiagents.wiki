# SIMULADOR DE AUTOMAÇÃO RESIDENCIAL 

O simulador presente nesse repositório consiste em um trabalho desenvolvido para avaliação parcial da disciplina de Paradigmas na Universidade de Brasília. A proposta se refere à automação residencial de uma kitnet, utilizando os conceitos de Multi Agentes. Todo o código foi desenvolvido em Python, utilizando-se como ferramenta para a criação e gerenciamento dos agentes o [Osbrain](https://osbrain.readthedocs.io/en/stable/about.html). A sessão [Ferramenta Utilizada]() contém os aspectos básicos de instalação e uso da ferramenta.Para a construção da parte gráfica utilizou-se a lib Tkinter, que permite a construção utilizando algumas figuras geométricas prontas, o que auxilia na construção da planta da kitnet.

Os cômodos da kitnet são : 1 Quarto, 1 cozinha, 1 sala e 1 banheiro e, para simular a automação das portas, foram instaladas 3 portas, referentes à porta de entrada na residência, a porta do banheiro e uma porta no quarto.

## MODELANDO AGENTES

Para a modelagem, consideramos o uso de agentes inteligentes, considerando os princípios de autonomia, cooperação e aprendizado. Basicamente existirão 6 agentes: Agente de sensores(reativos), saída elétrica (reativos), ar-condicionado(reativos), lâmpada (reativos), Luminosidade(proativo) e presença (proativa e reativa).

## Descrição

1. Agente de sensor de temperatura 

* Estado: Valor de temperatura varia ao logo do dia entre -50 a 50 C. Modifica situação do agente ar-condicionado.
* Comportamento: Varia temperatura sozinho (mocar clima ao longo do dia numa região média); Não aceita e não precisa ser modificado abruptamente por outro agente,
                               Aceita consultas/solicitação do estado, aceita mudanças de estado por outros agentes (ar-condicionado).

2. Agente de saída elétrica

* Estado: Valor da corrente elétrica. Modifica situação de todos os sensores(envia sinal avisando que não tem energia).
* Comportamento: Corrente varia conforme região em que se encontra <Usar dados "mocados" reais>

3. Agente de Ar-Condicionado 

* Estado: Pode estar ligado, desligado e com problema.
* Comportamento: Se receber mensagem da temperatura, muda estado para ligado/desligado. Caso apresente problema (2 anos de uso/mais) manda msg ao usuário para que ele leve o equipamento no técnico.

4. Agente lâmpada:

* Estado: Pode estar ligada, desligada ou queimada.
* Comportamento: Se oscilação de energia é muito alta, lâmpada tem brilho menor. Se pessoa pessoa envia sinal de que entrou no cômodo, lâmpada acende. Se pessoa envia sinal sonoro desligar, ela desliga. Após as 18h se iluminação for baixa liga a luz de fora automaticamente.

5. Agente luminosidade

* Estado: Contabilização de iluminação no ambiente
* Comportamento: Varia ao longo do dia (valores mocados) e envia valores pras lâmpadas após as 18h e para as cortinas da sala.

6. Agente presença

* Estado: Capta a presença de alguém no cômodo em que se encontra
* Comportamento: Detecta presença e envia sinal pros agentes lâmpada e ar-condicionado para que cu

7. Agente de sensor de proximidade

* Estado: Detecta proximidade de pessoa da porta, podendo ter ou não alguém presente.
* Comportamento: Ao detectar presença de alguém, envia sinal para a porta.

## Referências

ZAOUALI, Kalthoum et al.Smart Home Resource Management based on Multi-Agent System Modeling Combined with SVM Machine Learning for Prediction and Decision-Making. ACHI -The Eleventh International Conference on Advances in Computer-Human Interactions, 2018.



