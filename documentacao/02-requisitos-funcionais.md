## RF001 - Cadastro e Gestão de Moradores
- O sistema deve permitir que o síndico ou administrador registre os moradores, incluindo informações como nome completo, CPF, telefone, e-mail, dados de veículos (se aplicável), e unidade habitacional (número do apartamento, bloco, andar, etc.).
- O cadastro dos moradores poderá ser atualizado a qualquer momento. A validação de CPF e e-mail será realizada para evitar registros duplicados.
- Quando necessário, será possível alterar ou remover registros de moradores, sendo registrada a data de saída no sistema.
- O sistema emitirá alertas para o síndico quando ocorrer inadimplência relacionada ao pagamento das taxas condominiais.

## RF002 - Cadastro e Gestão de Funcionários
- O administrador ou síndico poderá cadastrar funcionários, incluindo informações como nome completo, cargo, horários de trabalho e dados de contato.
- Será implementado um controle de acessos específico, de modo que cada funcionário tenha permissões para acessar apenas as funcionalidades pertinentes ao seu cargo. Por exemplo, porteiros terão acesso restrito a informações de visitantes, enquanto zeladores poderão gerenciar ocorrências.

## RF003 - Gestão de Unidades Habitacionais
- O sistema permitirá o cadastro detalhado das unidades habitacionais, incluindo número do apartamento, status (ocupada, disponível, em reforma, etc.), e o morador responsável pela unidade.
- Será possível controlar as reservas de áreas comuns do condomínio (salão de festas, churrasqueira, quadras esportivas), visualizando horários disponíveis e evitando conflitos de agendamento.

## RF004 - Gestão de Ocorrências e Comunicados
- Moradores poderão registrar ocorrências no sistema, como problemas com elevadores ou defeitos nas áreas comuns.
- O síndico terá a capacidade de classificar e monitorar o andamento das ocorrências, com status atualizado de "pendente", "em andamento" ou "resolvida".
- O sistema possibilitará a criação e envio de comunicados para moradores e funcionários, com notificações automáticas.

## RF005 - Gestão Financeira
- O sistema gerará boletos para as taxas condominiais de forma automática, com informações sobre valores, vencimento, e eventuais descontos.
- O sistema monitorará os pagamentos realizados e informará ao síndico sobre pagamentos em atraso, além de gerar relatórios financeiros mensais sobre receitas, despesas e inadimplências.

## RF006 - Gestão de Visitantes
- O porteiro ou administrador será responsável pelo registro de entrada e saída de visitantes.
- O sistema notificará o morador sobre a chegada de visitantes e permitirá que o morador aprove ou recuse a entrada.

## RF007 - Comunicação Interna
- O sistema terá uma plataforma de mensagens para comunicação direta entre síndico e moradores, permitindo que sejam feitas solicitações, reclamações ou dúvidas.
- Além disso, o sistema permitirá a criação de enquetes ou votações online para questões do condomínio.
