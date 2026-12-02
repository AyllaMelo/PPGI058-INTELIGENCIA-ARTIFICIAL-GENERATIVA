# 08 · Output styles and the status line — *Aylla*

> 📓 Page generated from the notebook [`capitulo-08.ipynb`](https://github.com/victorflll/PPGI058-INTELIGENCIA-ARTIFICIAL-GENERATIVA/blob/main/content/agentic-coding/practice/notebooks/capitulo-08.ipynb), with the outputs of its last run. Code, string literals and outputs stay in Portuguese, as in the notebook; prose and comments are translated.

The book presents the output style as the communication protocol between the person and the model: the format, the tone and even workflow steps of every answer. The chapter writes styles in Markdown, explains why YAML changes how a task is organized, embeds a file-saving workflow in an HTML style, runs several instances with different styles, and ends with a status line in Python. **DevGuard**, the class project from chapters 3 and 4 (a discount function), adapts these examples.

**To reproduce:** Python, Matplotlib and PyYAML to run the notebook. The terminal steps need Claude Code installed and signed in. Python writes the styles, the settings and the status line script, and tests the script with sample inputs. The Claude Code steps are proposed exercises; no native results are recorded in this version.

```python
# Files and figures go in this chapter's folder.
from pathlib import Path
import json, sys, subprocess, shutil, platform, html, shlex, re
from IPython.display import display, HTML, Code
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch
import yaml
plt.rcParams.update({'figure.dpi': 125, 'font.size': 11, 'axes.spines.top': False, 'axes.spines.right': False})
BASE = Path.cwd() / 'laboratorio_cap08'
BASE.mkdir(parents=True, exist_ok=True)
FIGURAS = BASE / 'figuras'
FIGURAS.mkdir(exist_ok=True)
# When enabled, this needs an authenticated CLI and may use the account's quota.
EXECUTAR_CLAUDE = False
print(f'Python {platform.python_version()} | Claude CLI: {bool(shutil.which("claude"))}')
print('Laboratório:', BASE.resolve())

# Helper functions display data and write the files used in the demos.
# Builds an HTML table from the given data and shows it in the notebook.
def tabela(colunas, linhas, titulo=''):
    cabecalho = ''.join('<th>' + html.escape(str(c)) + '</th>' for c in colunas)
    corpo = ''.join('<tr>' + ''.join('<td>' + html.escape(str(v)) + '</td>' for v in linha) + '</tr>' for linha in linhas)
    display(HTML('<h4>' + html.escape(titulo) + '</h4><table class="aula"><thead><tr>' + cabecalho + '</tr></thead><tbody>' + corpo + '</tbody></table>'))

# Draws the steps joined by arrows and saves the figure as PNG.
def fluxo(rotulos, titulo, nome):
    fig, ax = plt.subplots(figsize=(max(9, len(rotulos) * 2.7), 2.8))
    ax.set(xlim=(0, len(rotulos) * 3), ylim=(0, 2))
    ax.axis('off')
    for i, rotulo in enumerate(rotulos):
        ax.add_patch(FancyBboxPatch((i * 3 + .1, .6), 2.4, .8, boxstyle='round,pad=.1', facecolor='#163b5c', edgecolor='none'))
        ax.text(i * 3 + 1.3, 1, rotulo, color='white', ha='center', va='center', fontsize=10)
        if i < len(rotulos) - 1:
            ax.annotate('', xy=(i * 3 + 3, 1), xytext=(i * 3 + 2.6, 1), arrowprops={'arrowstyle': '->', 'color': '#a4481b', 'lw': 2})
    ax.set_title(titulo, loc='left', fontweight='bold', pad=12)
    fig.tight_layout()
    fig.savefig(FIGURAS / nome, bbox_inches='tight')
    plt.show()

# Reads the file and shows its content with the chosen language.
def mostrar(arquivo, linguagem='python'):
    print(arquivo.relative_to(BASE))
    display(Code(arquivo.read_text(encoding='utf-8'), language=linguagem))

# Writes the text to a lab file and returns its path.
def gravar(nome, conteudo):
    destino = BASE / nome
    destino.parent.mkdir(parents=True, exist_ok=True)
    destino.write_text(conteudo, encoding='utf-8')
    return destino

# Splits the YAML frontmatter from the Markdown body. Without '---' on the first line, everything is body.
def ler_frontmatter(texto):
    if not texto.startswith('---\n'):
        return {}, texto
    _, cabecalho, corpo = texto.split('---', 2)
    return (yaml.safe_load(cabecalho) or {}), corpo.lstrip('\n')

display(HTML('<style>table.aula{border-collapse:collapse;width:100%;font:15px system-ui} .aula td,.aula th{border:1px solid #cbd5e1;padding:10px;text-align:left;vertical-align:top;white-space:normal}.aula th{background:#163b5c;color:white}.aula tr:nth-child(even){background:#eef4f8;color:#172b3a}</style>'))

# DevGuard returns as the class project: the validated version of the discount function.
codigo_referencia = r'''from math import isfinite

# Valida preço e percentual e retorna o preço após aplicar o desconto.
def calcular_desconto(preco, percentual):
    for nome, valor in [('preco', preco), ('percentual', percentual)]:
        if isinstance(valor, bool) or not isinstance(valor, (int, float)):
            raise TypeError(f'{nome}: use int ou float, sem booleanos')
        if not isfinite(valor):
            raise ValueError(f'{nome}: valor deve ser finito')
    if preco < 0 or not 0 <= percentual <= 100:
        raise ValueError('preco >= 0 e 0 <= percentual <= 100')
    return preco * (1 - percentual / 100)
'''
app = gravar('app.py', codigo_referencia)
gravar('CLAUDE.md', '# DevGuard\n\n- Projeto Python de desconto.\n- Execute: python -m unittest -v test_app\n- Preserve a assinatura calcular_desconto(preco, percentual).\n')
mostrar(app)
```

```text
Python 3.12.3 | Claude CLI: False
Laboratório: laboratorio_cap08
```

`app.py`

```python
from math import isfinite

# Valida preço e percentual e retorna o preço após aplicar o desconto.
def calcular_desconto(preco, percentual):
    for nome, valor in [('preco', preco), ('percentual', percentual)]:
        if isinstance(valor, bool) or not isinstance(valor, (int, float)):
            raise TypeError(f'{nome}: use int ou float, sem booleanos')
        if not isfinite(valor):
            raise ValueError(f'{nome}: valor deve ser finito')
    if preco < 0 or not 0 <= percentual <= 100:
        raise ValueError('preco >= 0 e 0 <= percentual <= 100')
    return preco * (1 - percentual / 100)
```

## 1. Creating and reviewing an output style

The `/output-style` command lists the active style and the built-in ones. The book shows **Default**, **Explanatory** and **Learning** and warns that the list changes between versions. The current documentation also has **Proactive** and **Concise**.

A custom style is a Markdown file with YAML frontmatter, the same format as subagents. In the **user scope** it lives in `~/.claude/output-styles/` and applies to every project. In the **project scope** it lives in `.claude/output-styles/` and applies only there. The book's first example is a style of short bullet points. DevGuard creates **topicos-diretos** ("direct bullets") in the user scope. To avoid touching the home folder of whoever runs the notebook, the lab simulates that scope in `home_simulada/`.

```python
# User scope, simulated inside the lab so ~/.claude is not touched.
estilo_topicos = gravar('home_simulada/.claude/output-styles/topicos-diretos.md', """---
description: Respostas em tópicos curtos, começando pela conclusão
---

# Comunicação
- Responda sempre em tópicos
- Comece pela resposta, sem introdução
- Use subtópicos para hierarquia

# Tom
- Profissional e direto
- Sem rodeios nem ressalvas desnecessárias
""")
mostrar(estilo_topicos, 'markdown')

# Reads the styles in a folder and records the name shown in the picker.
def carregar_estilos(pasta, escopo):
    estilos = {}
    for arquivo in sorted(pasta.glob('*.md')):
        meta, corpo = ler_frontmatter(arquivo.read_text(encoding='utf-8'))
        estilos[meta.get('name', arquivo.stem)] = {'escopo': escopo, 'arquivo': arquivo, 'meta': meta, 'corpo': corpo}
    return estilos

# Refreshes the list of visible styles; the project is read last and wins on repeated names.
def listar_estilos():
    estilos = carregar_estilos(BASE / 'home_simulada/.claude/output-styles', 'usuário')
    estilos.update(carregar_estilos(BASE / '.claude/output-styles', 'projeto'))
    return estilos

EMBUTIDOS = ['Default', 'Explanatory', 'Learning']
estilos = listar_estilos()
tabela(['Estilo', 'Origem', 'Descrição'],
       [(n, 'embutido', '—') for n in EMBUTIDOS] + [(n, e['escopo'], e['meta'].get('description', '—')) for n, e in estilos.items()],
       'O que /output-style mostraria neste laboratório')
```

`home_simulada/.claude/output-styles/topicos-diretos.md`

```markdown
---
description: Respostas em tópicos curtos, começando pela conclusão
---

# Comunicação
- Responda sempre em tópicos
- Comece pela resposta, sem introdução
- Use subtópicos para hierarquia

# Tom
- Profissional e direto
- Sem rodeios nem ressalvas desnecessárias
```

*O que /output-style mostraria neste laboratório*

| Estilo | Origem | Descrição |
| --- | --- | --- |
| Default | embutido | — |
| Explanatory | embutido | — |
| Learning | embutido | — |
| topicos-diretos | usuário | Respostas em tópicos curtos, começando pela conclusão |

**In Claude Code:** create the file at `~/.claude/output-styles/topicos-diretos.md`, open `claude`, run `/output-style` and pick **topicos-diretos**. Ask *"what does calcular_desconto do?"* and compare with the Default answer.

## 2. How a style works, and why YAML

The book describes the mechanism this way: when a style is selected, Claude Code removes its default software engineering instructions from the system prompt and puts the style's instructions in their place. The tools are still available and the model is the same; what changes is the prompt sent on every call. The current documentation adds the `keep-coding-instructions: true` field, which keeps the engineering instructions alongside the style.

The model below draws the prompt as blocks with illustrative sizes. It is **not** Claude Code's real text.

```python
# Illustrative blocks of the system prompt; the sizes are made up for the picture.
BLOCOS_BASE = {'Identidade e ferramentas': 40, 'Engenharia de software': 35, 'Ambiente e projeto': 25}

# Teaching model: a custom style replaces the engineering block, unless keep-coding-instructions is set.
def montar_prompt(meta=None):
    blocos = dict(BLOCOS_BASE)
    if meta is None:
        return blocos
    if not meta.get('keep-coding-instructions', False):
        del blocos['Engenharia de software']
    blocos['Instruções do estilo'] = 15
    return blocos

configs = [('Default', None), ('topicos-diretos', {}), ('topicos-diretos + keep-coding-instructions', {'keep-coding-instructions': True})]
cores = {'Identidade e ferramentas': '#163b5c', 'Engenharia de software': '#3f7cac', 'Ambiente e projeto': '#9db4c0', 'Instruções do estilo': '#a4481b'}
fig, ax = plt.subplots(figsize=(10, 3))
vistos = set()
for i, (nome, meta) in enumerate(configs):
    inicio = 0
    for bloco, tam in montar_prompt(meta).items():
        ax.barh(i, tam, left=inicio, color=cores[bloco], label=None if bloco in vistos else bloco)
        vistos.add(bloco)
        inicio += tam
ax.set_yticks(range(len(configs)), [c[0] for c in configs])
ax.invert_yaxis()
ax.set_xlabel('Tamanho ilustrativo (unidades arbitrárias)')
ax.legend(loc='upper left', bbox_to_anchor=(1.01, 1), fontsize=8)
ax.set_title('MODELO DIDÁTICO: o estilo troca o bloco de engenharia', loc='left', fontweight='bold')
fig.tight_layout(); fig.savefig(FIGURAS / '01_prompt.png', bbox_inches='tight'); plt.show()
```

![Figure 1](figures/08-output-styles-and-status-line-1.png)

In YAML, the format itself carries meaning. The book highlights three readings: nesting shows scope, the parent–child relation shows dependency, and order suggests priority. Instead of a list of steps, the answer becomes a map of the problem.

DevGuard creates the **yaml-conciso** style in the project scope. Below it is a YAML plan for the task *"reject discounts above 100%"*. The plan was **written for the class** in the format the style asks for; it is not a recorded Claude output. The anchor `&regras` and the alias `*regras` make the fix depend explicitly on the investigated rules.

```python
# Project style: applies only inside this repository.
estilo_yaml = gravar('.claude/output-styles/yaml-conciso.md', """---
description: Respostas em YAML válido, com a hierarquia expressando relações
---

# Formato
- Toda resposta deve ser YAML válido
- Use chaves de topo para as seções principais
- Aninhe subconceitos sob o contexto a que pertencem
- Use listas para sequências e pares chave-valor para atributos

# Tom
- Sem prosa e sem frases de transição
- Valores curtos; deixe a estrutura carregar o sentido
""")
mostrar(estilo_yaml, 'markdown')

# Plan written for the class in the format the style asks for.
plano_yaml = """tarefa: "Rejeitar desconto acima de 100%"
prioridade: alta
abordagem:
  investigar:
    regras: &regras
      - preco_nao_negativo
      - percentual_entre_0_e_100
      - tipos_numericos_finitos
    reproduzir: "calcular_desconto(100, 120) devolve -20"
correcao:
  depende_de: *regras
  arquivos:
    app.py: {escopo: "validação antes da fórmula", risco: baixo}
    test_app.py: {escopo: "casos de fronteira", risco: baixo}
verificar:
  testes: [test_limites, test_dominio_invalido]
  manual: "100 com 120% deve gerar ValueError"
"""
plano = yaml.safe_load(plano_yaml)
display(Code(plano_yaml, language='yaml'))
# The YAML is machine-readable: the anchor resolves to the same list as the investigated rules.
print('A correção depende das mesmas regras investigadas:', plano['correcao']['depende_de'] is plano['abordagem']['investigar']['regras'])
tabela(['Seção', 'O que a estrutura informa'], [
    ('abordagem → investigar', 'Escopo: a investigação vem antes e agrupa regras e reprodução'),
    ('correcao → depende_de', 'Dependência: ' + ', '.join(plano['correcao']['depende_de'])),
    ('correcao → arquivos', '; '.join(f'{a}: risco {d["risco"]}' for a, d in plano['correcao']['arquivos'].items())),
    ('verificar', 'Validação: ' + ', '.join(plano['verificar']['testes'])),
], 'Leitura estrutural do plano em YAML')
```

`.claude/output-styles/yaml-conciso.md`

```markdown
---
description: Respostas em YAML válido, com a hierarquia expressando relações
---

# Formato
- Toda resposta deve ser YAML válido
- Use chaves de topo para as seções principais
- Aninhe subconceitos sob o contexto a que pertencem
- Use listas para sequências e pares chave-valor para atributos

# Tom
- Sem prosa e sem frases de transição
- Valores curtos; deixe a estrutura carregar o sentido
```

```yaml
tarefa: "Rejeitar desconto acima de 100%"
prioridade: alta
abordagem:
  investigar:
    regras: &regras
      - preco_nao_negativo
      - percentual_entre_0_e_100
      - tipos_numericos_finitos
    reproduzir: "calcular_desconto(100, 120) devolve -20"
correcao:
  depende_de: *regras
  arquivos:
    app.py: {escopo: "validação antes da fórmula", risco: baixo}
    test_app.py: {escopo: "casos de fronteira", risco: baixo}
verificar:
  testes: [test_limites, test_dominio_invalido]
  manual: "100 com 120% deve gerar ValueError"
```

```text
A correção depende das mesmas regras investigadas: True
```

*Leitura estrutural do plano em YAML*

| Seção | O que a estrutura informa |
| --- | --- |
| abordagem → investigar | Escopo: a investigação vem antes e agrupa regras e reprodução |
| correcao → depende_de | Dependência: preco_nao_negativo, percentual_entre_0_e_100, tipos_numericos_finitos |
| correcao → arquivos | app.py: risco baixo; test_app.py: risco baixo |
| verificar | Validação: test_limites, test_dominio_invalido |

## 3. An HTML style with an embedded workflow

The book creates a project style that answers with complete HTML pages, styled as a retro ASCII blog. In the first version the HTML only shows up in the terminal. The author then adds a workflow section to the style with two instructions: save the HTML to a file with a descriptive name, and open it in the browser. From then on, every answer becomes a file. There is no code and no plugin, only text in the style.

DevGuard does the same with **relatorio-html**: review reports as HTML pages that look like an old terminal. The cell separates what is **format** from what is **workflow**.

```python
# Project style that defines the page format and what to do with it.
estilo_html = gravar('.claude/output-styles/relatorio-html.md', """---
description: Relatórios do DevGuard como páginas HTML com visual de terminal retrô
---

## Estrutura
Responda sempre com um documento HTML5 completo, com head, body e title descritivo.

## Visual
Use fonte monoespaçada, fundo escuro e texto verde ou âmbar.
Separe seções com molduras em caracteres de caixa, como ═, ║, ╔ e ╝.

## Conteúdo
Para cada achado, mostre entrada, resultado observado e resultado esperado.

## Fluxo
Salve o HTML num arquivo com nome descritivo terminado em .html, na pasta relatorios/.
Abra o arquivo gerado no navegador padrão.
""")
mostrar(estilo_html, 'markdown')

# Splits the body into sections and classifies each instruction.
meta, corpo = ler_frontmatter(estilo_html.read_text(encoding='utf-8'))
secoes = re.split(r'(?m)^## ', corpo)[1:]
linhas = []
for secao in secoes:
    titulo, *instrucoes = [l for l in secao.splitlines() if l.strip()]
    papel = 'fluxo: age sobre arquivos' if titulo == 'Fluxo' else 'formato da resposta'
    linhas += [(titulo, papel, i) for i in instrucoes]
tabela(['Seção', 'Papel', 'Instrução'], linhas, 'Duas linhas transformam o estilo em fluxo de trabalho')
```

`.claude/output-styles/relatorio-html.md`

```markdown
---
description: Relatórios do DevGuard como páginas HTML com visual de terminal retrô
---

## Estrutura
Responda sempre com um documento HTML5 completo, com head, body e title descritivo.

## Visual
Use fonte monoespaçada, fundo escuro e texto verde ou âmbar.
Separe seções com molduras em caracteres de caixa, como ═, ║, ╔ e ╝.

## Conteúdo
Para cada achado, mostre entrada, resultado observado e resultado esperado.

## Fluxo
Salve o HTML num arquivo com nome descritivo terminado em .html, na pasta relatorios/.
Abra o arquivo gerado no navegador padrão.
```

*Duas linhas transformam o estilo em fluxo de trabalho*

| Seção | Papel | Instrução |
| --- | --- | --- |
| Estrutura | formato da resposta | Responda sempre com um documento HTML5 completo, com head, body e title descritivo. |
| Visual | formato da resposta | Use fonte monoespaçada, fundo escuro e texto verde ou âmbar. |
| Visual | formato da resposta | Separe seções com molduras em caracteres de caixa, como ═, ║, ╔ e ╝. |
| Conteúdo | formato da resposta | Para cada achado, mostre entrada, resultado observado e resultado esperado. |
| Fluxo | fluxo: age sobre arquivos | Salve o HTML num arquivo com nome descritivo terminado em .html, na pasta relatorios/. |
| Fluxo | fluxo: age sobre arquivos | Abra o arquivo gerado no navegador padrão. |

A style is still an instruction. In the book, Claude Code still asks for confirmation before opening the file. When something must always happen, without depending on the model, the right tool is a hook, as in chapter 3.

**In Claude Code:** select **relatorio-html** and ask *"review calcular_desconto for percentual 120"*. Check that the file appeared in `relatorios/` and that the browser opened after your approval.

## 4. Several instances, a team of agents

The book opens two terminals in the same repository, each with a style, and the answers come out in different formats side by side. That leads to the chapter's closing idea: instead of one general assistant, several specialized instances, like a small team. Each instance has its own style, context and role, and its name tells which kind of task it handles.

In DevGuard, each role gets a settings file with its `outputStyle`. Each terminal opens Claude Code with its role's file.

```python
# Each DevGuard role has a style and a kind of task.
TIME = [
    ('revisor', 'topicos-diretos', 'Revisar código e apontar riscos'),
    ('devops', 'yaml-conciso', 'Planejar tarefas e dependências'),
    ('documentacao', 'relatorio-html', 'Gerar relatórios para a equipe'),
]
estilos = listar_estilos()
linhas = []
for papel, estilo, tarefa in TIME:
    assert estilo in estilos, f'estilo {estilo} não encontrado'
    cfg = gravar(f'instancias/{papel}.json', json.dumps({'outputStyle': estilo}, indent=2))
    linhas.append((papel, estilo, tarefa, f'claude --settings {cfg.relative_to(BASE)}'))
tabela(['Instância', 'Estilo', 'Tarefas', 'Comando no terminal'], linhas, 'Um terminal por papel')

# Compares the same question across the three roles. Runs only with EXECUTAR_CLAUDE = True and uses the account's quota.
pergunta = 'O que acontece em calcular_desconto(100, 120)? Responda sem editar arquivos.'
if EXECUTAR_CLAUDE and shutil.which('claude'):
    respostas = []
    for papel, estilo, _ in TIME:
        r = subprocess.run(['claude', '-p', '--settings', f'instancias/{papel}.json', pergunta], cwd=BASE, capture_output=True, text=True, timeout=300)
        respostas.append((papel, estilo, r.stdout[:600]))
    tabela(['Instância', 'Estilo', 'Início da resposta'], respostas, 'Evidência nativa do Claude Code')
else:
    print('Execução nativa desligada. Pergunta preparada:', pergunta)
```

*Um terminal por papel*

| Instância | Estilo | Tarefas | Comando no terminal |
| --- | --- | --- | --- |
| revisor | topicos-diretos | Revisar código e apontar riscos | claude --settings instancias/revisor.json |
| devops | yaml-conciso | Planejar tarefas e dependências | claude --settings instancias/devops.json |
| documentacao | relatorio-html | Gerar relatórios para a equipe | claude --settings instancias/documentacao.json |

```text
Execução nativa desligada. Pergunta preparada: O que acontece em calcular_desconto(100, 120)? Responda sem editar arquivos.
```

## 5. A status line that shows the active style

With several terminals open, it is not clear which style is active in each one. The book solves this with a **status line**: Claude Code runs a script, sends it the session data as JSON on standard input, and shows in the bottom bar whatever the script prints. The author generates the script with `/statusline` and then extends it to also show the person's last prompt, read from the file in `transcript_path`.

Two details differ between the book's text and the current documentation. The settings key is `statusLine`, with a capital L. And `output_style` arrives as an object, with the name in the `name` field. The script below follows the documentation and also accepts the book's format.

Finding the last prompt follows the steps the book describes: open the JSONL file, walk its lines, read the `message` field, keep only `role = user`, and skip commands that start with a slash. User messages that carry only tool results are skipped too.

```python
# The script reads the session JSON, extracts the style and the last prompt, and prints one line.
codigo_status = r"""import json, sys
from pathlib import Path

# Percorre o transcript de trás para frente e devolve o último texto digitado pela pessoa.
def ultimo_prompt(caminho):
    arquivo = Path(caminho or '')
    if not arquivo.is_file():
        return 'sem transcript'
    for linha in reversed(arquivo.read_text(encoding='utf-8').splitlines()):
        try:
            mensagem = json.loads(linha).get('message', {})
        except json.JSONDecodeError:
            continue
        if mensagem.get('role') != 'user':
            continue
        conteudo = mensagem.get('content', '')
        if isinstance(conteudo, list):
            conteudo = ' '.join(b.get('text', '') for b in conteudo if b.get('type') == 'text')
        conteudo = conteudo.strip()
        if conteudo and not conteudo.startswith('/'):
            return conteudo[:60]
    return 'nenhum prompt'

dados = json.load(sys.stdin)
estilo = dados.get('output_style', 'default')
if isinstance(estilo, dict):
    estilo = estilo.get('name', 'default')
# Verde e negrito para o estilo; texto normal para o prompt.
print(f"\033[1;32m{estilo}\033[0m | {ultimo_prompt(dados.get('transcript_path'))}")
"""
script_status = gravar('statusline.py', codigo_status)
mostrar(script_status)

# Project settings: the command calls the same Python that runs the notebook.
settings_path = gravar('.claude/settings.json', json.dumps({'statusLine': {'type': 'command', 'command': shlex.join([sys.executable, str(script_status.resolve())])}}, indent=2))
mostrar(settings_path, 'json')
```

`statusline.py`

```python
import json, sys
from pathlib import Path

# Percorre o transcript de trás para frente e devolve o último texto digitado pela pessoa.
def ultimo_prompt(caminho):
    arquivo = Path(caminho or '')
    if not arquivo.is_file():
        return 'sem transcript'
    for linha in reversed(arquivo.read_text(encoding='utf-8').splitlines()):
        try:
            mensagem = json.loads(linha).get('message', {})
        except json.JSONDecodeError:
            continue
        if mensagem.get('role') != 'user':
            continue
        conteudo = mensagem.get('content', '')
        if isinstance(conteudo, list):
            conteudo = ' '.join(b.get('text', '') for b in conteudo if b.get('type') == 'text')
        conteudo = conteudo.strip()
        if conteudo and not conteudo.startswith('/'):
            return conteudo[:60]
    return 'nenhum prompt'

dados = json.load(sys.stdin)
estilo = dados.get('output_style', 'default')
if isinstance(estilo, dict):
    estilo = estilo.get('name', 'default')
# Verde e negrito para o estilo; texto normal para o prompt.
print(f"\033[1;32m{estilo}\033[0m | {ultimo_prompt(dados.get('transcript_path'))}")
```

`.claude/settings.json`

```json
{
  "statusLine": {
    "type": "command",
    "command": "/usr/bin/python3 laboratorio_cap08/statusline.py"
  }
}
```

```python
# Artificial transcript with the cases the script must handle.
transcript = gravar('fixtures/sessao.jsonl', '\n'.join(json.dumps(e, ensure_ascii=False) for e in [
    {'type': 'user', 'message': {'role': 'user', 'content': 'revise calcular_desconto para percentual 120'}},
    {'type': 'assistant', 'message': {'role': 'assistant', 'content': [{'type': 'text', 'text': 'Encontrei um problema...'}]}},
    {'type': 'user', 'message': {'role': 'user', 'content': [{'type': 'tool_result', 'content': 'saída do teste'}]}},
    {'type': 'user', 'message': {'role': 'user', 'content': '/output-style yaml-conciso'}},
]) + '\n')

# Runs the script as Claude Code would: JSON in, one line out.
def rodar_status(entrada):
    r = subprocess.run([sys.executable, str(script_status)], input=json.dumps(entrada), capture_output=True, text=True, timeout=15)
    assert r.returncode == 0, r.stderr
    return r.stdout.strip()

casos = [
    ('Documentação: objeto com name', {'output_style': {'name': 'yaml-conciso'}, 'transcript_path': str(transcript)}),
    ('Livro: texto simples', {'output_style': 'topicos-diretos', 'transcript_path': str(transcript)}),
    ('Sem estilo e sem transcript', {}),
]
ansi = re.compile(r'\x1b\[[0-9;]*m')
tabela(['Caso', 'Saída sem cores', 'Saída com códigos ANSI'], [(n, ansi.sub('', rodar_status(e)), repr(rodar_status(e))) for n, e in casos],
       'Teste local do script com entradas artificiais, sem o Claude Code')
fluxo(['Claude Code\nROTEIRO', 'JSON no stdin\nTESTADO', 'statusline.py\nTESTADO', 'Barra inferior\nROTEIRO'], 'Quais partes da status line já foram verificadas?', '02_statusline.png')
```

*Teste local do script com entradas artificiais, sem o Claude Code*

| Caso | Saída sem cores | Saída com códigos ANSI |
| --- | --- | --- |
| Documentação: objeto com name | yaml-conciso \| revise calcular_desconto para percentual 120 | '\x1b[1;32myaml-conciso\x1b[0m \| revise calcular_desconto para percentual 120' |
| Livro: texto simples | topicos-diretos \| revise calcular_desconto para percentual 120 | '\x1b[1;32mtopicos-diretos\x1b[0m \| revise calcular_desconto para percentual 120' |
| Sem estilo e sem transcript | default \| sem transcript | '\x1b[1;32mdefault\x1b[0m \| sem transcript' |

![Figure 2](figures/08-output-styles-and-status-line-2.png)

The last prompt shown is the review request. The assistant line, the tool result and the `/output-style` command were discarded, as the book asks.

**In Claude Code:** open `claude` in the lab folder and check the bottom bar. Switch styles with `/output-style`, send a question and watch the bar change. To compare with the book, run `/statusline` and ask for a bar that shows the current style. Compare the generated script with this notebook's.

## Reference

Eden Marco, *Agentic Coding with Claude Code*, Packt, 2026. Chapter 8, pp. 235–267 of the PDF. The bullet, YAML and HTML styles and the status line were adapted to DevGuard. Differences from the current version were checked against the official documentation: [output styles](https://code.claude.com/docs/en/output-styles) and [status line](https://docs.anthropic.com/en/docs/claude-code/statusline).
