# Estrutura da Aplicação

Vamos criar uma aplicação web básica em HTML com JavaScript para chamar a API do ChatGPT. Essa aplicação permitirá que os usuários insiram dados e, por meio de um botão, gerar textos completos.

# 1. HTML Estrutural

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerador de Textos Corporativos</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        input, textarea, button { width: 100%; margin-top: 10px; }
        button { cursor: pointer; }
    </style>
</head>
<body>
    <h1>Gerador de Textos Corporativos</h1>
    <label for="tipoTexto">Tipo de Texto:</label>
    <select id="tipoTexto">
        <option value="E-mail">E-mail</option>
        <option value="Resumo">Resumo</option>
        <option value="Mensagem">Mensagem</option>
        <option value="Aviso">Aviso</option>
    </select>
    
    <label for="topicos">Tópicos:</label>
    <textarea id="topicos" rows="4"></textarea>
    
    <label for="tomVoz">Tom de Voz:</label>
    <select id="tomVoz">
        <option value="Formal">Formal</option>
        <option value="Casual">Casual</option>
    </select>

    <button id="gerarTexto">Gerar Texto</button>
    
    <h2>Texto Gerado:</h2>
    <textarea id="textoGerado" rows="10" readonly></textarea>

    <script src="script.js"></script>
</body>
</html>
```

# 2. JavaScript para Chamar a API

Crie um arquivo chamado `script.js` para lidar com a interação da API:

```javascript
document.getElementById('gerarTexto').onclick = async function() {
    const tipoTexto = document.getElementById('tipoTexto').value;
    const topicos = document.getElementById('topicos').value;
    const tomVoz = document.getElementById('tomVoz').value;

    const prompt = `Escreva um ${tipoTexto} sobre ${topicos} com um tom ${tomVoz}.`;

    const apiKey = 'SUA_API_KEY_AQUI'; // Substitua pela sua chave de API do ChatGPT

    const response = await fetch('https://api.openai.com/v1/chat/completions', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${apiKey}`
        },
        body: JSON.stringify({
            model: "gpt-3.5-turbo",
            messages: [{ role: "user", content: prompt }],
            max_tokens: 200
        })
    });

    const data = await response.json();

    // Assumindo que o texto gerado está na propriedade 'content'
    if (data.choices && data.choices.length > 0) {
        document.getElementById('textoGerado').value = data.choices[0].message.content;
    } else {
        document.getElementById('textoGerado').value = 'Error: Texto não gerado.';
    }
};
```

# 3. Configurações Adicionais

- Chave da API: Substitua `'SUA_API_KEY_AQUI'` pela chave da API que você obteve ao se registrar no OpenAI.
- 
# 4. Executando a Aplicação

1. Salve os arquivos `index.html` e `script.js` na mesma pasta.
2. Abra o arquivo `index.html` em um navegador.
3. Insira as informações solicitadas e clique em "Gerar Texto" para ver o resultado.

# 5. considerações Finais

- Segurança: Certifique-se de não expor sua chave de API em ambientes públicos. Para aplicações em produção, considere opções de backend para manusear as chamadas à API.
- **Estilo e Layout**: O código CSS é simples, mas você pode aprimorá-lo conforme necessário.
- **Validação**: Opcionalmente, adicione validação para entradas do usuário para garantir que os campos não estejam vazios antes de chamar a API.

Seguindo estas etapas, você terá um protótipo funcional que serve como ponto de partida para uma aplicação mais robusta. 
