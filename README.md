# MORPHEUS — Chatbot Matrix

Assistente virtual com interface web inspirada em terminais IRC e no universo Matrix. O MORPHEUS utiliza a API compatível com OpenAI da Pollinations para gerar respostas, mantém memória local das conversas e consulta notícias do Google News RSS.

## Recursos

- Interface web de chat com visual Matrix/terminal.
- Respostas geradas pela API Pollinations (`openai`).
- Personalidade MORPHEUS, com foco em sobrevivencialismo, preparação para emergências, bushcraft, primeiros socorros e vida ao ar livre.
- Memória persistente de conversas, com histórico de até 300 interações.
- Registro de nomes identificados nas mensagens, incluindo pessoas e animais.
- Detecção de assuntos da conversa para manter um tópico ativo.
- Consulta de notícias mundiais e brasileiras pelo Google News RSS.
- Pesquisa de notícias por assunto.
- Pesquisa de notícias por tópicos predefinidos, como crise alimentar, energia, água, guerras, pandemias, desastres naturais, economia, ciberataques e petróleo.

## Requisitos

- Python 3 instalado.
- Acesso à internet.
- Uma chave de API válida da Pollinations.

### Dependências Python

O projeto utiliza estas bibliotecas externas:

- `Flask` — servidor web e rotas HTTP.
- `requests` — comunicação HTTP com a API Pollinations e fontes de notícias.
- `beautifulsoup4` — leitura e extração de títulos dos feeds RSS.
- `lxml` — parser XML utilizado pelo Beautiful Soup para processar RSS.

Instale todas com:

```bash
python -m pip install Flask requests beautifulsoup4 lxml
```

Os demais módulos utilizados (`json`, `re`, `os`, `pickle`, `warnings`, `datetime`, `urllib`) fazem parte da biblioteca padrão do Python.

## Configuração da API

O arquivo utiliza a API de chat completions da Pollinations:

- Endpoint: `https://gen.pollinations.ai/v1/chat/completions`
- Modelo configurado: `openai`
- Autenticação: Bearer Token

Configure sua chave de API na variável `API_KEY` do arquivo `Morpheus_Pollinations.py`:

```python
API_KEY = "SUA_CHAVE_POLLINATIONS"
API_URL = "https://gen.pollinations.ai/v1/chat/completions"
MODEL = "openai"
```

**Segurança:** não publique sua chave real no GitHub. Para um repositório público, prefira carregar a chave por uma variável de ambiente e mantenha-a fora do código versionado. Se uma chave real já foi publicada, revogue-a e gere outra.

## Porta e acesso

O servidor Flask é iniciado com esta configuração:

```python
app.run(debug=True, host="0.0.0.0", port=666)
```

- **Porta TCP:** `666`
- **Host:** `0.0.0.0` — escuta em todas as interfaces de rede disponíveis.
- **Endereço local:** `http://127.0.0.1:666`
- **Acesso pela rede local:** `http://IP_DO_COMPUTADOR:666`

Para descobrir o endereço IP do computador na rede local, utilize `ipconfig` no Windows ou `ip addr` no Linux.

A porta `666` precisa estar liberada no firewall para permitir conexões de outros dispositivos. Não exponha o servidor diretamente à internet sem configurar medidas adicionais de segurança.

> **Atenção:** o código está com `debug=True`. Esse modo é destinado ao desenvolvimento. Antes de colocar o sistema em produção ou disponibilizá-lo em uma rede não confiável, desative o modo debug e utilize um servidor WSGI apropriado.

## Como executar

1. Abra um terminal na pasta do projeto.
2. Instale as dependências.
3. Configure sua chave Pollinations no arquivo.
4. Inicie o programa:

```bash
python Morpheus_Pollinations.py
```

5. Aguarde a inicialização e acesse:

```text
http://127.0.0.1:666
```

Na inicialização, o programa carrega a memória local e consulta notícias nacionais, internacionais e os tópicos configurados. Essa coleta depende de conexão com a internet.

## Comandos do chat

| Comando | Função |
|---|---|
| `/clear` | Limpa a conversa exibida na interface. Não apaga o histórico persistente em disco. |
| `/cls` | Mesmo comportamento de `/clear`. |
| `/mundo` | Exibe notícias mundiais obtidas pelo Google News RSS. |
| `/news assunto` | Pesquisa notícias sobre o assunto informado. |
| `/news crise_alimentar` | Exemplo de consulta usando um tópico predefinido. |

### Tópicos predefinidos

O código inclui pesquisas para:

- `crise_alimentar`
- `crise_energia`
- `crise_agua`
- `guerras`
- `terrorismo`
- `pandemia`
- `desastre_natural`
- `colapso_economico`
- `ciberataque`
- `refugiados`
- `greve`
- `nuclear`
- `climatico`
- `petroleo`
- `greve_caminhoneiros`
- `virus`
- `secas`
- `tempestades`
- `terremotos`

Também é possível pesquisar qualquer outro assunto com `/news`, por exemplo:

```text
/news tecnologia
/news agricultura
/news economia brasileira
```

## Memória e arquivos locais

O MORPHEUS cria e utiliza estes arquivos na pasta de execução:

| Arquivo | Finalidade |
|---|---|
| `chat_memory.brain` | Armazena o histórico de conversas e os nomes identificados. |
| `chat_context.json` | Armazena o tópico ativo da conversa. |

O histórico é limitado a 300 interações. Esses arquivos são necessários para preservar a memória entre execuções. Faça cópias de segurança se quiser manter os dados.

Como `chat_memory.brain` utiliza `pickle`, carregue esse arquivo somente se ele tiver sido criado pelo próprio programa ou vier de uma fonte confiável.

## Rotas HTTP

| Rota | Método | Função |
|---|---|---|
| `/` | `GET` | Exibe a interface web do chat. |
| `/api/chat` | `POST` | Recebe mensagens e comandos em formato JSON e retorna a resposta. |

Exemplo de corpo JSON enviado para `/api/chat`:

```json
{
  "message": "Olá, Morpheus"
}
```

## Observações

- As respostas da inteligência artificial dependem da disponibilidade da API Pollinations e de uma chave válida.
- As notícias dependem do acesso ao Google News RSS.
- Mensagens curtas e saudações podem receber uma resposta local, sem chamada à API.
- A limpeza `/clear` ou `/cls` é apenas visual; ela não remove os arquivos de memória.
- O programa consulta notícias atuais durante a geração de respostas mais longas, o que pode aumentar o tempo de resposta.

## Licença

Defina neste repositório a licença de distribuição desejada antes de publicar o projeto.
