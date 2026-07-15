# ParaGym
Gestão de treino e saúde para mais produtividade

# ParaGym

App pessoal de treino, dieta e saúde. Roda **inteiro no navegador** (HTML/CSS/JS puro, sem build, sem framework), guarda os dados no **IndexedDB do próprio aparelho** e funciona como **PWA instalável** na tela de início do iPhone.

Não tem backend, não tem servidor de banco de dados: é só abrir o `index.html` (via um servidor local simples) e usar.

## Estrutura

```
paragym/
  index.html            → shell do app
  manifest.webmanifest  → configuração do PWA (ícone, nome, tema)
  sw.js                 → service worker (cache offline)
  css/style.css         → design system
  icons/                → ícones do app (192, 512, apple-touch-icon)
  js/
    db.js               → camada de IndexedDB (banco local)
    exercises-data.js   → banco de ~60 exercícios embutido
    exams-data.js       → checklist padrão de exames de check-up
    plans.js            → gerador de treino e dieta (regras fixas, offline)
    onboarding.js       → questionário inicial completo
    dashboard.js        → tela Início + execução de treino com timer
    diet.js             → tela Dieta (calorias, macros, IMC)
    exams.js            → tela Exames (checklist, foto, OCR opcional)
    notifications.js    → lembretes (água, levantar, treino, exames)
    app.js              → roteador das abas + tela de Configurações
```

## Rodando localmente (para testar/editar no Antigravity)

Não precisa de `npm install` nem build. Qualquer servidor estático funciona,
porque o app usa Service Worker e `fetch`, que exigem `http://` (não abrem
direto com duplo clique em `file://`).

```bash
cd paragym
python3 -m http.server 8080
# abra http://localhost:8080 no navegador
```

ou, se preferir Node:

```bash
npx serve paragym
```

No Antigravity, basta abrir a pasta `paragym/` como projeto e rodar um dos
comandos acima no terminal integrado — não há dependências para instalar.

## Publicando para acessar do iPhone

Para instalar no iPhone via "Adicionar à Tela de Início", o Safari exige
HTTPS (exceto em `localhost` na mesma rede). Formas simples e gratuitas de
publicar:

- **Vercel**: `vercel` na pasta do projeto (é um site estático, nenhuma
  configuração especial é necessária — não tem API routes nem build step).
- **GitHub Pages**: suba a pasta para um repositório e ative Pages.
- **Cloudflare Pages / Netlify**: arraste a pasta no painel deles.

Depois de publicado:
1. Abra a URL no Safari do iPhone.
2. Toque no ícone de Compartilhar (quadrado com seta para cima).
3. Toque em **"Adicionar à Tela de Início"**.
4. O ParaGym passa a abrir como um app normal, em tela cheia, com ícone
   próprio.

## Sobre os dados

Tudo fica salvo local, no IndexedDB do navegador daquele aparelho:
perfil, planos gerados, histórico de treinos, registros de água/peso,
exames e as fotos anexadas (como base64). Nada é enviado para nenhum
servidor — exceto, opcionalmente, a foto de um exame, e só se você
configurar um endpoint de OCR (veja abaixo).

Como os dados moram no navegador, um "Limpar dados do Safari" ou trocar de
navegador apaga tudo. Não há sincronização entre aparelhos nesta versão.

## Notificações (água, levantar, treino, exames)

Funcionam via `Notification API` enquanto o app está aberto. No iOS, isso
exige:
- iOS 16.4 ou mais recente;
- o app **instalado na Tela de Início** (modo standalone);
- ter aberto o app e autorizado a permissão de notificação pelo menos uma vez.

Não existe, hoje, um jeito confiável de disparar notificações com o app
totalmente fechado sem montar um serviço de push com backend próprio — é
uma limitação do iOS/Safari, não do ParaGym.

## Extração automática de dados de exames por foto (OCR) — opcional

O app já vem com a extração **desligada por padrão** e pronta para ligar.
O motivo de não vir "pronta" com uma chave de API embutida é segurança:
este app é um site estático, então **qualquer chave colocada no código
JavaScript fica visível para qualquer pessoa que abrir o app** (basta
inspecionar o código). Por isso o fluxo certo é:

1. Você sobe um pequeno backend/proxy seu (pode ser uma Cloudflare Worker,
   Vercel Function, ou qualquer servidor) que recebe a imagem e chama a API
   de visão (ex: Claude API) usando a chave guardada **no servidor**, não
   no navegador.
2. Em **Config > Extração automática de exames**, você cola a URL desse
   endpoint.
3. Ao anexar uma foto de exame, o ParaGym envia a imagem para essa URL e
   espera de volta `{ "text": "..." }` com o texto extraído.

Exemplo mínimo de proxy (Node/Express) que você pode adaptar e hospedar:

```js
// server.js — roda no SEU servidor, nunca no navegador do usuário
import express from 'express';
const app = express();
app.use(express.json({ limit: '10mb' }));

app.post('/ocr-exame', async (req, res) => {
  const { imageBase64, mimeType } = req.body;
  const r = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'x-api-key': process.env.ANTHROPIC_API_KEY, // chave fica só aqui
      'anthropic-version': '2023-06-01',
      'content-type': 'application/json',
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-6',
      max_tokens: 1000,
      messages: [{
        role: 'user',
        content: [
          { type: 'image', source: { type: 'base64', media_type: mimeType, data: imageBase64 } },
          { type: 'text', text: 'Extraia os principais valores e nomes de exames desta imagem, em texto simples.' },
        ],
      }],
    }),
  });
  const data = await r.json();
  const text = data.content?.map(c => c.text || '').join('\n') || '';
  res.json({ text });
});

app.listen(3000);
```

Sem esse endpoint configurado, o app funciona normalmente: a foto do exame
é só salva localmente, sem extração automática de texto.

## O que este app NÃO faz (e por quê)

- **Não é um diagnóstico médico.** Os cálculos de calorias, macros e IMC
  usam fórmulas padrão (Mifflin-St Jeor) e servem como estimativa geral —
  não substituem acompanhamento de nutricionista, médico ou educador
  físico, especialmente se você tiver alguma condição de saúde.
- **Não sincroniza entre aparelhos** nesta versão (é só local). Se quiser
  isso depois, dá para evoluir para um backend com banco de dados real
  (Postgres/Supabase, por exemplo) mantendo a mesma interface.
