# 09 · Agent skills — *Aylla*

> 📓 Page generated from the notebook [`capitulo-09.ipynb`](https://github.com/victorflll/PPGI058-INTELIGENCIA-ARTIFICIAL-GENERATIVA/blob/main/content/agentic-coding/practice/notebooks/capitulo-09.ipynb), with the outputs of its last run. Code, string literals and outputs stay in Portuguese, as in the notebook; prose and comments are translated.

The book presents skills as units that package instructions, scripts and resources for a task. The central idea is **progressive disclosure**: the agent always sees only each skill's name and description and loads the rest when the task calls for it. The chapter compares a request without and with a skill, adapts the **git-pushing** skill with a commit script, tests what drives selection, swaps the fixed message for a call to `claude -p`, breaks the folder structure on purpose, and compares skills with MCP, subagents and slash commands. **DevGuard** adapts these steps to the discount function.

**To reproduce:** Python, Matplotlib, PyYAML, Bash and Git to run the notebook. The terminal steps need Claude Code installed and signed in. Python writes the skills, runs the commit script in a local repository and models context loading. The Claude Code steps are proposed exercises; no native results are recorded in this version.

```python
# Files and figures go in this chapter's folder.
from pathlib import Path
import json, sys, subprocess, shutil, platform, html, shlex, re
from IPython.display import display, HTML, Code
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch
import yaml
plt.rcParams.update({'figure.dpi': 125, 'font.size': 11, 'axes.spines.top': False, 'axes.spines.right': False})
BASE = Path.cwd() / 'laboratorio_cap09'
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
Laboratório: laboratorio_cap09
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

## 1. Without a skill and with a skill

In the book, the request *"make this app Anthropic style"* works without a skill: the agent looks up the visual identity on the website and applies it. The problem is repetition, since it redoes the same lookup every time. Putting the rules in **CLAUDE.md** avoids the lookup, but attaches that text to every request, backend ones included. A skill solves both: only the frontmatter is always in context, and the body comes in when the task is about it.

In DevGuard, the repeated knowledge is the discount contract. The cell writes the **contrato-desconto** skill and compares how much text goes into context over a sequence of tasks, some about the discount and some not.

```python
# The domain rules the agent would have to rediscover on every task.
corpo_contrato = """# Contrato do desconto
- Preço: int ou float, finito, maior ou igual a zero. Booleanos são recusados.
- Percentual: int ou float, finito, entre 0 e 100 inclusive.
- Tipo inválido gera TypeError; valor fora do domínio gera ValueError.
- A validação acontece antes da fórmula.
- Todo achado deve trazer entrada, resultado observado e resultado esperado.

## Exemplos de referência
| Entrada | Esperado |
| --- | --- |
| (100, 15) | 85.0 |
| (100, 0) e (100, 100) | 100.0 e 0.0 |
| (100, 120) e (100, -1) | ValueError |
| (-1, 10) | ValueError |
| (True, 10) e ('100', 10) | TypeError |
| (nan, 10) e (inf, 10) | ValueError |

## Ao alterar o código
1. Leia app.py e test_app.py antes de editar.
2. Escreva primeiro o teste que reproduz o problema.
3. Mantenha a assinatura calcular_desconto(preco, percentual).
4. Rode python -m unittest -v test_app e mostre a saída.
"""
skill_contrato = gravar('.claude/skills/contrato-desconto/SKILL.md', '---\nname: contrato-desconto\ndescription: Regras de domínio do cálculo de desconto. Use ao alterar, revisar ou testar calcular_desconto.\n---\n\n' + corpo_contrato)
mostrar(skill_contrato, 'markdown')

meta_contrato, _ = ler_frontmatter(skill_contrato.read_text(encoding='utf-8'))
frontmatter = len(f"{meta_contrato['name']}: {meta_contrato['description']}".encode())
corpo = len(corpo_contrato.encode())
tarefas = [('Corrigir validação do desconto', True), ('Ajustar log do servidor', False), ('Testar percentual 100', True),
           ('Atualizar README', False), ('Revisar desconto negativo', True), ('Renomear variável do backend', False)]

# Teaching model: in CLAUDE.md the text always goes in; in a skill, only the frontmatter always goes in and the body only on relevant tasks.
acumulado = {'CLAUDE.md': [], 'Skill': []}
total = {'CLAUDE.md': 0, 'Skill': 0}
for _, relevante in tarefas:
    total['CLAUDE.md'] += corpo
    total['Skill'] += frontmatter + (corpo if relevante else 0)
    for k in total:
        acumulado[k].append(total[k])
tabela(['Tarefa', 'Sobre desconto?', 'Bytes via CLAUDE.md', 'Bytes via skill'],
       [(t, 'sim' if r else 'não', corpo, frontmatter + (corpo if r else 0)) for t, r in tarefas],
       'MODELO DIDÁTICO: texto anexado em cada tarefa')
fig, ax = plt.subplots(figsize=(9, 3.4))
for nome, cor in [('CLAUDE.md', '#163b5c'), ('Skill', '#a4481b')]:
    ax.plot(range(1, len(tarefas) + 1), acumulado[nome], marker='o', color=cor, label=nome)
ax.set_xlabel('Tarefa da sessão'); ax.set_ylabel('Bytes acumulados')
ax.legend(); ax.set_title('MODELO DIDÁTICO: o corpo da skill só entra quando é útil', loc='left', fontweight='bold')
fig.tight_layout(); fig.savefig(FIGURAS / '01_sem_com_skill.png', bbox_inches='tight'); plt.show()
```

`.claude/skills/contrato-desconto/SKILL.md`

```markdown
---
name: contrato-desconto
description: Regras de domínio do cálculo de desconto. Use ao alterar, revisar ou testar calcular_desconto.
---

# Contrato do desconto
- Preço: int ou float, finito, maior ou igual a zero. Booleanos são recusados.
- Percentual: int ou float, finito, entre 0 e 100 inclusive.
- Tipo inválido gera TypeError; valor fora do domínio gera ValueError.
- A validação acontece antes da fórmula.
- Todo achado deve trazer entrada, resultado observado e resultado esperado.

## Exemplos de referência
| Entrada | Esperado |
| --- | --- |
| (100, 15) | 85.0 |
| (100, 0) e (100, 100) | 100.0 e 0.0 |
| (100, 120) e (100, -1) | ValueError |
| (-1, 10) | ValueError |
| (True, 10) e ('100', 10) | TypeError |
| (nan, 10) e (inf, 10) | ValueError |

## Ao alterar o código
1. Leia app.py e test_app.py antes de editar.
2. Escreva primeiro o teste que reproduz o problema.
3. Mantenha a assinatura calcular_desconto(preco, percentual).
4. Rode python -m unittest -v test_app e mostre a saída.
```

*MODELO DIDÁTICO: texto anexado em cada tarefa*

| Tarefa | Sobre desconto? | Bytes via CLAUDE.md | Bytes via skill |
| --- | --- | --- | --- |
| Corrigir validação do desconto | sim | 876 | 991 |
| Ajustar log do servidor | não | 876 | 115 |
| Testar percentual 100 | sim | 876 | 991 |
| Atualizar README | não | 876 | 115 |
| Revisar desconto negativo | sim | 876 | 991 |
| Renomear variável do backend | não | 876 | 115 |

![Figure 1](figures/09-agent-skills-1.png)

On discount tasks, the skill costs slightly more than CLAUDE.md, because it adds the description to the body. The gain comes from the tasks where the body stays out. The chart measures bytes of the lab files, not tokens. For an order of magnitude, the book cites 100 to 200 tokens per skill at session start, whatever the skill's size.

In a real session, once loaded, the skill's body stays in the conversation for the following turns. The model counts each task separately to highlight the difference between the two strategies.

**In Claude Code:** the book installs Anthropic's example skills as a marketplace. In the current version, the command is `/plugin marketplace add anthropics/skills`. After installing, restart and ask *"which skills do you have?"*. In the lab, ask *"what do I need to know before changing calcular_desconto?"* and check whether Claude asks to use **contrato-desconto**.

## 2. A skill with a script: git-pushing

The book adapts the **git-pushing** skill from a community marketplace. Its `SKILL.md` tells the agent to **always** use the `smart_commit.sh` script and never loose git commands. The script does the work: it stages the changes, builds the message and pushes to the remote. It is an opinionated workflow: the team decides how a commit must be made, and the agent follows that path.

DevGuard's version has the same structure. Since the class repository has no remote, the script says so and skips the push.

```python
# The class repository gets the skill in the project's own .claude folder.
repo = BASE / 'repositorio'
repo.mkdir(exist_ok=True)
assert shutil.which('git') and shutil.which('bash'), 'Instale Git e Bash para executar esta seção.'
# Runs a Git command in the sample repository and returns its output.
def git(*args):
    return subprocess.run(['git', '-c', 'user.name=Laboratorio', '-c', 'user.email=aula@example.invalid', '-c', 'commit.gpgsign=false', '-c', 'core.hooksPath=/dev/null', *args],
                          cwd=repo, text=True, capture_output=True, check=True, timeout=20).stdout.strip()
if not (repo / '.git').exists():
    git('init', '-q')
    (repo / 'app.py').write_text('def calcular_desconto(preco, percentual):\n    return preco * (1 - percentual / 100)\n', encoding='utf-8')
    # Local permissions stay out of Git.
    (repo / '.gitignore').write_text('.claude/settings.local.json\n', encoding='utf-8')
    git('add', '-A'); git('commit', '-q', '-m', 'baseline didatico')

SKILL_GIT = """---
name: git-pushing
description: Adiciona, faz commit e envia mudanças com mensagem convencional. Use quando a pessoa pedir para salvar, commitar ou enviar o trabalho ao remoto.
---

# Fluxo de envio
Adicione as mudanças, faça o commit e envie ao remoto.

## Quando usar
- Pedidos como "envia isso", "commita e envia"
- Fim de uma funcionalidade que precisa ser compartilhada

## Como fazer
Use SEMPRE o script, nunca comandos git avulsos:
bash .claude/skills/git-pushing/scripts/smart_commit.sh
Com mensagem própria:
bash .claude/skills/git-pushing/scripts/smart_commit.sh "fix: validar percentual"
"""
SCRIPT_V1 = """#!/usr/bin/env bash
set -euo pipefail
git add -A
n=$(git diff --cached --name-only | wc -l | tr -d ' ')
if [ "$n" -eq 0 ]; then echo "Nada para commitar."; exit 0; fi
# Mensagem fixa: conta os arquivos, sem nenhuma chamada a modelo.
msg="${1:-chore: atualiza $n arquivo(s)}"
git commit -q -m "$msg"
echo "Commit: $msg"
if git remote get-url origin >/dev/null 2>&1; then git push -u origin HEAD; else echo "Sem remoto configurado; push ignorado."; fi
"""
pasta_skill = repo / '.claude/skills/git-pushing'
(pasta_skill / 'scripts').mkdir(parents=True, exist_ok=True)
(pasta_skill / 'SKILL.md').write_text(SKILL_GIT, encoding='utf-8')
script_commit = pasta_skill / 'scripts/smart_commit.sh'
script_commit.write_text(SCRIPT_V1, encoding='utf-8')
# The skill enters the repository in its own commit, before the demo.
git('add', '.claude/skills')
if git('status', '--short'):
    git('commit', '-q', '-m', 'adiciona skill git-pushing')
print('\n'.join(str(p.relative_to(repo)) for p in sorted(pasta_skill.rglob('*')) if p.is_file()))
display(Code(SKILL_GIT, language='markdown'))
display(Code(SCRIPT_V1, language='bash'))

# A real change to the app and a real run of the script, as the agent would do when using the skill.
(repo / 'app.py').write_text(codigo_referencia, encoding='utf-8')
r = subprocess.run(['bash', '.claude/skills/git-pushing/scripts/smart_commit.sh'], cwd=repo, capture_output=True, text=True, timeout=30,
                   env={**__import__('os').environ, 'GIT_AUTHOR_NAME': 'Laboratorio', 'GIT_AUTHOR_EMAIL': 'aula@example.invalid',
                        'GIT_COMMITTER_NAME': 'Laboratorio', 'GIT_COMMITTER_EMAIL': 'aula@example.invalid'})
assert r.returncode == 0, r.stderr
print('SAÍDA REAL DO SCRIPT\n' + r.stdout)
print('HISTÓRICO REAL\n' + git('log', '--oneline'))
```

```text
.claude/skills/git-pushing/SKILL.md
.claude/skills/git-pushing/scripts/smart_commit.sh
```

```markdown
---
name: git-pushing
description: Adiciona, faz commit e envia mudanças com mensagem convencional. Use quando a pessoa pedir para salvar, commitar ou enviar o trabalho ao remoto.
---

# Fluxo de envio
Adicione as mudanças, faça o commit e envie ao remoto.

## Quando usar
- Pedidos como "envia isso", "commita e envia"
- Fim de uma funcionalidade que precisa ser compartilhada

## Como fazer
Use SEMPRE o script, nunca comandos git avulsos:
bash .claude/skills/git-pushing/scripts/smart_commit.sh
Com mensagem própria:
bash .claude/skills/git-pushing/scripts/smart_commit.sh "fix: validar percentual"
```

```bash
#!/usr/bin/env bash
set -euo pipefail
git add -A
n=$(git diff --cached --name-only | wc -l | tr -d ' ')
if [ "$n" -eq 0 ]; then echo "Nada para commitar."; exit 0; fi
# Mensagem fixa: conta os arquivos, sem nenhuma chamada a modelo.
msg="${1:-chore: atualiza $n arquivo(s)}"
git commit -q -m "$msg"
echo "Commit: $msg"
if git remote get-url origin >/dev/null 2>&1; then git push -u origin HEAD; else echo "Sem remoto configurado; push ignorado."; fi
```

```text
SAÍDA REAL DO SCRIPT
Commit: chore: atualiza 1 arquivo(s)
Sem remoto configurado; push ignorado.

HISTÓRICO REAL
a77f5af chore: atualiza 1 arquivo(s)
28785e5 adiciona skill git-pushing
eaa4779 baseline didatico
```

Look at the last commit message: it only says how many files changed. The book points this out: a skill does not make a workflow smart by itself. It is a packaging format, and the result depends on what the script does.

The book also shows what happens when the script fails: Claude does not stop. It falls back to its default reasoning, inspects the repository and commits on its own. The skill guides the work but does not replace the agent's general ability.

## 3. What drives skill selection

In the book, the author adds the phrase *"push to remote"* to the **When to Use** section of the body and tests it. Claude picks the skill, but not because of the edit: the description already covered similar requests. Selection uses only the **name** and **description** in the frontmatter. The body is read only after the skill is chosen.

The model below extracts the text used for selection before and after two edits: one in the body and one in the description.

```python
# Teaching model: the text used for selection is the name plus the description.
def texto_de_selecao(texto_skill):
    meta, _ = ler_frontmatter(texto_skill)
    return f"{meta.get('name')}: {meta.get('description')}"

original = SKILL_GIT
edicao_corpo = original.replace('- Pedidos como "envia isso", "commita e envia"', '- Pedidos como "envia isso", "commita e envia", "sobe pro remoto"')
edicao_descricao = original.replace('enviar o trabalho ao remoto.', 'enviar o trabalho ao remoto, inclusive quando disser "sobe pro remoto".')
tabela(['Versão', 'Corpo mudou?', 'Texto de seleção mudou?', 'Texto de seleção'], [
    (nome, 'sim' if ler_frontmatter(v)[1] != ler_frontmatter(original)[1] else 'não',
     'sim' if texto_de_selecao(v) != texto_de_selecao(original) else 'não', texto_de_selecao(v))
    for nome, v in [('Original', original), ('Frase nova em "Quando usar"', edicao_corpo), ('Frase nova na descrição', edicao_descricao)]
], 'MODELO DIDÁTICO: só a descrição altera o que o agente vê antes de escolher')
fluxo(['Frontmatter\nsempre visível', 'Agente decide\nusar a skill', 'Corpo do\nSKILL.md', 'Script\nexecutado'], 'Divulgação progressiva em três etapas', '02_selecao.png')
```

*MODELO DIDÁTICO: só a descrição altera o que o agente vê antes de escolher*

| Versão | Corpo mudou? | Texto de seleção mudou? | Texto de seleção |
| --- | --- | --- | --- |
| Original | não | não | git-pushing: Adiciona, faz commit e envia mudanças com mensagem convencional. Use quando a pessoa pedir para salvar, commitar ou enviar o trabalho ao remoto. |
| Frase nova em "Quando usar" | sim | não | git-pushing: Adiciona, faz commit e envia mudanças com mensagem convencional. Use quando a pessoa pedir para salvar, commitar ou enviar o trabalho ao remoto. |
| Frase nova na descrição | não | sim | git-pushing: Adiciona, faz commit e envia mudanças com mensagem convencional. Use quando a pessoa pedir para salvar, commitar ou enviar o trabalho ao remoto, inclusive quando disser "sobe pro remoto". |

![Figure 2](figures/09-agent-skills-2.png)

**Question for the class:** the skill should be picked when someone says *"sobe pro remoto"* ("push it up"). Where should the phrase go? In the description. In the body, it would only be read after the choice.

## 4. Automatic approval and the script that calls Claude

Without adjustments, Claude asks permission to use the skill and again to run the script, which gets in the way of a workflow meant to be automatic. In the book, approving with the option not to ask again makes Claude Code save the permission in `settings.local.json`. The skill itself does not change. There are two permissions: activating the skill and running its script.

Then the author asks Claude to edit `smart_commit.sh` so the message is generated with `claude -p`, in a pirate's voice. The `-p` mode sends the request, prints the answer and exits. The workflow becomes layered: the agent picks the skill, the skill runs the script, the script calls Claude and uses the answer in the commit.

```python
# Rules in the documented format; the file your version writes on approval may word them differently.
permissoes = {'permissions': {'allow': ['Skill(git-pushing)', 'Bash(bash .claude/skills/git-pushing/scripts/smart_commit.sh *)']}}
(repo / '.claude/settings.local.json').write_text(json.dumps(permissoes, indent=2), encoding='utf-8')
display(Code(json.dumps(permissoes, indent=2), language='json'))

# Second version: tries the Claude CLI and falls back to the fixed message if it is missing or fails.
SCRIPT_V2 = SCRIPT_V1.replace('msg="${1:-chore: atualiza $n arquivo(s)}"', """msg="${1:-}"
if [ -z "$msg" ] && [ "${DEVGUARD_USAR_CLAUDE:-0}" = "1" ] && command -v claude >/dev/null; then
  msg=$(git diff --cached | claude -p "Escreva uma mensagem de commit convencional, em uma linha, como um pirata, para este diff." || true)
fi
msg="${msg:-chore: atualiza $n arquivo(s)}"
""".rstrip())
script_commit.write_text(SCRIPT_V2, encoding='utf-8')
display(Code(SCRIPT_V2, language='bash'))

# A new change for the second commit. Claude is called only with EXECUTAR_CLAUDE = True.
(repo / 'README.md').write_text('# DevGuard\n\nCálculo de desconto com validação.\n', encoding='utf-8')
ambiente = {**__import__('os').environ, 'DEVGUARD_USAR_CLAUDE': '1' if EXECUTAR_CLAUDE else '0',
            'GIT_AUTHOR_NAME': 'Laboratorio', 'GIT_AUTHOR_EMAIL': 'aula@example.invalid', 'GIT_COMMITTER_NAME': 'Laboratorio', 'GIT_COMMITTER_EMAIL': 'aula@example.invalid'}
r = subprocess.run(['bash', '.claude/skills/git-pushing/scripts/smart_commit.sh'], cwd=repo, capture_output=True, text=True, timeout=300, env=ambiente)
assert r.returncode == 0, r.stderr
origem = 'gerada pelo claude -p' if EXECUTAR_CLAUDE and shutil.which('claude') else 'mensagem fixa (Claude desligado ou ausente)'
print(f'SAÍDA REAL DO SCRIPT ({origem})\n' + r.stdout)
tabela(['Camada', 'Quem age', 'O que entrega'], [
    ('1', 'Agente principal', 'Escolhe a skill pela descrição'),
    ('2', 'Skill', 'Indica o script a executar'),
    ('3', 'smart_commit.sh', 'Prepara o diff e chama o Claude CLI'),
    ('4', 'claude -p', 'Gera a mensagem de commit'),
    ('5', 'smart_commit.sh', 'Faz o commit e o push'),
], 'Fluxo híbrido: script determinístico com uma chamada de IA')
```

```json
{
  "permissions": {
    "allow": [
      "Skill(git-pushing)",
      "Bash(bash .claude/skills/git-pushing/scripts/smart_commit.sh *)"
    ]
  }
}
```

```bash
#!/usr/bin/env bash
set -euo pipefail
git add -A
n=$(git diff --cached --name-only | wc -l | tr -d ' ')
if [ "$n" -eq 0 ]; then echo "Nada para commitar."; exit 0; fi
# Mensagem fixa: conta os arquivos, sem nenhuma chamada a modelo.
msg="${1:-}"
if [ -z "$msg" ] && [ "${DEVGUARD_USAR_CLAUDE:-0}" = "1" ] && command -v claude >/dev/null; then
  msg=$(git diff --cached | claude -p "Escreva uma mensagem de commit convencional, em uma linha, como um pirata, para este diff." || true)
fi
msg="${msg:-chore: atualiza $n arquivo(s)}"
git commit -q -m "$msg"
echo "Commit: $msg"
if git remote get-url origin >/dev/null 2>&1; then git push -u origin HEAD; else echo "Sem remoto configurado; push ignorado."; fi
```

```text
SAÍDA REAL DO SCRIPT (mensagem fixa (Claude desligado ou ausente))
Commit: chore: atualiza 2 arquivo(s)
Sem remoto configurado; push ignorado.
```

*Fluxo híbrido: script determinístico com uma chamada de IA*

| Camada | Quem age | O que entrega |
| --- | --- | --- |
| 1 | Agente principal | Escolhe a skill pela descrição |
| 2 | Skill | Indica o script a executar |
| 3 | smart_commit.sh | Prepara o diff e chama o Claude CLI |
| 4 | claude -p | Gera a mensagem de commit |
| 5 | smart_commit.sh | Faz o commit e o push |

## 5. When the folder structure breaks

The book moves `smart_commit.sh` out of `scripts/` and deletes the folder. The path written in `SKILL.md` is now wrong, but the skill works: the agent searches the project for the file and runs it. With the file deleted, there is nothing to find and the workflow fails. Skills are not rigid bindings to paths; they are instructions the agent interprets.

The model below reproduces the three scenarios. Searching by file name stands in for the behavior observed in the book, not for the agent's internal reasoning.

```python
# Teaching model: tries the declared path and, if it does not exist, looks for the file by name in the repository.
def localizar_script(caminho_declarado):
    alvo = repo / caminho_declarado
    if alvo.is_file():
        return 'executa pelo caminho declarado', alvo.relative_to(repo)
    encontrados = [p for p in repo.rglob(alvo.name) if '.git' not in p.parts]
    if encontrados:
        return 'caminho errado, mas encontra o arquivo', encontrados[0].relative_to(repo)
    return 'falha: arquivo inexistente', '—'

declarado = '.claude/skills/git-pushing/scripts/smart_commit.sh'
resultados = [('Estrutura original', *localizar_script(declarado))]
movido = pasta_skill / 'smart_commit.sh'
shutil.move(str(script_commit), movido)
shutil.rmtree(pasta_skill / 'scripts')
resultados.append(('Script movido e scripts/ apagada', *localizar_script(declarado)))
copia = movido.read_text(encoding='utf-8')
movido.unlink()
resultados.append(('Script apagado', *localizar_script(declarado)))
tabela(['Cenário', 'Resultado', 'Arquivo usado'], resultados, 'MODELO DIDÁTICO: os três cenários do livro')

# Restores the structure so the lab stays consistent.
script_commit.parent.mkdir(exist_ok=True)
script_commit.write_text(copia, encoding='utf-8')
print('Estrutura restaurada:', script_commit.relative_to(repo))
```

*MODELO DIDÁTICO: os três cenários do livro*

| Cenário | Resultado | Arquivo usado |
| --- | --- | --- |
| Estrutura original | executa pelo caminho declarado | .claude/skills/git-pushing/scripts/smart_commit.sh |
| Script movido e scripts/ apagada | caminho errado, mas encontra o arquivo | .claude/skills/git-pushing/smart_commit.sh |
| Script apagado | falha: arquivo inexistente | — |

```text
Estrutura restaurada: .claude/skills/git-pushing/scripts/smart_commit.sh
```

## 6. Isolated context and comparison with other primitives

By default, a skill runs in the main conversation's context. With `context: fork` in the frontmatter it runs in an isolated context, and the `agent` field picks the subagent type, such as **Explore** or **Plan**. With `disable-model-invocation: true`, only the person can call the skill through its command.

The book compares skills with MCP, subagents and slash commands by context loading, trigger and where they run. To illustrate the upfront cost, the author cites about 100 to 200 tokens per skill and an example where five MCP servers take 50,000 tokens before the first prompt.

```python
# An isolated investigation skill and a command-only variant of the push skill.
gravar('.claude/skills/investigar-desconto/SKILL.md', """---
name: investigar-desconto
description: Investiga onde o desconto é calculado e validado no projeto
context: fork
agent: Explore
---

Localize as funções que calculam ou validam desconto e liste arquivo, linha e regra aplicada.
""")
skills = {}
for arquivo in sorted(list((BASE / '.claude/skills').glob('*/SKILL.md')) + [pasta_skill / 'SKILL.md']):
    meta, _ = ler_frontmatter(arquivo.read_text(encoding='utf-8'))
    skills[meta.get('name', arquivo.parent.name)] = meta
skills['git-pushing (só por comando)'] = {**skills['git-pushing'], 'disable-model-invocation': True}
tabela(['Skill', 'Onde roda', 'Quem pode chamar'], [
    (n, f"contexto isolado ({m.get('agent', 'general-purpose')})" if m.get('context') == 'fork' else 'contexto principal',
     'só a pessoa, por /comando' if m.get('disable-model-invocation') else 'pessoa ou agente')
    for n, m in skills.items()], 'Skills do DevGuard por contexto e invocação')

tabela(['Dimensão', 'Skills', 'MCP', 'Subagents', 'Slash commands'], [
    ('Para que serve', 'Padronizar como a tarefa é feita', 'Ligar o agente a serviços externos', 'Delegar trabalho a outro contexto', 'Atalho disparado pela pessoa'),
    ('Carregamento', 'Frontmatter antes, corpo ao usar', 'Ferramentas no início da sessão', 'Contexto novo a cada execução', 'Prompt inteiro ao chamar'),
    ('Gatilho', 'Decisão do agente', 'Decisão do agente', 'Delegação do agente', 'A pessoa digita /comando'),
    ('Onde executa', 'Contexto principal (ou isolado com fork)', 'Servidor MCP, local ou remoto', 'Contexto isolado', 'Contexto principal'),
    ('Melhor uso', 'Fluxos repetidos', 'APIs e serviços', 'Tarefas longas', 'Ações rápidas'),
], 'Comparação das primitivas, resumida a partir da Tabela 9.1 do livro')

fig, ax = plt.subplots(figsize=(9, 2.8))
cenarios = [('10 skills × 150 tokens', 10 * 150), ('5 servidores MCP', 50000)]
ax.barh([c[0] for c in cenarios], [c[1] for c in cenarios], color=['#a4481b', '#163b5c'])
for i, (_, v) in enumerate(cenarios):
    ax.text(v + 500, i, f'{v:,}'.replace(',', '.'), va='center')
ax.set_xlabel('Tokens antes do primeiro prompt')
ax.set_title('Números citados no livro, não medidos neste notebook', loc='left', fontweight='bold')
fig.tight_layout(); fig.savefig(FIGURAS / '03_custo_inicial.png', bbox_inches='tight'); plt.show()
```

*Skills do DevGuard por contexto e invocação*

| Skill | Onde roda | Quem pode chamar |
| --- | --- | --- |
| contrato-desconto | contexto principal | pessoa ou agente |
| investigar-desconto | contexto isolado (Explore) | pessoa ou agente |
| git-pushing | contexto principal | pessoa ou agente |
| git-pushing (só por comando) | contexto principal | só a pessoa, por /comando |

*Comparação das primitivas, resumida a partir da Tabela 9.1 do livro*

| Dimensão | Skills | MCP | Subagents | Slash commands |
| --- | --- | --- | --- | --- |
| Para que serve | Padronizar como a tarefa é feita | Ligar o agente a serviços externos | Delegar trabalho a outro contexto | Atalho disparado pela pessoa |
| Carregamento | Frontmatter antes, corpo ao usar | Ferramentas no início da sessão | Contexto novo a cada execução | Prompt inteiro ao chamar |
| Gatilho | Decisão do agente | Decisão do agente | Delegação do agente | A pessoa digita /comando |
| Onde executa | Contexto principal (ou isolado com fork) | Servidor MCP, local ou remoto | Contexto isolado | Contexto principal |
| Melhor uso | Fluxos repetidos | APIs e serviços | Tarefas longas | Ações rápidas |

![Figure 3](figures/09-agent-skills-3.png)

The book's rule of thumb: if the task is heavy and may bloat the main context, use a subagent. If the goal is to give the agent knowledge or a method for a recurring task, use a skill.

**In Claude Code:** in the `repositorio` folder, run `/skills` and check **git-pushing**. Change `app.py` and ask *"commit and push"*. Watch the two permission prompts and choose not to be asked again. Then compare `.claude/settings.local.json` with the file this notebook wrote. Finally, in the lab folder, run `/investigar-desconto` and check that the result comes back summarized, without the intermediate steps.

## Reference

Eden Marco, *Agentic Coding with Claude Code*, Packt, 2026. Chapter 9, pp. 269–292 of the PDF. The git-pushing skill and the visual identity example were adapted to DevGuard. Fields and commands of the current version were checked against the [official documentation](https://code.claude.com/docs/en/skills).
