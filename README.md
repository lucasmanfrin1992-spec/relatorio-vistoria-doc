# Gerador de Relatório de Vistoria – DOC/TJPR

Ferramenta web para gerar o **Relatório de Vistoria (.docx ou PDF)** no modelo da Divisão de Obras de Construção - DOC (SG-SI-CED-DOC) do TJPR. É a mesma ferramenta usada pela DOR, com a lista de obras do **Controle de Obras em Andamento da DOC** no lugar da base de imóveis.

**Acesse:** https://lucasmanfrin1992-spec.github.io/relatorio-vistoria-doc/

## Instalar como aplicativo
O gerador é um PWA: pode ser instalado e funciona sem internet depois da primeira abertura. O ícone traz o selo **DOC**, para não confundir com o app da DOR no mesmo aparelho.
- **Computador (Chrome ou Edge):** clique em **Instalar app** no topo da página ou no ícone de instalar da barra de endereço.
- **Android (Chrome):** toque em **Instalar app** ou no menu **⋮ › Instalar app / Adicionar à tela inicial**.
- **iPhone/iPad (Safari):** **Compartilhar › Adicionar à Tela de Início**.
- **Mac (Safari):** **Arquivo › Adicionar ao Dock**.

## Como usar
1. Escolha o grupo de obras (novos fóruns em andamento, módulos e-Fórum por lote, obras a iniciar ou finalizadas), a comarca/município e a obra. Obra, endereço, protocolo SEI e contratada são preenchidos a partir do controle; ajuste na etapa 2 se precisar. Para uma obra fora da lista, escolha **Outra obra (preencher à mão)**.
2. Escolha a disciplina (Civil, Elétrica, Mecânica ou outra), confira a identificação e informe a data e o fiscal.
3. Escolha o modelo de objetivo e descreva a vistoria.
4. Inclua as fotos com legenda (arraste para reordenar).
5. Informe os assinantes e clique em **Gerar relatório .docx** ou **Gerar PDF**.

Campos obrigatórios vazios saem no documento como **[INDICAR …]** com fundo âmbar.

## Lista de obras
A lista vem da planilha *Controle de Obras em Andamento* da DOC (posição de 25/11/2026). Os nomes dos fiscais e os valores financeiros da planilha não foram incluídos, porque este repositório é público. Para atualizar a lista, substitua a linha `var DB = [...]` (e `var GROUPS`) no `index.html` e mude a versão (ver *Atualização*).

## Privacidade
Tudo roda no navegador. Nenhum dado ou foto é enviado a servidores: os relatórios, o fiscal e os assinantes ficam guardados apenas no navegador de quem usa, separados dos relatórios do app da DOR.

## Atualização
O app é o arquivo `index.html`, com `manifest.webmanifest`, `sw.js` e a pasta `icons/`. Ao publicar uma versão nova, altere `VERSION` em `sw.js` (mantendo o prefixo `rvdoc-`) e `APP_VERSION` no `index.html`. Faça commit na branch `main`; o GitHub Pages publica em cerca de 1 minuto.
