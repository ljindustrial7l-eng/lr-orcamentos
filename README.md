# LR Projetos — Orçamentos

App de orçamentos da **LR Projetos – Serralheria Industrial**: orçamento por medida, pelo aço ou valor fechado, porta de enrolar automática calculada pelo custo do fornecedor, fotos por item, PDF formal, recibo, WhatsApp e ditado por voz.

## 1. Colocar o app no ar (uma vez só)

1. Neste repositório, abra **Settings → Pages**.
2. Em **Branch**, escolha `main` e a pasta `/ (root)`. Toque em **Save**.
3. Em 1 ou 2 minutos o app fica disponível em:
   **https://ljindustrial7l-eng.github.io/lr-orcamentos/**

## 2. Instalar no celular

- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** abra o link → botão Compartilhar → **Adicionar à Tela de Início**.

O app abre com o ícone da LR, em tela cheia, e funciona sem internet depois da primeira abertura.

## 3. Onde ficam os dados

Os orçamentos, clientes e fotos ficam salvos **no aparelho**. Em **Ajustes → Empresa → Backup dos dados**:
- **Exportar backup** baixa um arquivo `.json` com tudo.
- **Importar backup** coloca esse arquivo em outro aparelho.

## 4. Sincronizar celular e computador (opcional, gratuito)

Usa o Firebase, do Google. Leva uns 10 minutos, uma vez só.

1. Entre em https://console.firebase.google.com e clique em **Adicionar projeto** (pode desativar o Google Analytics).
2. No projeto, abra **Authentication → Começar → Google → Ativar** e salve.
3. Ainda em Authentication, aba **Configurações → Domínios autorizados → Adicionar domínio**: `ljindustrial7l-eng.github.io`
4. Abra **Firestore Database → Criar banco de dados** (modo de produção, região `southamerica-east1`).
5. Na aba **Regras** do Firestore, troque tudo por isto e publique:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

6. Em **Configurações do projeto (⚙) → Seus apps → Web (</>)**, registre um app e copie o bloco `firebaseConfig`.
7. No app: **Ajustes → Empresa → Sincronizar entre aparelhos** → cole o bloco → **Salvar configuração** → **Entrar com Google**.
8. Repita o passo 7 nos outros aparelhos, com a mesma conta Google.

Na primeira conexão, se a conta estiver vazia, os dados do aparelho são enviados para ela. Se já tiver dados, o aparelho passa a usar os da conta.

## Arquivos

- `index.html` — o app inteiro
- `manifest.json` e os arquivos `.png` — ícone e instalação no celular
- `sw.js` — funcionamento sem internet
