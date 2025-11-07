# 💖 Ícone de Coração Interativo (Like Button)

Um exemplo prático de como criar um ícone complexo (um coração) usando apenas CSS, e adicionar funcionalidade interativa (efeito "curtir/descurtir") usando JavaScript.

## 🎨 Design e Tecnologia

* **HTML/CSS:** Criação do formato do coração (quadrado rotacionado + pseudo-elementos circulares) e aplicação de gradientes e sombras para um visual moderno.
* **JavaScript:** Responsável por alternar as classes CSS (`.liked` e `.unliked`) ao clicar, controlando a cor do ícone e o texto de status.

## 💻 Interação

Ao clicar no ícone:

1.  A classe `.unliked` é removida e a `.liked` é adicionada (o coração muda para vermelho com gradiente).
2.  Um pequeno efeito de escala (`:active`) simula o clique do usuário.
3.  O texto de status é atualizado em tempo real.

## ⚙️ Uso

Basta abrir o arquivo `coracao_melhorado.html` no seu navegador.