# ⚡ JKDD TECH — PowerCube 4 Universal | HANDOFF REV 12

**Código:** JKDD-PC4U | **Data:** 15/12/2026 | **Autor da revisão:** Claude (em colaboração com ChatGPT e o usuário) | **Estado:** maquete CAD não energizada concluída em FreeCAD; impressão física pendente.

---

## 1. Instrução de continuidade

1. Leia este HANDOFF REV 12 antes de trabalhar.
2. Leia o HANDOFF REV 11 e as revisões anteriores no Google Drive.
3. Não reinicie o projeto do zero. Continue a partir da REV 12.
4. Preserve todos os originais, ideias, imagens e revisões.
5. Não confunda maquete, simulação ou ideia com produto funcional.

## 2. Fontes oficiais

| Fonte | Local | Uso |
|---|---|---|
| GitHub (público) | https://github.com/joukinneto/jkdd-powercube-4 | Resumo não confidencial, README, HANDOFF, docs |
| Google Drive (privado) | Pasta `14 - JKDD POWERCUBE 4 UNIVERSAL` (id `1DtvflPGcpPAXOXRVn3w6OMYZwqTDaq0K`) | Acervo completo, CAD, referências |
| REV 12 no Drive | Subpasta `REV12 - FACE-002 E CUBO FREECAD` | Macro, FCStd, STEP, STL, estudo |
| Referência de terceiros | https://makerworld.com/models/1018911 (Babass1664) | Estudo privado; licença de adaptação não confirmada |

## 3. Atividades realizadas na REV 12

| # | Atividade | Evidência |
|---|---|---|
| 1 | Leitura dos HANDOFF REV 06, 09, 10, 11, DECISIONS REV 07 e análise REV 08 | Arquivos no Drive |
| 2 | Download e inspeção dos ZIP REV 09 e REV 10 (SCAD/STL) | Conteúdo preservado sem alteração |
| 3 | Estudo de uma face do corpo de referência (`Malette 8 batteries Dewalt.3mf`) | Imagem privada `ESTUDO_FACE_REFERENCIA_PRIVADO.png` (Drive) |
| 4 | Criação da macro FreeCAD paramétrica `JKDD_PC4U_REV12_MAQUETE.FCMacro` | Drive |
| 5 | Execução da macro no FreeCAD 1.0.2 (freecadcmd, Linux) e geração do `.FCStd` | `verificacao_freecad.json` |
| 6 | Exportação STEP (sólidos) e STL (visualização e impressão) | Drive |
| 7 | Verificação de sólidos e malhas | Seção 6 |
| 8 | Renderizações, desenhos de 3 vistas, gráficos de custo e progresso | `assets/img/` |
| 9 | README profissional, CHANGELOG, REQUIREMENTS, DECISIONS, ROADMAP, BOM | GitHub |

## 4. Estudo da face de referência (resumo não confidencial)

1. O corpo de referência é octogonal, com 8 posições. O envelope é 220 × 220 × 100,2 mm.
2. A face estudada tem uma zona de encaixe de cerca de 60 mm de largura.
3. A zona superior de trava ocupa cerca de 20–22 % da altura útil.
4. A parede da face tem degraus de cerca de 10 a 18 mm de profundidade.
5. **Uso:** somente proporção e ergonomia. A geometria de terceiros **não** foi copiada, convertida em sólido nem modificada.

## 5. Geometria própria criada (FACE-002 e CUBO)

| Elemento | Dimensão (mm) | Observação |
|---|---|---|
| Corpo | 200 × 200 × 200 | Rodapé 8, núcleo 188, tampo 8 |
| Painel FACE-002 | 160 × 176 × 6 | Chanfro 10 |
| Módulo amarelo | 84 × 128 × 12 | Referência visual do módulo comercial |
| Capuz | 84 × 26 × +6 | Aparência de trava, sem função |
| Lingueta | 56 × 92 × 3 | Placa de apresentação, 2 sulcos decorativos |
| Janela de status | 60 × 5 × 1,5 | Rebaixo vazio, sem LED |
| Ranhuras | 28 × 3 × 2 (×10) | Decorativas, não são ventilação |
| Display | Moldura 110 × 75 × 6; tela 76 × 52 | Referência TFT 3,5 pol., sem abertura |
| Alça | 150 × 24 × 72 | Decorativa, **não validada para carga** |
| Envelope total | 236 × 236 × 272 | Com módulos e alça |

Todos os parâmetros estão no início da macro. Edite e execute de novo.

## 6. Verificação (resultados reais)

| Item | Resultado |
|---|---|
| FreeCAD | 1.0.2 (freecadcmd) executou a macro sem erro |
| Objetos | 19 (3 da face + 16 do cubo); todos `isValid() = True`, 1 sólido cada |
| Reabertura do FCStd | Reaberto no FreeCAD 1.0.2; 19 objetos válidos |
| FACE-002 fundida | Válida, 1 sólido, volume 320.550 mm³ |
| Cubo fundido | Válido, 1 sólido, volume 8.538.758 mm³ |
| STL impressão FACE-002 1:1 | Fechado (watertight), 1 corpo, 160 × 24 × 176 mm |
| STL impressão cubo 1:2 | Fechado, 1 corpo, 118 × 118 × 136 mm |
| Abertura na GUI do FreeCAD 26.3 do usuário | **Não verificada** |
| Fatiamento no Bambu Studio | **Não realizado** |
| Impressão física | **Não realizada** |

Impressora: a FACE-002 1:1 e o cubo 1:2 cabem na área de 180 mm da A1 Mini e na área de 256 mm da A1. Verifique no fatiador.

## 7. Decisões novas

- **D19:** Painel FACE-002 de 160 × 176 mm substitui a FACE-001 de 200 × 200 mm. A FACE-001 fica preservada.
- **D20:** Corpo nominal 200 × 200 × 200 mm em escala 1:1 no CAD. Impressão do cubo completo em 1:2.
- **D21:** Os arquivos CAD ficam somente no Drive privado. O GitHub público recebe imagens e documentação.
- **D22:** A conversão da malha de terceiros em sólido não é necessária. A JKDD usa geometria própria.
- **D23:** O módulo amarelo é somente referência visual. Não é componente de carregamento aprovado.
- **D24:** A macro FreeCAD é a fonte paramétrica da maquete. STEP é o formato de troca.

## 8. Limites de segurança (mantidos)

1. Não desenvolver trilhos funcionais, contatos, pinagem, passagem de fios ou circuito de potência.
2. Não colocar baterias reais na maquete impressa.
3. Não ligar a maquete na rede elétrica.
4. O carregamento real exige carregador certificado com proteções originais intactas e avaliação de profissional qualificado.

## 9. Ponto de retomada (próxima revisão — REV 13)

1. No computador do usuário: abra `JKDD_PC4U_REV12_MAQUETE.FCStd` no FreeCAD 26.3. Confirme a abertura com uma captura de tela.
2. Ou execute a macro: **Macro → Macros… → selecione o arquivo → Executar**.
3. Revise a estética da FACE-002. Registre as mudanças de parâmetros.
4. Importe `PC4U_REV12_FACE002_PRINT_1x1.stl` no Bambu Studio. Registre tempo e filamento.
5. Imprima a FACE-002 em PETG (maquete). Registre fotos e medidas.
6. Meça os envelopes externos das baterias pretendidas (DCB201, DCB203, DCB205, DCB615). Não meça nem use contatos.
7. Atualize README, HANDOFF, CHANGELOG e BOM com os resultados reais.

## 10. Bloqueios

- Licença de adaptação do modelo MakerWorld 1018911: não confirmada.
- Compatibilidade mecânica com baterias reais: não medida.
- Solução certificada de carregamento: não definida.
- Sincronização GitHub ↔ Drive: manual.

**Estado final da REV 12:** CAD próprio de maquete não energizada concluído e verificado em software. Nenhum teste físico, nenhuma impressão e nenhum circuito funcional.
