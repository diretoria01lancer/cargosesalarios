# Cargos e Salários — Lancer Contadores Associados

Sistema de Cargos, Salários, Avaliação de Desempenho e Progressão da Lancer Contadores Associados, publicado via GitHub Pages e com dados persistidos na nuvem pelo Firebase (Firestore + Authentication).

## O que foi assumido nesta primeira versão

Como não houve resposta sobre qual backend de banco de dados usar, segui com **Firebase (Firestore + Authentication por e-mail/senha)**, por ser gratuito até um volume considerável de uso, não exigir servidor próprio e se integrar bem a uma página estática no GitHub Pages. Se preferir outra solução (Supabase, backend próprio etc.), é só avisar — a lógica de negócio do sistema está isolada da camada de dados e a migração é direta.

## Passo a passo para colocar no ar

### 1. Criar o projeto no Firebase

1. Acesse [console.firebase.google.com](https://console.firebase.google.com) e crie um novo projeto (ex.: `cargosesalarios-lancer`).
2. Não é necessário habilitar o Google Analytics.

### 2. Criar um app Web e pegar o `firebaseConfig`

1. Na página inicial do projeto, clique no ícone **`</>`** ("Adicionar app" → Web).
2. Dê um nome ao app (ex.: `cargosesalarios-web`) e finalize o cadastro.
3. O console mostrará um objeto `firebaseConfig` com `apiKey`, `authDomain`, `projectId` etc.
4. Copie esses valores para dentro de `index.html`, no início do `<script type="module">`, substituindo os campos `"COLOQUE_AQUI"`.

### 3. Habilitar o Firestore

1. No menu lateral, vá em **Build → Firestore Database → Create database**.
2. Escolha a região mais próxima (ex.: `southamerica-east1`, São Paulo).
3. Inicie em modo de produção (as regras de segurança abaixo cuidam do acesso).

### 4. Configurar as regras de segurança do Firestore

Em **Firestore Database → Regras**, cole:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Isso exige login para qualquer leitura ou escrita — essencial, já que os dados são confidenciais e a página fica em uma URL pública.

### 5. Habilitar Authentication por e-mail/senha

1. Vá em **Build → Authentication → Sign-in method**.
2. Habilite o provedor **E-mail/senha**.
3. Em **Users**, clique em **Add user** e crie um login para cada pessoa que deve ter acesso (ex.: o próprio Nícholas e quem mais da diretoria/RH for usar o sistema). Não existe tela de autocadastro no sistema — contas só são criadas aqui, pelo console.

### 6. Publicar no GitHub Pages

Já populado neste repositório. Após o push:

1. No GitHub, vá em **Settings → Pages**.
2. Em "Build and deployment", selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Salve. A URL final deve ficar em: `https://diretoria01lancer.github.io/cargosesalarios/`.

### 7. Primeiro acesso

1. Abra a URL publicada.
2. Entre com um dos e-mails/senhas criados no passo 5.
3. O sistema inicia vazio — pode conferir em **Parâmetros** se os valores padrão (faturamento, pesos de avaliação, encargos etc.) fazem sentido antes de cadastrar os funcionários.

## O que mudou em relação à versão em Claude Artifact

- A camada de dados trocou de `window.claude.use('db')`/`('user')` para Firestore + Firebase Authentication, por trás de uma pequena camada de compatibilidade que mantém toda a lógica de negócio (cálculo de custo mensal, alertas de progressão, avaliação ponderada etc.) sem alterações.
- Foi adicionada uma tela de login: sem autenticação, nenhum dado é lido ou exibido.
- O rodapé e o texto de status foram ajustados para refletir o novo ambiente (não é mais "do artefato").

## Pendência em aberto

- Preencher o `firebaseConfig` com os valores reais do projeto (passo 2 acima) — sem isso a página carrega mas fica presa na tela de login, sem conseguir autenticar.
