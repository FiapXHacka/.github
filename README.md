# .github

Arquivos padrão da organização **FiapXHacka**. Todo repositório da organização que não tiver os próprios usa estes:

| Arquivo | Para quê |
|---|---|
| [`.github/ISSUE_TEMPLATE/tarefa.yml`](.github/ISSUE_TEMPLATE/tarefa.yml) | Formulário de tarefa: contexto, tarefas, critérios de aceite e referências |
| [`.github/ISSUE_TEMPLATE/bug.yml`](.github/ISSUE_TEMPLATE/bug.yml) | Formulário de bug: o que aconteceu, o esperado, como reproduzir e ambiente |
| [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) | Link para a arquitetura e os ADRs na tela de nova issue |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Corpo inicial dos PRs: issue fechada, mudança, testes e checklist |

Para usar outro template em um repositório só, crie os arquivos nele:

- **PR:** um `.github/PULL_REQUEST_TEMPLATE.md` próprio substitui o daqui.
- **Issues:** se a pasta `.github/ISSUE_TEMPLATE` do repositório tiver qualquer arquivo, nenhum formulário daqui aparece nele. Copie também os que quiser manter.

As regras do time (Conventional Commits, branches, revisão) estão no [README do `fiapx`](https://github.com/FiapXHacka/fiapx#como-o-time-trabalha).
