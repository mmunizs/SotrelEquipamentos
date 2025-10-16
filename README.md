# Sotrel Equipamentos - Site Institucional

Site institucional da Sotrel Equipamentos Ltda, inspirado no layout da Guindastes Tatuapé e adaptado com as informações específicas da empresa.

## 📋 Sobre o Projeto

Este projeto foi desenvolvido baseado na análise do site da Guindastes Tatuapé (concorrente) e adaptado para apresentar os serviços e informações da Sotrel Equipamentos Ltda, empresa especializada em transporte rodoviário de cargas desde 1984.

## 🚀 Características

### Design e Layout
- **Design Responsivo**: Adaptado para desktop, tablet e mobile
- **Layout Moderno**: Inspirado no site da Guindastes Tatuapé
- **Cores Profissionais**: Paleta de cores vermelha e laranja para transmitir confiança
- **Tipografia**: Fonte Inter para melhor legibilidade

### Funcionalidades
- **Slider Hero**: Apresentação principal com navegação automática
- **Menu Responsivo**: Navegação adaptável para dispositivos móveis
- **Animações Suaves**: Efeitos de scroll e transições
- **Formulário de Contato**: Sistema de envio de mensagens
- **Navegação Suave**: Scroll suave entre seções

### Seções do Site
1. **Header**: Informações de contato e navegação principal
2. **Hero**: Slider com apresentação da empresa
3. **Sobre Nós**: História e características da empresa
4. **Serviços**: Transporte rodoviário, locação e logística
5. **Equipamentos**: Frota de caminhões e equipamentos especializados
6. **Notícias**: Atualizações e novidades da empresa
7. **Contato**: Formulário e informações de contato
8. **Footer**: Links rápidos e informações adicionais

## 📁 Estrutura de Arquivos

```
sotrel-website/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # Funcionalidades JavaScript
└── README.md           # Documentação
```

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Estilos modernos com Flexbox e Grid
- **JavaScript ES6+**: Funcionalidades interativas
- **Font Awesome**: Ícones
- **Google Fonts**: Tipografia Inter

## 📱 Responsividade

O site foi desenvolvido com abordagem mobile-first e inclui:

- **Breakpoints**:
  - Mobile: até 480px
  - Tablet: 481px - 768px
  - Desktop: 769px+

- **Adaptações**:
  - Menu hambúrguer para mobile
  - Grid responsivo para cards
  - Textos e espaçamentos adaptáveis
  - Imagens otimizadas

## 🎨 Paleta de Cores

```css
--primary-color: #dc2626    /* Vermelho principal */
--secondary-color: #ef4444  /* Vermelho secundário */
--accent-color: #f59e0b     /* Laranja de destaque */
--text-dark: #1f2937        /* Texto escuro */
--text-light: #6b7280       /* Texto claro */
--bg-light: #f8fafc         /* Fundo claro */
```

## ⚡ Funcionalidades JavaScript

### HeroSlider
- Navegação automática entre slides
- Controles manuais (anterior/próximo)
- Indicadores clicáveis
- Pausa no hover

### MobileNavigation
- Menu hambúrguer animado
- Fechamento automático ao clicar fora
- Navegação suave entre seções

### ScrollAnimations
- Animações baseadas em Intersection Observer
- Efeito fade-in-up para elementos
- Performance otimizada

### FormHandler
- Validação de formulário
- Feedback visual de envio
- Simulação de envio (substituir por integração real)

## 🔧 Como Usar

1. **Abrir o site**: Abra o arquivo `index.html` em qualquer navegador moderno
2. **Desenvolvimento**: Use um servidor local para desenvolvimento
3. **Personalização**: Edite os arquivos CSS e HTML conforme necessário

### Servidor Local (Recomendado)
```bash
# Python 3
python -m http.server 8000

# Node.js (com http-server)
npx http-server

# PHP
php -S localhost:8000
```

## 📝 Personalização

### Alterar Informações da Empresa
Edite as seguintes seções no `index.html`:

- **Header**: Informações de contato
- **Hero**: Textos do slider
- **Sobre Nós**: História da empresa
- **Serviços**: Descrição dos serviços
- **Equipamentos**: Frota disponível
- **Contato**: Informações de contato

### Alterar Cores
Modifique as variáveis CSS no arquivo `styles.css`:

```css
:root {
    --primary-color: #sua-cor-principal;
    --secondary-color: #sua-cor-secundaria;
    --accent-color: #sua-cor-destaque;
}
```

### Adicionar Imagens
1. Crie uma pasta `images/`
2. Adicione suas imagens
3. Atualize os caminhos no HTML

## 🌐 SEO e Acessibilidade

### SEO
- Meta tags otimizadas
- Estrutura semântica HTML5
- Alt text para imagens
- URLs amigáveis

### Acessibilidade
- Navegação por teclado
- Contraste adequado
- Textos alternativos
- Estrutura semântica

## 📞 Informações de Contato da Sotrel

- **Endereço**: Rodovia Washington Luiz, S/N, Área 1 Km 0,947, Área A1, Parque Duque, Duque de Caxias, RJ, CEP 25065-007
- **Telefone**: +55 21 3880-0000
- **E-mail**: sotrel@sotrel.com.br

## 📄 Licença

Este projeto foi desenvolvido especificamente para a Sotrel Equipamentos Ltda. Todos os direitos reservados.

## 🔄 Atualizações Futuras

- [ ] Integração com sistema de envio de e-mails
- [ ] Painel administrativo
- [ ] Blog integrado
- [ ] Galeria de imagens
- [ ] Sistema de depoimentos
- [ ] Integração com redes sociais
- [ ] Analytics e métricas

---

**Desenvolvido com base no layout da Guindastes Tatuapé e adaptado para a Sotrel Equipamentos Ltda**
