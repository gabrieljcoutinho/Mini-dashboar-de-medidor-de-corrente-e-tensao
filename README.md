# Dash Board Medidor Corrente e Tensão


Este projeto é um dashboard interativo desenvolvido para simular o comportamento de um sistema de energia fotovoltaica com banco de baterias. Ele oferece uma visualização em tempo real de métricas elétricas essenciais, permitindo que o usuário manipule variáveis ambientais e de consumo.

## Funcionalidades e Monitoramento

* **Gauges Dinâmicos:** Visualização circular da Tensão ($V$), Corrente ($A$) e Potência ($W$) com indicadores de cor baseados na carga.
* **Gráfico de Geração (Real-time):** Um componente Canvas que desenha a curva de geração solar continuamente, permitindo observar a estabilidade da potência.
* **Gestão de Bateria (SoC):** Simulação de carga e descarga do banco de baterias de 2000Wh, com cálculo de Estado de Carga (SoC) em tempo real.
* **Alertas Inteligentes:** O sistema identifica e avisa sobre condições de *Sobrecorrente* ou *Bateria Baixa*.
* **Controles de Ambiente:**
    * **Slider de Sol:** Simula a irradiação solar (0% a 100%).
    * **Slider de Carga:** Simula o consumo dos aparelhos domésticos (0W a 2000W).
    * **Toggles de Sistema:** Alterna o uso da bateria e pausa/retoma a simulação.

## Lógica Elétrica Aplicada

O simulador utiliza princípios básicos de física e engenharia elétrica para garantir verossimilhança:

* **Cálculo de Potência:** Baseado na Lei de Joule, onde $P = V \cdot I$.
* **Eficiência:** Considera perdas de 5% (fator de 0.95) nos processos de carga e descarga da bateria.
* **Dinâmica de Fluxo:** Prioriza o uso da energia solar (PV) para alimentar a carga; o excedente carrega a bateria e o déficit é suprido pela bateria ou rede.



## Tecnologias Utilizadas

* **HTML5 & CSS3:** Layout estruturado em Grid e Flexbox com variáveis CSS para controle de gauges.
* **JavaScript (Vanilla):** Motor de simulação baseado em `requestAnimationFrame` para garantir 60 FPS.
* **Canvas API:** Renderização de alta performance para o gráfico histórico de potência.

## Como Executar

1. Salve o código em um arquivo `index.html`.
2. Certifique-se de ter o arquivo `style.css` na mesma pasta (ou integre os estilos).
3. Abra no navegador e interaja com os seletores à direita para ver o impacto nos medidores.

## Estrutura do Motor (Script)

O código é organizado em um loop principal (`step`) que calcula:
1. **Geração PV:** Influenciada pelo nível de "Sol" e ruído aleatório.
2. **Balanço de Energia:** Determina se a bateria está carregando ou descarregando.
3. **Atualização de UI:** Reflete os cálculos nos medidores e no gráfico.

---
*Projeto educacional para visualização de sistemas de energia renovável e conceitos de elétrica.*

<img width="1140" height="556" alt="Image" src="https://github.com/user-attachments/assets/e2f102a2-51e7-4713-bd50-e1d132a4966d" />
