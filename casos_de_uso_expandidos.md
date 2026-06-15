# Engenharia de Software - Especificação de Casos de Uso

Este documento apresenta a expansão detalhada dos casos de uso prioritários para o **Sistema de Clima Organizacional do HRO / ALVF**, garantindo a rastreabilidade entre os objetivos de negócio e a futura implementação.

---

## UC01 - Planejar Campanha de Clima

* **Ator Principal:** Profissional de RH
* **Objetivo:** Configurar os parâmetros, o questionário e as datas para um novo ciclo de escuta organizacional no HRO / ALVF.
* **Gatilho:** O calendário institucional indica a necessidade de uma nova avaliação de clima organizacional.
* **Pré-condições:** O Profissional de RH deve estar autenticado no sistema com perfil de administrador.
* **Fluxo Principal (Caminho Feliz):**
  1. O Profissional de RH acessa o módulo de Gestão de Campanhas.
  2. O Sistema exibe a listagem de campanhas anteriores e a opção de criar uma nova.
  3. O Profissional de RH seleciona "Criar Nova Campanha".
  4. O Profissional de RH define o nome da campanha, período de vigência (data de início e fim) e o público-alvo (setores do organograma).
  5. O Profissional de RH vincula um questionário padrão existente ou cria novas perguntas.
  6. O Profissional de RH revisa as configurações e solicita a publicação.
  7. O Sistema valida as datas e a integridade do questionário.
  8. O Sistema registra a campanha e altera o status para "Agendada" ou "Aberta".
  9. O Sistema gera os links únicos ou tokens de acesso para distribuição.
* **Fluxos Alternativos:**
  * *5a. Salvar Rascunho:* Em qualquer etapa antes da publicação, o RH pode salvar o progresso. O sistema armazena a campanha com o status "Rascunho".
  * *4a. Duplicar Campanha Anterior:* O RH escolhe usar uma campanha passada como base. O sistema copia o questionário e os parâmetros, exigindo apenas a atualização das datas.
* **Exceções:**
  * *7a. Conflito de Período:* O Sistema detecta que já existe uma campanha ativa para o mesmo público-alvo no período selecionado. O Sistema exibe um alerta de erro e impede a publicação até que as datas sejam ajustadas.
* **Pós-condições:** O banco de dados relacional reflete a criação da campanha, que passa a ficar disponível para os colaboradores na data estipulada.

---

## UC02 - Responder Pesquisa de Clima Organizacional

* **Ator Principal:** Colaborador
* **Objetivo:** Permitir que o colaborador registre anonimamente suas percepções no ciclo de escuta organizacional.
* **Gatilho:** O colaborador acessa o link da pesquisa recebido na campanha de clima vigente.
* **Pré-condições:** O colaborador deve estar ativo no sistema do HRO/ALVF e uma campanha de clima deve estar com o status "Aberta".
* **Fluxo Principal (Caminho Feliz):**
  1. O Colaborador acessa a interface de pesquisa.
  2. O Sistema apresenta o termo de confidencialidade e anonimato.
  3. O Colaborador aceita o termo.
  4. O Sistema carrega e exibe as perguntas do questionário.
  5. O Colaborador preenche as respostas.
  6. O Colaborador solicita o envio da pesquisa.
  7. O Sistema valida se todas as perguntas obrigatórias foram respondidas.
  8. O Sistema processa as respostas de forma anonimizada e computa a participação para o setor.
  9. O Sistema exibe uma mensagem de agradecimento.
* **Fluxos Alternativos:**
  * *5a. Salvar rascunho:* O Colaborador opta por pausar a pesquisa. O Sistema salva o progresso localmente ou vinculado a um token seguro, permitindo retomada posterior.
* **Exceções:**
  * *7a. Perguntas em branco:* O Sistema detecta questões não respondidas. O Sistema destaca visualmente as perguntas pendentes e impede o envio até a correção.
  * *Gatilho fora do prazo:* A campanha foi encerrada. O Sistema bloqueia o acesso e exibe a mensagem "Pesquisa encerrada".
* **Pós-condições:** As respostas são persistidas no banco de dados sem vínculo identificável com o colaborador (garantindo a anonimização) e os painéis setoriais são atualizados com a nova entrada.

---

## UC03 - Consultar Painel Setorial e Registrar Plano de Ação

* **Ator Principal:** Gestor (Liderança)
* **Objetivo:** Visualizar os indicadores consolidados de sua respectiva área e registrar iniciativas de melhoria para os pontos críticos.
* **Gatilho:** O Gestor é notificado de que a campanha de clima atingiu o quórum mínimo de respostas ou foi encerrada.
* **Pré-condições:** O Gestor deve estar autenticado e vinculado a um setor específico no organograma institucional do HRO / ALVF. A pesquisa do setor deve ter superado o limite mínimo de respostas para garantir a anonimização.
* **Fluxo Principal (Caminho Feliz):**
  1. O Gestor acessa a área de "Resultados Setoriais".
  2. O Sistema verifica as permissões do usuário e o atingimento do quórum do setor.
  3. O Sistema consolida as métricas e exibe o painel de bordo (dashboard) com os resultados agregados.
  4. O Gestor analisa os indicadores e identifica uma dimensão com pontuação abaixo da meta institucional.
  5. O Gestor clica na opção "Registrar Plano de Ação" referente àquela dimensão específica.
  6. O Sistema apresenta um formulário para estruturação da ação.
  7. O Gestor preenche a descrição da ação, os responsáveis pela execução e os prazos.
  8. O Gestor confirma o registro.
  9. O Sistema valida as informações e vincula o plano de ação à dimensão avaliada e ao setor do gestor.
  10. O Sistema exibe mensagem de sucesso e atualiza o painel indicando que a dimensão possui um plano em andamento.
* **Fluxos Alternativos:**
  * *3a. Filtros de visualização:* O Gestor pode aplicar filtros de período ou comparar o resultado do seu setor com a média geral do hospital (sem acessar dados de outros setores individuais).
* **Exceções:**
  * *2a. Quórum não atingido:* O Sistema detecta que o número de respondentes no setor compromete a regra de anonimização dos colaboradores. O Sistema bloqueia a exibição dos gráficos do setor e exibe a mensagem: "Dados indisponíveis no momento para preservar o sigilo das respostas. Incentive a adesão da equipe."
  * *9a. Prazo inválido no plano de ação:* O Gestor insere uma data de conclusão no passado. O Sistema exibe um erro de validação e exige correção.
* **Pós-condições:** Os dados do plano de ação são persistidos, permitindo posterior acompanhamento executivo pelo setor de Recursos Humanos.