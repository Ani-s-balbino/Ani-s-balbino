# Segurança

Este repositório contém o README do perfil da mantenedora, um banner em SVG (`assets/banner.svg`) e este arquivo. Não tem código executável. Esta revisão foi feita em 19/12/2026, lendo o código do repositório. Não houve auditoria de segurança independente nem teste de intrusão.

## Como o repositório funciona

- O `README.md` usa links `https` para o LinkedIn, o GitHub, a página de certificação do NVDA, um site pessoal e selos do serviço `img.shields.io`. Os selos são imagens carregadas desse serviço de terceiros quando a página do perfil é aberta.
- O `banner.svg` não contém scripts, eventos nem referências a recursos externos.

## Limitações conhecidas

- Os links apontam para sites de terceiros. Se um deles mudar de dono ou de conteúdo, o perfil continuará apontando para lá até a mantenedora revisar.
- O README é público e traz informações profissionais escolhidas pela mantenedora.

## O que reportar

- Link do perfil que passou a apontar para conteúdo malicioso ou enganoso.
- Informação pessoal publicada por engano.
- Credencial ou token publicado por engano.

## Como reportar

1. Use a opção **Security**, depois **Report a vulnerability**, nesta página do repositório. Ela mantém o relato privado entre você e a mantenedora.
2. Descreva o que acontece, como reproduzir, a versão ou o commit afetado e o impacto que você imagina. Não coloque credenciais, tokens nem dados pessoais de terceiros no relato.
3. Não abra uma issue pública com detalhes que permitam explorar o problema.

## O que esperar

Os relatos são analisados pela mantenedora, que mantém este projeto sozinha e sem prazo contratual. Se o relato envolver uma credencial ou token exposto, revogue-o você mesma antes de qualquer outra providência: remover o arquivo do histórico não desfaz a exposição.

## Versões com suporte

Apenas a versão mais recente, no branch principal, recebe correções.
