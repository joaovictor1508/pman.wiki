# Diagrama de casos de uso
![diagrama_UC](https://github.com/joaovictor1508/pman/assets/127452811/b86a77c7-8fe8-460a-9c24-3e8fc183272d)

# Especificações de casos de uso
<table>
  <tr>
    <th>Identificação</th>
    <td>UC001 - Atribuir informações de trabalho ao candidato.</td>
  </tr>
  <tr>
    <th>Função</th>
    <td>Caso de uso no qual o contratante atribui informações de trabalho ao perfil PMAN do candidato.</td>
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
    <td>Informações de trabalho atribuídas ao candidato.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
        <li>O contratante solicita o PMAN ID do candidato.</li>
        <li>O candidato fornece o seu PMAN ID (QR Code).</li>
        <li>O contratante escaneia o PMAN ID do candidato (QR Code).</li>
        <li>O contratante atribui informações do cargo ao candidato inserindo informações do trabalho (jornada, função, salário, etc.).</li>
        <li>O sistema associa informações de trabalho ao perfil PMAN do candidato e vincula o candidato ao contratante.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Fluxo Alternativo</th>
    <td>
      <ol>
        <li>O contratante solicita o PMAN ID do candidato.</li>
        <li>O candidato se cadastra na plataforma.</li>
        <li>O sistema cadastra o usuario na plataforma.</li>
        <li>Segue fluxo principal a partir do passo 2</li>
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
    <td>Uma data de pagamento deve ter sido estipulada pelo contratante.</td>
  </tr>
  <tr>
    <th>Pós-Condição</th>
    <td>Pagamento realizado.</td>
  </tr>
  <tr>
    <th>Fluxo Principal</th>
    <td>
      <ol>
<li>O sistema calcula o pagamento proporcional do candidato e envia uma notificação ao contratante.</li>
        <li>O sistema envia uma notificação ao contratante informando que chegou a data combinada para o pagamento junto ao resumo do pagamento necessário.</li>
        <li>O contratante realiza o pagamento.</li>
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
        <li>O sistema apresenta um formulário de cadastro de usuário.</li>
        <li>O candidato preenche todos os campo do formulário.</li>
        <li>O sistema cadastra o novo usuário.</li>
        <li>O sistema leva o candidato para sua tela do PMAN ID.</li>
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
    <td>O candidato precisa ter informações do cargo em eu perfil.</td>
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
        <li>O candidato seleciona que deseja consultar informações de trabalho.</li>
        <li>O sistema exibe as informações dos trabalhos atribuídos a ele.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <th>Fluxo Alternativo</th>
    <td>
      <ol>
        <li>O candidato acessa a plataforma.</li>
        <li>O candidato seleciona que deseja consultar informações de trabalho.</li>
        <li>O sistema informa ao candidato que o mesmo não está associado a nenhum trabalho.</li>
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
    <td>O candidato precisa ter informações do cargo em eu perfil.</td>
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
        <li>O candidato seleciona que deseja consultar informações de trabalho.</li>
        <li>O sistema exibe as informações dos trabalhos atribuídos a ele.</li>
        <li>O candidato seleciona que deseja registrar seu ponto.</li>
        <li>O sistema exibe a tela de registro de ponto.</li>
        <li>O candidato confirma a hora.</li>
        <li>O sistema registra o ponto.</li>
      </ol>
    </td>
  </tr>
</table>