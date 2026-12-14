# 🎮 Java Graphics

Base de um jogo 2D feito em **Java puro**, usando apenas **AWT/Swing**, sem bibliotecas externas.
A ideia do projeto é estudar como funciona um *game loop* por dentro: janela, renderização e controle de FPS.

---

## ✨ O que já tem

- 🪟 Janela com `JFrame` (fixa, centralizada na tela)
- 🖼️ Renderização em um `BufferedImage` de **160x120** pixels, ampliado **4x** (janela de 640x480), o que dá aquele visual pixelado de jogo retrô
- 🔁 **Triple buffering** com `BufferStrategy`, para evitar *flickering* (tela piscando)
- ⏱️ *Game loop* com taxa fixa de **60 ticks por segundo**
- 📊 Contador de **FPS** exibido no console a cada segundo
- 🧵 O loop roda em uma `Thread` separada (`start()` / `stop()`)

---

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| ☕ Java 25 | Linguagem |
| 🎨 AWT / Swing | Janela e desenho na tela |
| 💡 IntelliJ IDEA | IDE usada no projeto |

> ⚠️ O projeto usa o novo formato de `main` sem `public` e sem `String[] args` (`static void main()`), recurso disponível a partir do **JDK 25**.
> Com versões mais antigas, troque para `public static void main(String[] args)`.

---

## 📁 Estrutura

```
Java-Graphics/
└── src/
    └── br/com/Renanmc132/main/
        └── Game.java   # janela, game loop e renderização
```

---

## 🚀 Como rodar

### Pelo IntelliJ
1. Clone o repositório:
   ```bash
   git clone https://github.com/Renanmc132/Java-Graphics.git
   ```
2. Abra a pasta no IntelliJ IDEA.
3. Confira se o SDK do projeto está no **JDK 25**.
4. Rode a classe `Game`.

### Pelo terminal
```bash
git clone https://github.com/Renanmc132/Java-Graphics.git
cd Java-Graphics
javac -d out src/br/com/Renanmc132/main/Game.java
java -cp out br.com.Renanmc132.main.Game
```

Vai abrir uma janela cinza e o FPS vai aparecer no console:

```
FPS: 60
FPS: 60
...
```

---

## 🧠 Como funciona o game loop

```
┌─────────────┐
│  run()      │  calcula o tempo desde o último frame
└─────┬───────┘
      │  passou 1/60 s?
      ▼
┌─────────────┐
│  tick()     │  atualiza a lógica do jogo
└─────┬───────┘
      ▼
┌─────────────┐
│  render()   │  desenha no BufferedImage pequeno
└─────┬───────┘  e escala para a janela
      ▼
   bs.show()     mostra o frame pronto
```

- **`tick()`**: lugar da lógica (movimento, colisão, input). Ainda está vazio.
- **`render()`**: desenha tudo na imagem de 160x120 e depois amplia para a tela.
- **`delta`**: acumula o tempo passado para garantir 60 atualizações por segundo, independente da velocidade da máquina.

---

## 🗺️ Próximos passos

- [ ] Adicionar entidades (jogador, inimigos)
- [ ] Captura de teclado (`KeyListener`)
- [ ] Carregar sprites
- [ ] Mapa / tiles
- [ ] Colisão

---

## 👤 Autor

Feito por **[Renanmc132](https://github.com/Renanmc132)** 🚀
