# Descrição textual Diagrama de Use Cases 

1.  **Gerenciar Quartos (Gestor)**:
   - Ator Primário: Gestor;
   - Descrição: Permite criar, editar e remover quartos no sistema. As características do quarto, como capacidade, número de camas, tipo de vista, presença de cozinha, número de banheiros e varanda, podem ser especificadas ou alteradas;
   - Fluxo Principal: O gestor seleciona a opção "Gerenciar Quartos", Insere ou edita as características do quarto, Confirma a ação para salvar no sistema.
   - Pós-condição: Os dados do quarto são atualizados ou registrados no sistema.

2.  **Necessidades de Manutenção (Gestor/Funcionário)**:
   - Atores Primários: Gestor, Funcionário;
   - Descrição: Permite visualizar quais quartos precisam de manutenção, detalhando o tipo de manutenção necessária;
   - Fluxo Principal: O usuário acessa a seção "Manutenção", visualiza a lista de quartos com detalhes das necessidades.
   - Pós-condição: A lista de manutenções é exibida.

3.  **Manutenções Realizadas (Gestor/Funcionário)**:
   - Atores Primários: Gestor, Funcionário;
   - Descrição: Permite registrar as manutenções concluídas nos quartos;
   - Fluxo Principal: O usuário seleciona um quarto na lista de manutenção, Insere os detalhes da manutenção realizada, Confirma a ação.
   - Pós-condição: O registro da manutenção é salvo no sistema.

4.  **Fazer Reservas (Gestor/Funcionário/Hóspede)**:
   - Atores Primários: Gestor, Funcionário, Hóspede;
   - Descrição: Permite cadastrar uma nova reserva com detalhes como datas de entrada e saída e hóspedes associados;
   - Pré-condição: Os dados do hóspede devem estar registrados no sistema;
   - Fluxo Principal: O usuário preenche as informações da reserva, Confirma os dados.
   - Pós-condição: A reserva é registrada como pendente de confirmação.

5.  **Confirmar Reservas (Gestor/Funcionário)**:
   - Atores Primários: Gestor;
   - Descrição: Confirma reservas feitas por hóspedes;
   - Pré-condição: Reserva deve estar registrada no sistema;
   - Fluxo Principal: O funcionario seleciona a reserva pendente, Valida os dados e confirma.
   - Pós-condição: A reserva é marcada como confirmada.

6.  **Sugerir Quartos para Reserva (Gestor)**:
   - Ator Primário: Gestor;
   - Descrição: Automatiza a sugestão de quartos adequados com base nos critérios da reserva;
   - Pré-condição: Detalhes da reserva devem estar inseridos;
   - Fluxo Principal: O sistema analisa os dados da reserva, Sugere quartos disponíveis que atendem às exigências;
   - Pós-condição: Quartos sugeridos são exibidos.

7.  **Registrar Avaliação da Estadia (Hóspede)**:
   - Ator Primário: Hóspede;
   - Descrição: Permite que o hóspede avalie a estadia após o check-out, dentro de um período de 30 dias;
   - Pré-condição: A estadia deve estar concluída;
   - Fluxo Principal: O hóspede acessa a opção de avaliação, Preenche os campos de avaliação e feedback, Submete os dados.
   - Pós-condição: A avaliação é armazenada no sistema.

8.  **Registrar Ocorrências(Gestor/Funcionário/Hóspede)**:
   - Atores Primários: Gestor, Funcionário, Hóspede;
   - Descrição: Permite registar uma ocorrência;
   - Pré condição: é necessário que o registo de ocupação do quarto esteja feito;
   - Fluxo principal: Qualquer autor tem acesso à realização de uma ocorrência, Preenche detalhadamente o ocorrido.
   - Pós-condição: Este registo deverá ficar associado ao histórico de cada hóspede.

9.  **Registar ocupação dos quartos**:
   - Ator primário: Gestor;
   - Descrição: Após a confirmação de uma reserva é registada a ocupação de um quarto.
   - Pré condição: é necessário que o gestor ou o funcionário confirme a reserva.
   - Fluxo Principal: Todos os quartos ocupados são aqui registador, para que depois o gestor consiga fazer a Gerencia de Quartos.
   - Pós-condição: Este registo irá permitir verificar os quartos disponiveis para próximas reservas.  










