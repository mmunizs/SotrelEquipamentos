# 📋 Instruções para Adicionar o Logo da Sotrel

## 🖼️ Como Adicionar o Logo

### 1. **Preparar a Imagem**
- Salve o logo da Sotrel como `sotrel-logo.png`
- Recomendado: formato PNG com fundo transparente
- Tamanho ideal: largura máxima de 200px, altura proporcional

### 2. **Colocar o Arquivo**
- Copie o arquivo `sotrel-logo.png` para a pasta `images/`
- Caminho completo: `C:\Users\Administrador\Desktop\sotrel-website\images\sotrel-logo.png`

### 3. **Verificar o Resultado**
- Abra o arquivo `index.html` no navegador
- O logo deve aparecer no header ao lado do texto "Sotrel Equipamentos"

## 🎨 **Características do Logo no Site**

### **Desktop:**
- Altura: 50px
- Largura: automática (proporcional)
- Posição: lado esquerdo do header
- Espaçamento: 15px do texto

### **Mobile:**
- Altura: 40px
- Largura: automática (proporcional)
- Posição: lado esquerdo do header
- Espaçamento: 10px do texto

## 🔧 **Personalização Adicional**

Se quiser ajustar o tamanho ou posição do logo, edite o arquivo `styles.css`:

```css
.logo {
    height: 50px;        /* Altere a altura */
    width: auto;         /* Largura automática */
    max-width: 200px;    /* Largura máxima */
    object-fit: contain; /* Mantém proporção */
}
```

## 📱 **Responsividade**

O logo se adapta automaticamente para diferentes tamanhos de tela:
- **Desktop**: Logo maior (50px)
- **Tablet**: Logo médio (45px)
- **Mobile**: Logo menor (40px)

## ✅ **Verificação**

Após adicionar o logo, verifique:
- [ ] Logo aparece no header
- [ ] Logo está alinhado com o texto
- [ ] Logo funciona em mobile e desktop
- [ ] Logo mantém boa qualidade visual
- [ ] Logo não quebra o layout

---

**Nota**: Se o logo não aparecer, verifique se o arquivo está no caminho correto: `images/sotrel-logo.png`


