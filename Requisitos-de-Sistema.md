# Requisitos do Sistema

1.  **Gestão de Quartos**:
   - O sistema deve permitir a criação, leitura, atualização e remoção de quartos.
   - Atributos do Quarto: Devem ser geridos atributos como capacidade máxima de hóspedes, número de camas, tipo de vista, se tem cozinha ou não, número de casas de banho e se tem varanda ou não.
   - Atualização em Tempo Real: Qualquer propriedade dos quartos deve poder ser atualizada a qualquer momento pelo gestor.

2.  **Gestão de Manutenção**:
  - Verificação de Manutenção: O sistema deve permitir que os funcionários e gestores verifiquem quais os quartos que necessitam de manutenção.
  - Tipos de Manutenção: Registar tipos de manutenção, como limpeza, troca de lâmpadas, etc.
  - Registo de Manutenções: Permitir o registo de todas as manutenções realizadas em cada quarto, incluindo a data e o tipo de manutenção.

3. **Gestão de Reservas**:
  - Registo de Ocupação: O sistema deve permitir o registo da ocupação de cada quarto.
  - Sugestão de Quartos: O sistema deve sugerir quais os quartos que devem ser associados a uma reserva, considerando as restrições da reserva (número de hóspedes, tipologia dos quartos, datas de entrada e saída).
  - Registo de Ocorrências: Associar a cada estadia um registo de ocorrências (queixas, comportamentos inadequados, etc.), que deve ficar ligado ao histórico de cada hóspede.
  - Reserva Imediata: Permitir a realização imediata de uma reserva após a aceitação da sugestão.
  - Gestão de Dados dos Hóspedes: Registar os dados pessoais dos hóspedes no sistema.

4. **Confirmação de Reservas**:
  - Confirmação de Reservas pelos Funcionários ou gestor: As reservas feitas pelos hóspedes devem ser confirmadas pelo gestor ou pelos funcionários do hotel.

5. **Avaliações de Hóspedes**:
  - Registo de Avaliações: Após cada estadia, os hóspedes podem registrar as suas avaliações no sistema, disponível até 1 mês após o fim da estadia.

6. **Segurança e Acessibilidade**:
  - Controle de Acesso: Implementar diferentes níveis de acesso para gestores, funcionários e hóspedes, garantindo que cada grupo só tenha acesso às operações permitidas.
  - Autenticação e Autorização: Garantir que apenas utilizadores autenticados possam realizar operações no sistema.
  - Proteção de Dados: Assegurar a proteção dos dados pessoais dos hóspedes e a conformidade com regulamentos de privacidade (como o GDPR).

7. **Relatórios e Histórico**:
  - Histórico de Hóspedes: Manter um histórico detalhado das estadias e ocorrências de cada hóspede.
  - Relatórios de Manutenção e Ocupação: Gerar relatórios sobre a manutenção dos quartos e a ocupação ao longo do tempo.