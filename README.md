# 🤟 Tradutor de Português e Inglês para LIBRAS

![Versão](https://img.shields.io/badge/vers%C3%A3o-2.0.0-blueviolet)
![Linguagem](https://img.shields.io/badge/linguagem-HTML5%20%2F%20CSS3%20%2F%20JS-orange)
![Responsivo](https://img.shields.io/badge/responsivo-sim-success)

Um tradutor web moderno, rápido e de alta performance desenvolvido por **Diogo do Nascimento**. O sistema converte de forma dinâmica textos digitados em Português ou Inglês para o alfabeto datilológico (soletração) da **Língua Brasileira de Sinais (LIBRAS)**.

---

## 🖥️ Sobre o Projeto e Atualizações de Layout

Esta versão (v2.0) foi reestruturada focando na experiência do usuário (UX) e na correção de problemas crônicos de layouts web comuns.

### 🌟 Correções Implementadas:
*   **Contatos Sempre Visíveis:** A seção de WhatsApp e E-mail foi integrada de forma fixa e compacta na base do cartão principal. Ela não desaparece mais da tela.
*   **Contêiner com Rolagem Interna (`Overflow-Y`):** Ao digitar textos longos ou parágrafos inteiros, as imagens geradas ficam restritas a um bloco de visualização com barra de rolagem customizada. Isso impede que as fotos "empurrem" o layout e quebrem o design da página.
*   **Imagens Otimizadas:** O tamanho dos cartões de sinais foi ajustado para `65px × 65px`, permitindo uma leitura fluida de palavras inteiras na horizontal antes de quebrar a linha.
*   **Estética Computacional (Glassmorphism):** Fundo escuro baseado em `#0f172a` com desfoque de fundo (`backdrop-filter`) que reduz drasticamente o cansaço visual.

---

## 🛠️ Tecnologias de Ponta Utilizadas

Para manter o projeto leve e independente de servidores pesados, foi utilizada a arquitetura **Vanilla Web** (sem frameworks externos):
*   **HTML5 Semântico:** Estruturação limpa usando tags apropriadas para acessibilidade.
*   **CSS3 Avançado:** Uso de `Flexbox` para alinhamento dos cards, `Media Queries` para responsividade total em celulares e transições suaves (`transition`) nos botões.
*   **JavaScript ES6+ nativo:** Manipulação dinâmica do DOM, tratamento de strings via Regex e escuta de eventos do teclado.

---

## 📂 Arquitetura de Pastas Completa

Para o tradutor rodar perfeitamente no seu computador ou hospedagem, a estrutura de arquivos **deve** seguir este padrão exato:

```text
├── index.html          # Código-fonte principal da aplicação
├── README.md           # Documentação completa do sistema (este arquivo)
└── letras/             # Diretório obrigatório com as imagens das mãos
    ├── a.jpg
    ├── b.jpg
    ├── c.jpg
    ├── cedilha.jpg     # Foto específica para a letra 'Ç'
    ├── d.jpg
    └── [... restante de todas as letras de E até Z ...]