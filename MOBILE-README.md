# Versão Mobile - Devocionalzinho Kids

## Estrutura do Projeto

Este projeto possui duas versões separadas:

### 📱 `mobile.html` - Versão Mobile
- Arquivo otimizado especificamente para dispositivos móveis
- Use este arquivo para corrigir bugs e fazer ajustes mobile
- Não afeta a versão desktop

### 💻 `index.html` - Versão Desktop
- Versão principal otimizada para desktop
- Mantém todas as funcionalidades e animações complexas
- Não será afetada pelas correções mobile

## Como Usar

### Para Desenvolver/Corrigir Mobile:
1. Abra e edite o arquivo `mobile.html`
2. Faça todas as correções necessárias para mobile
3. Teste em dispositivos móveis ou usando DevTools (F12 > Toggle Device Toolbar)

### Para Ativar Redirecionamento Automático:
1. Abra `index.html`
2. Procure pelo script de redirecionamento (linha ~354)
3. Descomente o script para redirecionar automaticamente dispositivos mobile para `mobile.html`

```html
<!-- Descomente estas linhas para ativar -->
<script>
    if (window.innerWidth <= 768 || /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent)) {
        window.location.href = 'mobile.html';
    }
</script>
```

## Diferenças Principais

A versão mobile (`mobile.html`) pode ter:
- Layouts simplificados
- Animações reduzidas para melhor performance
- Elementos reorganizados para telas menores
- Menos efeitos visuais complexos
- Melhor otimização de imagens

## Notas Importantes

- ✅ As duas versões compartilham os mesmos recursos (imagens, CSS, etc.)
- ✅ Mantenha a consistência de conteúdo entre as versões
- ✅ Teste sempre em dispositivos reais quando possível
- ⚠️ Não edite `index.html` para correções mobile - use `mobile.html`

## Estrutura de Arquivos

```
lp-biblibico/
├── index.html          # Versão Desktop (NÃO EDITAR para mobile)
├── mobile.html         # Versão Mobile (EDITAR para correções mobile)
├── imagens/            # Recursos compartilhados
├── especial natal/      # Recursos compartilhados
└── MOBILE-README.md    # Este arquivo
```
