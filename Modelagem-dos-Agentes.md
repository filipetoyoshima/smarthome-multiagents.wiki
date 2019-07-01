Para a modelagem, consideramos o uso de agentes inteligentes, considerando os princípios de autonomia, cooperação e aprendizado. Basicamente existirão 10 agentes: 1 agente de ambiente (proativo e reativo, responsável por manipular a interface gráfica), 4 agentes para as lâmpadas dos cômodos (reativos), 3 agentes para as portas (reativos) e 2 agentes para os ar-condicionados (reativos).

## Descrição

### Agente de Ambiente:

* **Estado:** Detecta a presença no ambiente.
* **Comportamento:** A partir da presença detectada, envia para os respectivos _handlers_ de cada agente a posição do usuário (mouse), é responsável por alterar a interface gráfica a partir da resposta dos agentes.

### Agentes de Lâmpada:

* **Estado:** Ligada ou desligada.
* **Comportamento:**  Caso o ambiente detecte presença em determinado cômodo, a lâmpada é ligada. Se não houver presença, a lâmpada é desligada.

### Agentes de Porta:

* **Estado:** Aberta ou fechada.
* **Comportamento:** Caso o ambiente detecte presença na região próxima à porta, a porta se abre. Se não houver presença, a porta é fechada.

### Agentes de Ar-Condicionado:

* **Estado:** Ligado ou desligado.
* **Comportamento:** Caso o ambiente detecte presença em um cômodo com ar-condicionado e a temperatura estiver acima de 25 graus, o ar-condicionado é ligado. Se a temperatura estiver abaixo de 20 graus, o ar-condicionado é desligado (mesmo que seja detectada presença). Se não houver presença, o ar-condicionado é desligado.


## Referências

ZAOUALI, Kalthoum et al.Smart Home Resource Management based on Multi-Agent System Modeling Combined with SVM Machine Learning for Prediction and Decision-Making. ACHI -The Eleventh International Conference on Advances in Computer-Human Interactions, 2018.
