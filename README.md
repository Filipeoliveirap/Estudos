# 🚀 Como usar este vault no Obsidian

## Setup inicial (5 minutos)

1. Baixa o Obsidian em [obsidian.md](https://obsidian.md) — tem Windows, Mac e Linux
2. Abre o app → **"Create new vault"** → dá um nome (ex: "Estudos") e escolhe uma pasta no teu computador
3. Copia os 3 arquivos deste zip (`Cronograma de Estudos.md`, `Diario - Template.md`, `README.md`) pra dentro da pasta do vault
4. Abre o Obsidian e pronto — já aparece tudo

## Como organizar

Sugestão de estrutura de pastas dentro do vault:

```
Estudos/
├── Cronograma de Estudos.md       ← tua base, fixa no topo
├── Diario - Template.md           ← NÃO EDITA esse, é o molde
├── README.md                      ← este arquivo
├── Diario/                        ← cria essa pasta
│   ├── 2026-04-21.md
│   ├── 2026-04-22.md
│   └── ...
└── Anotacoes/                     ← notas soltas por tema (opcional)
    ├── Spring - Injecao de Dependencia.md
    ├── React - Hooks Avancados.md
    └── ...
```

## Fluxo diário

1. Abre o Obsidian
2. Duplica o `Diario - Template.md` (clique direito → "Make a copy")
3. Renomeia pro formato `AAAA-MM-DD.md` (ex: `2026-04-21.md`) e move pra pasta `Diario/`
4. Preenche ao longo do dia ou no final
5. Salva — o Obsidian salva automático

## Dicas pra turbinar

**Plugin Templates (nativo):** vai em Settings → Core plugins → ativa "Templates". Depois em Settings → Templates → define a pasta onde tá o template. Aí com um atalho de teclado (Ctrl/Cmd+P → "Insert template") você insere o template em qualquer nota nova. Mais rápido que duplicar manualmente.

**Plugin Daily Notes (nativo):** ativa também. Com ele, você aperta um botão e ele cria automaticamente a nota do dia com o nome `AAAA-MM-DD`, usando o teu template. Combinação perfeita com o diário de estudo.

**Comunidade de plugins:** Settings → Community plugins → Browse. Recomendo:
- **Calendar** — visualiza suas notas diárias num calendário
- **Dataview** — permite fazer consultas no teu vault (tipo "me mostra todas as notas com tag #hashmap")

## Vantagens vs Notion

- Offline por padrão (funciona sem internet)
- Sem limite de blocos ou páginas
- Arquivos são markdown puro — você sempre tem seus dados, sem depender de uma empresa
- Pode versionar com Git (hábito de dev)
- Links entre notas com `[[nome-da-nota]]` — bom pra conectar ideias

## Sincronização (opcional)

Se quiser acessar o vault de vários dispositivos:

- **Grátis:** coloca a pasta do vault dentro do Google Drive, Dropbox ou OneDrive
- **Oficial:** Obsidian Sync (pago, ~$10/mês, mais robusto e com criptografia)
- **Dev style:** versiona com Git + GitHub privado (grátis, mas precisa saber usar)

Pra começar, recomendo só colocar a pasta dentro do Google Drive ou não sincronizar nada e usar só no PC.

---

Começa hoje. Cria a primeira nota `2026-04-21.md` na pasta `Diario/` pra registrar a vitória da Contains Duplicate.
