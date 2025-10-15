# 🌀 Eleição em Anel — Sistemas Distribuídos

Este projeto implementa o **algoritmo de eleição em anel**, utilizado em sistemas distribuídos para determinar dinamicamente qual processo será o **líder** entre diversos nós de um sistema.  

O código foi desenvolvido em **Go (Golang)** e é baseado no exemplo fornecido pelo **Prof. César De Rose (PUCRS, 2022)**.

---

## 📘 Descrição

A simulação representa um **anel de processos** que se comunicam por canais (`chan`) em Go.  
Cada processo pode:
- Participar de uma **eleição de líder**.
- Ser **“morto”** (falho) e posteriormente **revivido**.
- Propagar mensagens no anel para coordenar a eleição.

O controle da simulação é feito por uma **goroutine controladora**, que envia comandos para iniciar eleições, simular falhas e coordenar o término dos processos.

---

## ⚙️ Estrutura do Código

- **`ElectionControler`** → Controla os eventos (falhas, reviver processos, iniciar eleições).  
- **`ElectionStage`** → Representa cada processo do anel, que recebe e envia mensagens.  
- **`main`** → Cria os processos e inicializa a simulação.  

Cada processo se comunica apenas com o **próximo no anel**, formando um circuito fechado.

---

## 🧠 Tipos de Mensagens

| Tipo | Significado                   |
|------|--------------------------------|
| 0    | Mensagem de eleição           |
| 1    | Iniciar eleição               |
| 2    | Matar processo                |
| 3    | Reviver processo              |
| 4    | Confirmar novo líder          |
| 999  | Finalizar processo            |
