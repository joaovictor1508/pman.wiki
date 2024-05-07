<h2>Políticas e SLAs</h2>
<h3><strong>Serviço de Usuário</strong><br></h3>
RNF01 - Interface de usuário intuitiva e simplificada.<br>
RNF02 - Seguir protocolos de segurança e privacidade para manipulação de informações sensíveis.<br>
RNF03 - Suportar conexões e atualizações simultâneas.<br>
RNF04 - Possibilidade ede acesso em território nacional.<br>

<h3><strong>Serviço de Pagamento</strong><br></h3>
RNF03 - Suportar conexões e atualizações simultâneas.<br>
RNF04 - Possibilidade ede acesso em território nacional.<br>

<h3><strong>Serviço de Ponto</strong><br></h3>
RNF01 - Interface de usuário intuitiva e simplificada.<br>
RNF03 - Suportar conexões e atualizações simultâneas.<br>
RNF04 - Possibilidade ede acesso em território nacional.<br>

<h3><strong>Serviço de Notificar</strong><br></h3>
RNF04 - Possibilidade ede acesso em território nacional.<br>
RNF05 - Garantir entrega rápida de notificações push no dispositivo do usuário.<br>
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
			<td>- infoTrabalho: String</td>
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
			<td>← Output infoTrabalho: DadosCadastro.infoTrabalho</td>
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

![interface-msg (1)](https://github.com/joaovictor1508/pman/assets/91041293/9e129a0b-15c7-4de6-9cc6-f0c431ce3ee6)

