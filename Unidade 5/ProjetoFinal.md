<div align="center">

# 🏎️ Estética Marques

**Plataforma web completa para estética automotiva — da descoberta do serviço ao acompanhamento em tempo real.**

[![Deploy](https://img.shields.io/badge/Demo_Online-estetica.lucas--andrade.dev-39FF88?style=for-the-badge&logo=vercel&logoColor=black)](https://estetica.lucas-andrade.dev)
[![Lighthouse Performance](https://img.shields.io/badge/Performance-95-39FF88?style=for-the-badge&logo=lighthouse&logoColor=black)](#qualidade-e-performance)
[![Lighthouse Accessibility](https://img.shields.io/badge/Acessibilidade-100-39FF88?style=for-the-badge&logo=lighthouse&logoColor=black)](#qualidade-e-performance)
[![WCAG 2.1 AA](https://img.shields.io/badge/WCAG_2.1-AA_Compliant-111111?style=for-the-badge)](#qualidade-e-performance)

*Trabalho final da disciplina **Desenvolvimento de Interfaces (2026)**.*

</div>

---

## 📋 Sobre o Projeto

A **Estética Marques** simula o ecossistema digital de uma estética automotiva de alto padrão. O sistema atende a dois perfis distintos em uma única aplicação:

1. **O Cliente:** Descobre o tratamento ideal via diagnóstico inteligente, consulta preços fechados por porte do veículo, agenda horários reais (com opção de *leva e traz*), acompanha cada etapa do serviço com fotos e acumula pontos de fidelidade.
2. **A Equipe (Operação):** Realiza o check-in digital com mapa de avarias, atualiza o status da linha de produção em tempo real e monitora indicadores de desempenho (NPS, ticket médio e recorrência).

### 🎨 Identidade Visual (*Black Chrome*)
* **Paleta:** Pretos em camadas com superfícies em acabamento cromado e acento único em verde neon (`#39FF88`), além de suporte completo ao tema claro (*Silver*).
* **Tipografia:** `Saira Extra Condensed` (títulos de impacto) combinada com `Manrope` (leitura de interface), embutidas localmente via `@fontsource` para funcionamento *offline*.

---

## ✨ Funcionalidades por Jornada

A navegação ocorre via roteamento próprio por hash (`#/pagina`) sem dependências externas, preservando o estado no histórico do navegador e recarregamentos (`F5`), com menu lateral retrátil (gaveta responsiva no mobile).

### 👤 Jornada do Cliente
| Rota | Página | Descrição |
| :--- | :--- | :--- |
| `#/` | **Início** | Cena 3D interativa (Civic Type R), painel de marchas/VTEC, métricas da marca e comparador arrastável *Antes × Depois* sobre foto real de polimento. |
| `#/servicos` | **Serviços** | Catálogo com cálculo dinâmico por porte do veículo, filtros, busca, comparativo lado a lado e lista de favoritos. |
| `#/diagnostico` | **Diagnóstico** | Questionário de 5 etapas com algoritmo de recomendação que entrega 3 opções justificadas. |
| `#/agendar` | **Agendar** | Grade com horários comerciais reais (Seg–Sex 8h–18h, Sáb 8h–13h), previsão de entrega, cálculo de *leva e traz* via CEP e geração de protocolo. |
| `#/veiculos` | **Meus Veículos** | Cadastro integrado à Tabela FIPE (com fallback manual) e validação de placas no padrão antigo ou Mercosul. |
| `#/acompanhamento` | **Acompanhamento** | Linha do tempo com percentual de conclusão, fotos das etapas, sincronização automática entre abas e notificação nativa ao finalizar. |
| `#/fidelidade` | **Fidelidade** | Programa de recompensas: a cada 5 procedimentos realizados, o cliente desbloqueia um **Polimento de Refino** gratuito. |
| `#/historico` | **Histórico** | Consulta de serviços anteriores, revisão do check-in, reagendamento rápido, lembretes de manutenção e avaliação NPS. |
| `#/como-funciona` | **Como Funciona** | Guia passo a passo do processo, perguntas frequentes (FAQ) e glossário técnico automotivo. |

### 🛠️ Operação da Estética
| Rota | Página | Descrição |
| :--- | :--- | :--- |
| `#/atendimento` | **Atendimento** | Fluxo operacional da equipe: registro de check-in fotográfico, mapa visual de avarias, avanço de etapas com evidências e baixa de entrega. |
| `#/painel` | **Painel** | Dashboard gerencial com NPS × meta, taxa de recorrência, ticket médio, ranking de serviços e gerador de dados de demonstração. |

---

## 🚀 Como Executar Localmente

### Pré-requisitos
* **Node.js** (v18 ou superior) e **npm**

### Passo a passo

```bash
# 1. Clone o repositório
git clone [https://github.com/LucasOlvrAndrade/estetica-marques.git](https://github.com/LucasOlvrAndrade/estetica-marques.git)

# 2. Acesse a pasta do projeto
cd estetica-marques

# 3. Instale as dependências
npm install

# 4. Inicie o servidor de desenvolvimento
npm run dev
