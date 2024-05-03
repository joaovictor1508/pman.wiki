# Diagrama de Classes
![diagramaClasse](https://github.com/joaovictor1508/pman/assets/127452811/7093d9eb-a678-4497-9ef5-977e1cf83986)


<h2>Mensagens</h2>
<table>
	<thead>
		<tr>
			<th><< Mensagem >></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>DadosCadastroUsuario</td>
		</tr>
		<tr>
			<td>- nome: String</td>
		</tr>
		<tr>
			<td>- login: String</td>
		</tr>
		<tr>
			<td>- senha: String</td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>DadosPerfilCandidato</td>
		</tr>
		<tr>
			<td>- nome: String</td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >><br/></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>InformacoesTrabalhoCandidato<br/></td>
		</tr>
		<tr>
			<td>- infoTrabalho: String<br/></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >><br/></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>DadosAtribuicaoTrabalho<br/></td>
		</tr>
		<tr>
			<td>- infoTrabalho: String<br/></td>
		</tr>
		<tr>
			<td>- candidato: pmanID<br/></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >><br/></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>VincularCandidato<br/></td>
		</tr>
		<tr>
			<td>- contratante: pmanID<br/></td>
		</tr>
		<tr>
			<td>- candidato: pmanID<br/></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >><br/></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>DadosPonto<br/></td>
		</tr>
		<tr>
			<td>- ponto: dataHoraPonto<br/></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr>
			<th><< Mensagem >><br/></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>DadosParaPagamento<br/></td>
		</tr>
		<tr>
			<td>- ponto: DadosPonto<br/></td>
		</tr>
		<tr>
			<td>- candidato: infoTrabalho<br/></td>
		</tr>
	</tbody>
</table>
<h2><< Serviço de Usuário >></h2>
<h3>Entidade</h3>
<h4>Interface Usuário<h4/><br/>
<table border="1">
  <tr>
    <th>Serviço</th>
    <th>Input -&gt;</th>
    <th>&lt;- Output</th>
  </tr>
  <tr>
    <td>Cadastrar usuário na plataforma.</td>
    <td>usuario: DadosCadastroUsuario</td>
    <td></td>
  </tr>
  <tr>
    <td>Atualizar informações de contratante.</td>
    <td>contratante: VincularCandidato</td>
    <td></td>
  </tr>
  <tr>
    <td>Cadastrar informações de trabalho ao candidato.</td>
    <td>contratante: DadosAtribuicaoTrabalho</td>
    <td></td>
  </tr>
  <tr>
    <td>Consultar informações dos trabalhos do candidato.</td>
    <td>usuario: pmanID</td>
    <td>candidato: InformacoesTrabalhoCandidato</td>
  </tr>
  <tr>
    <td>Consultar perfil do candidato (PMAN ID).</td>
    <td>usuario: pmanID</td>
    <td>candidato: DadosPerfilCandidato<br>String: linkPagamento</td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table>
<h2><< Serviço de Pagamento>></h2>
<h3>Tarefa</h3>
<h4>Interface Pagamento<h4/>
<table border="1">
  <tr>
    <th>Serviço</th>
    <th>Input -&gt;</th>
    <th>&lt;- Output</th>
  </tr>
  <tr>
    <td>Calcular pagamento proporcional do candidato.</td>
    <td>ponto: DadosParaPagamento</td>
    <td>pagamento: valorPagamento</td>
  </tr>
  <tr>
    <td>Gerar link de pagamento.</td>
    <td>pagamento: valorPagamento</td>
    <td>String: linkPagamento</td>
  </tr>
</table>

<h2><< Serviço de Ponto>></h2>
<h3>Utilitário</h3>
<h4>Interface Ponto<h4/>
<table border="1">
  <tr>
    <th>Serviço</th>
    <th>Input -&gt;</th>
    <th>&lt;- Output</th>
  </tr>
  <tr>
    <td>Cadastrar ponto.</td>
    <td>ponto: DadosPonto</td>
    <td></td>
  </tr>
  <tr>
    <td>Consultar marcação de ponto</td>
    <td>candidato: pmanID</td>
    <td>ponto: DadosPonto</td>
  </tr>
</table>

<h2><< Serviço notificar>></h2>
<h3>Utilitário</h3>
<h4>Interface Notificar<h4/>
<table border="1">
  <tr>
    <th>Serviço</th>
    <th>Input -&gt;</th>
    <th>&lt;- Output</th>
  </tr>
  <tr>
    <td>Enviar mensagem de vínculo de trabalho ao candidato.</td>
    <td></td>
    <td>String: "Trabalho vinculado"</td>
  </tr>
  <tr>
    <td>Enviar mensagem para o candidato que o mesmo não está associado a nenhum trabalho.</td>
    <td></td>
    <td>String: "Não existem trabalhos em seu Perfil PMAN."</td>
  </tr>
  <tr>
    <td>Enviar mensagem ao contratante do pagamento pendente</td>
    <td></td>
    <td>String: "Existem pagamentos pendentes."</td>
  </tr>
</table>