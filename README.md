# CP05 -IoT - Redes Neurais com Keras + Visão Computacional

### **Integrantes** 👥
- Eduardo do Nascimento Barriviera - **RM555309**
- Thiago Lima de Freitas - **RM556795**

---
## Parte 1 - 🧠 Machine Learning com Keras e Scikit-learn

#### Este projeto contém dois experimentos práticos de **aprendizado supervisionado** aplicando **Redes Neurais (Keras)** e **modelos clássicos do Scikit-learn**.  
#### Os exercícios têm como objetivo comparar o desempenho entre abordagens de **classificação** e **regressão**.

---

## 🚩 Exercício 1 – Classificação Multiclasse

### 🗂️ Dataset
**Wine Dataset (UCI)** — conjunto de dados com 13 atributos químicos de amostras de vinho, classificados em 3 tipos.
> **Link Dataset:** https://archive.ics.uci.edu/dataset/109/wine
### ⚙️ Configuração do modelo (Keras)
- 2 camadas ocultas com **32 neurônios** cada  
- Função de ativação: **ReLU**  
- Camada de saída com **3 neurônios (Softmax)**  
- Função de perda: **categorical_crossentropy**  
- Otimizador: **Adam**

### 🧩 Comparação
Modelos testados:
- **Rede Neural (Keras)**
- **RandomForestClassifier (Scikit-learn)**
- **LogisticRegression (Scikit-learn)**

### 📊 Resultados esperados

| Modelo | Acurácia (%) | Observações |
|--------|---------------|-------------|
| Rede Neural (Keras) | 95 – 98 | Bom desempenho, aprende padrões complexos. |
| RandomForestClassifier | 96 – 100 | Melhor desempenho, excelente em dados tabulares pequenos. |
| LogisticRegression | 93 – 96 | Simples, mas eficiente para problemas lineares. |

### 💬 Conclusão
O **RandomForestClassifier** apresentou desempenho levemente superior à rede neural, mostrando que modelos de árvore podem ser mais eficazes em conjuntos de dados pequenos e estruturados como o *Wine Dataset*.

---

## 🚩 Exercício 2 – Regressão

### 🗂️ Dataset
**California Housing Dataset** — contém informações sobre características demográficas e econômicas de distritos na Califórnia, com o objetivo de prever o **valor médio das casas**.
> **Link Dataset:** https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset
### ⚙️ Configuração do modelo (Keras)
- 3 camadas ocultas com **64, 32 e 16 neurônios**
- Função de ativação: **ReLU**
- Camada de saída: **1 neurônio (Linear)**
- Função de perda: **MSE (Mean Squared Error)**
- Otimizador: **Adam**

### 🧩 Comparação
Modelos testados:
- **Rede Neural (Keras)**
- **LinearRegression (Scikit-learn)**
- **RandomForestRegressor (Scikit-learn)**

### 📊 Resultados típicos (métricas de erro)

| Modelo | RMSE ↓ | MAE ↓ | Observações |
|--------|---------|--------|-------------|
| Rede Neural (Keras) | ~0.55 – 0.65 | ~0.40 – 0.50 | Bom resultado após normalização e tuning. |
| Linear Regression | ~0.75 – 0.85 | ~0.55 – 0.65 | Modelo linear, não capta complexidades. |
| RandomForestRegressor | ~0.40 – 0.50 | ~0.30 – 0.40 | Melhor desempenho geral, alto poder de generalização. |

### 💬 Conclusão
O **RandomForestRegressor** apresentou o menor erro (RMSE e MAE), mostrando ser o modelo mais eficaz para prever o valor médio das casas.  
A **rede neural** teve resultados próximos, mas exige maior ajuste de hiperparâmetros e mais tempo de treinamento.

---

## 🧾 Dependências
Para executar os experimentos instale as bibliotecas abaixo:

```bash
pip install numpy pandas scikit-learn tensorflow matplotlib
```
---

## Parte 2 - 💡 Visão computacional.

#### Este projeto utiliza **visão computacional** com **YOLOv5** e **OpenCV** para detectar motos em imagens e vídeos. O objetivo é identificar motos e status: **pronta para uso**, **em revisão** e **reservada**.
---
## 🔍 O que o código faz?
- Carrega um modelo YOLOv5 pré-treinado (yolov5s) para detectar objetos em tempo real.
- Abre um vídeo e processa frame a frame.
- Detecta motos (motorcycle) em cada frame.
- Desenha um retângulo verde em volta das motos detectadas e escreve o status da moto.
- Exibe o vídeo com as anotações.
---

## 🚀 Tecnologias Utilizadas

| Tecnologia | Descrição |
|------------|-----------|
| **Python 3** | Linguagem de programação usada no projeto. |
| **OpenCV** (`cv2`) | Biblioteca para manipulação de imagens e vídeos em tempo real. |
| **PyTorch** (`torch`) | Framework de machine learning usado para carregar o modelo YOLOv5. |
| **YOLOv5** | Modelo pré-treinado de detecção de objetos em tempo real. |
| **Ultralytics Hub** | Permite baixar modelos YOLOv5 diretamente via PyTorch Hub. |

---
O projeto conta com **3 scripts principais**:
| Arquivo | Tipo de entrada | Finalidade |
|--------|------------------|------------|
| `detectar_motos_simples.py` | 🎥 Vídeo | Detecta motos e marca como "**Pronta**" com retângulo verde 🟢 |
| `detectar_motos_2.py` | 🎥 Vídeo | Detecta motos e marca como "**Revisão**" com retângulos amarelos 🟡 |
| `detectar_imagens.py` | 🖼️ Imagem | Detecta motos em uma imagem estática e amarca como "**Reservada**" com retângulos azuis 🔵 |

Cada um pode ser usado separadamente dependendo da sua fonte de entrada e objetivo.

---

## 📦 Requisitos

Antes de executar o projeto, você precisa ter:

- Python 3.7 ou superior instalado
- Pip atualizado

---

## 📥 Instalação

### 1. **Clone o repositório (ou salve o arquivo `.py`):**

```bash
git clone https://github.com/edu1805/CP05-IoT.git
cd seu-repositorio
```
depois entre na pasta do projeto:
```bash
cd visao_computacional
```
### 2. **Instale as dependências:**

```bash
pip install torch torchvision opencv-python
```
```bash
pip install requests
```
```bash
pip install ultralytics
```
---

## 📹 Como usar

**Execute o script**
```bash
python detectar_motos_simples.py
```
para ver motos detectadas como "pronta";

**Execute o script**
```bash
python detectar_motos_2.py
```
para ver motos detectadas como "em revisão";

**Execute o script**
```bash
python detectar_imagens.py
```
para ver motos detectadas em uma imagem como "reservado".

> **🔴 Para encerrar o vídeo a qualquer momento, pressione a tecla Q.**
---
### 🎥 Link demonstração do projeto rodando e funcionando: https://youtu.be/8OcEb4dHPF0
