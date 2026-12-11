# DNScope Beta

Consulta registros DNS no Windows e explica o resultado em português com o Gemini.

## Primeira configuração

Use Windows com PowerShell, Python 3.11 ou mais recente e conexão à internet. Na pasta do `main.py`, crie um arquivo `.env` com `GEMINI_API_KEY=sua_chave_aqui`. Substitua o valor de exemplo pela sua chave do [Google AI Studio](https://aistudio.google.com/apikey).

O projeto mantém o `.env`, a `.venv` e os relatórios fora do Git. O Gemini recebe o domínio e o resultado DNS para gerar a explicação.

## Abrir o DNScope

Abra o [main.py](../main.py) com o Python. Se preferir o CMD, entre na pasta do projeto e rode o comando abaixo.

```bat
py main.py
```

Na primeira execução, o programa cria a `.venv` e instala as dependências do [requirements.txt](requirements.txt). Ao executar `py main.py` pelo CMD com o Windows Terminal disponível, o DNScope abre uma nova aba e fecha o CMD de origem quando a nova sessão estiver pronta. Se houver outros processos no mesmo console, o CMD de origem fica aberto.

No início da sessão, escolha o idioma da interface e das explicações do Gemini. Use `1` para português do Brasil (`pt-BR`), `2` para inglês dos EUA (`en-US`) ou `3` para espanhol da Espanha (`es-ES`). Depois, escolha se quer usar o Gemini e digite um domínio (`registro.br`) ou cole um link (`https://example.org/pagina`). Após ver o resultado, escolha `1` para consultar o mesmo domínio, `2` para digitar outro domínio ou `0` para sair.

O menu divide as opções entre **Registros DNS** e **Modos**. Digite o número ou o nome da opção. Use `8` para desligar a IA durante a sessão e `8` novamente para ligar. Com a IA desligada, as consultas mostram só os resultados DNS.

Na aba, os registros DNS aparecem em azul e a explicação do Gemini em roxo, com formatação para listas e destaques.

Escolha `Resumo` para ver `A`, `AAAA`, `MX`, `TXT` e `CNAME` do domínio em uma tabela e receber uma única explicação do Gemini. A tabela também indica quando um tipo não retorna registros.

Escolha `Rápido` (ou `Rapido`) e selecione um tipo ou `Resumo` para ver só os resultados DNS. Esse modo funciona sem chave do Gemini.

## Tipos de consulta

| Tipo | O que significa | Exemplo de valor | Domínio para testar |
| --- | --- | --- | --- |
| `A` | Endereço IPv4. | `192.0.2.10` | `example.org` |
| `AAAA` | Endereço IPv6. | `2001:db8::10` | `example.net` |
| `MX` | Servidor que recebe e-mails do domínio. Um número menor indica maior prioridade. | `1 clone.registro.br` | `registro.br` |
| `TXT` | Texto publicado no DNS, usado para verificar domínios ou definir políticas de e-mail, como SPF. | `"v=spf1 -all"` | `example.com` |
| `CNAME` | Nome de destino de um alias, como um subdomínio que aponta para outro nome. | `ipv6.l.google.com` | `ipv6.google.com` |

## Terminações de domínio

Você pode consultar nomes com terminações como `.com`, `.cn`, `.de`, `.net`, `.org`, `.xyz`, `.uk`, `.co.uk`, `.top`, `.ru`, `.br`, `.com.br`, `.nl`, `.info`, `.fr`, `.shop`, `.online`, `.it`, `.eu`, `.au`, `.com.au`, `.ca`, `.store`, `.app`, `.io`, `.ai`, `.dev`, `.tech`, `.bv`, `.sj`, `.aq`, `.pn`, `.tf`, `.hm`, `.gs`, `.google`, `.apple`, `.netflix`, `.amazon`, `.microsoft`, `.bradesco`, `.itau`, `.vivo`, `.globo`, `.pru`, `.aramco`, `.dnp`, `.mtr` e `.williamhill`. Digite o nome completo, como `registro.br`. Os resultados dependem dos registros DNS desse nome.

A terminação `.arpa` serve à infraestrutura do DNS. `.example`, `.test`, `.invalid`, `.localhost` e `.onion` são de uso especial. A terminação `.onion` é usada por serviços da rede Tor e fica fora do DNS público consultado pelo DNScope. Na verificação, `.blanco`, `.bananarepublic`, `.ceb`, `.spreadbetting` e `.onyourside` estavam fora da raiz pública. [Raiz pública da IANA](https://data.iana.org/TLD/tlds-alpha-by-domain.txt) · [Nomes de uso especial](https://www.iana.org/assignments/special-use-domain-names) · [RFC 7686](https://www.rfc-editor.org/rfc/rfc7686.html)
