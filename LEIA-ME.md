# TABBOR no GitHub Pages (operação)

## Publicar
1. Em github.com, crie um repositório **Public** (ex.: `tabbor-site`).
2. **Add file → Upload files**: arraste todo o conteúdo desta pasta e clique em **Commit changes**.
3. **Settings → Pages → Source: Deploy from a branch → main → /(root) → Save**.
4. Em 1 a 2 minutos ficam no ar:
   - apresentação e propostas: `https://SEU-USUARIO.github.io/tabbor-site/apresentacao.html`
   - apresentação avulsa: `.../avulsa.html`

Para atualizar depois: **Add file → Upload files** com os arquivos novos, por cima dos antigos.

## Banco de dados no Firebase (recomendado, uma vez)
1. Em **console.firebase.google.com**, logado com a sua conta Google, clique em **Criar projeto** (ex.: `tabbor`). O Google Analytics pode ficar desligado.
2. **Criação → Firestore Database → Criar banco de dados**: modo **produção**, local **southamerica-east1 (São Paulo)**.
3. **Criação → Authentication → Vamos começar → Google → Ativar** e salvar.
4. **Authentication → Configurações → Domínios autorizados → Adicionar domínio**: `SEU-USUARIO.github.io`.
5. **Configurações do projeto (engrenagem) → Seus apps → ícone `</>` (Web)**: registre o app (ex.: `tabbor-web`) e copie o bloco `firebaseConfig`.
6. No sistema, abra **Configurações → Banco de dados · Firebase**, cole o bloco e clique em **Salvar configuração**. Depois clique em **Entrar com Google**.
7. A mesma tela mostra as **regras de segurança** já com o seu e-mail. Copie e cole em **Firestore → Regras → Publicar**. Assim só você lê e grava.

Em cada aparelho (celular, tablet, outro computador): abra o endereço, cole o mesmo bloco em Configurações e entre com Google. Os dados aparecem sozinhos e as mudanças passam de um aparelho para o outro na hora. Sem internet, o sistema continua funcionando e sincroniza depois. O canto inferior esquerdo mostra "Salvo no Firebase".

Com o Firebase ligado, o Google Drive deixa de ser usado para os dados. O script do Google (abaixo) continua servindo para criar os rascunhos no Gmail.

## Ligar ao Gmail (rascunhos) e, se não usar o Firebase, ao Google Drive (uma vez)
1. Em **script.google.com**, logado com a sua conta do Gmail, clique em **Novo projeto**.
2. No sistema, abra **Configurações → Rascunho no Gmail → Copiar código** e cole no projeto.
3. Troque `TROQUE-ESTE-TOKEN` por uma senha sua e salve.
4. **Implantar → Nova implantação → App da Web**, com "Executar como: Eu" e "Quem pode acessar: Qualquer pessoa". Autorize o **Gmail** e o **Google Drive**.
5. Copie a URL que termina em `/exec` e cole em **Configurações**, junto com a mesma senha.

A partir daí:
- **Envio:** o botão de envio cria o **rascunho** no Gmail, com os PDFs anexados. Você confere e envia.
- **Dados:** todos os dados ficam no seu Google Drive, no arquivo `TABBOR_dados.json`, com uma cópia de segurança por dia (guardadas por 60 dias). O canto inferior esquerdo mostra "Salvo no Drive".
- **Outro aparelho** (celular, tablet): abra o endereço, vá em **Configurações** e preencha a URL e a senha uma vez. Os dados aparecem sozinhos.

Se mudar o código do script depois: **Implantar → Gerenciar implantações → editar (lápis) → Versão: Nova versão → Implantar**.

## Antes de começar a usar no dia a dia
No computador onde você usa o sistema hoje, faça **Configurações → Exportar backup** e guarde o arquivo. Depois de ligar o script, os dados desse computador vão para o Drive na primeira vez.

## Atalhos no celular (ícones TABBOR)

- Site institucional (`index.html`): ícone azul-marinho com o símbolo colorido, nome "Tabbor".
- Sistema (`apresentacao.html`): ícone turquesa com o símbolo branco, nome "Tabbor Sistema".
- Para trocar o ícone, apague o atalho antigo da Tela de Início e adicione de novo (o iPhone guarda o ícone antigo).
- iPhone: abra a página → Compartilhar → Adicionar à Tela de Início. Android (Chrome): menu ⋮ → Instalar aplicativo.
- O atalho abre em tela cheia e tem armazenamento próprio: na primeira vez, cole de novo o firebaseConfig em Configurações e toque em "Entrar com Google". Os dados voltam do Firebase.
