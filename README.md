# Esquetes de Palito — versões

Este repositório guarda as versões da plataforma Esquetes de Palito.
A plataforma lê o `versao.json` daqui e, quando há versão nova, mostra **Instalar agora** em
Configurações → Atualizar a plataforma.

- `versao.json`: versão mais nova, caminho do zip e notas.
- `versoes/`: os pacotes .zip de cada versão.

Para publicar uma versão: coloque o zip em `versoes/` e troque `versao` e `zip` no `versao.json`.
