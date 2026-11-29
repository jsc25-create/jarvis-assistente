# JARVIS v1 — exportação do projeto

Cópia fiel do JARVIS v1 publicado como Artifact do Claude em 28/11/2026
(versão publicada `1795903293-ebaf`). Nenhuma linha do app foi alterada,
reescrita, resumida ou reorganizada nesta exportação.

## Estrutura

```
jarvis-v1-export/
├── README.md                      este arquivo
├── MIGRACAO.md                    dependências do Artifact a substituir, modelo de dados e passos
├── CHECKSUMS.sha256               somas SHA-256 de todos os arquivos
├── src/
│   └── jarvis.html                O PROJETO. Arquivo único, exatamente como foi escrito e publicado
├── publicado/
│   └── jarvis-como-servido-pelo-artifact.html
│                                  o mesmo código já envolvido pelo esqueleto HTML que o Artifact
│                                  adiciona (doctype, head, reset de CSS). Abre direto num navegador
└── extras/                        cópias literais usadas apenas nos testes, não fazem parte do app
    ├── core.js                    trecho entre /*CORE-START*/ e /*CORE-END*/ de jarvis.html
    └── test.js                    teste rápido do interpretador (rode com: node test.js)
```

## Por que é um arquivo só

O JARVIS v1 foi construído como uma única página (HTML + CSS + JavaScript sem
frameworks). Não há `package.json`, bundler, build, imagens, nem bibliotecas
npm. O app não usa nenhuma biblioteca de terceiros. Por isso `src/jarvis.html`
é o projeto completo e foi mantido intacto. O próprio arquivo marca a lógica pura
do chat e das datas com `/*CORE-START*/ ... /*CORE-END*/`.

## Mapa interno de `src/jarvis.html` (1.162 linhas)

| Linhas       | Conteúdo |
|--------------|----------|
| 1–3          | `<title>`, meta específica do Artifact, link das fontes do Google |
| 4–232        | CSS em `<style>` (tokens de cor e tipografia, componentes, telas, menu, folhas) |
| 234–250      | Ícones SVG inline (`<symbol>`) |
| 252–289      | Estrutura HTML: topo, `<main id="view">`, composer do chat, menu inferior, toast, scrim, folha |
| 291–1162     | JavaScript, tudo dentro de uma função anônima |
| 295–475      | Núcleo puro: tipos, prioridades, datas, pontuação, interpretador de português |
| 477–575      | Estado, sanitização e **armazenamento** (localStorage + nuvem do Artifact) |
| 576–598      | Dados: adicionar item, desfazer, concluir, aviso (toast) |
| 599–640      | Componentes: linha de item, painel, seção, anel de progresso, sugestão do dia |
| 641–779      | Telas: Início, Tarefas, Agenda, Pendências, Semana |
| 780–947      | Chat: respostas, cartões de proposta, regras de confirmação |
| 948–1046     | Folhas: formulário de item, Configurações, exemplos, apresentação inicial |
| 1047–1154    | Navegação, ações, eventos, teclado virtual |
| 1155–1162    | Inicialização |

Cada bloco começa com um comentário `/* ====== nome ====== */` que serve de âncora de busca.

## Como abrir sem migrar nada

Abra `publicado/jarvis-como-servido-pelo-artifact.html` num navegador. O app
funciona usando só o localStorage. A etiqueta do topo mostrará "Neste navegador"
porque a nuvem do Artifact não existe fora do Claude. O arquivo `src/jarvis.html`
sozinho também abre, mas sem o esqueleto do Artifact (ver `MIGRACAO.md`, item 1)
alguns elementos escondidos podem aparecer.

## Verificação

`CHECKSUMS.sha256` traz as somas de cada arquivo. Conferência feita na exportação:
`src/jarvis.html` é idêntico, byte a byte, ao arquivo que foi enviado ao Artifact,
e o código publicado é esse mesmo arquivo mais o esqueleto e o fechamento
`</body></html>` do Artifact (nenhuma outra diferença).

## O que esta exportação NÃO contém

- **Seus dados** (tarefas, provas, conversa). Eles ficam no armazenamento do Artifact,
  não no código. Veja em `MIGRACAO.md` como levá-los pelo backup de texto das Configurações.
- Metadados de publicação (ícone, descrição, capacidades `db` e `user`), que vivem no
  serviço de Artifacts e não no arquivo. Estão descritos em `MIGRACAO.md`.
