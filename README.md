# Wiki da organização: guia passo a passo

Os botões do GitHub estão em inglês e aparecem aqui **tal como no ecrã**.

## 1. Preparar os ficheiros
1. Descarrega `wiki-github.zip`.
2. No Windows, clica com o botão direito > **Extrair tudo**. No Mac, faz duplo clique.
3. Deves ter `index.html`, `dados.json` e `README.md`.

Não testes com duplo clique no `index.html`: os dados só carregam com o site online.

## 2. Criar a conta e o repositório
1. Abre github.com e carrega em **Sign up** (ou **Sign in**, se já tiveres conta).
2. No canto superior direito, carrega em **+** > **New repository**.
3. Em **Repository name**, escreve por exemplo `wiki`.
4. Escolhe **Public**.
5. Carrega em **Create repository**.

## 3. Enviar os ficheiros
1. Na página do repositório, carrega no link **uploading an existing file** (ou **Add file** > **Upload files**).
2. Arrasta `index.html`, `dados.json` e `README.md`.
3. Carrega no botão verde **Commit changes**.

## 4. Ligar o site
1. No repositório, carrega em **Settings**.
2. No menu da esquerda, carrega em **Pages**.
3. Em **Source**, escolhe **Deploy from a branch**.
4. Em **Branch**, escolhe **main** e **/ (root)**.
5. Carrega em **Save**.
6. Espera um ou dois minutos, atualiza a página e carrega em **Visit site**.

O endereço costuma ser `https://UTILIZADOR.github.io/wiki/`.

## 5. Criar o token (a "chave" do Admin)
1. Carrega na tua foto, no canto superior direito > **Settings**.
2. No fundo do menu da esquerda, carrega em **Developer settings**.
3. **Personal access tokens** > **Fine-grained tokens** > **Generate new token**.
4. Em **Token name**, escreve `wiki-admin`.
5. Em **Expiration**, escolhe a validade.
6. Em **Repository access**, escolhe **Only select repositories** e seleciona o teu.
7. Em **Permissions**, procura **Contents** (se preciso, **Add permissions**) e escolhe **Read and write**.
8. Carrega em **Generate token** e copia-o logo, porque só aparece uma vez.

Guarda o token como uma palavra-passe. Nunca o metas num ficheiro do repositório.

## 6. Entrar no Admin
1. Abre o teu site e carrega em **Admin** no menu.
2. Preenche **Utilizador do GitHub**, **Nome do repositório** e **Token de acesso**.
3. Carrega em **Entrar**.

O botão **Sair** termina a sessão. Ao fechar o separador também sais.

## 7. Preencher a wiki (por esta ordem)
Em cada secção: carrega no nome para a abrir, depois em **Adicionar**, e preenche os campos.

1. **Topo da página:** Nome da organização, **Logótipo** (substitui o texto no menu) e **Capa da página inicial**.
2. **Equipas:** Nome, Jogo e Logótipo.
3. **Jogadores:** Nick, Nome, Função, Equipa, Foto, Nacionalidade, Data de nascimento, Estado, Biografia e ligações (começam por `https://`).
4. **Torneios e porta-chaves:** Nome, Jogo, Começa, Termina, Prémio, Imagem do torneio, Sigla, Forma, Cores e Logótipo do porta-chaves.
   - Para o porta-chaves usa de preferência um PNG sem fundo. A opção **Remover fundo liso dos porta-chaves** (no topo) deve ser marcada ou desmarcada **antes** de escolheres a imagem.
5. **Pódios:** escolhe Jogador, Torneio e Lugar. É isto que dá o porta-chaves ao jogador.
6. **Campeões importantes:** Nome, Título, Ano e Imagem.
7. **Transferências:** Data, Jogador, De e Para. Muda também a Equipa na secção Jogadores.
8. **Destaques da página inicial:** Título, Texto e Imagem.

Para escolher uma imagem, carrega no botão de ficheiro do campo e espera até aparecer a miniatura.

## 8. Guardar
- **Guardar alterações:** publica tudo. O site atualiza em um ou dois minutos.
- **Descartar alterações:** volta ao último estado guardado.
- **Tirar imagem:** retira a imagem desse campo.
- **Apagar** e depois **Confirmar apagar:** remove a entrada.

Guarda sempre antes de sair ou de recarregar a página.

## 9. Atualizar o desenho do site mais tarde
Envia **apenas** o novo `index.html` (**Add file** > **Upload files** > **Commit changes**).
Não voltes a enviar o `dados.json`: o antigo substituiria o que já guardaste.

## Problemas comuns
| Problema | O que fazer |
|---|---|
| Página 404 | Espera uns minutos e confirma o passo 4. O ficheiro tem de se chamar `index.html`. |
| "Não consegui entrar" | Confirma o utilizador, o nome do repositório e o token (pode ter expirado). |
| "Não foi possível guardar" | O token precisa de **Contents: Read and write**. |
| "Alguém guardou entretanto" | Recarrega a página e repete a alteração. |
| Não vejo as alterações | Espera dois minutos e carrega em Ctrl+F5 (Mac: Cmd+Shift+R). |

Tudo o que guardas fica **público**, incluindo nomes, fotos e datas de nascimento. Pede autorização aos jogadores.
