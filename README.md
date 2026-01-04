# MRR Inject

![MRR Inject Logo](assets/icon-128.png)

Extensão do Chrome para injetar CSS e JavaScript personalizados em qualquer site. Organize seus scripts por título, tipo e escopo. Persistente após refresh.

## 🚀 Instalação

1. Baixe ou clone este repositório
2. Abra o Chrome e navegue até `chrome://extensions/`
3. Ative o "Modo do desenvolvedor" (canto superior direito)
4. Clique em "Carregar sem compactação"
5. Selecione a pasta `MRR Inject`

## ✨ Funcionalidades

- **Injeção de CSS/JS** - Adicione estilos ou scripts em qualquer site
- **Escopo flexível** - Aplique em todo o site ou apenas em páginas específicas
- **Persistência** - Suas injeções permanecem após refresh e ao reabrir o navegador
- **Detecção de SPA** - Funciona com React, Vue, Angular e outros frameworks SPA
- **Import/Export** - Faça backup e restaure suas configurações
- **Logs** - Acompanhe execuções e erros

## 📖 Como Usar

### Popup Rápido
1. Clique no ícone da extensão
2. Veja itens ativos para o site atual
3. Toggle rápido para ativar/desativar
4. Clique em "Injetar Todos" para reaplicar

### Dashboard Completo
1. Clique no ícone de grade no popup OU
2. Acesse via botão "Dashboard"
3. Gerencie todos os seus itens de injeção
4. Importe/exporte configurações

## 📝 Exemplos

### CSS - Modo Escuro
```css
body {
  background-color: #1a1a1a !important;
  color: #e0e0e0 !important;
}

a {
  color: #6cb6ff !important;
}
```

### JavaScript - Console Log
```javascript
console.log('MRR Inject: Script carregado!');
console.log('URL atual:', window.location.href);
```

### JavaScript - Remover Elemento
```javascript
// Remove popups de newsletter
document.querySelectorAll('[class*="newsletter"], [class*="popup"]').forEach(el => {
  el.remove();
});
```

## ⚠️ Aviso de Segurança

**JavaScript injetado tem acesso total às páginas.** Isso significa que pode:

- Ler e modificar conteúdo
- Acessar cookies e dados de sessão
- Fazer requisições em nome do usuário

**Nunca injete código de fontes não confiáveis.**

## 🔧 Troubleshooting

### Extensão não carrega
- Verifique se selecionou a pasta correta (deve conter `manifest.json`)
- Verifique erros no console de extensões

### Injeção não funciona
- Verifique se o item está **ativo** (toggle verde)
- Verifique se o hostname/padrão está correto
- Algumas páginas (chrome://, about:) não permitem injeção
- Verifique os **Logs** no Dashboard

### CSS não aparece
- Use `!important` para sobrescrever estilos existentes
- Verifique o seletor no DevTools

### JS não executa
- Verifique o console do DevTools (F12)
- Tente mudar "Mundo" para "Principal" se precisar acessar variáveis da página
- Verifique CSP (Content Security Policy) do site

## 📄 Licença

MIT License - Use livremente!

---

Desenvolvido com ❤️ para facilitar customizações web.
