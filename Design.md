<h2>Políticas e SLAs</h2>
<h3><strong>Serviço de Usuário</strong><br></h3>
Seguir protocolos de segurança e privacidade para manipulação de informações sensíveis.<br>
Suportar conexões e atualizações simultâneas.<br>

<h3><strong>Serviço de Pagamento</strong><br></h3>
Suportar conexões e atualizações simultâneas. (Disponibilidade) <br>
Seguir protocolos de segurança e privacidade para manipulação de informações sensíveis. (Segurança)<br>

<h3><strong>Serviço de Ponto</strong><br></h3>
Suportar conexões e atualizações simultâneas.<br>

<h3><strong>Serviço de Notificar</strong><br></h3>
Garantir entrega rápida de notificações push no dispositivo do usuário.<br>
<h2>Mensagens</h2>
<table>
	<thead>
		<tr>
			<th><< Mensagem >></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>DadosCadastro</strong></td>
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
		<tr>
			<td>- identificacaoUsuario: int</td>
		</tr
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
			<td><strong>DadosTrabalho<br/></strong></td>
		</tr>
		<tr>
			<td>- dataHoraPonto: datetime<br/></td>
		</tr>
		<tr>
			<td>- valorTrabalho: float</td>
		</tr>
		<tr>
			<td>- dataParaPagamento: datetime</td>
		</tr>
		<tr>
			<td>- statusPagamento: String</td>
		</tr>
        <tr>
			<td>- statusTrabalho: String</td>
		</tr>
		<tr>
			<td>- infoTrabalho: String</td>
		</tr>
	</tbody>
</table>
<h2>Interfaces</h2>
<table>
	<thead>
		<tr>
			<th align="center">
				<< Interface Usuário >>
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>+ Cadastrar usuário na plataforma.</strong></td>
		</tr>
		<tr>
			<td>→ Input usuario: DadosCadastro</td>
		</tr>
		<tr>
			<td><strong>+ Atualizar informações de contratante.</strong></td>
		</tr>
		<tr>
			<td>→ Input idUsuario: DadosCadastro.identificacaoUsuario</td>
		</tr>
        <tr>
			<td><strong>+ Cadastrar informações de trabalho ao candidato.</strong></td>
		</tr>
        <tr>
			<td>→ Input infoTrabalho: DadosCadastro.infoTrabalho</td>
		</tr>
        <tr>
			<td><strong>+ Consultar informações dos trabalhos do candidato.</strong></td>
		</tr>
        <tr>
			<td>→ Input idUsuario: DadosCadastro.identificacaoUsuario</td>
		</tr>
        <tr>
			<td>← Output infoTrabalho: DadosTrabalho</td>
		</tr>
        <tr>
			<td><strong>+ Consultar perfil do candidato.</strong></td>
		</tr>
        <tr>
			<td>→ Input idUsuario: DadosCadastro.identificacaoUsuario</td>
		</tr>
        <tr>
			<td>← Output usuario: DadosCadastro</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th align="center">
				<< Interface Pagamento >>
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>+ Calcular pagamento proporcional do candidato.</strong></td>
		</tr>
		<tr>
			<td>→ Input dadosTrabalho: DadosTrabalho</td>
		</tr>
        <tr>
			<td>← Output valorPagamento: float</td>
		</tr>
        <tr>
			<td><strong>+ Gerar link de pagamento.</strong></td>
		</tr>
		<tr>
			<td>→ Input valorPagamento: float</td>
		</tr>
        <tr>
			<td>← Output linkPagamento: String</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th align="center">
				<< Interface Ponto >>
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>+ Cadastrar ponto.</strong></td>
		</tr>
		<tr>
			<td>→ Input dataHora: DadosTrabalho.dataHoraPonto</td>
		</tr>
        <tr>
			<td><strong>+ Consultar marcação de ponto.</strong></td>
		</tr>
		<tr>
			<td>→ Input idUsuario: DadosCadastro.identificacaoUsuario</td>
		</tr>
        <tr>
			<td>← Output dataHoraPonto: DadosTrabalho.dataHoraPonto</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th align="center">
				<< Interface Notificar >>
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>+ Enviar mensagem de vínculo de trabalho ao candidato.</strong></td>
		</tr>
		<tr>
			<td>← Output msgVinculoTrabalho: String</td>
		</tr>
        <tr>
			<td><strong>+ Enviar mensagem para o candidato que o mesmo não está associado a nenhum trabalho.</strong></td>
		</tr>
		<tr>
			<td>← Output msgNenhumTrabalho: String</td>
		</tr>
        <tr>
			<td><strong>+ Enviar mensagem ao contratante do pagamento pendente.</strong></td>
		</tr>
		<tr>
			<td>← Output msgPagamentoPendente: String</td>
		</tr>
	</tbody>
</table>
<h3><< Serviço Usuário >></h3>

![image](https://github.com/joaovictor1508/pman/assets/127452811/ab5946b0-2871-462c-9261-8de5aeb28b3e)

<h3><< Serviço Pagamento >><h3>

![image](https://github.com/joaovictor1508/pman/assets/91041293/cdf36db0-3981-4c16-806e-912c81677d43)

<h3><< Serviço Ponto >><h3>

![image](https://github.com/joaovictor1508/pman/assets/91041293/361ea669-4a58-4966-aebb-ffac3811a250)

<h3><< Serviço Notificar>><h3>

![image](https://github.com/joaovictor1508/pman/assets/91041293/b36921dc-f147-4319-b6eb-06fc6837a661)

