# 🍀 Lucky Labs Consulting

> **Projeto Fictício** - Site institucional para consultoria em desenvolvimento de software multiplataforma

## 📋 Sobre o Projeto

Este é um **projeto acadêmico/portfólio** que apresenta o site institucional da **Lucky Labs Consulting**, uma consultoria fictícia especializada em desenvolvimento de software multiplataforma.

### 🏢 Sobre a Consultoria (Fictícia)

A **Lucky Labs Consulting** é uma empresa fictícia que oferece soluções completas em desenvolvimento de software, incluindo:

- 💻 **Desenvolvimento Web** - Aplicações modernas e responsivas
- 📱 **Aplicativos Mobile** - iOS e Android nativos e híbridos  
- ☁️ **Soluções em Nuvem** - Migração e otimização de infraestrutura
- 🔧 **Consultoria Tecnológica** - Orientação estratégica em tecnologia

### 🎯 Projeto Destaque: FATEC Conecta

O site destaca o projeto principal da consultoria, o **FATEC Conecta** - uma plataforma fictícia de conexão estudantil desenvolvida com tecnologias modernas como Vue.js, TypeScript, Node.js e PostgreSQL.

### ⚠️ Aviso Importante

**Este é um projeto puramente educacional/demonstrativo.** Todos os conteúdos, incluindo:
- Nome da empresa (Lucky Labs Consulting)
- Projetos mencionados (FATEC Conecta)
- Informações de contato
- Missão, visão e valores

São **fictícios** e criados apenas para fins de demonstração de habilidades em desenvolvimento front-end.

## 🛠️ Tecnologias Utilizadas

- **Vue 3** - Framework JavaScript progressivo
- **TypeScript** - Superset do JavaScript com tipagem estática
- **Vite** - Build tool moderna e rápida
- **Atomic Design** - Metodologia de design de componentes
- **CSS Modular** - Estilos organizados e reutilizáveis

## 🏗️ Arquitetura do Projeto

O projeto segue a metodologia **Atomic Design** para organização dos componentes:

```
src/
├── components/
│   ├── atoms/          # Componentes básicos (Button, Input, Logo)
│   ├── molecules/      # Grupos de átomos (Navigation, ServiceCard, ContactForm)
│   ├── organisms/      # Componentes complexos (Header, HeroSection, AboutSection)
│   └── templates/      # Layouts de página (MainTemplate)
└── App.vue            # Componente principal
```

## 🎨 Funcionalidades

- ✅ Design responsivo e moderno
- ✅ Navegação suave entre seções
- ✅ Formulário de contato interativo
- ✅ Cards informativos sobre missão, visão e valores
- ✅ Showcase de serviços oferecidos
- ✅ Destaque para o projeto principal (FATEC Conecta)
- ✅ Animações e efeitos visuais
- ✅ Menu hamburger para dispositivos móveis

## 🚀 Configuração do Ambiente

### IDE Recomendado

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (desabilite o Vetur).

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
pnpm install
```

### Compile and Hot-Reload for Development

```sh
pnpm dev
```

### Type-Check, Compile and Minify for Production

```sh
pnpm build
```

### Lint with [ESLint](https://eslint.org/)

```sh
pnpm lint
```
