# designidj
SISTEMA DE DESIGN E REFINO DE IMAGENS COMPLETO
from pathlib import Path
import zipfile

root = Path("/mnt/data/design-humanizado")
root.mkdir(exist_ok=True)

files = {
"README.md": """# Design Humanizado

Repositório inicial para orientar a criação de peças gráficas com mais personalidade, intenção visual e sensação de trabalho feito por gente.

## Objetivo
Usar estas referências como uma base de direção criativa. A ideia não é aplicar uma estética única em todos os projetos, mas evitar soluções genéricas, layouts previsíveis e imagens com aparência artificial.

## Como usar
1. Leia `DIRECAO-CRIATIVA.md` antes de iniciar um projeto.
2. Preencha `BRIEFING.md` com as informações da marca e da peça.
3. Use `PROMPT-BASE.md` como ponto de partida ao trabalhar com uma ferramenta de IA.
4. Revise o resultado com `CHECKLIST.md`.

## Princípio central
A peça precisa parecer que nasceu de uma ideia, de um olhar e de uma escolha — não de uma fórmula pronta.
""",
"DIRECAO-CRIATIVA.md": """# Direção criativa

## 1. Comece pela intenção
Antes de escolher cores, fontes ou imagens, defina:
- O que a peça precisa comunicar?
- O que a pessoa deve sentir ou entender?
- Qual detalhe pode tornar essa comunicação memorável?

## 2. Procure sinais de humanidade
- Prefira cenas com gestos naturais, expressões espontâneas e pequenas imperfeições.
- Use luz, textura, materiais e ambientes que pareçam reais.
- Valorize enquadramentos com personalidade, inclusive quando não forem perfeitamente simétricos.
- Quando fizer sentido, combine fotografia, tipografia e elementos gráficos com linguagem editorial.

## 3. Evite o visual genérico
Evite:
- Composições excessivamente centralizadas sem motivo.
- Gradientes, brilhos, sombras e elementos decorativos usados apenas para preencher espaço.
- Pessoas com poses artificiais ou expressões plastificadas.
- Imagens excessivamente lisas, pele sem textura e objetos com aparência impossível.
- Ícones, mockups e recursos visuais clichês que não acrescentem significado.
- Repetir a mesma estrutura em todas as peças.

## 4. Dê intenção às escolhas
Cada elemento deve cumprir uma função. Trabalhe com hierarquia clara, respiro, contraste e ritmo. Não adicione elementos só porque existe espaço vazio.

## 5. Preserve a identidade da marca
A criatividade não deve descaracterizar a marca. Respeite logotipo, paleta, tipografia, tom de voz, público e posicionamento. Consulte o manual da marca sempre que existir.

## 6. Fotografia e imagem
Busque referências de fotografia real: luz natural ou luz de estúdio coerente, materiais com textura, profundidade, sombras plausíveis e composição pensada. Não confunda “humanizado” com aparência amadora ou desorganizada.
""",
"PROMPT-BASE.md": """# Prompt-base para direção de arte

Atue como diretor(a) de arte e designer gráfico sênior. Desenvolva uma proposta visual para a peça descrita no briefing.

A direção deve ser original, humana e intencional. Fuja de soluções genéricas e de composições que pareçam montadas a partir de um template. Procure uma ideia visual própria para a mensagem e para o contexto da marca.

**Priorize:**
- Fotografia e elementos com aparência material e realista.
- Gestos, expressões e situações naturais quando houver pessoas.
- Texturas, luz e enquadramentos com personalidade.
- Hierarquia tipográfica clara e composição editorial.
- Pequenas assimetrias e detalhes que tragam caráter, sem perder refinamento.
- Coerência com o posicionamento e o sistema visual da marca.

**Evite:**
- Aparência de imagem gerada por IA.
- Pele plástica, mãos deformadas, objetos incoerentes e cenários artificiais.
- Layout previsível, excesso de efeitos e elementos decorativos sem função.
- Textos inventados, logotipos alterados ou informações que não estejam no briefing.

Antes de finalizar, explique brevemente o conceito, a hierarquia da informação e as escolhas visuais. Se alguma informação essencial estiver faltando, sinalize em vez de inventar.

## Briefing da peça
[INSIRA AQUI O OBJETIVO, A MARCA, O FORMATO, O TEXTO, O PÚBLICO E AS REFERÊNCIAS.]
""",
"BRIEFING.md": """# Briefing de design

- **Marca / projeto:**
- **Objetivo da peça:**
- **Público:**
- **Formato e dimensão:**
- **Canal de publicação:**
- **Mensagem principal:**
- **Texto obrigatório:**
- **Identidade visual disponível:** (manual, logo, fontes, paleta)
- **Referências visuais:** (links ou arquivos)
- **O que deve ser evitado:**
- **Prazo / observações:**

## Direção desejada
Descreva em poucas linhas a atmosfera, a sensação e o tipo de linguagem visual que a peça deve transmitir.
""",
"CHECKLIST.md": """# Checklist de revisão

## Conceito
- [ ] A peça comunica uma ideia clara?
- [ ] Existe uma escolha visual específica, em vez de apenas decoração?
- [ ] A solução faz sentido para a marca e para o público?

## Humanidade e imagem
- [ ] Pessoas, objetos e ambientes parecem naturais?
- [ ] Luz, sombras, perspectiva e materiais são coerentes?
- [ ] Há textura e detalhes suficientes para evitar aparência artificial?
- [ ] A imagem evita poses, expressões e acabamentos excessivamente artificiais?

## Design
- [ ] A hierarquia da informação está clara?
- [ ] Tipografia, contraste e respiro funcionam no tamanho real?
- [ ] A composição tem personalidade sem perder legibilidade?
- [ ] Cada elemento tem uma função?

## Entrega
- [ ] Logo, textos e informações estão corretos?
- [ ] A identidade visual foi respeitada?
- [ ] O arquivo está no formato e nas dimensões solicitadas?
- [ ] A peça foi conferida em tela de celular, quando destinada às redes sociais?
"""
}

for name, content in files.items():
    (root / name).write_text(content, encoding="utf-8")

zip_path = Path("/mnt/data/design-humanizado-github.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, Path("design-humanizado") / p.relative_to(root))

print(zip_path)
