# Análise de um incidente real: o ataque à C&M Software

> Estudo feito no curso "Cibersegurança: princípios, riscos e pensamento de
> segurança", da Alura, a partir de informações públicas sobre o caso.

## Resumo executivo

Em 2025, criminosos usaram acessos legítimos ligados à C&M Software, que conecta instituições ao Sistema de Pagamentos Brasileiro, para desviar centenas de milhões de reais de contas reserva. Falharam o controle sobre acessos privilegiados e a detecção de transações anômalas. Recomendo gestão de acesso privilegiado, bloqueio automático de operações atípicas e governança de fornecedores.

## Contexto

Caso ainda sujeito a apuração. Objetivo: entender como um acesso válido permitiu a fraude e quais controles reduziriam o risco.

## Linha do tempo

| Data (2025) | Evento, segundo as investigações e a imprensa |
|---|---|
| Março | Um funcionário da C&M é abordado por criminosos |
| Maio | O funcionário recebe instruções para executar comandos |
| 30/06 | Transferências indevidas de madrugada; uma instituição afetada alerta a C&M |
| Início de julho | O caso vem a público e o Banco Central desconecta a C&M |
| 03/07 | Prisão do funcionário; retomada parcial das operações da C&M |
| 31/10 | Segunda fase de operação da Polícia Federal, com 21 prisões; desvio estimado em mais de R$ 813 milhões |

## Achados

### Ativos e propriedades afetados

Contas reserva, credenciais e o serviço de conexão ao SPB. **Integridade:** ordens fraudulentas foram processadas como legítimas. **Confidencialidade:** o acesso foi entregue a terceiros. **Disponibilidade:** instituições ficaram temporariamente sem Pix após a desconexão.

### Agente de ameaça e motivação

Grupo criminoso com motivação financeira, apoiado por um insider pago. A C&M declarou que foram usadas credenciais de clientes; a polícia apontou também o acesso cedido pelo funcionário.

### Como aconteceu

1. Compra do acesso de um insider: **Acquire Access (T1650)**.
2. Uso de credenciais verdadeiras: **Valid Accounts (T1078)**.
3. Chegada às instituições por um fornecedor confiável: **Trusted Relationship (T1199)**.
4. Desvio do dinheiro: **Financial Theft (T1657)**.

![Técnicas do caso C&M mapeadas no MITRE ATT&CK](attack-matriz.png)

### O que falhou

Autenticar não basta quando quem tem o acesso colabora com o crime. Faltaram limites sobre o que cada identidade podia fazer e alerta rápido para volume e horário fora do padrão. Não há um CVE a corrigir porque o caso explorou pessoas, acessos e processos, e não uma falha de software divulgada.

## Recomendações

1. **Acesso privilegiado (Proteger):** menor privilégio, cofre de credenciais e chaves, acesso temporário, dupla aprovação e gravação de sessões. Vem primeiro porque limita o que um único insider consegue fazer.
2. **Monitoramento de transações (Detectar):** limites por valor, volume e horário, com bloqueio automático. Reduz o prejuízo quando a prevenção falha.
3. **Gestão de fornecedores (Governar):** requisitos de segurança em contrato, auditorias e plano conjunto de desconexão.

**Aprovação do investimento:** diretoria, com apoio do CISO e da área de riscos.

## Decisões e o que deu errado

Coloquei a gestão de acesso privilegiado em primeiro lugar, e não o MFA. MFA confirma quem está entrando, mas não impede que o próprio dono do acesso aprove o segundo fator e o entregue a criminosos. Neste caso, o que reduz o risco é limitar o que uma única pessoa consegue fazer e detectar rápido o que sai do padrão. O MFA continua necessário, só não basta.

Usei IA para pesquisar fontes públicas e redigir o rascunho. As fontes estão listadas em Referências.

## Minha extensão

Propus um controle para cada função do NIST CSF 2.0:

| Função | Controle no caso C&M |
|---|---|
| Governar | Definir responsável pelo risco de fornecedores e insiders |
| Identificar | Inventariar identidades, chaves e integrações com o SPB |
| Proteger | PAM com dupla aprovação |
| Detectar | Alertas no SIEM para transações e acessos atípicos |
| Responder | Playbook para suspender credenciais e isolar a integração |
| Recuperar | Reconciliar transações e reconectar de forma gradual, com validação |

O que aprendi: nenhum controle isolado cobre um insider. Prevenção, detecção e resposta precisam funcionar juntas.

## Referências

- [CNN Brasil: operação da PF e prisões](https://www.cnnbrasil.com.br/nacional/brasil/pf-prende-21-pessoas-responsaveis-por-ataque-hacker-que-afetou-pix/)
- [LACNIC: análise do ataque, com linha do tempo](https://blog.lacnic.net/wp-content/uploads/2025/08/ataque-bilionaario-ao-sistema-financeiro.pdf)
- [Metrópoles: aliciamento e prisão](https://www.metropoles.com/sao-paulo/ataque-hacker-insider-preso-bar)
- MITRE ATT&CK: [T1650](https://attack.mitre.org/techniques/T1650/), [T1078](https://attack.mitre.org/techniques/T1078/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1657](https://attack.mitre.org/techniques/T1657/)
- [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29)



# Portfólio de cibersegurança — Miguel Petená

## Sobre mim

Estudante de Tecnologia em Segurança da Informação na FATEC São Caetano do Sul, com experiência de estágio em IAM e SOC. Meu interesse hoje é em gestão de identidades e detecção de incidentes.

## Peças

| Peça | O que mostra | Habilidades |
|---|---|---|
| [Análise de um incidente real: o ataque à C&M Software](01-analise-incidente-cm/) | Análise de incidente, mapeamento no MITRE ATT&CK e recomendações de controles | Tríade CIA, MITRE ATT&CK, NIST CSF 2.0, gestão de riscos |

## Como ler este portfólio

As peças foram feitas como estudo, a partir de informações públicas e de cenários fictícios. Nenhuma envolve sistemas de terceiros sem autorização.

## Contato

[LinkedIn](https://www.linkedin.com/in/miguel-peten%C3%A1-1315012b3)


