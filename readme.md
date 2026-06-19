# 🏆 Desafio Full-Stack Serverless: Sistema de Gestão de Cursos e Certificados (for_code)

## 📌 Sobre o Projeto
Este sistema é uma plataforma completa e responsiva de gestão acadêmica desenvolvida para a **Diretoria de Presidência** da **for_code**. A plataforma foi projetada utilizando uma arquitetura moderna **Serverless (Sem Servidor)**, rodando de forma 100% estática diretamente no navegador do usuário e integrada nativamente ao ecossistema do **Google Drive**, **Google Sheets** e **Google Forms**.

O objetivo deste desafio é consolidar o domínio prático de desenvolvimento Front-end (HTML5, CSS3, JavaScript Vanilla), consumo de APIs via requisições assíncronas (`fetch`), design responsivo móvel e integrações de processos de negócio com ferramentas de automação na nuvem.

---

## 🏗️ Arquitetura do Sistema e Infraestrutura

Para eliminar custos de servidores e burocracias de chaves do Google Cloud Console, o sistema opera sob três pilares:
1. **Hospedagem Estática (GitHub Pages):** Todas as páginas (`.html`) e regras de interface rodam diretamente do repositório no GitHub.
2. **Ponte de Execução (Google Apps Script):** Um único script publicado como *Web App* na conta pessoal do administrador intercepta comandos seguros e manipula de forma nativa a criação de arquivos.
3. **Persistência de Dados e Documentos (Google Drive):** Senhas, cadastros, formulários públicos e arquivos finais de certificados ficam armazenados de forma estruturada no Drive do administrador.

---

## 📁 Estrutura de Arquivos Recomendada
O repositório no GitHub deve ser organizado com a seguinte árvore de diretórios na branch principal (`main`):

```text
site_presidencia/
│
├── index.html            # Tela de Entrada / Controle de Acesso por Senha
├── home.html             # Painel Principal (Diretoria de Presidência)
├── curso.html            # Gestão de Inscrições, Relatórios e Criação de Forms
├── adm.html              # Controle de Usuários e Lançamento de Notas/Frequência
├── certificado.html      # Assinatura Digital (.gov) e Disparo de Certificados
└── readme.md             # Documentação oficial do projeto (Este arquivo)
```

---

## 🛠️ Passo a Passo para Configuração e Testes

### Passo 1: Preparação do Banco de Dados de Segurança (Google Sheets)
1. Acesse o seu [Google Drive](https://google.com).
2. Crie uma nova planilha em branco e dê o nome de `Configuracoes_Sistema`.
3. Altere o nome da primeira aba/página (na parte inferior) de *Página1* para **`Usuarios`**.
4. Na **linha 1**, defina os seguintes cabeçalhos exatos:
   * Coluna A: `Usuario`
   * Coluna B: `Senha`
5. Na **linha 2**, insira um usuário padrão de testes. Exemplo: `admin` na coluna A e `1234` na coluna B.
6. **Copie o ID da Planilha** presente na URL do navegador (o longo código entre `/d/` e `/edit`). Você usará este ID no código do Apps Script.

### Passo 2: Implementação do Google Apps Script
1. Acesse o [Google Apps Script Dash](https://google.com) logado na mesma conta Google.
2. Clique em **Novo Projeto** e limpe todo o código existente na janela.
3. Cole o código fornecido na especificação do projeto (`codigo_apps_script.js`).
4. **Substitua** o texto `"COLOQUE_AQUI_O_ID_DA_SUA_PLANILHA_DE_USUARIOS"` pelo ID real que você copiou no Passo 1 (mantenha as aspas).
5. Clique no ícone de disquete para **Salvar**.
6. Clique em **Implantar > Nova implantação**.
7. No ícone de engrenagem, selecione **App da Web**.
8. Preencha as configurações obrigatoriamente desta forma:
   * *Executar como:* **Sua Conta (suo-email@gmail.com)**
   * *Quem tem acesso:* **Qualquer pessoa** (Isso é vital para o JavaScript do GitHub conseguir se comunicar).
9. Clique em **Implantar**. O Google solicitará uma autorização de segurança da sua conta pessoal (clique em *Avançado* e depois em *Acessar projeto (não seguro)* para liberar).
10. Ao final, **copie a "URL do app da web"** gerada.

### Passo 3: Vinculação do Código Front-end
1. Abra a pasta do seu projeto no **VS Code**.
2. Abra cada um dos arquivos html (`index.html`, `curso.html`, `adm.html`).
3. Localize logo no início da tag `<script>` a constante global:
   ```javascript
   const URL_WEB_APP = "SUA_URL_DO_WEB_APP_DO_GOOGLE_AQUI";
   ```
4. Subsitua o texto pelo link real gerado no encerramento do Passo 2.
5. Salve todas as alterações.

### Passo 4: Publicação no GitHub Pages
1. Crie um repositório público no seu GitHub e suba os 5 arquivos HTML editados.
2. No menu do repositório, acesse **Settings (Configurações) > Pages** (na barra lateral esquerda).
3. Na seção *Build and deployment*, certifique-se de que a opção *Source* está como **Deploy from a branch**.
4. Logo abaixo, selecione a branch `main` e a pasta `/ (root)`. Clique em **Save**.
5. Aguarde cerca de 1 a 2 minutos. O GitHub gerará um link permanente (ex: `https://github.io`).
6. Abra este link em qualquer navegador ou celular para testar.

---

## 📌 Regras de Negócio e Validações Implementadas

* **Controle de Acesso Segregado:** Tentativas de acessar `home.html`, `curso.html`, `adm.html` ou `certificado.html` sem realizar a autenticação prévia em `index.html` resultam em bloqueio automático de tela via validação de sessão em `localStorage`.
* **Novos Campos do Desafio:** Toda planilha de captação de leads de curso gerada possui a nova coluna primária sequencial `id` e a propriedade `carga_horaria` logo após o período de vigência.
* **Formatadores e Máscaras JavaScript:** O preenchimento de campos públicos de formulários barra envios incompletos e força a formatação textual restrita de CPFs (`xxx.xxx.xxx-xx`).
* **Lógica de Avaliação de Desempenho:** Lançamentos administrativos recalculam instantaneamente os pareceres pedagógicos com base nas constantes globais de aproveitamento configuradas no painel administrativo:
  * $\text{Frequência} < \text{Limite Parametrizado} \Rightarrow \text{"Aluno Reprovado por Falta"}$
  * $\text{Nota} < \text{Limite Parametrizado} \Rightarrow \text{"Aluno Reprovado por Nota"}$

---

## 📊 Instruções de Operação para o Usuário Final (Extensão AutoCrat)
Para ativar a esteira de geração automatizada de certificados em PDF descrita no submenu de `curso.html`, siga os critérios:
1. Abra a planilha de respostas do curso criada pelo sistema.
2. Instale o complemento **AutoCrat** via central de extensões.
3. Elabore um documento de design no **Google Slides** contendo marcações de substituição textuais exatas baseadas nas colunas da tabela, tais como: `<<Nome Completo>>`, `<<Curso>>` e `<<Carga Horária>>`.
4. Vincule os campos na parametrização interna do AutoCrat, escolha o formato de saída como **PDF** e determine os disparos baseados em gatilhos de formulário (*Form Trigger*).

---

## ⚖️ Critérios Práticos de Avaliação

O projeto será avaliado pela banca examinadora levando em conta os seguintes pesos e entregas:
1. **Responsividade Mobile Extrema:** O comportamento visual e alinhamento dos botões, menus colapsáveis e tabelas dinâmicas em aparelhos celulares de telas estreitas (Ex: 360px a 480px).
2. **Qualidade de Manipulação do DOM:** Uso correto do JavaScript para desabilitar e habilitar inputs de maneira condicional (como as regras associadas à UFRJ).
3. **Versionamento e Git Flow:** Organização e clareza nas mensagens de históricos de *commits* enviados ao GitHub demonstrando a evolução lógica do desenvolvimento.
