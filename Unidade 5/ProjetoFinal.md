<div align="center">

# 🏎️ PK Estética Automotiva

**Backlog do produto — requisitos, histórias de usuário e critérios de aceitação da plataforma web.**

[![Projeto](https://img.shields.io/badge/Projeto-PK_Estética_Automotiva-39FF88?style=for-the-badge&logo=github&logoColor=black)](https://github.com/joaopedroduarteborges/pk-estetica-automotiva)
[![Disciplina](https://img.shields.io/badge/Disciplina-Engenharia_de_Requisitos-111111?style=for-the-badge)](../)
[![Unidade](https://img.shields.io/badge/Unidade-5-39FF88?style=for-the-badge&logoColor=black)](../)

*Backlog criado para o Projeto Final da disciplina **Engenharia de Requisitos (2026.2)**.*

</div>

---

## 📋 Visão do Produto

A **PK Estética Automotiva** é uma plataforma digital que oferece uma experiência simples, transparente e personalizada para proprietários de veículos. O produto conecta a descoberta do serviço à cotação, ao agendamento, ao acompanhamento do atendimento e à fidelização do cliente.

### 🎯 Objetivos

- Informar preços fechados conforme o porte do veículo.
- Recomendar o tratamento mais adequado a partir das necessidades do cliente.
- Permitir agendamento rápido com horários reais e opção de leva e traz.
- Registrar o estado do veículo no check-in e acompanhar cada etapa do serviço.
- Medir a satisfação e incentivar a recorrência dos clientes.

### 👥 Personas

| Persona | Necessidade principal |
| :--- | :--- |
| **Cliente** | Descobrir, contratar e acompanhar os serviços pelo celular ou computador. |
| **Atendente** | Registrar o veículo na entrada e atualizar o andamento da operação. |
| **Gestor da estética** | Acompanhar indicadores de desempenho e identificar oportunidades comerciais. |

---

## 🗂️ Épicos

| Épico | Objetivo |
| :--- | :--- |
| **EP01 — Descoberta e orientação** | Exibir serviços e recomendar opções adequadas ao veículo e objetivo do cliente. |
| **EP02 — Cadastro e agendamento** | Cadastrar veículos e reservar horários com cálculo de valores e previsão. |
| **EP03 — Atendimento e acompanhamento** | Registrar o check-in e mostrar o progresso do serviço em tempo real. |
| **EP04 — Histórico e fidelidade** | Consultar serviços anteriores, receber lembretes e acumular recompensas. |
| **EP05 — Gestão e qualidade** | Monitorar NPS, recorrência, ticket médio e resultados comerciais. |
| **EP06 — Experiência e acesso** | Garantir navegação, persistência, identidade visual, acessibilidade e responsividade. |

---

## ✨ Backlog Priorizado

### 🔴 Must — Obrigatório

| ID | História de Usuário | Critérios de Aceitação |
| :--- | :--- | :--- |
| **US01** | Como cliente, quero visualizar os serviços disponíveis, para comparar tratamentos e entender preços por porte. | O catálogo apresenta nome, descrição, categoria e preço; é possível buscar e filtrar os itens. |
| **US02** | Como cliente, quero realizar um diagnóstico de 5 perguntas, para receber recomendações adequadas ao meu veículo e orçamento. | O sistema valida as respostas, calcula 3 recomendações justificadas e permite reiniciar o diagnóstico. |
| **US03** | Como cliente, quero cadastrar meu veículo, para reutilizá-lo em agendamentos futuros. | A busca FIPE aceita marca, modelo e ano; o modo manual funciona quando a API falhar; a placa aceita ABC-1234 e ABC1D23. |
| **US04** | Como cliente, quero consultar horários disponíveis, para escolher um dia e horário compatível com minha rotina. | São exibidos horários reais; slots ocupam 1 hora; serviços longos ocupam o dia inteiro; domingos não possuem atendimento. |
| **US05** | Como cliente, quero agendar um serviço, para confirmar o procedimento e receber um protocolo. | O resumo mostra veículo, serviço, porte, preço, previsão e leva e traz; o agendamento é confirmado e salvo localmente. |
| **US06** | Como atendente, quero registrar o check-in, para documentar o estado inicial do veículo. | É possível informar fotos, mapa de avarias, km, combustível e itens entregues; a fotografia é comprimida antes do armazenamento. |
| **US07** | Como cliente, quero acompanhar o andamento, para saber o percentual e a previsão de entrega. | A linha do tempo mostra etapas, fotos, percentual e previsão; a atualização ocorre também entre abas abertas. |
| **US08** | Como cliente, quero consultar meu histórico, para revisar serviços realizados e agendar novamente. | O histórico permite pesquisar, filtrar, revisar o check-in e iniciar um novo agendamento. |
| **US09** | Como usuário, quero navegar pelas páginas por meio do menu lateral, para acessar rapidamente todas as áreas. | As rotas usam hash; o menu apresenta o estado atual; a navegação é preservada após F5 e funciona em dispositivos móveis. |
| **US10** | Como usuário, quero usar temas claro e escuro, para adequar a interface à minha preferência. | A escolha é persistida; a primeira visita usa a preferência do sistema; o contraste permanece adequado nos dois temas. |

### 🟡 Should — Importante

| ID | História de Usuário | Critérios de Aceitação |
| :--- | :--- | :--- |
| **US11** | Como cliente, quero calcular o leva e traz pelo CEP, para saber o custo e preencher o endereço. | O ViaCEP consulta o endereço com timeout e plano manual; o custo informado é somado ao resumo. |
| **US12** | Como cliente, quero salvar serviços favoritos, para encontrá-los rapidamente depois. | É possível salvar e remover favoritos; a ação oferece opção de desfazer. |
| **US13** | Como cliente, quero receber lembretes de manutenção, para não perder o prazo indicado para nova proteção. | O histórico identifica serviços elegíveis após 90 dias e permite acessar o agendamento. |
| **US14** | Como cliente, quero participar do PK Club, para acumular procedimentos e resgatar uma recompensa. | Cada procedimento gera um progresso; após 5 procedimentos, o sistema libera o Polimento de Refino gratuito no agendamento. |
| **US15** | Como gestor, quero visualizar métricas da estética, para acompanhar NPS, recorrência e ticket médio. | O painel apresenta indicadores calculados e dados demonstrativos claramente identificados. |
| **US16** | Como cliente, quero avaliar o atendimento por NPS, para registrar minha satisfação. | Após a entrega, é possível informar uma nota de 0 a 10 e registrar comentários quando aplicável. |
| **US17** | Como usuário, quero avisos visuais e acessíveis, para compreender mensagens de sucesso, erro e confirmação. | Ações críticas possuem confirmação; mensagens aparecem por toast ou diálogo e são anunciadas por tecnologia assistiva. |

### 🟢 Could — Desejável

| ID | História de Usuário | Critérios de Aceitação |
| :--- | :--- | :--- |
| **US18** | Como cliente, quero comparar quatro tipos de proteção, para decidir entre Cera, Selante, Vitrificação e PPF. | O comparativo apresenta diferenças de durabilidade, aplicação e benefício em formato claro. |
| **US19** | Como usuário, quero uma apresentação 3D da marca, para reconhecer visualmente o modelo e a identidade da estética. | O modelo funciona em desktop compatível e possui fallback visual em dispositivos sem WebGL ou conexão lenta. |
| **US20** | Como cliente, quero receber uma notificação nativa, para saber quando meu veículo estiver pronto. | A notificação só é enviada após autorização; o ambiente sem suporte não causa erro. |

### ⚪ Won't — Fora do Escopo Atual

| ID | História de Usuário | Justificativa |
| :--- | :--- | :--- |
| **US21** | Como gestor, quero integração com um banco de dados central, para compartilhar dados entre múltiplas unidades. | Exige backend e infraestrutura não previstos nesta versão front-end. |
| **US22** | Como cliente, quero realizar pagamento dentro da plataforma, para concluir a compra sem interação externa. | Não faz parte do MVP e depende de gateway de pagamento e segurança adicional. |
| **US23** | Como atendente, quero autenticação administrativa, para controlar permissões por perfil. | O projeto utiliza dados locais e simulação; autenticação real depende de backend. |

---

## ✅ Critérios Transversais de Aceitação

- Dados devem ser persistidos no navegador por meio do `LocalStorage` ou `SessionStorage` com tratamento de falha.
- APIs externas devem possuir timeout e mensagem clara de indisponibilidade.
- A interface deve funcionar em telas desktop, tablet e celular.
- Links de navegação devem preservar o estado ao atualizar a página.
- O sistema deve oferecer foco visível, labels acessíveis, navegação por teclado e `aria-live`.
- Os temas devem atender contraste WCAG 2.1 AA.
- Interações e animações devem respeitar `prefers-reduced-motion`.
- O projeto deve preservar a identidade **Black Chrome**, com verde neon `#39FF88` como acento.

---

## 🧪 Requisitos Não Funcionais

| Categoria | Requisito | Validação |
| :--- | :--- | :--- |
| **Usabilidade** | Navegação clara e intuitiva | Teste com usuários por cada jornada principal. |
| **Desempenho** | Respostas da interface sem travamentos perceptíveis | Verificação por Lighthouse e testes manuais. |
| **Acessibilidade** | Compatibilidade com teclado e tecnologias assistivas | Auditoria Axe/WCAG 2.1 AA. |
| **Disponibilidade** | Falha de API não impede o uso essencial | Teste da tabela FIPE e ViaCEP em modo manual. |
| **Persistência** | Dados locais não podem ser perdidos ao navegar ou atualizar | Recarregamento das páginas com dados cadastrados. |
| **Compatibilidade** | Funcionamento nos navegadores modernos | Teste em Chrome, Edge e Firefox atuais. |
| **Segurança** | Dados sensíveis não devem ser enviados a serviços externos sem necessidade | Revisão de armazenamento e requisições. |

---

## 📊 Métricas de Sucesso

| Métrica | Meta |
| :--- | :--- |
| NPS | Acima de 85 |
| Taxa de recorrência | 40% dos veículos com 2 ou mais serviços |
| Ticket médio | Evolução mensal positiva |
| Participação de PPF/Vitrificação | Acompanhar participação no faturamento |

---

## 🔗 Repositórios Relacionados

- [PK Estética Automotiva](https://github.com/joaopedroduarteborges/pk-estetica-automotiva)
- [Engenharia de Requisitos 2026.2](https://github.com/joaopedroduarteborges/Engenharia_De_Requisitos_2026_2)

## Alunos Responsáveis
Lucas De Oliveira Andrade <br>
Lucas Martins Barreto <br>
Yuri Marques <br>
João Pedro Duarte <br>
Henrique Mota <br>
Sara Rebeca 
