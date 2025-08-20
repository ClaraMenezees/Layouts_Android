# Layouts_Android
# 📱 Exemplos de Layouts no Android

Este repositório apresenta exemplos práticos dos principais **layouts do Android**:  
`FrameLayout`, `LinearLayout`, `RelativeLayout`, `ConstraintLayout` e `RecyclerView`.

O objetivo é **comparar** cada tipo de layout, mostrando **características, vantagens, limitações e casos de uso**.

---

## 🚀 Estrutura do Projeto


---

## 🧩 Layouts Implementados

### 🔹 FrameLayout
- Empilha elementos (um sobre o outro).
- ✅ Ideal para: sobreposições (ex: imagem de fundo + ícone).
- ❌ Não recomendado para interfaces complexas.  

📌 **Exemplo:** imagem de fundo com texto centralizado.

---

### 🔹 LinearLayout
- Organiza os elementos em **linha vertical ou horizontal**.
- ✅ Ideal para: formulários, menus, colunas simples.
- ➕ Permite usar `weight` para dividir o espaço proporcionalmente.
- ❌ Pouco eficiente quando há muitos elementos aninhados.  

📌 **Exemplo:** campo de texto + botão logo abaixo.

---

### 🔹 RelativeLayout
- Posiciona elementos **em relação ao pai ou entre si**.
- ✅ Ideal para: interfaces moderadas (ex: botão abaixo de um título).
- ❌ Pode ficar confuso em layouts grandes.
- 🔄 Muitas vezes substituído pelo `ConstraintLayout`.  

📌 **Exemplo:** botão centralizado abaixo de um texto.

---

### 🔹 ConstraintLayout
- Usa **restrições** para definir posições entre elementos.
- ✅ Ideal para: interfaces complexas com melhor performance.
- ➕ Evita o excesso de layouts aninhados.
- ❌ Configuração inicial mais trabalhosa.  

📌 **Exemplo:** texto centralizado no topo + botão logo abaixo.

---

### 🔹 RecyclerView
- Lista ou grade de elementos **rolável** e **reutilizável**.
- ✅ Ideal para: grandes quantidades de itens (ex: feed de rede social).
- ➕ Muito mais eficiente que o antigo `ListView`.
- ❌ Requer `Adapter` e `ViewHolder` para funcionar.  

📌 **Exemplo:** lista de nomes exibidos dinamicamente.

---

