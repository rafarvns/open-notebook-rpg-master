# Open Notebook - RPG Edition

Este repositório é um fork do projeto original [Open Notebook](https://github.com/lfnovo/open-notebook).

## Objetivo do Fork

O objetivo desta versão é focar na criação de ferramentas para **Mestres de RPG** criarem suas aventuras, utilizando toda a infraestrutura de API já pronta do Open Notebook, mas com uma interface (frontend) totalmente nova e dedicada.

## Premissas

1. **Core Intocado**: O núcleo da aplicação (API e lógica de processamento) será mantido sincronizado com o repositório original. Não faremos alterações no backend que impeçam a atualização fácil a partir da branch `main`.
2. **Novo Frontend**: Toda a inovação para RPG será feita na pasta `frontend-rpg`, utilizando Next.js para a interface e Electron para apresentação desktop.

## Estrutura do Projeto

- `main`: Reservada para atualizações do repositório original.
- `main-rpg`: Branch principal deste fork, onde o desenvolvimento do frontend RPG acontece.
- `frontend-rpg/`: Pasta contendo a nova interface Next.js + Electron.

---

Este README serve como guia para as modificações específicas desta edição RPG e não substitui o manual original do Open Notebook.
