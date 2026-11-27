# Playbook: Checklist de Triagem Inicial (Suporte N1)

## Objetivo
Padronizar o levantamento inicial de informações para isolar a causa raiz rapidamente e evitar escalonamentos indevidos.

## 1. Identificação e Escopo
- [ ] Quem é o usuário afetado e qual o departamento?
- [ ] O problema afeta apenas uma máquina/usuário ou todo o setor/empresa?
- [ ] O usuário está trabalhando presencialmente ou remoto (VPN)?

## 2. Histórico Recente
- [ ] Quando o problema começou?
- [ ] Funcionava normalmente antes?
- [ ] Houve alguma alteração recente (troca de senha, atualização do Windows, queda de energia/internet, troca de equipamento)?

## 3. Evidências
- [ ] Qual a mensagem ou código exato de erro exibido na tela?
- [ ] O erro ocorre em um programa específico ou no sistema inteiro?

## 4. Critérios para Escalonamento (N1 -> N2)
Escalar o chamado para Nível 2 quando:
- Múltiplos usuários reportarem a mesma falha simultaneamente (indício de queda de servidor, switch ou link principal).
- A resolução exigir permissões administrativas em servidores, Active Directory avançado ou firewall.
- Todos os testes locais básicos (rede, cache, reinicialização e permissões de perfil) já foram executados sem sucesso.