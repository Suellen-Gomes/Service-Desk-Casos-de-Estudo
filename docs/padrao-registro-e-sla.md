# Padrão de Registro, Classificação e SLA (Service Desk)

Este documento define os critérios adotados neste repositório para categorização, priorização, prazos de atendimento (SLA), escalonamento e encerramento dos chamados técnicos.

---

## 1. Classificação por Tipo de Demanda
- **Incidente:** Interrupção não planejada ou redução na qualidade de um serviço de TI que o usuário já utilizava (ex.: VPN desconectada, sistema fora do ar, sem acesso à internet).
- **Requisição de Serviço:** Solicitação padrão de um usuário para algo novo ou alteração planejada (ex.: criação de conta, liberação de acesso a pasta, instalação de software homologado).

---

## 2. Matriz de Priorização (Impacto × Urgência) e SLA

A prioridade de cada chamado é definida cruzando o **Impacto** (quantas pessoas ou processos críticos são afetados) com a **Urgência** (quão rápido o negócio precisa da solução):

| Prioridade | Critério de Classificação | Tempo de 1ª Resposta | Tempo Alvo de Resolução (SLA) | Exemplo Prático |
| :--- | :--- | :--- | :--- | :--- |
| **Crítica (P1)** | Parada total de setor, servidor ou serviço essencial; múltiplos usuários bloqueados sem alternativa. | Até 15 min | Até 2 horas | Queda geral da VPN corporativa ou servidor de arquivos inacessível para toda a empresa. |
| **Alta (P2)** | Usuário único totalmente bloqueado para trabalhar ou processo crítico afetado sem contorno imediato. | Até 30 min | Até 4 horas | Usuário remoto sem acesso à VPN e às pastas do setor. |
| **Média (P3)** | Degradação parcial de desempenho ou falha em recurso não crítico; existe contorno temporário. | Até 2 horas | Até 8 horas (1 dia útil) | Lentidão pontual em estação de trabalho ou erro em impressora secundária. |
| **Baixa (P4)** | Dúvidas operacionais, orientações de uso ou requisições sem impacto imediato na rotina. | Até 4 horas | Até 24 horas (3 dias úteis) | Solicitação de ajuste de preferência ou dúvida sobre funcionalidade de sistema. |

---

## 3. Ciclo de Vida e Status do Chamado
- **Aberto (Novo):** Ticket registrado, aguardando início da triagem pelo analista N1.
- **Em Atendimento:** Analista N1 realizando contato, diagnóstico e testes na estação ou ambiente do usuário.
- **Pendente / Aguardando Usuário:** Atendimento pausado aguardando retorno, disponibilidade de acesso remoto ou confirmação do solicitante.
- **Escalado (N2):** Incidente transferido para o Nível 2 (Infraestrutura, Redes, Sistemas ou Segurança) acompanhado do histórico de testes já executados.
- **Resolvido:** Solução aplicada e validada junto ao solicitante, com registro da causa raiz e orientação preventiva.

---

## 4. Regras de Escalonamento (N1 → N2)
Um chamado só deve ser escalonado para o Nível 2 após o cumprimento do checklist básico de N1 e quando se enquadrar em pelo menos um dos cenários abaixo:
1. **Abrangência:** Evidência de que a falha afeta múltiplos usuários ou a infraestrutura central (switch, roteador, servidor, AD).
2. **Privilégio de Acesso:** A correção exige permissões administrativas em servidores, firewall ou banco de dados de produção.
3. **Esgotamento de Diagnóstico N1:** Todos os procedimentos locais (rede, cache, serviços, reinicialização e permissões de perfil) foram testados e documentados sem sucesso.

---

## 5. Checklist de Qualidade Antes do Encerramento
Nenhum chamado deve ser encerrado sem conter:
- [ ] Descrição clara do sintoma reportado e do impacto no negócio.
- [ ] Registro objetivo dos testes e comandos executados durante o diagnóstico.
- [ ] Identificação da **Causa Raiz** (o que provocou o problema).
- [ ] Passo a passo da **Solução Aplicada** (para alimentar a Base de Conhecimento).
- [ ] Confirmação explícita do usuário de que o serviço voltou a funcionar.