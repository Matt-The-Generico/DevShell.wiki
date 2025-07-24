<!DOCTYPE html>

<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
<body>
  <h1>📚 DevShell - Wiki de Comandos PARTE 2</h1>
  <p>Esta wiki documenta todos os comandos disponíveis no DevShell, um shell interativo com ferramentas úteis para desenvolvedores, sysadmins e usuários avançados.</p>

  <section>
    <h2>📁 Comandos de Arquivos e Sistema</h2>
    <h3><code>ls</code></h3>
    <p>Lista todos os arquivos e pastas no diretório atual.</p>
    <pre><code>devshell&gt; ls</code></pre>

<h3><code>cd &lt;diretório&gt;</code></h3>
<p>Navega para outro diretório.</p>
<pre><code>devshell&gt; cd projeto</code></pre>

<h3><code>mkdir &lt;nome&gt;</code></h3>
<p>Cria um novo diretório.</p>
<pre><code>devshell&gt; mkdir scripts</code></pre>

<h3><code>open &lt;arquivo&gt;</code></h3>
<p>Abre um arquivo ou programa associado.</p>
<pre><code>devshell&gt; open README.md</code></pre>

<h3><code>search &lt;termo&gt;</code></h3>
<p>Procura por arquivos que contenham o termo.</p>
<pre><code>devshell&gt; search config</code></pre>

<h3><code>read &lt;arquivo&gt;</code></h3>
<p>Exibe o conteúdo de um arquivo.</p>
<pre><code>devshell&gt; read exemplo.txt</code></pre>

<h3><code>touch &lt;arquivo&gt;</code></h3>
<p>Cria um novo arquivo vazio.</p>
<pre><code>devshell&gt; touch novo.md</code></pre>

  </section>

  <section>
    <h2>🧪 Comandos Git</h2>
    <h3><code>gitstatus</code></h3>
    <p>Mostra o status atual do repositório Git.</p>
    <pre><code>devshell&gt; gitstatus</code></pre>

<h3><code>gitbranch</code></h3>
<p>Exibe os branches locais.</p>
<pre><code>devshell&gt; gitbranch</code></pre>

<h3><code>gitlog</code></h3>
<p>Exibe os últimos 5 commits.</p>
<pre><code>devshell&gt; gitlog</code></pre>

<h3><code>gitreset</code></h3>
<p>Restaura o repositório ao último commit (hard reset). <strong>Requer confirmação.</strong></p>
<pre><code>devshell&gt; gitreset

Tem certeza? (s/n): s</code></pre>

<h3><code>gpush</code></h3>
<p>Adiciona arquivos, comita e envia. Solicita mensagem:</p>
<pre><code>devshell&gt; gpush

Mensagem do commit: ajuste de layout no login</code></pre>

  </section>

  <section>
    <h2>🌐 Rede e API</h2>
    <h3><code>ip</code></h3>
    <p>Exibe o IP local e público da máquina.</p>
    <pre><code>devshell&gt; ip</code></pre>

<h3><code>ping &lt;site&gt;</code></h3>
<p>Executa ping para um domínio/IP.</p>
<pre><code>devshell&gt; ping google.com</code></pre>

<h3><code>httpget &lt;url&gt;</code></h3>
<p>Requisição GET e impressão JSON.</p>
<pre><code>devshell&gt; httpget https://api.github.com</code></pre>

<h3><code>headers &lt;url&gt;</code></h3>
<p>Exibe os headers da URL.</p>
<pre><code>devshell&gt; headers https://openai.com</code></pre>

  </section>

  <section>
    <h2>🧬 Codificação, JSON e Regex</h2>
    <h3><code>jsonfmt &lt;arquivo&gt;</code></h3>
    <p>Reformata conteúdo JSON com indentação.</p>
    <pre><code>devshell&gt; jsonfmt dados.json</code></pre>

<h3><code>jsonval &lt;arquivo&gt;</code></h3>
<p>Valida se o JSON está bem-formado.</p>
<pre><code>devshell&gt; jsonval dados.json</code></pre>

<h3><code>regex &lt;texto&gt; &lt;expressão&gt;</code></h3>
<p>Executa <code>re.findall</code> sobre o texto.</p>
<pre><code>devshell&gt; regex "meuemail@exemplo.com" "[\w.-]+@[\w.-]+"</code></pre>

<h3><code>minify &lt;arquivo&gt;</code></h3>
<p>Remove espaços e quebras de linha.</p>
<pre><code>devshell&gt; minify estilo.css</code></pre>

<h3><code>diff &lt;arquivo1&gt; &lt;arquivo2&gt;</code></h3>
<p>Mostra diferenças com <code>unified_diff</code>.</p>
<pre><code>devshell&gt; diff versao1.py versao2.py</code></pre>

  </section>

  <section>
    <h2>🔐 Segurança</h2>
    <h3><code>hash &lt;texto&gt;</code></h3>
    <p>Gera hash SHA-256 do texto.</p>
    <pre><code>devshell&gt; hash minh@senh@123</code></pre>

<h3><code>comparehash &lt;hash1&gt; &lt;hash2&gt;</code></h3>
<p>Compara dois hashes.</p>
<pre><code>devshell&gt; comparehash abcd1234 efgh5678</code></pre>

<h3><code>securedel &lt;arquivo&gt;</code></h3>
<p>Remove arquivo de forma segura.</p>
<pre><code>devshell&gt; securedel senha.txt</code></pre>

  </section>

  <section>
    <h2>⚙️ DevOps e Servidores</h2>
    <h3><code>serve</code></h3>
    <p>Inicia servidor local na porta 8000.</p>
    <pre><code>devshell&gt; serve</code></pre>

<h3><code>portscan &lt;ip&gt;</code></h3>
<p>Scan de portas 1–1024.</p>
<pre><code>devshell&gt; portscan 192.168.0.1</code></pre>

<h3><code>dockerps</code></h3>
<p>Lista containers ativos.</p>
<pre><code>devshell&gt; dockerps</code></pre>

<h3><code>dockerstart &lt;id&gt;</code></h3>
<p>Inicia container Docker por ID.</p>
<pre><code>devshell&gt; dockerstart 01a3e29c1b6f</code></pre>

<h3><code>ssh &lt;host&gt;</code></h3>
<p>Conecta a um host por SSH.</p>
<pre><code>devshell&gt; ssh user@meuservidor.com</code></pre>

  </section>

  <section>
    <h2>✅ Organização e Tarefas</h2>
    <h3><code>todo</code></h3>
    <p>Lista tarefas salvas no <code>todo.md</code>.</p>
    <pre><code>devshell&gt; todo</code></pre>

<h3><code>addtodo &lt;tarefa&gt;</code></h3>
<p>Adiciona nova tarefa.</p>
<pre><code>devshell&gt; addtodo Corrigir bug de login</code></pre>

<h3><code>deltodo &lt;índice&gt;</code></h3>
<p>Remove tarefa pelo índice.</p>
<pre><code>devshell&gt; deltodo 0</code></pre>

  </section>

  <section>
    <h2>📌 Observação</h2>
    <p>Para sair do DevShell, digite <code>exit</code>.</p>
  </section>
</body>
</html>
