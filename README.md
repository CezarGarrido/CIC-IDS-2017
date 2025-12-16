# Aprendizado Federado para IDS com CIC-IDS-2017

## Objetivo
Simular um cenário federado onde múltiplos **sites/organizações** treinam localmente detectores de intrusão a partir de **dados de fluxo de rede (CIC-IDS-2017)**, sem compartilhar os dados brutos. O objetivo é comparar desempenho entre modelos federados e o modelo centralizado já desenvolvido em aulas anteriores.

---

## Dataset
Use o conjunto **CIC-IDS-2017**. Para reduzir tempo de execução, trabalhe com **5–10%** dos dados totais, selecionados aleatoriamente **e estratificados** por classe (manter proporção de ataques/benigno).

---

## Cenário e Preparação
- Simule **N = 4** sites (por exemplo: `Site A, B, C, D`).  
- Cada site terá apenas sua fração dos dados; crie dois tipos de divisão (cenários):
  - **IID (balanceado)**: cada site recebe amostras estratificadas com mesma distribuição de classes.
  - **Non-IID (realista)**: cada site recebe dados com viés. Por exemplo, Site A: tráfego predominantemente benigno, Site B: mais DoS, Site C: mais Botnet, Site D: mistura. Você pode também dividir por *dia de coleta* para simular redes diferentes.
- Para cada site gere `train` e `test` locais (hold-out 80:20 no subconjunto do site).

---

## Implementação

### 1) Pré-processamento
- Carregue apenas um subconjunto (5–10%) do dataset, estratificado.  
- Trate valores faltantes, normalize features e remova colunas constantes.  

### 2) Modelo base
- Use um classificador leve (ex.: MLP o mais simples possível).  
- Defina funções:
  - `train_local(model, dataloader, epochs, lr)`  
  - `evaluate(model, dataloader)`  
  - `aggregate(models)` — implementação FedAvg.

### 3) Experimento Federado
- Número de rodadas federadas: **R = 5**.  
- Em cada rodada:
  1. Cada site treina localmente por `E` épocas sobre seu `train` local.  
  2. Envia apenas os **parâmetros** (ou suas atualizações) ao servidor.  
  3. O servidor agrega com FedAvg e redistribui o modelo agregado.  
- Execute o protocolo em ambos os cenários: **IID** e **Non-IID**.

### 4) Avaliação
- A cada rodada calcule:
  - F1-score local por site (avaliar modelo agregado no `test` local de cada site).  
  - Matriz de confusão por classe para cada cliente.
- Compare com o **modelo centralizado** treinado em todo o subconjunto (recuperar resultados que vocês obtiveram na aula anterior).
- Compare o F1-score para os dois cenários (IID e non-IID).
