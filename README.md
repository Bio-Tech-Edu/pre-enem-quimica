# ⚗️ ENEM Quest — Química

Apresentações web gamificadas em HTML5 com storytelling ramificado, aplicadas a duas aulas de Química para estudantes do 2º e 3º ano do Ensino Médio em preparação para o **ENEM**.

> 📝 **Versão 2.0 — Questões aprimoradas no padrão oficial INEP/ENEM**
> Todas as questões foram reescritas seguindo o formato das provas reais: contextualização ampla (situações cotidianas, industriais, ambientais ou de saúde) → equação/dados → comando direto → 5 alternativas (A a E).

## 📚 Conteúdo

| Aula | Tema | Arquivo |
|------|------|---------|
| **Lição 20** | Cálculos Químicos (Massa atômica, Mol, Avogadro, Massa Molar, Estequiometria) | [`licao20-calculos-quimicos.html`](licao20-calculos-quimicos.html) |
| **Aulão** | Introdução à Química Orgânica e Solubilidade dos Compostos | [`aulao-organica-solubilidade.html`](aulao-organica-solubilidade.html) |
| **Portal** | Página inicial com acesso às duas lições | [`index.html`](index.html) |

## 🎯 Padrão ENEM/INEP aplicado às questões

Conforme a [Matriz de Referência do INEP](https://www.gov.br/inep/pt-br/areas-de-atuacao/avaliacao-e-exames-educacionais/enem/provas-e-gabaritos), as questões seguem o modelo:

1. **Contextualização real** — situação cotidiana, industrial, ambiental ou de saúde
2. **Apresentação de dados** — equações químicas balanceadas, massas molares, constantes
3. **Pergunta direta** — em itálico, ao final do enunciado
4. **5 alternativas (A a E)** — uma única correta, com distratores plausíveis
5. **Resolução comentada** — passo a passo no feedback, citando a alternativa correta

### Temas reais usados nas questões (estilo INEP)

| Lição | Desafio | Contexto Real |
|-------|---------|---------------|
| 20 | 1 | Cobre na indústria elétrica — isótopos |
| 20 | 2 | Cilindros de oxigênio em hospitais |
| 20 | 3 | CO₂ e mudanças climáticas |
| 20 | 4 | Processo Haber-Bosch (fertilizantes) |
| 20 | 5 | Bicarbonato como antiácido estomacal |
| 20 | **BOSS** | Combustão do isoctano com rendimento real de 80% |
| Aulão | 1 | Etileno e amadurecimento de frutas |
| Aulão | 2 | Vinagre e fermentação acética |
| Aulão | 3 | Soro glicosado em reidratação hospitalar |
| Aulão | 4 | Biodiesel e transesterificação |
| Aulão | 5 | Tabela de solubilidade de álcoois |
| Aulão | **BOSS** | Vazamento de petróleo no litoral brasileiro (2019) — análise de afirmações I, II e III |

## 🎮 Recursos pedagógicos aplicados

- **Storytelling ramificado**: cenas com escolhas (caminho do Guerreiro / caminho do Sábio) que personalizam a jornada.
- **Conceito teórico + cálculo + exemplo do cotidiano** em cada tópico.
- **Sistema "Duelo contra o Boss"** estilo H5P nativo:
  - 3 desafios **Fáceis** (+10 XP cada)
  - 2 desafios **Intermediários** (+20 XP cada)
  - 1 **Boss Final Difícil Bônus** (+40 XP) — desbloqueado **somente** se o aluno acertar todos os 5 anteriores.
- **HUD gamificado**: barra de XP, vidas (❤️), mapa de progresso animado.
- **Feedback imediato** com resolução passo a passo e indicação da alternativa correta.
- **Tag visual "ESTILO ENEM"** em cada desafio.

## 🚀 Hospedagem no GitHub Pages

1. Crie um repositório novo no GitHub (ex: `enem-quimica-quest`).
2. Faça upload dos 4 arquivos para a raiz do repositório.
3. Vá em **Settings → Pages**.
4. Em **Source**, selecione `Deploy from a branch → main → / (root)`.
5. Aguarde 1–2 minutos. O site estará disponível em:
   ```
   https://<seu-usuario>.github.io/<nome-do-repo>/
   ```

## 🛠️ Detalhes técnicos

- **100% HTML5, CSS3 e JavaScript puro** — sem dependências externas.
- **Funciona offline** após o primeiro carregamento.
- **Responsivo** — adaptado para mobile, tablet e desktop.
- **Componentes estilo H5P** implementados nativamente (Single Choice + sistema de pontuação + feedback).
- **Conteúdo alinhado** ao programa do ENEM (Matriz de Referência — Ciências da Natureza).

## 📋 Estrutura de cada apresentação

```
1. INTRO (storytelling + mapa)
   ↓
2. SALÃO/ZONA I — Conceito 1 + Exemplo + [Escolha ramificada] → Desafio 1 (FÁCIL, estilo ENEM)
   ↓
3. SALÃO/ZONA II — Conceito 2 + Exemplo → Desafio 2 (FÁCIL, estilo ENEM)
   ↓
4. SALÃO/ZONA III — Conceito 3 + Exemplo + [Escolha ramificada] → Desafio 3 (FÁCIL, estilo ENEM)
   ↓
5. SALÃO/ZONA IV — Conceito 4 + Exemplo → Desafio 4 (MÉDIO, estilo ENEM) → Desafio 5 (MÉDIO, estilo ENEM)
   ↓
6. PORTÃO DO BOSS — verifica se aluno acertou os 5 anteriores
   ↓
7. BOSS FINAL (DIFÍCIL BÔNUS) — questão completa estilo ENEM, com texto longo + dados + 5 alternativas
   ↓
8. TELA DE VITÓRIA / TROFÉU
```

## 📖 Como apresentar em aula

1. **Projete o `index.html`** e deixe os alunos escolherem a quest.
2. **Modo individual**: cada aluno joga no celular/notebook (URL do GitHub Pages).
3. **Modo coletivo**: a turma vota nas escolhas ramificadas e responde os desafios em conjunto, discutindo cada alternativa.
4. **Avaliação**: ao final, a tela de vitória mostra XP, acertos e vidas restantes — pode ser tirada um print pelo aluno como comprovação.

## 🎯 Habilidades do ENEM trabalhadas (Matriz de Referência INEP)

- **H17** — Relacionar informações apresentadas em diferentes formas de linguagem e representação.
- **H18** — Relacionar propriedades químicas, físicas e biológicas de produtos.
- **H24** — Utilizar leis físicas e/ou químicas para interpretar processos naturais ou tecnológicos.
- **H25** — Caracterizar materiais ou substâncias por meio de suas propriedades.
- **H26** — Avaliar implicações do uso, sociais e ambientais, de substâncias.

## 📚 Referências

- [INEP — Provas e Gabaritos ENEM](https://www.gov.br/inep/pt-br/areas-de-atuacao/avaliacao-e-exames-educacionais/enem/provas-e-gabaritos)
- [Matriz de Referência do ENEM](https://download.inep.gov.br/download/enem/matriz_referencia.pdf)

---
📅 Versão 2.0 — 2026 · Material gratuito para uso educacional
