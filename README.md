# SolarCAD v1.6.1: Estação de Engenharia Fotovoltaica, BESS e Homologação GD

<div align="center">

[![Autoridade Técnica](https://img.shields.io/badge/CREA--RJ-2026104562-blue.svg)](https://www.linkedin.com/in/lucasantannaeng)
[![Normas](https://img.shields.io/badge/Normas-NBR%2016690%20%7C%205410%20%7C%206123%20%7C%20Lei%2014.300%20%7C%20REN%201.191%2F2026-108548.svg)]()
[![Verificações](https://img.shields.io/badge/Verifica%C3%A7%C3%B5es-908%20Automatizadas-6E9F18.svg)]()
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-Propriet%C3%A1ria%20%2F%20Comercial-darkred.svg)]()

<br />

**Pare de perder margem redesenhando diagrama unifilar no AutoCAD, corrigindo planilha quebrada de Fio B e tomando glosa por erro de `Voc` a frio, cabo ou campo errado no portal da distribuidora.**

O **SolarCAD v1.6.1** é uma estação desktop (Windows) e mobile (Android) construída para engenheiros e integradores solares saírem da conta de luz até o dossiê completo de homologação em **14 minutos** (queda de **-76%** frente aos 60 minutos do fluxo manual).

</div>

---

## Baixar e Começar em 3 Passos

> **Download oficial Windows (última versão estável):**  
> [Baixar SolarCAD-Setup-v1.6.1.exe em Releases](https://github.com/lucasantannaeng/SolarCad/releases/latest)

1. **Baixe e instale** o arquivo `SolarCAD-Setup-v1.6.1.exe` diretamente na página de [Releases do GitHub](https://github.com/lucasantannaeng/SolarCad/releases/latest).
2. **Abra o aplicativo, crie sua conta e faça login** no próprio SolarCAD (aplicativo desktop com autenticação integrada, sem depender de site externo).
3. **Conclua a assinatura pelo link de pagamento integrado** dentro do aplicativo para liberar todos os módulos de dimensionamento, CAD, BESS e automação de homologação.

<div align="center">

<img src="assets/og-image.png" alt="Interface da Estação de Engenharia SolarCAD" width="100%" />

</div>

---

## Tour Completo do Produto (72 s · v1.6.1)

<div align="center">

https://github.com/lucasantannaeng/SolarCad/raw/main/assets/solarcad-demonstration.mp4

<br />

*Tour completo do SolarCAD Suite v1.6.1 (72 s) com capturas reais do Desktop (dados sensíveis ocultados): OCR de fatura por IA, perfis desacoplados Empresa vs. RT, validação MPPT e strings NBR 16690 ao vivo, CAD vetorial em 3 modos com saída DXF R12, BESS híbrido e off-grid, robô preenchendo o portal ENEL RJ ao vivo (dados fictícios), trava pré-voo anti-glosa, 5 concessionárias (incluindo CERAL NTC D 09), suíte comercial, rateio Lei 14.300, REN ANEEL 1.191/2026 e CTA de download.*

</div>

---

## Por que o SolarCAD não é mais um CRM solar (Os 4 Mecanismos Únicos)

O mercado solar está saturado de plataformas que prometem "proposta bonita em 2 minutos", mas deixam a engenharia e a homologação por sua conta. O SolarCAD atua com quatro mecanismos técnicos nomeados e verificáveis:

1. **Trava Pré-Voo Anti-Glosa (5 Pilares) & Motor NBR Determinístico**  
   Valida o projeto antes do protocolo sob **ABNT NBR 16690** (`Voc` a frio com fator térmico `1,07x` no teto MPPT), **NBR 5410** (ampacidade, FCT/FCA e queda de tensão), **NBR 5419** (aterramento com corte regulatório em `75 kW` CA) e **REN ANEEL 1.191/2026** (separação entre `kWp CC` e `kW CA`, cálculo de *clipping* CA por FDI, conferência de `maxDcPower` do fabricante e alerta de ampliação/prazo de `30/06/2027`). Em projetos híbridos ou off-grid, bloqueia combinações de inversor incompatíveis com bateria antes do envio.

2. **CAD Vetorial Paramétrico com Exportação AutoCAD DXF R12 em Blocos Nomeados**  
   Canvas interativo 2D (pan/zoom de 40% a 300%, folhas A4/A3) com alternância imediata entre **Unifilar NBR**, **Multifilar/Trifilar** (com segregação de microinversores) e **Comunicação RS-485 Modbus / BMS**. Gera blocos gráficos para **Banco BESS**, **Quadro EPS**, **Acoplamento CA** e **Controlador MPPT**, exportando direto para AutoCAD, LibreCAD e BricsCAD em camadas nomeadas.

3. **Homologation Runner (Robô Desktop ENEL & CERAL) + 5 Concessionárias**  
   Automação integrada em 1 clique para preenchimento de portal, geração de anexos regulatórios, assinatura digital e upload validado para **Light S.A.** (RECON-BT), **Enel Distribuição RJ** (CNC-GD), **Energisa Minas-Rio** (NDU-013), **CERCI** e **CERAL Araruama** (NTC D 09), apoiada por catálogo com **111+ documentos INMETRO** validados por IA.

4. **Engenharia BESS Ponta a Ponta + Simulador 3D Estrutural**  
   Suporte completo a topologias **On-Grid**, **Híbrido** e **Off-Grid Puro** (bateria LFP `51,2 V` mapeada para barramento nominal `48 V`, controlador MPPT, cargas EPS, LCOS 25 anos vs. extensão de rede rural). Inclui o [Simulador 3D em Vista Explodida](simulators/solar-structural-teardown.html) em Three.js (módulo bifacial 585 Wp, grampos M8, perfil 6063-T5, L-Foot com vedação EPDM, telha trapezoidal e terça U) acoplado às normas **ABNT NBR 6123** (vento) e **NBR 14762** (flexão e flecha).

---

## Provas Visuais e Entregáveis Reais

### 1. CAD Vetorial em 3 Modos e Blocos DXF R12

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                 MODOS CAD SOLARCAD                                     │
├──────────────────────────┬─────────────────────────────┬───────────────────────────────┤
│ Modo 1: Unifilar (SLD)   │ Modo 2: Multifilar/Trifilar │ Modo 3: Comunicação & BMS     │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ • Simbologia NBR         │ • Fases R-S-T individuais   │ • Daisy-Chain RS-485 Modbus   │
│ • Arranjo FV e FDI       │ • Neutro e PE com bitolas   │ • Par blindado STP 2x24 AWG   │
│ • String Box e DPS       │ • Microinversores segregados│ • Terminação 120 Ω e TC       │
│ • BESS, EPS e Acop. CA   │ • Barramento CC BESS        │ • BMS bateria CAN / RS-485    │
│ • Medidor e QDS          │ • Queda de tensão NBR 5410  │ • Cargas isoladas (EPS)       │
└──────────────────────────┴─────────────────────────────┴───────────────────────────────┘
```

Exportação DXF R12 com blocos nomeados (`BLOCK_INVERSOR`, `BLOCK_DISJUNTOR`, `BLOCK_MEDIDOR`, `BLOCK_STRINGBOX` e `BLOCK_AC_COUPLED`), compatível com Autodesk AutoCAD, LibreCAD e BricsCAD.

### 2. Formulários Oficiais das Concessionárias

As imagens abaixo são saídas diretas do motor documental do SolarCAD com campos em branco por sigilo de dados.

<div align="center">

| Light S.A. (RECON-BT) | Enel Distribuição RJ (CNC-GD) |
| :---: | :---: |
| <img src="assets/generateLightFormPDF.png" alt="Formulário Light gerado pelo motor SolarCAD" width="450" /> | <img src="assets/generateEnelAccessFormPDF.png" alt="Formulário Enel RJ gerado pelo motor SolarCAD" width="450" /> |
| *Anexo Técnico de Microgeração BT (RECON-BT)* | *Formulário Oficial de Solicitação de Acesso GD* |

| Energisa (NDU-013) | CERCI Cooperativa |
| :---: | :---: |
| <img src="assets/generateEnergisaFormPDF.png" alt="Formulário Energisa gerado pelo motor SolarCAD" width="450" /> | <img src="assets/generateCerciFormPDF.png" alt="Formulário CERCI gerado pelo motor SolarCAD" width="450" /> |
| *Norma de Distribuição Unificada NDU-013* | *Formulário de Homologação Rural e Regional* |

</div>

### 3. Matriz de Rateio Lei 14.300/2022 e Fio B (2026: 60%)

<div align="center">

<img src="assets/generateCreditMatrixPDF.png" alt="Matriz de Rateio de Créditos Lei 14.300/2022" width="600" />

*Matriz executiva de rateio entre UCs beneficiárias (saída direta do motor documental, campos em branco por sigilo).*

</div>

* **Escalonamento progressivo do Fio B:** 2023: 15% | 2024: 30% | 2025: 45% | **2026: 60%** | 2027: 75% | 2028: 90% | 2029+: 100%.
* **Planilha oficial `.xlsm`:** geração direta do arquivo com macros exigido pelos portais de acesso, além de proposta comercial com cálculo de *clipping* CA por FDI e modo econômico Off-Grid (LCOS 25 anos).

### 4. Procuração Específica em Folha Única (REN ANEEL 1.000/2021)

<div align="center">

<img src="assets/procuracao-uma-folha.png" alt="Procuração Específica em Folha Única" width="600" />

*Procuração em folha única com proteção contra quebra de página nas assinaturas (saída direta do motor documental, campos em branco por sigilo).*

</div>

### 5. Equações Determinísticas de Dimensionamento Térmico (ABNT NBR 16690)

$$V_{oc,max} = V_{oc,STC} \cdot \left[1 + \frac{\beta_{Voc}}{100} \cdot (T_{min} - 25^\circ\text{C})\right]$$

$$V_{mp,min} = V_{mp,STC} \cdot \left[1 + \frac{\gamma_{Pmp}}{100} \cdot (T_{max} - 25^\circ\text{C})\right]$$

* **Proteção contra sobretensão a frio:** garante $N_{modulos} \cdot V_{oc,max} \le V_{max,inversor}$ em manhãs de inverno.
* **Janela MPPT a quente:** garante $N_{modulos} \cdot V_{mp,min} \ge V_{min,MPPT}$ sob temperatura elevada no telhado.

---

## Concessionárias Atendidas

| Concessionária | Área de Concessão | Norma Técnica | Entregáveis Automatizados |
| :--- | :--- | :--- | :--- |
| **Light S.A.** | Rio de Janeiro e Baixada | RECON-BT | Anexo A (Microgeração), Memorial Descritivo e Unifilar DXF |
| **Enel Distribuição RJ** | Niterói, Região dos Lagos e Norte RJ | CNC-GD | Formulário de Acesso GD, Planilha Oficial de Rateio (.xlsm) e Robô de Portal |
| **Energisa Minas-Rio** | Interior RJ e Zona da Mata MG | NDU-013 | Solicitação de Acesso e Memorial de Coordenação de Proteções |
| **CERCI** | Região Serrana e Cooperativas | Padrão Cooperativo | Requerimento Técnico e Estudo de Carga Rural |
| **CERAL Araruama** | Região dos Lagos (Araruama) | NTC D 09 | Anexos 1, 2, 4 e 7-8-9 (Dados Técnicos e Matriz de Rateio) e Automação |

---

## Arquitetura & Stack de Engenharia

Esta seção reúne a base técnica adotada no núcleo privado do SolarCAD v1.6.1 para auditoria de engenheiros e integradores técnicos.

<div align="left">

![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Electron](https://img.shields.io/badge/Electron-44.9-47848F?logo=electron&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?logo=vite&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-8.5-119EFF?logo=capacitor&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-805%20Passed-6E9F18?logo=vitest&logoColor=white)

</div>

| Camada | Tecnologias e Verificação |
| :--- | :--- |
| **Interface & CAD 2D** | React 18.3, TypeScript 5.8, Tailwind CSS 3.4, HTML5 Canvas 2D, serializador DXF R12 em blocos nomeados |
| **Desktop & Mobile** | Electron 44.9 (IPC isolado por contexto, bytecode V8 e atualizador NSIS), Capacitor 8.5 (Android) |
| **Motor Documental** | jsPDF, jspdf-autotable, pdf-lib, ExcelJS (planilhas `.xlsm`), PDF.js |
| **Nuvem, Perfis & Segurança** | Supabase (PostgreSQL, RLS endurecido, Edge Functions, limite de consulta em catálogo e gate de licença SaaS), hardening SEC-06 |
| **IA & Dados Climáticos** | Google Gemini (OCR multimodal de conta de luz e leitura de datasheets INMETRO), base CRESESB/IBGE, BrasilAPI CNPJ |
| **Qualidade & Regressão** | **908 verificações automatizadas** (`805` testes Vitest + `96` testes Edge/Access + `7` testes de segurança de dependências) e `tsc --noEmit` |

```
SolarCad/
├── Motor CAD & DXF             # Canvas vetorial 2D, BESS/EPS/Acop. CA e blocos DXF R12
├── Núcleo Elétrico & BESS      # NBR 5410, NBR 16690, NBR 5419 (75 kW CA), REN 1.191/2026
├── Trava Pré-Voo Anti-Glosa    # 5 pilares de validação antes do protocolo
├── Homologation Runner         # Automação de portais (ENEL/CERAL) e 5 concessionárias
├── Suíte Comercial & Legal     # Proposta, clipping CA, LCOS Off-Grid, Lei 14.300 e procuração
└── Pipeline Desktop & Nuvem    # Electron endurecido, Android Capacitor e Supabase RLS
```

---

## Serviços de Engenharia e Contato Comercial

Para integradores solares, empresas de EPC e consultorias que precisam de apoio técnico em projetos executivos apoiados pelo SolarCAD:

1. **Projetos Completos de Conexão GD (Micro e Minigeração):** diagramas unifilar, multifilar e comunicação, memorial de cálculo, rateio de créditos e acompanhamento de protocolo.
2. **Responsabilidade Técnica (ART / CREA-RJ):** registro de ART para projeto, execução e comissionamento.
3. **Diagnóstico Regulatório e Reversão de Glosas:** revisão técnica e recursos administrativos contra reprovações de acesso.

---

## Autoridade Técnica e Contato

**Luca Rodrigues Gomes de Sant'Anna**  
*Engenheiro Mecânico · CREA-RJ: 2026104562 · RNP: 2024137695*  
Formação: Instituto Federal Fluminense (IFF Cabo Frio)

- **Download Oficial (Windows):** [github.com/lucasantannaeng/SolarCad/releases/latest](https://github.com/lucasantannaeng/SolarCad/releases/latest)
- **E-mail:** [lucasantannaeng@gmail.com](mailto:lucasantannaeng@gmail.com)
- **LinkedIn:** [linkedin.com/in/lucasantannaeng](https://www.linkedin.com/in/lucasantannaeng)
- **GitHub:** [github.com/lucasantannaeng](https://github.com/lucasantannaeng)

---

## Propriedade Intelectual e Direitos Comerciais

O código-fonte, os motores de cálculo, a automação documental e os scripts de integração do SolarCAD constituem **propriedade intelectual proprietária** do autor. Este repositório atua exclusivamente como vitrine técnica pública e canal oficial de distribuição dos instaladores em **Releases**. Para licenciamento ou parcerias, entre em contato pelos canais acima.
