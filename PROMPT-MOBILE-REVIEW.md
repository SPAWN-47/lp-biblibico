# Prompt para Revisão e Correção da Versão Mobile

## Contexto do Projeto

**Repositório:** `/Users/guilhermefonseca/produtos/lp-biblibico`

**Arquivo Principal Mobile:** `mobile.html`

**Estrutura de Pastas:**
- `/imagens/` - Contém todas as imagens usadas no projeto
- `/especial natal/` - Imagens do módulo especial de natal
- Arquivos na raiz: `index.html` (versão desktop), `mobile.html` (versão mobile), `favicon.svg`, `logo (1).png`

## Objetivo

Revisar e corrigir o arquivo `mobile.html` para garantir que seja **totalmente responsivo e otimizado para dispositivos móveis** (smartphones e tablets). A versão desktop (`index.html`) não deve ser alterada.

## Problemas Específicos a Corrigir

### 1. Layout e Responsividade
- **Cards centralizados**: Todos os cards devem estar centralizados na versão mobile
- **Espaçamento adequado**: Garantir padding e margin apropriados para telas pequenas
- **Largura máxima**: Elementos não devem ultrapassar a largura da tela
- **Quebras de linha**: Evitar que elementos quebrem de forma estranha

### 2. Tipografia e Texto
- **Evitar texto curto em duas linhas**: Se um texto cabe em uma linha, deve ficar em uma linha. Se precisa quebrar, quebrar de forma inteligente
- **Tamanhos de fonte**: Ajustar tamanhos de fonte para serem legíveis em mobile (mínimo 14px para texto corrido)
- **Hierarquia visual**: Manter hierarquia clara mesmo em telas pequenas
- **Quebras de palavra**: Evitar que palavras importantes sejam quebradas no meio

### 3. Elementos Visuais
- **Imagens responsivas**: Todas as imagens devem ter `max-width: 100%` e `height: auto`
- **Ícones**: Tamanhos apropriados para toque (mínimo 44x44px para áreas clicáveis)
- **Botões**: Largura adequada para mobile, fácil de clicar
- **Cards**: Bordas arredondadas apropriadas, sombras sutis

### 4. Navegação e Interação
- **Menu mobile**: Se houver menu, deve ser otimizado para mobile (hamburger menu)
- **Links e botões**: Espaçamento adequado entre elementos clicáveis
- **Scroll horizontal**: Eliminar qualquer scroll horizontal indesejado
- **Touch targets**: Todos os elementos clicáveis devem ter área mínima de 44x44px

### 5. Performance Mobile
- **Animações**: Reduzir ou otimizar animações complexas que podem causar lag
- **Carrosséis**: Garantir que carrosséis funcionem bem com swipe em mobile
- **Imagens**: Verificar se imagens não são muito pesadas
- **Loading**: Elementos devem carregar rapidamente

### 6. Seções Específicas a Verificar

#### Hero Section
- Título principal não deve quebrar de forma estranha
- Botão CTA deve estar bem visível e acessível
- Imagens de fundo devem se adaptar bem

#### Seção de Valores ("Ensinando valores que transformam vidas")
- Cards devem estar centralizados
- Texto dentro dos cards não deve ficar em duas linhas quando pode ficar em uma
- Espaçamento entre cards adequado

#### Seção "Como funciona a Jornada Diária?"
- Carrossel deve funcionar bem com swipe
- Cards das imagens devem estar bem dimensionados
- Texto legível

#### Seção de Planos
- Cards de planos centralizados
- Preços bem visíveis
- Botões de CTA acessíveis
- Lista de benefícios legível

#### Seção de Garantia
- Cronômetro visível e funcional
- Texto não deve quebrar de forma estranha
- Botão de CTA bem posicionado

#### Footer
- Links e informações organizados
- Redes sociais acessíveis
- Texto de copyright legível

## Diretrizes de Design Mobile

1. **Breakpoints principais:**
   - Mobile: até 640px (sm)
   - Tablet: 641px - 1024px (md)
   - Desktop: acima de 1024px (lg) - mas focar em mobile

2. **Espaçamento:**
   - Padding mínimo: 16px (1rem) nas laterais
   - Espaçamento entre seções: 32px-48px
   - Espaçamento entre elementos relacionados: 16px-24px

3. **Tipografia mobile:**
   - Títulos principais: 24px-32px
   - Subtítulos: 18px-20px
   - Texto corrido: 16px-18px
   - Texto pequeno: 14px mínimo

4. **Cores e Contraste:**
   - Garantir contraste adequado para leitura em telas pequenas
   - Texto branco em fundos escuros deve ter contraste suficiente

## Checklist de Verificação

- [ ] Todos os cards estão centralizados em mobile
- [ ] Não há texto curto quebrando em duas linhas desnecessariamente
- [ ] Todas as imagens são responsivas
- [ ] Botões têm tamanho adequado para toque (mínimo 44x44px)
- [ ] Não há scroll horizontal
- [ ] Textos são legíveis (tamanho mínimo 14px)
- [ ] Espaçamentos são consistentes
- [ ] Animações não causam lag
- [ ] Carrosséis funcionam com swipe
- [ ] Formulários (se houver) são fáceis de preencher em mobile
- [ ] Links e botões têm espaçamento adequado
- [ ] Seções têm padding lateral adequado
- [ ] Títulos não quebram de forma estranha
- [ ] Elementos não se sobrepõem
- [ ] Footer está bem organizado

## Instruções para o Claude Code

1. **Abra o arquivo `mobile.html`** no repositório `/Users/guilhermefonseca/produtos/lp-biblibico`

2. **Analise cada seção** do arquivo verificando os problemas mencionados acima

3. **Faça correções específicas:**
   - Ajuste classes Tailwind para mobile (use `sm:`, `md:`, `lg:` quando necessário)
   - Centralize cards usando `mx-auto` e `text-center` quando apropriado
   - Ajuste tamanhos de fonte para mobile
   - Corrija quebras de linha desnecessárias
   - Otimize espaçamentos
   - Garanta que imagens sejam responsivas

4. **Teste mentalmente** como cada seção apareceria em uma tela de 375px (iPhone) e 768px (tablet)

5. **Mantenha a consistência** com a versão desktop, mas otimize para mobile

6. **Documente mudanças significativas** se necessário

## Exemplos de Correções Esperadas

### Antes (Problema):
```html
<h2 class="text-3xl">Título que 
quebra</h2>
```

### Depois (Corrigido):
```html
<h2 class="text-2xl sm:text-3xl">Título que não quebra desnecessariamente</h2>
```

### Antes (Problema):
```html
<div class="grid grid-cols-3 gap-4">
```

### Depois (Corrigido):
```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
```

### Antes (Problema):
```html
<div class="flex">
  <p>Texto curto</p>
</div>
```

### Depois (Corrigido):
```html
<div class="flex justify-center">
  <p class="text-center">Texto curto em uma linha</p>
</div>
```

## Notas Finais

- **NÃO altere** o arquivo `index.html` (versão desktop)
- **Foque apenas** em `mobile.html`
- Use classes Tailwind responsivas (`sm:`, `md:`, `lg:`)
- Mantenha a funcionalidade JavaScript intacta
- Preserve todas as imagens e recursos
- Garanta que o design seja visualmente atraente mesmo em telas pequenas

## Recursos do Projeto

- **Framework CSS:** Tailwind CSS (via CDN)
- **Ícones:** Font Awesome 6.4.0
- **Fontes:** Google Fonts (Fredoka One, Baloo 2, Nunito)
- **JavaScript:** Vanilla JS (sem frameworks)

---

**Inicie a revisão do arquivo `mobile.html` e faça todas as correções necessárias para torná-lo totalmente responsivo e otimizado para dispositivos móveis.**
