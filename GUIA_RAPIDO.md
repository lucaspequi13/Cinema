# 🎬 SISTEMA DE CINEMA - GUIA RÁPIDO

## ✅ O QUE FOI CRIADO

### 📂 Estrutura de Arquivos
```
projeto_cinema/
├── index.html                 ← Dashboard inicial
├── cadastro-filmes.html       ← Formulário de filmes
├── cadastro-salas.html        ← Formulário de salas
├── cadastro-sessoes.html      ← Formulário de sessões
├── venda-ingressos.html       ← Formulário de vendas
├── sessoes.html               ← Listagem de sessões
├── style.css                  ← Estilos responsivos
└── README.md                  ← Documentação completa
```

---

## 🚀 COMO USAR (3 PASSOS)

### 1️⃣ ABRIR O PROJETO
- Navegue até: `c:\Users\lucas\Downloads\TCS\projeto_cinema\`
- Duplo clique em `index.html`
- OU clique direito → "Abrir com" → seu navegador

### 2️⃣ COMEÇAR A USAR
- Vá em **"Cadastro de Filmes"** e adicione filmes
- Vá em **"Cadastro de Salas"** e adicione salas
- Vá em **"Cadastro de Sessões"** e crie sessões
- Vá em **"Venda de Ingressos"** e venda ingressos
- Vá em **"Sessões Disponíveis"** para ver tudo

### 3️⃣ DADOS SALVAM AUTOMATICAMENTE
- Tudo é salvo em `localStorage` do navegador
- Feche e abra novamente - os dados continuam lá!

---

## 📋 FUNCIONALIDADES

| Página | O que faz |
|--------|-----------|
| **Índice** | Dashboard com totais |
| **Filmes** | Criar, ver, deletar filmes |
| **Salas** | Criar, ver, deletar salas |
| **Sessões** | Agendar filmes em salas |
| **Vendas** | Vender ingressos |
| **Disponíveis** | Ver sessões em cards |

---

## 🎯 CAMPOS DOS FORMULÁRIOS

### Filmes
- Título ✅
- Descrição
- Gênero ✅
- Classificação ✅
- Duração (min) ✅
- Data de Estreia ✅

### Salas
- Nome ✅
- Capacidade ✅
- Tipo (2D/3D/IMAX) ✅

### Sessões
- Filme ✅ (select)
- Sala ✅ (select)
- Data e Hora ✅
- Preço ✅
- Idioma ✅
- Formato (2D/3D) ✅

### Ingressos
- Sessão ✅ (select)
- Nome ✅
- CPF ✅
- Assento ✅
- Pagamento ✅ (Cartão/Pix/Dinheiro)

---

## 🎨 DESIGN

- 🌑 Tema escuro profissional
- 🔴 Destaque em vermelho (#ff6b6b)
- 📱 100% responsivo (mobile/tablet/desktop)
- ⚡ Menu de navegação em todas as páginas
- 🎬 Ícones e emojis para melhor UX

---

## 💾 DADOS ARMAZENADOS EM

| Chave | O quê |
|-------|-------|
| `filmes` | Array de filmes |
| `salas` | Array de salas |
| `sessoes` | Array de sessões |
| `ingressos` | Array de ingressos |

*Tudo salvo em `localStorage` do navegador*

---

## ✨ FEATURES ESPECIAIS

✅ **Auto-preenchimento**: Selects de Filme e Sala se atualizam automaticamente

✅ **Dashboard**: Mostra totais de filmes, salas, sessões e ingressos

✅ **Confirmação**: Antes de deletar, pede confirmação

✅ **Validação**: Campos obrigatórios marcados com *

✅ **Cards Informativos**: Sessões disponíveis em layout visual

✅ **Botão "Comprar"**: Redireciona direto para venda de ingressos

---

## 🐛 SOLUÇÃO DE PROBLEMAS

**"Dados não estão salvando?"**
- Abra DevTools (F12) → Verificar Console para erros
- Verifique se localStorage está habilitado

**"Selects vazios?"**
- Primeiro cadastre filmes e salas antes de criar sessões

**"Página em branco?"**
- Abra em navegador moderno (Chrome, Firefox, Edge)
- Verifique se o arquivo .html está no lugar certo

---

## 📊 FLUXO DO SISTEMA

```
1. Cadastra Filmes
2. Cadastra Salas
3. Cria Sessões (Filme + Sala)
4. Vende Ingressos (Sessão selecionada)
5. Visualiza Sessões com botão Comprar
```

---

## 🎓 APRENDIZADOS

- ✅ DOM Manipulation
- ✅ Local Storage
- ✅ JSON
- ✅ Eventos JavaScript
- ✅ Grid e Flexbox
- ✅ HTML Forms
- ✅ Responsividade

---

**Pronto para usar! 🎉**
