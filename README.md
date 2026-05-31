
# 🎯 Wireframe para Programa de Fidelidade - One Page

> Wireframe de alta fidelidade para um sistema de programa de pontos e fidelidade em uma única página (one-page).

## 📋 Descrição do Projeto

Este é um wireframe profissional desenvolvido em React e exportado do Figma, apresentando a interface completa de um **programa de fidelidade e pontos** em formato one-page responsivo. O projeto utiliza tecnologias modernas e componentes reutilizáveis para criar uma experiência visual clara e intuitiva.

### Características Principais

- ✅ **Design Responsivo**: Adaptável para diferentes tamanhos de tela (mobile, tablet, desktop)
- ✅ **Componentes Reutilizáveis**: Biblioteca completa de componentes UI com Radix UI
- ✅ **Sistema de Design**: Cores, tipografia e espaçamento bem definidos
- ✅ **One-Page**: Toda a experiência em uma única página com navegação fluida
- ✅ **Moderna Stack**: React 18+, Vite, TypeScript e Tailwind CSS

## 🛠️ Tecnologias Utilizadas

### Frontend
- **React** - Biblioteca para construção de interfaces
- **TypeScript** - Tipagem estática para JavaScript
- **Vite** - Build tool rápido e moderno
- **Tailwind CSS** - Utility-first CSS framework

### Componentes e UI
- **Radix UI** - Componentes acessíveis e sem estilo
- **Lucide React** - Ícones modernos e consistentes
- **Material-UI** - Componentes adicionais e ícones
- **Motion** - Animações suaves

### Bibliotecas Utilitárias
- **clsx** - Gerenciamento condicional de classes
- **date-fns** - Manipulação de datas
- **Embla Carousel** - Carrossel responsivo
- **Canvas Confetti** - Efeitos de confete
- **Sonner** - Notificações toast

## 📁 Estrutura do Projeto

```
wireframe-de-m-dia-fidelidade-para-uma-nica-p-gina-One-Page-/
├── src/
│   ├── app/
│   │   ├── App.tsx                 # Componente principal da aplicação
│   │   └── components/
│   │       ├── WireframeBox.tsx    # Caixa base do wireframe
│   │       ├── figma/
│   │       │   └── ImageWithFallback.tsx  # Manipulação de imagens
│   │       └── ui/                 # Componentes reutilizáveis
│   │           ├── accordion.tsx
│   │           ├── alert.tsx
│   │           ├── button.tsx
│   │           ├── card.tsx
│   │           ├── dialog.tsx
│   │           ├── input.tsx
│   │           ├── tabs.tsx
│   │           ├── table.tsx
│   │           ├── tooltip.tsx
│   │           └── [outros componentes...]
│   ├── styles/
│   │   ├── globals.css             # Estilos globais
│   │   ├── tailwind.css            # Configuração do Tailwind
│   │   ├── theme.css               # Tema customizado
│   │   └── fonts.css               # Definições de fontes
│   └── main.tsx                    # Ponto de entrada da aplicação
├── guidelines/
│   └── Guidelines.md               # Guia de desenvolvimento
├── package.json                    # Dependências do projeto
├── vite.config.ts                  # Configuração do Vite
├── postcss.config.mjs              # Configuração do PostCSS
├── index.html                      # Arquivo HTML principal
├── tailwind.config.ts              # Configuração do Tailwind
└── README.md                       # Este arquivo
```

## 🚀 Como Começar

### Pré-requisitos
- **Node.js** 16.0 ou superior
- **npm** ou **pnpm** (gerenciador de pacotes)

### Instalação

1. **Clone o repositório:**
```bash
git clone https://github.com/seu-usuario/wireframe-de-m-dia-fidelidade-para-uma-nica-p-gina-One-Page-.git
cd wireframe-de-m-dia-fidelidade-para-uma-nica-p-gina-One-Page-
```

2. **Instale as dependências:**
```bash
npm install
# ou
pnpm install
```

3. **Inicie o servidor de desenvolvimento:**
```bash
npm run dev
# ou
pnpm dev
```

A aplicação estará disponível em `http://localhost:5173` (ou outra porta exibida no terminal).

### Build para Produção

Para gerar a versão otimizada para produção:

```bash
npm run build
# ou
pnpm build
```

Os arquivos otimizados serão gerados na pasta `dist/`.

## 📱 Componentes Disponíveis

O projeto inclui uma biblioteca completa de componentes reutilizáveis:

### Componentes de Entrada
- **Input** - Campo de entrada de texto
- **Textarea** - Área de texto multilinha
- **Checkbox** - Caixa de seleção
- **Radio Group** - Grupo de opções exclusivas
- **Select** - Seleção com dropdown
- **Slider** - Controle deslizante

### Componentes de Exibição
- **Card** - Container para conteúdo
- **Badge** - Rótulos e tags
- **Avatar** - Imagens de perfil
- **Table** - Tabelas de dados
- **Breadcrumb** - Navegação estruturada
- **Pagination** - Navegação entre páginas

### Componentes de Feedback
- **Alert** - Alertas e mensagens
- **Alert Dialog** - Diálogos de confirmação
- **Dialog** - Modais personalizados
- **Tooltip** - Dicas flutuantes
- **Progress** - Indicador de progresso

### Componentes de Navegação
- **Navigation Menu** - Menu de navegação principal
- **Tabs** - Abas para organizar conteúdo
- **Drawer** - Drawer lateral
- **Dropdown Menu** - Menu suspenso
- **Accordion** - Painel colapsável

## 🎨 Sistema de Design

O projeto utiliza um sistema de design consistente baseado em tokens de cores:

- **Fundo**: `#f7f7f9`
- **Superfície**: `#ffffff`
- **Borda**: `#d8d8e0`
- **Acento Primário**: `#3d3dff`
- **Acento Claro**: `#e8e8ff`
- **Texto Primário**: `#1a1a2e`
- **Texto Secundário**: `#5a5a72`

## 📦 Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Compila o projeto para produção |
| `npm run preview` | Visualiza a build de produção localmente |

## 🔗 Referências

- **Figma Original**: [Wireframe para Fábrica de Ideias](https://www.figma.com/design/afiY7KKKdmgQd9kRKcD7fx/Wireframe-para-Fabrica-de-Ideias)
- **Documentação React**: [react.dev](https://react.dev)
- **Documentação Vite**: [vitejs.dev](https://vitejs.dev)
- **Tailwind CSS**: [tailwindcss.com](https://tailwindcss.com)
- **Radix UI**: [radix-ui.com](https://radix-ui.com)

## 📄 Licença

Este projeto é fornecido como está. Para mais informações sobre a licença, consulte o arquivo [ATTRIBUTIONS.md](./ATTRIBUTIONS.md).

## 👨‍💻 Desenvolvimento

Para contribuir ao projeto ou relatar problemas, abra uma issue ou pull request no repositório.

### Guia de Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Notas Adicionais

- O projeto foi exportado do Figma usando a integração de código
- Todos os componentes são reutilizáveis e bem documentados
- O design é responsivo e segue boas práticas de acessibilidade
- Consulte o arquivo [Guidelines.md](./guidelines/Guidelines.md) para mais informações sobre padrões de desenvolvimento

---

**Desenvolvido com ❤️ para criar experiências de fidelidade incríveis**
  