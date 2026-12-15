# ⚡ JKDD PowerCube 4 Universal

**JKDD TECH • Pesquisa e Desenvolvimento • JKDD-PC4U • REV 12 • 15/12/2026**

Estação compacta em formato de cubo, com quatro posições laterais, para estudo de baterias de ferramentas DeWalt 12V MAX, 20V MAX e 60V FLEXVOLT.

> ⚠️ **Projeto em fase de estudo.** Este repositório mostra uma maquete **não energizada**. Não é um carregador funcional. Não é um projeto elétrico validado. O carregamento real exige uma solução comercial certificada e a avaliação de um profissional qualificado. Não há afiliação com a DeWalt.

![PowerCube 4 — maquete REV 12](assets/img/hero_dark.png)

---

## 📌 Resumo executivo

| Indicador | Valor REV 12 |
|---|---|
| Fase | Maquete visual não energizada (CAD) |
| Ferramenta CAD | FreeCAD 1.0.2 (Part), macro paramétrica |
| Corpo (sem módulos e sem alça) | 200 × 200 × 200 mm (7,87 × 7,87 × 7,87 pol.) |
| Envelope com módulos e alça | 236 × 236 × 272 mm (9,29 × 9,29 × 10,71 pol.) |
| Painel de face FACE-002 | 160 × 176 × 24 mm (6,30 × 6,93 × 0,94 pol.) |
| Faces | 4, a 90° |
| Validação do sólido | Válido, 1 sólido (face e cubo) |
| Impressão física | Não realizada |
| Validação elétrica | Não aplicável nesta fase |
| Orçamento histórico de estudo | US$ 89,38 (estimativa, não é cotação) |

---

## 🖼️ Galeria de renderizações

| Cubo de 4 faces | Vista oposta | Painel FACE-002 |
|---|---|---|
| ![Cubo](assets/img/render_cubo_iso.png) | ![Traseira](assets/img/render_cubo_iso_traseira.png) | ![Face](assets/img/render_face002_iso.png) |

Renderizações geradas a partir das malhas exportadas pelo FreeCAD. Cores de aparência: preto/grafite e amarelo.

---

## 📐 Desenhos técnicos

### FACE-002 — painel de uma face
![Desenho FACE-002](assets/img/desenho_face002_3vistas.png)

### Cubo — maquete de 4 faces
![Desenho cubo](assets/img/desenho_cubo_3vistas.png)

Dimensões de aparência. Elas não foram verificadas com baterias reais.

---

## 🧩 Conceito da face

1. Um **painel** de 160 × 176 × 6 mm com cantos chanfrados.
2. Um **módulo amarelo** de 84 × 128 mm. Ele é uma referência visual de um dock comercial.
3. Um **capuz** superior. Ele dá a aparência de uma trava.
4. Uma **lingueta** escura de 56 × 92 mm. Ela é uma placa de apresentação.
5. **Ranhuras** decorativas e uma **janela de status** vazia.

O painel **não tem** trilhos funcionais, contatos, pinos, fixação de bateria nem passagem de fios.

---

## 🧭 Arquitetura da pesquisa

```mermaid
flowchart LR
  A[Referência de terceiros<br/>estudo privado] --> B[Proporções e ergonomia]
  B --> C[FACE-002<br/>geometria própria]
  C --> D[Cubo 4 faces a 90°]
  D --> E[Desenhos e renders]
  D --> F[Impressão de maquete<br/>pendente]
  G[Simulador HTML/JS] --> H[Painel digital virtual]
  I[Carregador comercial certificado] --> J[Avaliação profissional<br/>pendente]
```

---

## 📊 Indicadores de desenvolvimento

![Progresso](assets/img/grafico_progresso.png)

| Frente | Estado |
|---|---|
| Conceito e requisitos | 🟢 Documentados |
| Simulador HTML/JS | 🟡 Versão inicial (REV 01) |
| Estudo da referência | 🟢 Proporções registradas (acervo privado) |
| CAD da face (FACE-002) | 🟢 FreeCAD, sólido válido |
| CAD do cubo de 4 faces | 🟢 FreeCAD, sólido válido |
| Desenhos técnicos | 🟡 Vistas conceituais, sem tolerâncias |
| Impressão física | ⚪ Pendente |
| Validação ergonômica | ⚪ Pendente |
| Avaliação elétrica profissional | ⚪ Pendente |

---

## 💵 Custos

![Custos](assets/img/grafico_custos.png)

| Item | USD | Situação |
|---|---:|---|
| Eletrônica didática (ESP32-S3, TFT 3,5 pol.) | 30,50 | Estimativa histórica |
| Material mecânico (filamento da maquete) | 29,00 | Estimativa histórica |
| USB comercial independente | 29,88 | Estimativa histórica |
| **Total** | **89,38** | Sem frete, impostos ou unidade de carga |

Nenhuma compra foi aprovada. Detalhes em [docs/BOM.md](docs/BOM.md).

---

## 🗓️ Linha do tempo

![Linha do tempo](assets/img/linha_do_tempo.png)

| REV | Entrega |
|---|---|
| 01 | Simulador HTML/JS |
| 06 | Requisitos consolidados |
| 07 | README e conceito SVG no GitHub |
| 08 | Análise dos arquivos de referência (privada) |
| 09 | FACE-001, placa plana (OpenSCAD) |
| 10 | Cubo visual 1:2 (OpenSCAD) |
| 11 | Handoff de continuidade |
| **12** | **FACE-002 e cubo de 4 faces no FreeCAD** |

Histórico completo em [CHANGELOG.md](CHANGELOG.md).

---

## 📂 Documentação

| Arquivo | Conteúdo |
|---|---|
| [HANDOFF.md](HANDOFF.md) | Estado atual e ponto de retomada |
| [CHANGELOG.md](CHANGELOG.md) | Histórico de revisões |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Requisitos |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Decisões D01–D24 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Próximas etapas |
| [docs/BOM.md](docs/BOM.md) | Lista de materiais e custos |

---

## 🔒 Confidencialidade e licenças

1. Este repositório é **público**. Ele mostra somente um resumo não confidencial.
2. Os arquivos CAD (FCStd, STEP, STL e macro) ficam no **Google Drive** privado da JKDD TECH.
3. A referência mecânica de terceiros é o modelo MakerWorld 1018911 (autor Babass1664). A licença indicada é a Standard Digital File License. A autorização de adaptação e redistribuição **não foi confirmada**.
4. Os arquivos e as imagens de terceiros **não** são publicados aqui. A geometria da JKDD TECH **não** copia a malha de terceiros.
5. DeWalt, XR, FLEXVOLT, POWERSTACK e POWERPACK são marcas de seus proprietários.

© 2026 JKDD TECH. Todos os direitos reservados.
