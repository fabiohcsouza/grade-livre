# Grade Livre

[English](README.md) · Português

[![lint](https://github.com/fabiohcsouza/grade-livre/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/fabiohcsouza/grade-livre/actions/workflows/lint.yml)
[![test](https://github.com/fabiohcsouza/grade-livre/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/fabiohcsouza/grade-livre/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/fabiohcsouza/grade-livre)](https://github.com/fabiohcsouza/grade-livre/releases)
[![image](https://img.shields.io/badge/image-ghcr.io-2496ed)](https://github.com/fabiohcsouza/grade-livre/pkgs/container/grade-livre)
[![license](https://img.shields.io/github/license/fabiohcsouza/grade-livre)](LICENSE)

Site: <https://gradelivre.dev/>

Curadoria de cursos livres do YouTube, de universidades e professores, em trilhas de estudo.

Cursos completos que USP, Unicamp, Univesp, UFMG, MIT, Stanford e outras publicaram no YouTube, separados por disciplina
e em trilhas, com cards de repetição espaçada. Livros abertos, repositórios e plataformas entram como complemento. O
site só indexa: cada item leva à página original e nada é baixado. O catálogo inteiro é texto neste repositório, e
qualquer pessoa pode sugerir um material ou uma mudança por uma issue.

|                  |                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Materiais        | 2.828: disciplinas, cursos, repositórios, plataformas de prática, livros e perfis que dão dicas    |
| Disciplinas      | 137                                                                                                |
| Trilhas          | 46, como [Programação do zero](https://gradelivre.dev/trails/programming-from-scratch/)            |
| Cards de revisão | 442, em 17 baralhos, exportáveis para o Anki                                                       |

`uv run task validate` mostra os números atuais.

![A página inicial](web/public/link-preview.png)

<p>
  <img src="docs/screenshots/trail-dark.png" alt="Uma trilha, com a grade de módulos" width="49%">
  <img src="docs/screenshots/resource-light.png" alt="A página de um material" width="49%">
</p>
<p>
  <img src="docs/screenshots/map-dark.png" alt="O mapa de disciplinas" width="49%">
  <img src="docs/screenshots/phone-home.png" alt="A página inicial no celular" width="24%">
  <img src="docs/screenshots/phone-review.png" alt="Revisão de cards no celular" width="24%">
</p>

## Rodar

Precisa do [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run task dev        # http://127.0.0.1:8000
uv run task check      # o que a CI roda
```

Ou só com Docker: `docker compose -f docker/compose.dev.yml up --build`.

## Como é feito

O catálogo é YAML validado por JSON Schema. Um script gera os dados do site, e um app FastAPI mínimo serve a página
com uma CSP estrita. O progresso fica no navegador, ou numa conta quando o login está ligado (Google ou GitHub,
SQLite). O Astro gera uma página estática e indexável por disciplina, trilha e material, ao lado da página única
(`uv run task web`); a próxima versão leva o resto da interface para ele. A tag de uma release publica a imagem de
produção no GHCR.

```text
YAML (catalog/, trails/, decks/) ──► validação ──► data.json ─┬─► página única (busca, mapa, trilhas, revisão)
                                                              └─► Astro: uma página por trilha, disciplina e material
                                                                       │
                                              visitante ──► FastAPI ◄──┘
```

## Documentação

| Documento                                    | O que tem                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| [Arquitetura](docs/pt-BR/architecture.md)    | o caminho dos dados e de uma requisição, o código, a próxima versão       |
| [Catálogo](docs/pt-BR/catalog.md)            | o que entra, os campos, duplicatas, a fila do YouTube                     |
| [Desenvolvimento](docs/pt-BR/development.md) | tarefas, scripts do YouTube, como mudar a interface                       |
| [Design](docs/pt-BR/design.md)               | cores, tipografia, a grade, regras de texto                               |
| [Segurança](docs/pt-BR/security.md)          | o que está implementado; regras em [SECURITY.pt-BR.md](SECURITY.pt-BR.md) |
| [Decisões](docs/pt-BR/decisions.md)          | stack, nomes, fontes, regras                                              |
| [TODO](TODO.md)                              | o que ficou para depois                                                   |

## Contribuir

Sugira um material, ajuste uma trilha ou proponha cards pelos [formulários de issue](https://github.com/fabiohcsouza/grade-livre/issues/new/choose). Para mudar o catálogo
diretamente, veja [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md).

## Licença

O código está sob a [licença MIT](LICENSE). Os dados do catálogo (`catalog/`, `trails/`, `decks/`) estão sob a
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br): credite o Grade Livre com um link para este repositório. Os
materiais indexados pertencem aos seus autores e instituições; as listas abertas que as sequências das trilhas seguem
estão creditadas no campo `sources` de cada trilha e na página "Fontes" do site.
