# Ticket #001 – Falha de Conexão VPN e Remapeamento de Servidor de Arquivos

## Informações Gerais
- **Título:** A VPN desconectou e não reconecta
- **Solicitante:** Felipe Vasquez (`fvasquez@servicedesk-simulator.com`)
- **Departamento:** Recursos Humanos (RH)
- **Localização:** Remoto (Trabalho em casa)
- **Contato:** Ramal 3270
- **Categoria:** Rede e Conectividade / Acesso Remoto (VPN) e Compartilhamento de Arquivos
- **Prioridade / SLA:** Alta (usuário remoto sem acesso aos recursos internos do setor)
- **Nível de Atendimento:** N1
- **Status:** Resolvido

---

## 1. Relato do Usuário e Impacto nos Negócios
> **Descrição do problema:** "A VPN desconectou e não reconecta."  
> **Impacto nos negócios:** "Estou trabalhando remotamente e perdi a conexão VPN. Não consigo acessar nenhum recurso interno."

---

## 2. Triagem e Diagnóstico Inicial (N1)
1. **Acesso Remoto:** Estabelecida sessão de acesso remoto na estação de trabalho do usuário para inspeção direta do ambiente.
2. **Análise do Cliente VPN:** Ao abrir o aplicativo **Cliente VPN**, constatou-se que a conexão não era concluída e o sistema exibia uma instrução orientando a limpar o cache DNS via terminal e reiniciar o equipamento.
3. **Verificação Pós-Reconexão:** Após o restabelecimento da conexão VPN, o usuário ainda relatava indisponibilidade de acesso aos recursos internos. Ao inspecionar o **Explorador de Arquivos > Meu PC**, identificou-se que a unidade de rede referente ao servidor de arquivos do departamento de Recursos Humanos não estava mapeada.

---

## 3. Causa Raiz
Dupla ocorrência decorrente da queda de conexão:
1. **Cache DNS corrompido/desatualizado**, impedindo a resolução de endereço e o fechamento do túnel no aplicativo **Cliente VPN**.
2. **Perda do mapeamento da unidade de rede** no perfil do Windows após a queda abrupta da sessão VPN, bloqueando o acesso direto ao servidor de arquivos departamental mesmo após o túnel ser restabelecido.

---

## 4. Solução Aplicada (Passo a Passo)
1. **Limpeza de Cache DNS:**
   - Aberto o terminal (Prompt de Comando) na máquina do cliente.
   - Executado o comando:
     ```cmd
     ipconfig /flushdns
     ```
2. **Reinicialização e Reconexão VPN:**
   - Reiniciado o computador do cliente para aplicar a limpeza de rede e redefinir os serviços locais.
   - Aberto novamente o aplicativo **Cliente VPN** e confirmada a conexão ativa com a rede corporativa.
3. **Remapeamento do Servidor de Arquivos:**
   - Acessado o **Explorador de Arquivos** na seção **Meu PC**.
   - Adicionado manualmente o caminho de rede (`UNC`) do servidor de arquivos do departamento de Recursos Humanos.
4. **Validação:**
   - Com a VPN conectada, testado o acesso às pastas compartilhadas do departamento e confirmado com o solicitante Felipe Vasquez o retorno completo das operações.

---

## 5. Orientação Preventiva
- Orientado o usuário a aguardar a estabilização da internet doméstica antes de reconectar o **Cliente VPN** em caso de oscilações.
- Caso o túnel VPN volte a conectar mas as pastas do setor não apareçam em **Meu PC**, verificar o mapeamento de rede antes de abrir novo incidente crítico.