# Ticket #002 - Travamento de Spooler de Impressão

## Informações Gerais

- **Título:** Trabalhos presos na fila de impressão 
- **Solicitante:**  Theo Bergstrom (`tbergstrom@servicedesk-simulator.com`)
- **Departamento:** Engenharia
- **Localização:** Escritório (2º Andar)
- **Contato:** Ramal 6315
- **Categoria:** Hardware e Periféricos / Serviços Windows (Impressão) 
- **Prioridade/ SLA:** Médio (estação individual impossibilitada de imprimir)
- **Nível de Atendimento:** N1
- **Status:** Resolvido

---

## 1. Relato do Usuário e Impacto nos Negócios
> **Descrição do problema:** "Os Trabalhos de impressão ficam na fila e nunca são impressos"
> **Impacto nos negócios:** "Não consigo imprimir nada nesta máquina"

---

## 2. Triagem e Diagnóstico Inicial (N1)
1. **Acesso Remoto e Verificação de Dispositivos:** Estabelecida sessão de acesso remoto na máquina do usuário. Ao acessar **Configurações > Dispositivos**, constatou-se que não havia impressoras conectadas na sessão, sendo adicionada a impressora do andar via protocolo TCP/IP.
2. **Análise de Rede e Mapeamento:** Após uma primeira impressão de teste sem sucesso, identificou-se que o aplicativo **Cliente VPN** estava desconectado e a unidade de rede do servidor departamental não estava mapeada no **Explorador de Arquivos**. Ambos foram restabelecidos, porém a falha de impressão persistiu.
3. **Inspeção de Serviços do Sistema:** Acessado o menu **Iniciar > Serviços** e filtrado por **Spooler de Impressão**, observando que a coluna *Status* estava em branco. Ao consultar o serviço via Prompt de Comando (Administrador) com `sc query Spooler`, identificou-se o estado **`STOPPING`**.

---

## 3. Causa Raiz
Travamento do serviço nativo **Spooler de Impressão** (`spoolsv.exe`) no estado `STOPPING`. A retenção de documentos corrompidos na fila — preservados mesmo após a reinicialização da máquina — bloqueou a finalização adequada do serviço, impedindo o processamento de novas impressões ou a exclusão dos trabalhos pendentes.

---

## 4. Solução Aplicada (Passo a Passo)
1. **Restabelecimento de Impressora e Conectividade:**
   - Adicionada a impressora do andar via protocolo TCP/IP em **Configurações > Dispositivos**.
   - Conectado o aplicativo **Cliente VPN** e realizado o mapeamento manual da unidade departamental em **Este PC > Mais > Mapear unidade de rede**.
2. **Diagnóstico do Serviço via Terminal:**
   - Aberto o Prompt de Comando como Administrador e verificada a condição do serviço:
     ```cmd
     sc query Spooler
     ```
   - Confirmado o travamento no status `STOPPING`.
3. **Reinicialização do Serviço Spooler:**
   - Executado o comando para iniciar novamente o gerenciador de impressão:
     ```cmd
     sc start Spooler
     ```
4. **Validação:**
   - Confirmado o retorno do serviço ao status em execução (`RUNNING`), liberando a fila de impressão. Validado junto ao usuário que as impressões voltaram a funcionar normalmente.

---

## 5. Orientação Preventiva
- Em incidentes nos quais documentos permaneçam presos com status **"Excluindo"** mesmo após reiniciar o computador, priorizar a verificação do serviço **Spooler de Impressão** antes de reconfigurar portas de rede ou dispositivos.
- Evitar o envio repetido de múltiplos documentos enquanto a fila estiver travada, pois o acúmulo pode corromper o spooler local.