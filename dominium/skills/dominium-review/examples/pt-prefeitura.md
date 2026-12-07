# Exemplo (PT): prefeitura que quer resumir processos com um chatbot

## Pedido

> Sou da TI de uma prefeitura de 400 mil habitantes. Os servidores da Secretaria de Assistência Social já estão
> usando chatbot pelo celular para resumir processos de benefício (com CPF, renda e laudo médico). O prefeito quer
> oficializar e ainda pôr um robô no WhatsApp para o cidadão saber a situação do pedido. Temos contrato com uma
> nuvem e um sistema de processos próprio. Dá para seguir?

## Perguntas que a skill faz antes (numa mensagem só)

1. O chatbot que os servidores usam é conta pessoal ou um plano contratado pela prefeitura?
2. O robô do WhatsApp só consulta a situação ou também altera o pedido?
3. O sistema de processos registra quem consultou o quê? Existe ambiente de teste?
4. Há uma lista de classes de dados (público, interno, pessoal, sigiloso) aprovada?

Resposta do usuário: contas pessoais; o robô só consulta; o sistema registra acesso de pessoas, não de robôs; não há
ambiente de teste; não há lista de classes.

## Relatório (resumido)

### Revisão Dominium: Assistência Social
06/12/2026 · escopo: resumo de processos, robô de consulta no WhatsApp

**1. Veredito**

| Uso | Dado mais sensível | Rota hoje | Veredito | Base | Por quê, em uma linha |
|---|---|---|---|---|---|
| Resumo de processos | pessoal e de saúde | R4 contas pessoais | NÃO SEGUE | desenho | laudo e CPF saem por rota sem contrato nem barreira |
| Robô de situação do pedido | pessoal (CPF) | ainda não existe | SEGUE COM CONDIÇÕES | prova | só lê e nem precisa de modelo; falta trilha de robô e confirmação de identidade |

**2. Placar** (itens que mais pesam)

| Domínio | Item | Nota | Prova |
|---|---|---|---|
| A. Saída de dados | A1 Retenção e treino | 0 | não comprovado: contas pessoais, sem contrato |
| | A3 Sem rotas paralelas | 0 | o uso pelo celular é a rota principal |
| | A4 Classes definidas | 0 | não há lista aprovada |
| B. Necessidade e rota | B1 Precisa de modelo | 2 | resumo de laudo precisa; a consulta de situação **não** precisa |
| E. Controle | E1 Permissão por cargo | 1 | regras existem para pessoas, não para robôs |
| | E2 Trilha completa | 1 | registra pessoas; robôs ficam fora |

Médias: A 0,3 · B 1,3 · C não avaliado · D 0,5 · E 0,8

**3. Onde o controle se perde**
1. **Laudos e CPF em contas pessoais**: dado de saúde de cidadãos sai sem contrato, sem registro e sem como apagar.
   Prova: o próprio pedido. Isso também é ponto de LGPD para o jurídico.
2. **Robôs sem trilha**: se um robô consultar o sistema, ninguém saberá depois o que ele leu.
3. **O saber fica com o fornecedor**: os bons resumos feitos hoje não ficam guardados em lugar nenhum da prefeitura.

**4. Rotas**

| Uso | Precisa de modelo? | Classe | Rota recomendada | O que se perde |
|---|---|---|---|---|
| Situação do pedido | **Não**: é uma consulta ao banco com resposta pronta | pessoal | software comum, dentro da nuvem contratada | nada |
| Resumo de processos | Sim | pessoal e saúde | R3 com cláusula de não retenção cobrindo registros, ou R2 com modelo aberto | R2 custa mais e exige equipe |

**5. Plano**

| Quando | Ação | Responsável | Fecha |
|---|---|---|---|
| 30 dias | Comunicado proibindo dados de cidadão em contas pessoais e oferta de uma ferramenta oficial no lugar | Secretaria + TI | A3 |
| 30 dias | Lista de 4 classes de dados aprovada por portaria | Controladoria | A4 |
| 90 dias | Contrato de IA com cláusulas da seção 6; resumos guardados no sistema de processos, com nota do servidor | TI + Jurídico | A1, A2, D3 |
| 90 dias | Robô de situação como consulta comum, com registro por robô e confirmação de identidade | TI | B1, E2 |
| 180 dias | Conjunto de 200 processos reais anonimizados com resumo correto, para comparar modelos antes de trocar | TI | D2 |

**6. Perguntas para cada fornecedor**: as quatro do modelo, mais: os registros de segurança guardam trechos do texto?

**7. Não avaliado**: onde fica a nuvem (C1 a C3); segurança do WhatsApp; leitura final da LGPD pelo jurídico.
