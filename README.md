# Alfa+ • ODS 4

## 1. Descrição do Problema
Milhões de jovens e adultos convivem com baixo letramento funcional, o que dificulta atividades cotidianas como leitura de textos simples, compreensão de instruções e tomada de decisão informada. Além disso, há barreiras de acesso a materiais de aprendizagem acessíveis, responsivos e com uso offline.

## 2. Justificativa
O Alfa+ apoia a ODS 4 (Educação de Qualidade), especialmente a meta 4.6 (letramento e numeramento para todos) e 4.5 (equidade). A proposta é oferecer uma experiência inclusiva, leve e multiplataforma, reduzindo barreiras de acesso via PWA, com recursos de acessibilidade, conteúdo estruturado em trilhas e prática por meio de quizzes.

## 3. Público-Alvo
- Pessoas jovens e adultas com baixo letramento que desejam reforçar competências básicas.
- Educadores e agentes sociais que precisam de um recurso simples e gratuito para apoio.
- Instituições e projetos que promovem alfabetização e inclusão digital.

## 4. Objetivos do App 
- Aumentar a taxa de acertos média nas trilhas/quiz ao longo do uso.
- Ampliar a progressão nas trilhas (percentual de lições concluídas por trilha).
- Promover engajamento recorrente (retornos semanais ao app).
- Garantir acessibilidade: tema escuro/claro, ajustes de fonte e navegação simples.
Observação: o progresso é armazenado localmente (LocalStorage) e exibido em cada trilha.

## 5. Tipo de Aplicação
PWA (Progressive Web App), com Service Worker, manifest e funcionamento offline.

## 6. Instalação e Uso
- Pré‑requisito: servir os arquivos via HTTP (localhost ou servidor). Não há build; é HTML/CSS/JS estático.
- Ambiente comum (Windows/Laragon): coloque a pasta `PWA` em `c:\laragon\www\PWA` e acesse `http://localhost/PWA/`.
- Navegação principal: `#home` (Trilhas), `#t/<id>` (Trilha), `#quiz/<id>` (Quiz), `#sobre`, `#contato`.
- Instalação como app: use o botão “Instalar” quando disponível; em Android/iOS, use “Adicionar à tela inicial”.
- Offline: o Service Worker faz cache dos assets e exibe `offline.html` quando necessário.
- Acessibilidade: ajuste de tamanho da fonte, tema escuro/claro e navegação por botões no menu lateral.
- Credenciais de teste: não se aplicam (app sem autenticação).

## 7. Requisitos do Sistema
- Sistemas: Windows, Linux, macOS; Android e iOS para uso como PWA.
- Navegadores: suporte a Service Worker e PWA (Chrome/Edge/Firefox modernos; Safari recente).
- Dependências: nenhuma instalação local obrigatória; usa CDN do Font Awesome para ícones.
- Conectividade: necessária no primeiro acesso para baixar assets; depois, funciona offline.

## Criado Por Josué