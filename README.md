# Galdiano.com Informática - Website Bootstrap

Este projeto é um website desenvolvido seguindo o tutorial de Introdução à Programação WEB, utilizando Bootstrap 5.

## 📋 Componentes Implementados

### ✅ Navbar (Barra de Navegação)
- Navbar fixo no topo com tema escuro (`navbar-dark bg-dark`)
- Logo da empresa (Galdiano.com Informática)
- Links de navegação personalizados em vermelho
- Menu responsivo com botão toggle para dispositivos móveis
- Links: Home, Produtos, Serviços, Contato, Sobre

### ✅ Carrossel
- Carrossel com 4 slides (conforme atividade)
- Controles de navegação (anterior/próximo)
- Indicadores de slides
- Transição automática entre imagens
- Imagens placeholder caso as imagens locais não existam

### ✅ Grid Cards
- 3 cards de produtos em grupo
- Cards com imagens, títulos, descrições e rodapé
- Produtos incluídos:
  1. Celular Samsung A22
  2. Notebook Dell Inspiron
  3. Mouse Gamer RGB
- Margem personalizada (`my-3 mx-5`)
- Imagens placeholder caso as imagens locais não existam

### ✅ Footer (Rodapé)
- Footer sofisticado com redes sociais (conforme atividade)
- Ícones do Font Awesome integrados
- Seções organizadas:
  - Redes sociais (Facebook, Twitter, Google, Instagram, LinkedIn, GitHub)
  - Descrição da empresa
  - Links de Produtos
  - Links de Serviços
  - Informações da Empresa
  - Informações de Contato
- Copyright com fundo escuro

## 🎨 Personalizações CSS

- Links de navegação em vermelho (`color: red !important`)
- Padding no body para compensar navbar fixo
- Altura fixa para imagens do carrossel (500px)
- Altura fixa para imagens dos cards (250px)
- Object-fit para manter proporções das imagens

## 📁 Estrutura de Arquivos

```
/vercel/sandbox/
├── index.html          # Página principal
├── imagens/            # Diretório para imagens
│   ├── logo.png       # Logo da empresa (40x40px recomendado)
│   ├── figura01.jpg   # Imagem do carrossel 1
│   ├── figura02.jpg   # Imagem do carrossel 2
│   ├── figura03.jpg   # Imagem do carrossel 3
│   ├── figura04.jpg   # Imagem do carrossel 4
│   ├── produto01.jpg  # Imagem do produto 1
│   ├── produto02.jpg  # Imagem do produto 2
│   └── produto03.jpg  # Imagem do produto 3
└── README.md          # Este arquivo
```

## 🚀 Como Usar

1. **Adicionar Imagens** (Opcional):
   - Coloque suas imagens na pasta `imagens/`
   - O site já possui imagens placeholder que serão exibidas caso as imagens locais não existam

2. **Abrir o Site**:
   - Abra o arquivo `index.html` em qualquer navegador moderno
   - Ou use um servidor local:
     ```bash
     python3 -m http.server 8000
     ```
   - Acesse: `http://localhost:8000`

3. **Personalizar**:
   - Edite o arquivo `index.html` para alterar textos, cores e conteúdo
   - Substitua as imagens na pasta `imagens/` pelas suas próprias

## 🔗 Recursos Utilizados

- **Bootstrap 5.3.0**: Framework CSS
- **Font Awesome**: Ícones para redes sociais
- **Placeholder Images**: Via placeholder.com (fallback automático)

## 📚 Referências

- Bootstrap Documentation: https://getbootstrap.com/
- Font Awesome: https://fontawesome.com/
- Flaticon (para logos): https://www.flaticon.com/
- MDBootstrap Footer Examples: https://mdbootstrap.com/docs/standard/navigation/footer/

## ✨ Atividades Concluídas

- [x] Alterar componente NavBar com cores personalizadas
- [x] Adicionar 5 opções de menu (Home, Produtos, Serviços, Contato, Sobre)
- [x] Personalizar Brand com nome da empresa
- [x] Adicionar logo ao navbar
- [x] Implementar navbar fixo no topo
- [x] Adicionar 4 imagens ao carrossel
- [x] Implementar controles de navegação (indicadores, avançar, recuar)
- [x] Criar 3 cards de produtos
- [x] Adicionar margem personalizada aos cards
- [x] Implementar footer sofisticado com redes sociais
- [x] Integrar Font Awesome para ícones

## 📱 Responsividade

O site é totalmente responsivo e se adapta a diferentes tamanhos de tela:
- Desktop (> 992px): Layout completo
- Tablet (768px - 991px): Layout adaptado
- Mobile (< 768px): Menu colapsável, cards empilhados

---

**Desenvolvido como parte do curso de Introdução à Programação WEB**
