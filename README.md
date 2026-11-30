<a href="https://plfrancisco.github.io/portfolio/">
  <img src="assets/portfolio-banner.svg" alt="Abrir o portfólio interativo de Pedro Lucas Francisco" width="100%">
</a>

# Pedro Lucas Francisco

**Desenvolvedor em formação com foco em Python, IA e dados. Aberto a estágio ou vaga júnior em back-end ou dados.**

<p>
  <a href="https://plfrancisco.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-abrir-F2B24C?style=for-the-badge" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/pedro-lucas-francisco"><img src="https://img.shields.io/badge/LinkedIn-conectar-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:f.pedrolucas.2002@gmail.com"><img src="https://img.shields.io/badge/E--mail-escrever-0F766E?style=for-the-badge" alt="E-mail"></a>
</p>

- 🎓 Tecnologia em Sistemas Inteligentes, FATEC Pompeia (3º semestre)
- 💼 Estagiário no Laboratório de Solos da Fundação Shunji Nishimura
- 🚀 Inova Skill 2026: atuei como desenvolvedor do Síntegra Twin, pela Síntegra (Grupo Jacto)
- 📍 Pompeia / SP

## Projetos em destaque

### 🪤 TrapSight
**Visão computacional que diz quando trocar o refil de armadilhas adesivas**, a partir de um problema levantado com uma empresa real do setor.

**[Ver demo](https://trapsight-pi3.vercel.app)** · **[Ver código](https://github.com/plfrancisco/trapsight-pi3)** · A demo pede login; a conta de teste está no repositório.

```mermaid
flowchart LR
    A[Foto da armadilha] --> B[U-Net segmenta a placa] --> C[% coberta por insetos] --> D[Status e previsão de troca]
```

- U-Net (ResNet34) com Dice de **0,966**, contra 0,835 do baseline em OpenCV, em 450 imagens sintéticas de teste. A validação com fotos de campo ainda não foi feita.
- Aplicativo instalável com histórico, previsão de saturação e contas por papel.
- `Python` `PyTorch` `FastAPI` `React` `TypeScript` `PostgreSQL` `Docker`

### 🧠 Síntegra Twin
**Pipeline multiagente com machine learning e IA generativa para previsão de demanda**, desenvolvido em colaboração com a Síntegra (Grupo Jacto). Projeto corporativo, com código privado.

**[Ver o fluxo animado no portfólio](https://plfrancisco.github.io/portfolio/)**

```mermaid
flowchart LR
    S[Scout: dados de mercado] --> M[Modelo de ML]
    K[Keeper: histórico operacional] --> M
    M --> D[Director: IA generativa explica]
```

- Desenvolvimento e arquitetura do sistema.
- O modelo calcula as previsões; a IA generativa explica os resultados, sem recalcular os números, para apoiar a decisão humana.
- `LangGraph` `LangChain` `Gemini` `LightGBM` `FastAPI` `PostgreSQL` `React` `Docker`

## Stack

| Área | Tecnologias |
| --- | --- |
| Back-end | Python, FastAPI, PostgreSQL, Docker |
| Dados e ML | pandas, NumPy, scikit-learn, LightGBM, PyTorch |
| IA generativa | LangChain, LangGraph |
| Front-end | React, TypeScript |

## De onde eu vim

Comecei na indústria: na **Jacto**, com metrologia e usinagem, aprendi na prática o que significa precisão. Na **Abase**, em suporte técnico de redes, aprendi a resolver problemas sob pressão e a enxergar o sistema como um todo. Hoje levo isso para o software: entender o problema real antes de escrever código.

