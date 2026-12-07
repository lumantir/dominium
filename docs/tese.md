# Quem é dono da sua IA

### Cinco coisas que uma instituição precisa manter nas próprias mãos ao adotar IA, e como conferir cada uma

*Lumantir · texto de proposta · 7 de dezembro de 2026*

---

## 1. A pergunta que chega tarde

Quase toda instituição começa a usar IA do mesmo jeito. Alguém de um setor descobre que um modelo resume um documento
ou rascunha uma resposta em segundos. Os colegas copiam o hábito. Vem um piloto, depois um contrato, depois um agente
que faz mais do que rascunhar. Meses depois, alguém do jurídico, da segurança ou da auditoria faz a pergunta que
ninguém fez no começo: se quiséssemos parar, trocar de fornecedor ou provar o que o sistema fez na terça passada,
conseguiríamos?

Muitas vezes a resposta honesta é não, porque cada passo era pequeno e razoável sozinho. Os comandos foram escritos em cima de recursos de um único fornecedor. As correções que a equipe fez nas
respostas nunca foram guardadas em nenhum lugar da instituição. O agente ganhou uma conta de administrador porque era
mais rápido. Ninguém registrou o que o modelo leu antes de agir.

O Dominium é uma skill para o Claude, publicada pela Lumantir, que faz essa pergunta tardia logo no início. Ela lê um
plano de IA, um piloto, uma proposta de fornecedor, uma política ou o fluxo de um agente e mostra onde a instituição
perde o controle do que mais importa. Este texto explica a ideia, as regras e os limites dela.

## 2. A tese

> **Modelos mudam rápido e são fáceis de trocar. O que a instituição sabe sobre si mesma, não.**

O modelo que lidera hoje pode ficar para trás no ano que vem. Tudo bem, desde que a instituição consiga se mudar. O
que não se substitui é o material da própria instituição: seus registros, suas decisões, o jeito como sua equipe
corrige e melhora o sistema, e a confiança dos cidadãos, pacientes ou clientes cujos dados ela guarda.

Por isso, a pergunta certa sobre qualquer adoção de IA não é "qual modelo é melhor?", e sim "de quem é o resultado?".
Dividimos essa pergunta em cinco coisas que a instituição precisa manter nas próprias mãos.

## 3. As cinco coisas

**1. Dados: o que sai.** Todo pedido a um modelo de fora leva alguma coisa junto. A parte óbvia é o texto enviado e a
resposta. A parte menos óbvia é tudo o que deriva deles: registros, resultados de filtros de segurança, cópias em
cache, vetores, dados de uso, filas de revisão humana. Isso pode durar mais que o próprio pedido. E o maior vazamento
muitas vezes nem está em contrato nenhum: são servidores e funcionários colando trabalho em contas pessoais no
celular, porque a ferramenta oficial é mais lenta ou não existe.

**2. Rota: precisa de modelo, e qual combina.** Antes de escolher fornecedor, vale perguntar se a tarefa precisa de
modelo. Saber a situação de um pedido é uma consulta ao banco. Detectar uma entrega atrasada é uma regra. Nenhuma das
duas precisa de modelo, então nenhuma precisa mandar nada para fora. Para as tarefas que precisam, a rota deve
acompanhar a sensibilidade do dado. O Dominium usa uma escada de quatro rotas:

- **R1, máquinas próprias e isoladas.** Nada sai. Para trabalho sigiloso ou classificado e para o saber central da
  instituição.
- **R2, máquinas alugadas com prova de hardware.** O chip comprova que o trabalho rodou lacrado, fora do alcance de
  quem opera a máquina. Para trabalho sensível quando a instituição não tem máquinas próprias.
- **R3, fornecedor com contrato de não retenção.** Apoiada numa promessa, não numa barreira. Para dado interno e
  pessoal do dia a dia, de preferência tirando nomes e números de documento antes de qualquer coisa sair.
- **R4, serviço padrão ou de consumo.** Parta do princípio de que tudo é visto e guardado. Só para informação pública.

**3. Máquina: onde roda.** A instituição precisa saber quem opera a computação, em que país, e quem tem acesso. Para
dado sensível, a garantia deve ser estrutural, não só escrita. Uma cláusula dizendo que o operador não lê os dados é
promessa. Um hardware que impede a leitura é prova. O plano também precisa resistir a uma regra de exportação, uma
sanção, uma queda ou uma mudança de política no país onde a computação fica.

**4. Saída: a capacidade de ir embora.** Duas coisas decidem se a instituição consegue trocar de fornecedor. A
primeira é técnica: se comandos, ferramentas e dados foram montados sobre recursos próprios de um fornecedor, mudar é
refazer tudo, e não sobra poder de negociação na renovação. Uma camada fina, controlada pela instituição, entre seus
sistemas e qualquer modelo, transforma uma mudança de meses numa mudança de dias. Um conjunto de casos reais com a
resposta certa conhecida permite comparar modelos antes de trocar, em vez de chutar. A segunda é sobre conhecimento.
Quando a equipe corrige uma resposta, dá nota a um rascunho ou acrescenta um exemplo, está ensinando o sistema. Se
essas correções ficam só dentro do produto de um fornecedor, a instituição pagou o próprio pessoal para melhorar o
patrimônio de outra empresa.

**5. Controle: o que o agente pode fazer, e como desfazer.** Quando o modelo passa a agir (gravar num sistema, enviar
uma mensagem, mudar um registro), quatro controles importam. As permissões dele devem vir da mesma fonte que as
permissões da equipe, iguais às do cargo em nome do qual ele age, e não de uma lista à parte ou de uma conta de
administrador. Cada ação deve deixar trilha completa: quem disparou, a entrada exata, o modelo e a versão, os dados
lidos e o que mudou, num registro que não se pode editar. As mudanças devem cair primeiro numa cópia de teste ou num
ramo dos dados e só chegar à produção depois de uma conferência, para poderem ser desfeitas. E decisões, casos e
resultados devem ficar numa camada estruturada da instituição, que qualquer modelo futuro consiga ler. Comando escrito não
guarda conhecimento.

## 4. Por que promessa vale menos que barreira

Boa parte da governança de IA hoje se apoia em contratos: o fornecedor promete não guardar os dados, não treinar com
eles, não deixar sua equipe ler. Essas promessas importam, e a instituição deve pedi-las por escrito. Mas não são a
mesma coisa que uma barreira técnica.

Uma promessa pode mudar por aviso na renovação. Depende de sistemas e pessoas que a instituição nunca vai ver.
Costuma cobrir o "conteúdo" e dizer pouco sobre os registros e dados derivados em volta dele. Uma ordem judicial em
outro país pode passar por cima dela. Uma barreira funciona quer alguém cumpra a palavra, quer não: um filtro que tira
identificadores antes de o dado sair, uma máquina que nunca se conecta para fora, uma conta de agente que
simplesmente não alcança a tabela da folha de pagamento.

O Dominium pontua as duas coisas separadamente. Cada um dos 18 itens vai de 0 a 3. Uma política, uma cláusula ou um
slide vale no máximo 1. Uma barreira técnica vale 2. Uma barreira que cobre todas as rotas e foi testada ou auditada
vale 3. Cada nota cita a prova e a marca como **contrato** ou **garantido**.

## 5. Por que "não comprovado" vale zero

Quando a skill não sabe algo, ela não supõe o melhor. Uma política de retenção desconhecida, uma reversão nunca
testada, um registro que ninguém abriu: cada um recebe 0 e a marca "não comprovado".

Parece duro, e é de propósito. As falhas que dão problema são justamente as que ninguém conferiu. O zero para "não
comprovado" ainda tem um efeito útil: transforma a revisão numa lista de provas a buscar. Quando chega a cláusula ou o
resultado do teste, a nota sobe e o veredito muda junto.

## 6. Um veredito por uso, com a sua base

Instituições raramente adotam "a IA" inteira. Adotam usos específicos: resumir processos, rascunhar respostas, mudar
horários de entrega. Cada uso envolve dados e riscos diferentes, por isso o Dominium dá a cada um o seu veredito,
aplicando portões em ordem:

- **Não segue.** Dado pessoal, sigiloso ou classificado sem prova sobre retenção, dados derivados ou uso paralelo; ou
  qualquer coisa além de dado público na R4; ou dado sigiloso na R3 ou na R4.
- **Só com aprovação humana.** A IA age (grava, envia, paga, decide sobre uma pessoa) e suas permissões, trilha ou
  reversão ainda não são garantidas. Ela pode ler e rascunhar; uma pessoa nomeada aprova cada ação dentro do sistema.
- **Segue com condições.** Algum item relevante ainda está abaixo de 2. Cada condição ganha um responsável e uma data.
- **Segue.** Todos os itens relevantes estão garantidos.

Cada veredito também diz a sua **base**. Base em **prova** quer dizer que um item falhou porque nada foi mostrado;
vira "segue com condições" quando a prova chega, e o relatório diz qual. Base em **desenho** quer dizer que o próprio
plano é inseguro, e nenhum documento resolve. A diferença diz a quem lê se o próximo passo é juntar papel ou mudar o
plano.

## 7. Proporção

Nem toda tarefa precisa da rota mais forte. Um comunicado público pode ser rascunhado em qualquer modelo. Traduzir um
edital público não exige máquina própria. Exigir o controle mais pesado em tudo gasta dinheiro e empurra a equipe para as
ferramentas paralelas.

Por isso a skill recomenda o controle mais barato que fecha a falha para aquele grau de sensibilidade, e diz o que se
perde: capacidade, custo ou esforço. O investimento vai para onde o dado ou o saber tem valor. É também por isso que a
primeira pergunta de rota é se precisa de modelo. O controle mais barato muitas vezes é uma consulta ao banco que
nunca sai do prédio.

## 8. Como a skill trabalha

1. **Entrada.** Lê o que o usuário mandou e, se faltar algo essencial, faz no máximo seis perguntas curtas numa única
   mensagem: os usos, as classes de dados, os fornecedores e como são acessados, o que dizem os termos, onde roda, e o
   que já existe de permissões, registros, testes e reversão. Se o usuário quiser a resposta na hora, ela segue e
   marca tudo o que é desconhecido como não comprovado.
2. **Notas.** Pontua os 18 itens, em cinco domínios, cada um com a sua prova.
3. **Portões.** Aplica os portões para dar a cada uso um veredito e uma base.
4. **Rotas.** Para cada uso, pergunta se precisa de modelo e escolhe a rota de menor risco na escada que ainda resolve.
5. **Relatório.** Escreve a tabela de vereditos, o placar, as três a cinco piores perdas de controle, a tabela de
   rotas, um plano de 30, 90 e 180 dias com um responsável por ação, e as perguntas para cada fornecedor, feitas para
   obter a cláusula e não um "sim".

Responde em português ou inglês, conforme o usuário.

## 9. Dois casos ilustrativos

Os casos abaixo foram inventados para mostrar o método. Não descrevem nenhuma instituição real.

**Uma rede de hospitais sugerindo códigos de faturamento.** Uma rede hospitalar quer que um modelo leia resumos de
alta e sugira códigos de faturamento, que os codificadores depois confirmam. Os resumos trazem diagnósticos, nomes e
números de prontuário. Alguns codificadores já colam resumos numa conta pessoal de chat para ganhar tempo. A revisão
encontra dois usos. O hábito atual não segue, por desenho: dado de saúde na R4, sem contrato e sem barreira. A
ferramenta oficial segue com condições: ela só sugere, e o sistema de faturamento trava até o codificador confirmar,
então não age sozinha. As condições são uma cláusula de não retenção que cubra registros e dados derivados, um filtro
que tire nomes e números de prontuário antes de qualquer coisa sair, e a gravação de cada sugestão aceita ou recusada
no banco da própria rede. As correções dos codificadores são o material de treino mais valioso da rede e não devem
morar só dentro do produto de um fornecedor.

**Um agente de logística mudando horários de entrega.** Uma empresa de logística montou um agente sobre a API de um
fornecedor. Ele lê as entregas atrasadas, manda e-mail aos clientes e muda o horário de entrega no sistema de
planejamento. Usa uma conta de administrador. Só o e-mail final fica registrado. Os horários mudam direto na produção.
O veredito é só com aprovação humana, por desenho: o agente age, mas ninguém consegue reconstruir o que ele viu, ele
alcança muito mais do que um despachante e suas mudanças não têm volta. A tabela de rotas mostra que detectar atraso
não precisa de modelo nenhum. O plano de 30 dias dá ao agente o cargo de despachante, põe cada mudança de horário
atrás de uma aprovação de um clique e começa um registro que só aceita acréscimos. O plano de 90 dias leva comandos e
ferramentas para uma camada da própria empresa e monta um conjunto de teste com casos passados.

## 10. O que isto não faz

- **Não é parecer jurídico.** Contratos e leis de privacidade variam por país e por setor. A skill aponta esses
  pontos para o jurídico da instituição e não os interpreta como palavra final.
- **Não afirma nada sobre fornecedores de memória.** Termos mudam. A skill diz qual cláusula procurar e como é uma boa resposta; quem lê a versão atual é o usuário.
- **Recomenda capacidades, não produtos.** Uma camada de abstração, um conjunto de teste, um registro só de acréscimo.
  Não cita marca e não vende nada.
- **Uma revisão é uma foto.** Reflete o que foi mostrado naquele dia. Um fornecedor novo, uma permissão nova para um
  agente ou um contrato alterado podem mudar um veredito, então a revisão deve ser refeita quando o plano muda.
- **Depende do que lhe contam.** A skill não inspeciona rede nem lê contrato que não recebeu.

## 11. Do diagnóstico ao remédio

O Dominium é um diagnóstico. Diz onde o controle vaza, quão grave é cada vazamento e qual a correção mais barata. Para
a primeira das cinco coisas, o que sai, a Lumantir também constrói um remédio: o **VelumOS**, uma camada aberta que
troca identificadores por códigos antes de qualquer coisa sair, roda a análise sobre os registros reais onde eles
estão e devolve os nomes só na tela da própria pessoa. A primeira versão roda no navegador; a tese e a arquitetura dele
estão num texto à parte.

Os dois foram pensados para trabalhar juntos. Uma revisão do Dominium que encontra dado pessoal na R3 sem remoção de
identificadores aponta para o tipo de controle que o VelumOS oferece. Uma instalação do VelumOS é o tipo de prova que
leva uma nota do Dominium de 1 para 2.

## 12. Diga onde ele falha

Esta é uma primeira versão. Os 18 itens, os portões e a escada de rotas são o nosso melhor julgamento hoje, e vão
melhorar com o uso. Se você cuida de IA, dados, segurança ou auditoria numa empresa ou num órgão público e testar o
Dominium num plano real, queremos saber onde o veredito pareceu errado, que item faltou e que pergunta você gostaria
que ele tivesse feito.

---

*Lumantir · lumantir.com · contact@lumantir.com · Apoie o trabalho: https://lumantir.com/apoiar/*
