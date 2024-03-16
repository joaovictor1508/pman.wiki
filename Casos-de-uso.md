# Diagrama de casos de uso
![diagramaCasoUso](https://github.com/joaovictor1508/pman/assets/91041293/a7238d70-d4be-4afd-ad8c-cc8d45da4366)

# Especificações de casos de uso
<table>
  <tr>
    <th>Identificação</th>
    <td>UC001 - Atribuir um cargo ao candidato.</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o contratante atribui um cargo ao perfil PMAN do candidato.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Candidato e Contratante.</td>
  </tr>
  <tr>
    <th>Pré-Condição</th>
    <td>A empresa do contratante ter uma conta no PMAN.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>Cargo atribuído ao candidato.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O contratante solicita o PMAN ID do candidato.</li>
        <li>O candidato informa o seu PMAN ID.</li>
        <li>O contratante atribui um cargo ao candidato inserindo informações do trabalho (jornada, função, salário, etc.).</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Fluxo Alternativo</th>
    <td>
      <ol>
        <li>O contratante solicita o PMAN ID do candidato.</li>
        <li>O candidato informa o seu PMAN ID.</li>
        <li>O contratante atribui um cargo ao candidato inserindo informações do trabalho (jornada, função, salário, etc.).</li>
      </ol>
    </td>
  </tr>
</table>

***

<table>
  <tr>
    <th>Identificação</th>
    <td>UC002 - Realizar pagamento.</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o contratante realiza o pagamento.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Contratante.</td>
  </tr>
  <tr>
    <th>Pré-Condição</th>
    <td>Contratante ter acesso ao PIX.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>Pagamento realizado.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O contratante recebe uma notificação do sistema, informando que chegou o dia do pagamento.</li>
        <li>O contratante confirma o valor do pagamento e é encaminhado para fazer o PIX.</li>
      </ol>
    </td>
  </tr>
</table>

***

<table>
  <tr>
    <th>Identificação</th>
    <td>UC003 - Cadastrar na plataforma</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o candidato se cadastra na plataforma.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Candidato.</td>
  </tr>
  <tr>
    <th>Pré-Condição</th>
    <td>O candidato necessita ter um CPF.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>Candidato cadastrado na aplicação.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O candidato acessa a plataforma.</li>
        <li>O sistema apresenta um formulário de registro.</li>
        <li>O candidato preenche todos os campos obrigatórios do formulário.</li>
        <li>O sistema verifica se as informações são válidas.</li>
        <li>O sistema informa ao candidato que o cadastro foi finalizado com sucesso.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Fluxo Alternativo</th>
    <td>
      <ol>
        <li>A partir do passo 4 do fluxo principal.</li>
        <li>O sistema informa ao candidato que os dados são inválidos impossibilitando o cadastro.</li>
      </ol>
    </td>
  </tr>
</table>

***

<table>
  <tr>
    <th>Identificação</th>
    <td>UC004 – Consultar informações do trabalho</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o candidato consulta as informações do seu trabalho.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Candidato.</td>
  </tr>
  <tr>
    <th>Pré-Condição</th>
    <td>O candidato precisa estar atribuído à algum cargo.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>O candidato visualiza as informações dos seus trabalhos.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O candidato acessa a plataforma.</li>
        <li>O candidato seleciona que deseja consultar seus trabalhos.</li>
        <li>O sistema exibe todos os trabalhos atribuídos.</li>
        <li>O candidato seleciona qual trabalho deseja visualizar as informações.</li>
        <li>O sistema exibe um formulário com as informações do trabalho selecionado.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Fluxo Alternativo</th>
    <td>
      <ol>
        <li>O candidato acessa a plataforma.</li>
        <li>O candidato seleciona que deseja consultar seus trabalhos.</li>
        <li>O sistema informa ao candidato que o mesmo não está atribuído a nenhum trabalho.</li>
      </ol>
    </td>
  </tr>
</table>

***

<table>
  <tr>
    <th>Identificação</th>
    <td>UC005 – Registrar ponto</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o candidato registra seu ponto de trabalho.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Candidato.</td>
  </tr>
  <tr>
    <th>Pré-Condição</th>
    <td>O candidato precisa estar atribuído a algum cargo.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>O candidato registra seu ponto de trabalho.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O candidato acessa a plataforma.</li>
        <li>O candidato seleciona que deseja registrar seu ponto.</li>
        <li>O sistema exibe a tela de registro de ponto.</li>
        <li>O candidato confirma a hora.</li>
        <li>O sistema registra o ponto.</li>
      </ol>
    </td>
  </tr>
</table>