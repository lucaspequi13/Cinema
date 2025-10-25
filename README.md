# 🎬 Sistema Web de Controle de Cinema

## Objetivo
Desenvolvido um sistema web completo de controle de cinema utilizando **HTML, CSS e JavaScript**, implementando funcionalidades como cadastro de filmes, sessões, salas e venda de ingressos. Os dados são armazenados em `localStorage` e a navegação é feita com páginas HTML interligadas.

## Requisitos do Sistema

### Conceitos Trabalhados
- ✅ Manipulação do DOM com JavaScript
- ✅ Uso de `localStorage`
- ✅ Estruturação de formulários HTML
- ✅ Criação dinâmica de elementos (ex: `option` nos `<select>`)
- ✅ Armazenamento e leitura de arrays de objetos em JSON
- ✅ Encadeamento de dados entre entidades

---

## 📁 Páginas e Formulários

### 1. **Página Inicial** (`index.html`)
- Menu de navegação com links para todas as páginas
- Dashboard mostrando:
  - Total de filmes cadastrados
  - Total de salas cadastradas
  - Total de sessões agendadas
  - Total de ingressos vendidos

### 2. **Cadastro de Filmes** (`cadastro-filmes.html`)

#### Formulário
- **Título** (input text) *
- **Descrição** (textarea)
- **Gênero** (select)
- **Classificação Indicativa** (select)
- **Duração** (input number em minutos) *
- **Data de Estreia** (input date) *
- **Botão:** Salvar Filmes

#### Armazenamento
- Salvar em `localStorage` com chave `filmes`
- Formato: Array de objetos com id, título, descrição, gênero, classificação, duração, estreia

#### Listagem
- Tabela com: Título, Gênero, Classificação, Duração
- Botão deletar para cada filme

---

### 3. **Cadastro de Salas** (`cadastro-salas.html`)

#### Formulário
- **Nome da Sala** (input text) *
- **Capacidade** (input number) *
- **Tipo** (select: 2D, 3D, IMAX) *
- **Botão:** Salvar Sala

#### Armazenamento
- Salvar em `localStorage` com chave `salas`
- Formato: Array de objetos com id, nome, capacidade, tipo

#### Listagem
- Tabela com: Nome, Capacidade, Tipo
- Botão deletar para cada sala

---

### 4. **Cadastro de Sessões** (`cadastro-sessoes.html`)

#### Formulário
- **Filme** (select → carregado do `localStorage`) *
- **Sala** (select → carregado do `localStorage`) *
- **Data e Hora** (input datetime-local) *
- **Preço** (input number) *
- **Idioma** (select: Dublado, Legendado) *
- **Formato** (select: 2D, 3D) *
- **Botão:** Salvar Sessão

#### Armazenamento
- Salvar em `localStorage` com chave `sessoes`
- Formato: Array de objetos com id, filmeId, salaId, dataHora, preço, idioma, formato

#### Listagem
- Tabela com: Filme, Sala, Data/Hora, Preço
- Botão deletar para cada sessão

---

### 5. **Venda de Ingressos** (`venda-ingressos.html`)

#### Formulário
- **Sessão** (select → carregado do `localStorage`) *
- **Nome do Cliente** (input text) *
- **CPF** (input text, formato: 000.000.000-00) *
- **Assento** (input text, ex: A10) *
- **Tipo de Pagamento** (select: Cartão, Pix, Dinheiro) *
- **Botão:** Confirmar Venda

#### Armazenamento
- Salvar em `localStorage` com chave `ingressos`
- Formato: Array de objetos com id, sessaoId, cliente, cpf, assento, pagamento

#### Listagem
- Tabela com: Cliente, CPF, Assento, Sessão, Pagamento, Valor (preço da sessão)

---

### 6. **Listagem de Sessões Disponíveis** (`sessoes.html`)

#### Exibição
- Listar sessões com dados combinados:
  - **Filme** (título)
  - **Sala** (nome)
  - **Data e Hora**
  - **Preço**
  - **Idioma**
  - **Formato**
  - **Duração** (do filme)
  - **Classificação** (do filme)

#### Interatividade
- **Botão:** "Comprar Ingresso" → Redireciona para `venda-ingressos.html`
  - A sessão selecionada pode ser armazenada em `localStorage` para pré-seleção

#### Layout
- Cards em grid responsivo
- Design atrativo com informações bem organizadas

---

## 🔗 Navegabilidade entre Páginas

- A navegação é feita via `<a href="...">` com um menu fixo em todas as páginas
- Todas as páginas contêm um menu de navegação com links para as demais
- A página ativa é destacada com classe `.active`

---

## 💾 Armazenamento de Dados

- Todos os dados são salvos em `localStorage` com as chaves:
  - `filmes` → Array de objetos (filme)
  - `salas` → Array de objetos (sala)
  - `sessoes` → Array de objetos (sessão)
  - `ingressos` → Array de objetos (ingresso)

- Os dados persistem entre aberturas da página
- Conversão entre JSON e objetos JavaScript usando `JSON.stringify()` e `JSON.parse()`

---

## 🎨 Estilos

- **CSS** responsivo em `style.css`
- Layout com **Flexbox e Grid**
- Cores: Tema escuro com destaque em **#ff6b6b** (vermelho)
- **Hover effects** em botões e cards
- Responsivo para **desktop, tablet e mobile**

---

## 🚀 Como Começar

### 1. Abrir o Projeto
```bash
# Navegue até a pasta do projeto
cd c:\Users\lucas\Downloads\TCS\projeto_cinema

# Abra o arquivo index.html em um navegador
# Pode usar:
# - Duplo clique em index.html
# - Arrastar para o navegador
# - Usar Live Server (extensão VS Code)
```

### 2. Funcionalidades

**Cadastrar um Filme:**
1. Clique em "Cadastro de Filmes"
2. Preencha os campos obrigatórios (Título, Gênero, Classificação, Duração, Data de Estreia)
3. Clique em "Salvar Filme"
4. O filme aparecerá na tabela abaixo

**Cadastrar uma Sala:**
1. Clique em "Cadastro de Salas"
2. Preencha Nome, Capacidade e Tipo
3. Clique em "Salvar Sala"

**Agendar uma Sessão:**
1. Clique em "Cadastro de Sessões"
2. Selecione um filme e uma sala
3. Preencha Data/Hora, Preço, Idioma e Formato
4. Clique em "Salvar Sessão"

**Vender um Ingresso:**
1. Opção A: Clique em "Venda de Ingressos" e selecione uma sessão
2. Opção B: Clique em "Sessões Disponíveis" e clique "Comprar Ingresso"
3. Preencha Nome, CPF, Assento e Tipo de Pagamento
4. Clique em "Confirmar Venda"

**Ver Sessões Disponíveis:**
1. Clique em "Sessões Disponíveis"
2. Veja todos as sessões em cards informativos
3. Clique "Comprar Ingresso" em qualquer sessão

---

## ✨ Recursos Especiais

- ✅ **Dashboard** mostrando total de cada entidade
- ✅ **Seleção Dinâmica**: Selects de Filme e Sala são preenchidos com dados do localStorage
- ✅ **Validação**: Campos obrigatórios marcados com *
- ✅ **Confirmação**: Dialogs de confirmação ao deletar
- ✅ **Responsivo**: Layout adapta para mobile, tablet e desktop
- ✅ **Persistência**: Dados salvos mesmo após fechar o navegador
- ✅ **Design Moderno**: Tema escuro com UI/UX intuitiva

---

## 📱 Compatibilidade

- ✅ Google Chrome
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari
- ✅ Navegadores móveis (iOS Safari, Chrome Mobile)

---

## 🎓 Conceitos Aprendidos

1. **DOM Manipulation**: Criar, modificar e deletar elementos
2. **Event Listeners**: Submissão de forms, clicks em botões
3. **Local Storage**: Persistência de dados
4. **JSON**: Conversão entre objetos e strings
5. **Array Methods**: forEach, find, map, splice
6. **Seletores CSS**: Classes, IDs, atributos
7. **Grid e Flexbox**: Layouts responsivos
8. **Encadeamento de Dados**: Relacionamento entre Filmes, Salas, Sessões e Ingressos

---

## 📞 Suporte

Para dúvidas ou problemas:
1. Verifique se `localStorage` está habilitado no navegador
2. Limpe o cache do navegador (Ctrl+Shift+Del)
3. Abra o DevTools (F12) para ver mensagens de erro no console

---

**Desenvolvido com ❤️ usando HTML, CSS e JavaScript Puro**
