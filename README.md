# UNINGÁ ARTES: atualizações oficiais

Endereço de distribuição do programa **UNINGÁ ARTES**, da Chronus Labs. Aqui ficam apenas os arquivos que os programas
instalados baixam para se atualizar. O código do programa não é publicado.

Quem usa o programa não precisa baixar nada daqui: ele se atualiza sozinho.

## O que há em cada versão
As versões ficam em [Releases](../../releases), numeradas em sequência (`v1`, `v2`, ...). O título diz a versão do programa.

| Arquivo | Para que serve |
|---|---|
| `manifesto.json` | Lista assinada da versão. É a única que o programa aceita |
| `indice.json` | A mesma lista, sem assinatura, para consulta |
| `Instalar_UNINGA_ARTES.exe` | Instalador do programa |
| `<arte>_v<n>.zip` | Pacote de cada arte |

Endereço consultado pelo programa:
`https://github.com/Akalanata/uninga-artes-updates/releases/latest/download/manifesto.json`

## Segurança
O programa confere a assinatura digital (Ed25519) do manifesto e o SHA-256 de cada arquivo antes de instalar. Arquivo
alterado, de outro produto ou mais antigo é recusado.
