## 🎹 Virtual Piano - Piano Interativo

Este projeto consiste em um piano virtual interativo, desenvolvido com HTML, CSS e JavaScript. Ele permite que o usuário toque as notas usando o mouse ou o teclado, ajuste o volume e visualize as teclas do piano.

-----

### 🚀 Visão Geral do Projeto

O **Virtual Piano** oferece uma interface simples e responsiva que simula um teclado de piano.

  * **Entrada de Teclado:** Cada tecla do piano corresponde a uma tecla específica no teclado do computador (ex: 'A', 'S', 'D', 'W', 'E', etc.).
  * **Controle de Volume:** Um *slider* permite ajustar o volume da reprodução do som.
  * **Alternância de Teclas:** Um botão *toggle* (liga/desliga) permite esconder ou exibir as letras de mapeamento do teclado sobre as teclas do piano.

### ⚙️ Estrutura de Arquivos

A organização do projeto segue uma estrutura clara e modular:

```
PIANO/
├── src/
│   ├── scripts/
│   │   └── engine.js         # Lógica principal do piano (reprodução de som, mapeamento de teclas, volume)
│   ├── styles/
│   │   ├── main.css          # Estilos principais da interface e do piano
│   │   └── reset.css         # Estilos para resetar padrões do navegador
│   ├── tunes/                # Arquivos de áudio (.wav, .mp3) de cada nota do piano
│   └── index.html            # Estrutura HTML da aplicação
└── README.md
```

### 🎯 Funcionalidades Implementadas

  * **Reprodução de Áudio:** O arquivo `engine.js` contém a lógica para carregar e tocar a nota musical correspondente quando uma tecla do piano é pressionada (via mouse ou teclado).
  * **Mapeamento de Teclado:** Mapeamento das teclas do teclado físico do usuário para as notas do piano virtual, permitindo tocar de forma rápida e intuitiva.
  * **Controles de UI:**
      * **Volume:** Implementação do controle do volume através de um input *range*.
      * **Visualização de Teclas:** Funcionalidade para ocultar/mostrar as letras de atalho das teclas.
  * **Estilização:** O `main.css` cuida do design responsivo do piano e da animação de pressão das teclas.

### 💻 Como Executar

1.  Clone este repositório.
2.  Abra o arquivo `index.html` em seu navegador.
3.  O script `engine.js` será carregado automaticamente, e o piano estará pronto para ser tocado.

-----
