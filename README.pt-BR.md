# 🧵 ARA 3129 · Guardião dos Processos · Filas

![ARA 3129](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

O trabalho espera sua vez, para nada se perder na pressa.

## O que faz
Uma fila é uma linha de espera para tarefas: quem produz adiciona trabalhos, quem executa retira um por um. Ela suaviza picos, protege sistemas frágeis e deixa claro o que ainda está pendente. Quase toda automação confiável tem uma fila escondida em algum lugar.

Fatos pesquisáveis, quiz com pontos salvos, favoritos, notas e um desafio interativo (Simulador de fila). Interface completa em inglês, português e espanhol, com preferência de idioma salva. Tudo fica só no seu navegador (localStorage).

## Como usar
Abra `index.html` em qualquer navegador. Sem build, sem conta, sem servidor. Repositório: https://github.com/allyxzs/ara3129

## Testes
`node tests/run.mjs`

## Limites honestos
Um conjunto pequeno e curado de fatos para aprender e brincar, não uma referência completa. A ferramenta interativa é uma simulação local no seu navegador: não conecta em serviços, contas ou credenciais reais e não automatiza nada fora desta página. Pontos, favoritos e notas vivem só neste navegador e somem se os dados do site forem apagados. CI e GitHub Pages não são afirmados como ativos. Se `.github/workflows/` estiver presente neste repositório, confira o estado na aba Actions; se estiver ausente, essa rota de publicação foi recusada pela integração do GitHub e segue como pendência. Este README não afirma uma página ao vivo.

MIT · ARA 31xx · Hub da família: https://github.com/allyxzs/ara3199
