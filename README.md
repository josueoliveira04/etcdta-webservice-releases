# Etcdta WebService: versões publicadas

Este repositório contém apenas as versões publicadas do Etcdta WebService, sem código-fonte.

Cada release tem três ficheiros:

| Ficheiro | Conteúdo |
|---|---|
| `Etcdta.WebService.exe` | Executável para Windows (x64). Com duplo clique abre o assistente de instalação. |
| `manifest.json` | Versão, endereço, SHA-256 e tamanho do executável. |
| `manifest.json.sig` | Assinatura ECDSA P-256 do manifesto. |

O serviço de atualização instalado nos servidores consulta
`releases/latest/download/manifest.json` e só instala versões cuja assinatura corresponda à chave
pública incluída no executável. Um ficheiro alterado ou um manifesto não assinado é recusado.

Para instalar num servidor novo, transfira `Etcdta.WebService.exe` da
[versão mais recente](https://github.com/josueoliveira04/etcdta-webservice-releases/releases/latest).
