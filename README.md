# 90s Tattoo Studio - Website Institucional

Landing page moderna e imersiva para estúdio de tatuagem com estilo dark, desenvolvida com animações sofisticadas e scrolling fluido.

**[Ver projeto ao vivo](https://90stattoo.netlify.app/)**

---

## Sobre o Projeto

Website institucional desenvolvido para apresentar um estúdio de tatuagem com estética dark. A aplicação apresenta uma experiência imersiva através de scrollytelling, galeria interativa de trabalhos, informações do estúdio, história e formas de contato. Construído com tecnologias modernas para garantir performance e responsividade em todos os dispositivos.

## Funcionalidades Principais

- **Scrollytelling imersivo** - Experiência de navegação fluida com indicadores visuais de seção
- **Design nostálgico** - Estética dark com elementos visuais dos anos 90
- **Totalmente responsivo** - Otimizado para desktop, tablet e mobile
- **Animações sofisticadas** - Transições suaves e efeitos visuais com Framer Motion
- **Galeria interativa** - Sistema de filtros para visualizar tatuagens e piercings
- **Integração social** - Links rápidos para Instagram, Facebook e WhatsApp
- **Performance otimizada** - Carregamento rápido e navegação fluida

## Tecnologias Utilizadas

- **React 18** - Biblioteca JavaScript para interfaces de usuário
- **TypeScript** - Tipagem estática para JavaScript
- **Vite** - Build tool de última geração para desenvolvimento rápido
- **Tailwind CSS 3** - Framework CSS utilitário para estilização
- **Framer Motion** - Biblioteca de animações para React
- **React Scroll** - Navegação suave entre seções
- **Lucide React** - Ícones modernos e consistentes

## Instalação e Execução

```bash
# Clone o repositório
git clone https://github.com/WilliamFreire19/90S-Tattoo.git

# Entre na pasta do projeto
cd 90S-Tattoo

# Instale as dependências
npm install

# Execute o servidor de desenvolvimento
npm run dev
```

Abra http://localhost:5173 no navegador para ver o resultado.

## Build para Produção

```bash
# Crie a build otimizada
npm run build

# Visualize a versão de produção localmente
npm run preview
```

## � Estrutura do Projeto

```
90S-Tattoo/
├── src/
│   ├── components/           # Componentes React reutilizáveis
│   │   ├── ui/              # Componentes de interface base
│   │   │   ├── Button.tsx
│   │   │   ├── GalleryItem.tsx
│   │   │   └── SectionTitle.tsx
│   │   ├── Header.tsx       # Barra de navegação fixa
│   │   ├── Hero.tsx         # Seção hero com animações
│   │   ├── Studio.tsx       # Informações do estúdio
│   │   ├── Gallery.tsx      # Galeria de trabalhos com filtros
│   │   ├── History.tsx      # História do estúdio
│   │   ├── Contact.tsx      # Formulário e informações de contato
│   │   ├── Footer.tsx       # Rodapé com newsletter
│   │   ├── SectionIndicator.tsx  # Indicador visual de seção
│   │   └── SocialIcons.tsx  # Ícones de redes sociais fixos
│   ├── App.tsx              # Componente principal da aplicação
│   ├── main.tsx             # Ponto de entrada da aplicação
│   └── index.css            # Estilos globais e variáveis CSS
├── public/                  # Arquivos estáticos
├── index.html              # Template HTML
└── vite.config.ts          # Configuração do Vite
```

## Características de Design

- **Paleta de cores**: Fundo escuro (#000000) com detalhes em roxo (#9333EA) e branco
- **Tipografia**: Fontes modernas e legíveis para ótima experiência de leitura
- **Animações**: Transições suaves com Framer Motion em hover e scroll
- **UX**: Navegação intuitiva com sticky header e indicadores de seção
- **Responsividade**: Layout adaptativo com breakpoints otimizados

## Licença

Este projeto foi desenvolvido como portfólio pessoal.

---

**Desenvolvido por William Cerveira**
