# 🚀 Início Rápido

## Visualizar o Site

### Opção 1: Abrir Diretamente no Navegador
1. Navegue até a pasta do projeto
2. Clique duas vezes no arquivo `index.html`
3. O site abrirá no seu navegador padrão

### Opção 2: Usar Servidor Local (Recomendado)

**Com Python:**
```bash
cd /vercel/sandbox
python3 -m http.server 8000
```
Acesse: http://localhost:8000

**Com Node.js (se tiver instalado):**
```bash
npx http-server -p 8000
```
Acesse: http://localhost:8000

**Com PHP (se tiver instalado):**
```bash
php -S localhost:8000
```
Acesse: http://localhost:8000

---

## 📁 Arquivos do Projeto

```
/vercel/sandbox/
├── index.html                    # ⭐ Página principal (ABRA ESTE ARQUIVO)
├── README.md                     # Documentação completa
├── RESUMO_ATIVIDADES.md         # Resumo de todas as atividades
├── INSTRUCOES_IMAGENS.md        # Como adicionar imagens
├── INICIO_RAPIDO.md             # Este arquivo
└── imagens/                      # Pasta para suas imagens
    ├── logo.png                 # Logo da empresa (40x40px)
    ├── figura01.jpg             # Carrossel 1
    ├── figura02.jpg             # Carrossel 2
    ├── figura03.jpg             # Carrossel 3
    ├── figura04.jpg             # Carrossel 4
    ├── produto01.jpg            # Produto 1
    ├── produto02.jpg            # Produto 2
    └── produto03.jpg            # Produto 3
```

---

## ✨ O Que Você Vai Ver

### 1. Navbar (Barra de Navegação)
- Logo da empresa "Galdiano.com Informática"
- Menu com 5 opções: Home, Produtos, Serviços, Contato, Sobre
- Links em vermelho
- Fixo no topo da página
- Responsivo (menu hambúrguer em telas pequenas)

### 2. Carrossel de Imagens
- 4 slides com transição automática
- Botões de navegação (anterior/próximo)
- Indicadores na parte inferior
- Imagens placeholder coloridas

### 3. Cards de Produtos
- 3 produtos em destaque:
  - Celular Samsung A22
  - Notebook Dell Inspiron
  - Mouse Gamer RGB
- Imagens, descrições e informações de atualização

### 4. Footer (Rodapé)
- Redes sociais: Facebook, Twitter, Google, Instagram, LinkedIn, GitHub
- Links organizados em 4 colunas
- Informações de contato
- Copyright

---

## 🎨 Personalizar o Site

### Alterar Cores

**Navbar:**
```html
<!-- Trocar bg-dark por outras cores -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
<!-- Opções: bg-primary, bg-success, bg-danger, bg-warning, bg-info -->
```

**Links:**
```css
/* No <style> dentro do <head> */
.nav-link {
    color: blue !important;  /* Trocar red por outra cor */
}
```

### Alterar Textos

1. Abra `index.html` em um editor de texto
2. Procure pelo texto que deseja alterar
3. Substitua e salve
4. Recarregue a página no navegador (F5)

### Adicionar Suas Imagens

1. Coloque suas imagens na pasta `imagens/`
2. Nomeie-as conforme indicado:
   - `logo.png` - Logo da empresa
   - `figura01.jpg` até `figura04.jpg` - Carrossel
   - `produto01.jpg` até `produto03.jpg` - Produtos
3. Recarregue a página (Ctrl + F5)

**Nota:** O site já funciona com imagens placeholder! Você não precisa adicionar imagens para testá-lo.

---

## 🔧 Solução de Problemas

### As imagens não aparecem
- ✅ **Normal!** O site usa imagens placeholder automáticas
- Para usar suas próprias imagens, adicione-as na pasta `imagens/`

### O menu não abre em telas pequenas
- Verifique se o JavaScript do Bootstrap está carregado
- Verifique sua conexão com a internet (Bootstrap é carregado via CDN)

### Os ícones das redes sociais não aparecem
- Verifique sua conexão com a internet (Font Awesome é carregado via CDN)
- Aguarde alguns segundos para o carregamento

### O navbar não fica fixo no topo
- Verifique se a classe `fixed-top` está presente
- Verifique se o CSS do Bootstrap está carregado

---

## 📱 Testar Responsividade

### No Navegador:
1. Pressione `F12` para abrir as ferramentas de desenvolvedor
2. Clique no ícone de dispositivo móvel (ou pressione `Ctrl + Shift + M`)
3. Selecione diferentes tamanhos de tela
4. Teste o menu hambúrguer

### Redimensionando a Janela:
1. Arraste a borda da janela do navegador
2. Observe como os elementos se adaptam
3. Em telas pequenas, o menu se transforma em um botão

---

## 📚 Próximos Passos

1. ✅ **Visualize o site** - Abra o `index.html`
2. 📖 **Leia o README.md** - Documentação completa
3. 📋 **Veja RESUMO_ATIVIDADES.md** - Todas as atividades implementadas
4. 🖼️ **Leia INSTRUCOES_IMAGENS.md** - Como adicionar suas imagens
5. 🎨 **Personalize** - Altere cores, textos e imagens
6. 🚀 **Publique** - Hospede em GitHub Pages, Netlify, Vercel, etc.

---

## 💡 Dicas

- **Sempre salve** o arquivo antes de recarregar o navegador
- **Use Ctrl + F5** para recarregar sem cache
- **Teste em diferentes navegadores** (Chrome, Firefox, Edge)
- **Valide seu HTML** em https://validator.w3.org/
- **Aprenda mais Bootstrap** em https://getbootstrap.com/

---

## 🆘 Precisa de Ajuda?

- **Bootstrap Docs**: https://getbootstrap.com/docs/
- **W3Schools Bootstrap**: https://www.w3schools.com/bootstrap5/
- **MDN Web Docs**: https://developer.mozilla.org/

---

**🎉 Divirta-se explorando seu novo site!**
