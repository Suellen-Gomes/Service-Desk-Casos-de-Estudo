### 2. Modelo para `chamados-resolvidos/template-chamado.md`

Use este formato para cada caso relevante que você resolver no simulador (salvando como `ticket-01-nome-do-problema.md`, `ticket-02-...`):

```markdown
# Ticket #001 – [Título resumido do incidente]

## Informações Gerais
- **Categoria:** [Ex.: Rede e Conectividade / Hardware / Software / Acesso e Permissões]
- **Prioridade / SLA:** [Ex.: Alta – Resolução em até 4h]
- **Nível de Atendimento:** [N1 / Escalado para N2]
- **Status:** Resolvido

---

## 1. Relato do Usuário (Sintoma)
> Descreva como o usuário reportou o problema inicialmente.

## 2. Triagem e Perguntas de Sondagem
- O problema afeta apenas um usuário ou toda a equipe/setor?
- Quando a falha começou a ocorrer? Houve alguma alteração recente (atualização, troca de equipamento, mudança de senha)?
- Mensagens de erro exibidas na tela: `[informar mensagem ou código]`

## 3. Diagnóstico e Testes Realizados
1. [Ex.: Verificação de status físico e lógico da interface de rede.]
2. [Ex.: Teste de conectividade via linha de comando (`ping`, `ipconfig` / `ip a`).]
3. [Ex.: Validação de permissões ou serviços em execução.]

## 4. Causa Raiz
Explicação objetiva do que estava causando a falha.

## 5. Solução Aplicada
Passo a passo exato executado para restabelecer o serviço:
1. Passo 1...
2. Passo 2...
3. Validação junto ao usuário confirmando a normalização.

## 6. Orientação Preventiva
Recomendação passada ao usuário para evitar a recorrência do chamado.