<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 DevShell Wiki</h1>
<p><strong>DevShell</strong> é uma ferramenta de terminal multifuncional escrita em Python, projetada para auxiliar desenvolvedores em tarefas do dia a dia com comandos simples e diretos.</p>
<hr>
<h2>Sumário</h2>
<hr>
<ol>
<li>
<p>Clone o repositório e instale dependências:</p>
</li>
</ol>
<pre><code class="language-bash">git clone https://github.com/Matt-The-Generico/DevShell.git
cd C:\caminho\até\pasta-do\DevShell
pip install requests
</code></pre>
<ol start="2">
<li>
<p>Execute:</p>
</li>
</ol>
<pre><code class="language-bash">DevShell.py
</code></pre>
<hr>
<h2>Categorias de Comandos</h2>
<h3>Utilidades Básicas</h3>

Comando | Descrição | Exemplo
-- | -- | --
uuid | Gera um UUID | devshell> uuid
genpass | Gera senha forte | devshell> genpass
timestamp | Timestamp atual | devshell> timestamp
dateconv <ts> | Converte timestamp | devshell> dateconv 1723459200
base64enc <txt> | Codifica em Base64 | devshell> base64enc teste
base64dec <txt> | Decodifica Base64 | devshell> base64dec dGVzdGU=
calc | Calculadora | devshell> calc (digite: 5*9+3)
`color <hex | rgb>` | HEX ↔ RGB
qrgen <txt> | Gera QR code | devshell> qrgen https://meusite.com


<hr>
<h2>Notas Finais</h2>
<ul>
<li>
<p>DevShell é uma ferramenta local e segura, ideal para uso offline.</p>
</li>
<li>
<p>Evite uso de comandos destrutivos sem certeza (<code inline="">securedel</code>, <code inline="">gitreset</code>).</p>
</li>
</ul>
<hr>
<blockquote>
<p>Dúvidas ou sugestões? Abra uma issue no GitHub ou envie um e-mail para o autor!</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>