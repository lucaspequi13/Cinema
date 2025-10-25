# 🎬 GUIA DE TESTE - SISTEMA DE CINEMA

## 🚀 COMO ABRIR E TESTAR

### OPÇÃO 1: Abrir no PowerShell (MAIS FÁCIL)
```powershell
# Navegue até a pasta do projeto
cd c:\Users\lucas\Downloads\TCS\projeto_cinema\

# Abra o arquivo index.html no navegador padrão
start index.html

# Pronto! O sistema abre automaticamente
```

### OPÇÃO 2: Abrir pelo Explorador de Arquivos
1. Abra: c:\Users\lucas\Downloads\TCS\projeto_cinema\
2. Duplo clique em `index.html`
3. Pronto!

### OPÇÃO 3: Abrir em VS Code com Live Server
1. Abra VS Code
2. Abra a pasta: c:\Users\lucas\Downloads\TCS\projeto_cinema\
3. Clique direito em index.html
4. Selecione "Open with Live Server"

---

## ✅ TESTES RÁPIDOS (5 MINUTOS)

### 1. PÁGINA INICIAL
- [ ] Abra index.html
- [ ] Veja o dashboard
- [ ] Clique nos links do menu (devem funcionar)
- [ ] Verifique: 0 filmes, 0 salas, 0 sessões, 0 ingressos

### 2. CADASTRO DE FILMES
- [ ] Clique em "Cadastro de Filmes"
- [ ] Preencha:
  - Título: "Homem-Aranha"
  - Gênero: "Ação"
  - Classificação: "12 anos"
  - Duração: "150"
  - Data: qualquer data
- [ ] Clique "Salvar Filme"
- [ ] Verifique se aparece na tabela

### 3. CADASTRO DE SALAS
- [ ] Clique em "Cadastro de Salas"
- [ ] Preencha:
  - Nome: "Sala 1"
  - Capacidade: "100"
  - Tipo: "3D"
- [ ] Clique "Salvar Sala"
- [ ] Verifique se aparece na tabela

### 4. CADASTRO DE SESSÕES
- [ ] Clique em "Cadastro de Sessões"
- [ ] Filme e Sala devem estar no select (auto-preenchidos)
- [ ] Preencha:
  - Data e Hora: uma data e hora
  - Preço: "35.00"
  - Idioma: "Dublado"
  - Formato: "3D"
- [ ] Clique "Salvar Sessão"
- [ ] Verifique na tabela

### 5. VENDA DE INGRESSOS
- [ ] Clique em "Venda de Ingressos"
- [ ] Sessão deve estar no select
- [ ] Preencha:
  - Nome: "João Silva"
  - CPF: "123.456.789-00"
  - Assento: "A10"
  - Pagamento: "Cartão"
- [ ] Clique "Confirmar Venda"
- [ ] Verifique na tabela

### 6. SESSÕES DISPONÍVEIS
- [ ] Clique em "Sessões Disponíveis"
- [ ] Deve aparecer um card com:
  - Filme: Homem-Aranha
  - Sala: Sala 1
  - Data, Hora, Preço
  - Botão "Comprar Ingresso"

### 7. VOLTA AO DASHBOARD
- [ ] Clique em "Início"
- [ ] Dashboard deve mostrar:
  - 1 filme
  - 1 sala
  - 1 sessão
  - 1 ingresso

### 8. PERSISTÊNCIA
- [ ] Feche completamente a aba
- [ ] Abra index.html novamente
- [ ] ✅ TODOS OS DADOS DEVEM ESTAR LÁ!

---

## 🔍 VERIFICAR DADOS (DevTools)

1. Abra o navegador
2. Pressione F12 (abre DevTools)
3. Vá em Console
4. Cole e execute:

```javascript
console.log("Filmes:", JSON.parse(localStorage.getItem('filmes')))
console.log("Salas:", JSON.parse(localStorage.getItem('salas')))
console.log("Sessões:", JSON.parse(localStorage.getItem('sessoes')))
console.log("Ingressos:", JSON.parse(localStorage.getItem('ingressos')))
```

5. Você verá os dados em formato JSON

---

## 🎯 O QUE TESTAR

| Funcionalidade | OK? |
|----------------|-----|
| Menu de navegação | ☐ |
| Formulário de Filmes | ☐ |
| Formulário de Salas | ☐ |
| Formulário de Sessões | ☐ |
| Formulário de Ingressos | ☐ |
| Selects preenchidos dinamicamente | ☐ |
| Tabelas exibindo dados | ☐ |
| localStorage funcionando | ☐ |
| Dados persistem após fechar | ☐ |
| Dashboard atualizado | ☐ |
| Botão deletar com confirmação | ☐ |
| Layout responsivo (mobile) | ☐ |
| Cards de sessões visíveis | ☐ |
| Botão "Comprar Ingresso" | ☐ |

---

## 🐛 PROBLEMAS COMUNS

### Página em branco?
1. Verifique se o arquivo está em: c:\Users\lucas\Downloads\TCS\projeto_cinema\
2. Abra DevTools (F12) → Console
3. Veja se há erros vermelhos

### Selects vazios?
1. Você cadastrou filmes e salas primeiro?
2. Cadastre filmes → salas → depois sessões

### Dados não salvam?
1. Abra DevTools (F12) → Application → Local Storage
2. Procure por: filmes, salas, sessoes, ingressos
3. Se não estiverem lá, limpe cache (Ctrl+Shift+Del)

### Formulário não envia?
1. Verificar se todos os campos obrigatórios (*) estão preenchidos
2. Abrir DevTools para ver erros no console

---

## 📱 TESTE DE RESPONSIVIDADE

1. Abra DevTools (F12)
2. Clique no ícone de dispositivo (📱)
3. Mude para diferentes tamanhos:
   - [ ] Mobile (375px)
   - [ ] Tablet (768px)
   - [ ] Desktop (1200px)
4. Verifique se tudo se adapta bem

---

## ✨ RESULTADO ESPERADO

✅ Sistema funcionando 100%
✅ Todos os dados salvando
✅ Navegação funcionando
✅ Layout responsivo
✅ localStorage persistindo dados

---

## 🎓 CONCEITOS TESTADOS

- ✅ DOM Manipulation (criar/remover elementos)
- ✅ Event Listeners (submit, click)
- ✅ Local Storage (salvar/recuperar dados)
- ✅ JSON (converter objetos para strings)
- ✅ Arrays (push, splice, find, forEach)
- ✅ Select dinâmico (preencher com dados)
- ✅ Validação de form (campos obrigatórios)
- ✅ Confirmação de ação (deletar)

---

## 🚀 PRÓXIMOS PASSOS (OPCIONAL)

Se tudo passou no teste:

1. **Backend (Opcional)**
   - Criar API Express em Node.js
   - Conectar frontend com backend

2. **Deploy**
   - Hospedar em GitHub Pages
   - Ou em servidor web

3. **Melhorias**
   - Adicionar edição de dados
   - Gráficos e estatísticas
   - Sistema de login

---

**Pronto para testar? 🎉**
