# 📱 My Wallet, My Future — Guia de Publicação

---

## PARTE 1 — HOSPEDAR O APP (GRÁTIS, 5 minutos)

**1.** Acesse: **netlify.com/drop** no navegador

**2.** Arraste a pasta `MyWalletApp` inteira para a tela

**3.** Aguarde o upload terminar

**4.** Copie o link gerado (ex: `https://mywallet123.netlify.app`)

**5.** ✅ App no ar! Funciona em celular e desktop.

---

## PARTE 2 — INSTALAR NO CELULAR (Sem Play Store)

**Android (Chrome):**
1. Abra o link no Chrome
2. Toque nos 3 pontinhos (canto superior direito)
3. Toque em "Adicionar à tela inicial"
4. Confirme — ícone aparece como app nativo ✅

**iPhone (Safari):**
1. Abra o link no Safari
2. Toque no ícone de compartilhar (quadrado com seta)
3. Toque em "Adicionar à Tela de Início"
4. Confirme ✅

---

## PARTE 3 — PUBLICAR NO GOOGLE PLAY

### Passo 1 — Conta de desenvolvedor
1. Acesse: **play.google.com/console**
2. Faça login com sua conta Google
3. Pague a taxa única de **US$ 25**
4. Preencha os dados pessoais

### Passo 2 — Gerar o APK (GRÁTIS)
1. Acesse: **pwabuilder.com**
2. Cole seu link Netlify
3. Clique em "Package for stores"
4. Selecione "Google Play"
5. Clique "Generate Package"
6. Baixe o arquivo `.zip`

### Passo 3 — Criar o app no Play Console
1. No Play Console → "Criar app"
2. Nome: `My Wallet, My Future`
3. Idioma: Português (Brasil)
4. Tipo: Gratuito
5. Categoria: Finanças

### Passo 4 — Upload do APK
1. Vá em "Teste interno" → "Criar nova versão"
2. Faça upload do arquivo `.aab` do ZIP baixado
3. Preencha notas da versão

### Passo 5 — Informações da loja
- **Ícone:** use `icons/icon-512.png`
- **Categoria:** Finanças
- **Classificação:** Livre
- **Descrição curta:**
  `Controle seus investimentos, orçamento e conquiste sua liberdade financeira.`

### Passo 6 — Enviar para revisão
1. Complete todas as seções obrigatórias
2. Clique em "Enviar para revisão"
3. Aguarde 1 a 3 dias úteis ✅

---

## COMO ATUALIZAR O APP

**Quando tiver uma versão nova do `index.html`:**

1. Acesse seu painel no Netlify
2. Arraste o novo `index.html` para atualizar
3. O app atualiza automaticamente para todos os usuários
4. Usuários com o app instalado verão o banner de atualização

**Para forçar atualização no celular:**
- Vá em ⚙️ Config → "Buscar atualização agora"

---

## ARQUIVOS DO PROJETO

```
MyWalletApp/
├── index.html          ← App completo (atualize este)
├── manifest.json       ← Não precisa alterar
├── sw.js               ← Atualizar versão a cada release
└── icons/              ← Ícones do app
```

---

## CUSTO TOTAL
| Item | Valor |
|------|-------|
| Hospedagem Netlify | GRÁTIS |
| Geração APK (PWABuilder) | GRÁTIS |
| Conta Google Play | US$ 25 (única vez) |
