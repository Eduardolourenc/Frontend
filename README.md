# Frontend - Gerenciador de Tarefas

Interface web para gerenciamento de tarefas com design neo brutalista.

## 🎨 Características

- **Design Neo Brutalista**: bordas grossas, cores vibrantes, sombras marcantes
- **CRUD Completo**: Criar, ler, atualizar e deletar tarefas
- **Campos**: título, descrição, prioridade (alta/média/baixa), status (concluída/pendente)
- **Filtros**: por status e prioridade
- **Armazenamento**: localStorage + sincronização com API
- **Responsivo**: funciona em desktop e mobile

## 🚀 Como usar

### Opção 1: Abrir diretamente no navegador
Basta abrir o arquivo `index.html` em qualquer navegador moderno.

### Opção 2: Servidor local (recomendado para testar API)
```bash
# Usando Python 3
python -m http.server 8000

# Usando Node.js (http-server)
npx http-server -p 8000
```

Depois acesse: `http://localhost:8000`

## 🔌 Integração com Backend

O frontend está configurado para se comunicar com a API em `http://localhost:3000/tarefas`

**Importante**: Certifique-se de que o backend está rodando antes de testar a sincronização com a API.

Se o backend não estiver disponível, o app continuará funcionando usando apenas o localStorage.

## 🛠️ Tecnologias

- HTML5
- CSS3 (Neo Brutalist Design)
- JavaScript (Vanilla)
- LocalStorage API
- Fetch API (para comunicação com backend)

## 📱 Funcionalidades

- ✅ Criar novas tarefas
- ✅ Editar tarefas existentes
- ✅ Deletar tarefas
- ✅ Marcar como concluída/pendente
- ✅ Filtrar por status e prioridade
- ✅ Persistência com localStorage
- ✅ Sincronização com API backend
- ✅ Design responsivo
- ✅ Proteção contra XSS
