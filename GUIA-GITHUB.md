# 🚀 GUIA: Como Subir o Projeto no GitHub

## 📦 Arquivos Incluídos

Você recebeu uma pasta completa com:
- ✅ `index.html` - Página principal
- ✅ `README.md` - Documentação do projeto
- ✅ `LICENSE` - Licença MIT
- ✅ `.gitignore` - Arquivos a ignorar
- ✅ `assets/css/styles.css` - Estilos
- ✅ `assets/js/script.js` - Scripts
- ✅ `assets/images/` - Pasta para imagens (vazia)

---

## 🌐 OPÇÃO 1: GitHub (Interface Web - Mais Fácil)

### Passo 1: Criar Conta no GitHub
1. Acesse: https://github.com
2. Clique em "Sign up" (Criar conta)
3. Preencha: email, senha e nome de usuário
4. Verifique seu email

### Passo 2: Criar Novo Repositório
1. Clique no **+** no canto superior direito
2. Selecione **"New repository"**
3. Preencha os dados:
   - **Repository name:** `datacenter-pecem` (ou outro nome)
   - **Description:** "Site informativo sobre o Data Center OMNIA no Pecém-CE"
   - **Public** (para usar GitHub Pages grátis)
   - ✅ **NÃO** marque "Add a README" (já temos um)
4. Clique em **"Create repository"**

### Passo 3: Fazer Upload dos Arquivos
1. Na página do repositório, clique em **"uploading an existing file"**
2. **Arraste toda a pasta** `datacenter-pecem-github` para a área de upload
   - OU clique em "choose your files" e selecione todos os arquivos
3. No campo de commit, escreva: "Primeiro commit - Site Data Center OMNIA"
4. Clique em **"Commit changes"**

### Passo 4: Ativar GitHub Pages
1. No repositório, clique em **"Settings"** (Configurações)
2. No menu lateral, clique em **"Pages"**
3. Em **"Source"**, selecione:
   - Branch: **main** (ou master)
   - Folder: **/ (root)**
4. Clique em **"Save"**
5. Aguarde 1-2 minutos
6. Seu site estará em: `https://seu-usuario.github.io/datacenter-pecem`

---

## 💻 OPÇÃO 2: GitHub (Linha de Comando - Avançado)

### Pré-requisitos
- Git instalado no computador
- Conta no GitHub criada

### Comandos

```bash
# 1. Abra o terminal na pasta do projeto
cd datacenter-pecem-github

# 2. Inicialize o repositório Git
git init

# 3. Adicione todos os arquivos
git add .

# 4. Faça o primeiro commit
git commit -m "Primeiro commit - Site Data Center OMNIA"

# 5. Adicione o repositório remoto (substitua SEU-USUARIO)
git remote add origin https://github.com/SEU-USUARIO/datacenter-pecem.git

# 6. Envie para o GitHub
git branch -M main
git push -u origin main
```

### Ativar GitHub Pages (via terminal)
1. Acesse: https://github.com/SEU-USUARIO/datacenter-pecem/settings/pages
2. Configure conforme Opção 1, Passo 4

---

## 🎨 OPÇÃO 3: Netlify (Alternativa - Ainda Mais Fácil!)

Se preferir uma alternativa ao GitHub:

### Passo a Passo Netlify
1. Acesse: https://www.netlify.com
2. Clique em **"Sign up"** (pode usar conta do GitHub)
3. No painel, clique em **"Add new site"** → **"Deploy manually"**
4. **Arraste a pasta** `datacenter-pecem-github` inteira
5. Aguarde 30 segundos
6. Pronto! Você recebe uma URL tipo: `https://nome-aleatorio.netlify.app`

### Personalizar URL no Netlify
1. Clique em **"Site settings"**
2. Clique em **"Change site name"**
3. Escolha um nome: `datacenter-pecem`
4. Sua URL será: `https://datacenter-pecem.netlify.app`

---

## ✅ Checklist Final

Após subir o site, verifique:
- [ ] Todos os arquivos foram enviados
- [ ] O site está acessível pela URL
- [ ] Navegação entre seções funciona
- [ ] Links externos abrem corretamente
- [ ] Site responsivo no celular

---

## 🔧 Solução de Problemas

### Problema: "Página não encontrada" no GitHub Pages
**Solução:** 
- Certifique-se que o arquivo se chama `index.html` (não `Index.html`)
- Aguarde 5 minutos após ativar o GitHub Pages
- Limpe o cache do navegador (Ctrl + Shift + R)

### Problema: CSS/JS não carregam
**Solução:**
- Verifique se a estrutura de pastas está correta:
  ```
  datacenter-pecem/
  ├── index.html
  └── assets/
      ├── css/styles.css
      └── js/script.js
  ```
- Os caminhos nos arquivos devem ser relativos

### Problema: Erro ao fazer upload
**Solução:**
- Tente fazer upload de poucos arquivos por vez
- Use a opção de linha de comando
- Ou use o arquivo ZIP e descompacte no GitHub

---

## 🎯 Próximos Passos

Depois de publicar:

1. **Compartilhe o link** com outras pessoas
2. **Atualize o README.md** com a URL real do site
3. **Adicione imagens** na pasta `assets/images/` se quiser
4. **Personalize** cores e estilos no `styles.css`
5. **Adicione mais informações** conforme surgir notícias

---

## 📞 Precisa de Ajuda?

- **GitHub Docs:** https://docs.github.com/pt/pages
- **Netlify Docs:** https://docs.netlify.com
- **Vídeos:** Busque "como subir site no github pages" no YouTube

---

## 🎉 Parabéns!

Você criou e publicou seu primeiro site sobre o Data Center OMNIA!

Agora outras pessoas podem acessar as informações facilmente. 🚀

---

**Criado em:** Fevereiro 2026  
**Para dúvidas:** Consulte a documentação oficial do GitHub/Netlify