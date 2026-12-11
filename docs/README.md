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

Digite um domínio (`registro.br`) ou cole um link (`https://example.org/pagina`). O DNScope usa só o nome do site para consultar o DNS. Escolha o tipo de registro e digite `s` para fazer outra consulta na mesma sessão ou `n` para sair.

Na aba, os registros DNS aparecem em azul e a explicação do Gemini em roxo, com formatação para listas e destaques.

Ao sair, responda `s` para salvar os resultados e as explicações da sessão em `dnscope-relatorio-1.txt` na pasta do projeto. O número muda se o arquivo já existir. Responda `n` para sair sem salvar.

## Tipos de consulta

| Tipo | O que significa | Exemplo de valor | Domínio para testar |
| --- | --- | --- | --- |
| `A` | Endereço IPv4. | `192.0.2.10` | `example.org` |
| `AAAA` | Endereço IPv6. | `2001:db8::10` | `example.net` |
| `MX` | Servidor que recebe e-mails do domínio. Um número menor indica maior prioridade. | `1 clone.registro.br` | `registro.br` |
| `TXT` | Texto publicado no DNS, usado para verificar domínios ou definir políticas de e-mail, como SPF. | `"v=spf1 -all"` | `example.com` |
| `CNAME` | Nome de destino de um alias, como um subdomínio que aponta para outro nome. | `ipv6.l.google.com` | `ipv6.google.com` |
