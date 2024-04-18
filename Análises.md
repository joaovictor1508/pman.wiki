# Tarefas Identificadas (TO BE e UC)
## Tarefas identificadas na estruturação do sistema.
<table class="tabela">
	<thead>
		<tr>
			<th>Tarefa</th>
			<th>Origem</th>
		</tr>
	</thead>
	<tbody>
		<tr>
		        <td>Cadastrar novo usuário.</td>
			<td>TO BE</td>
		</tr>
		<tr>
			<td>Vincular candidato ao contratante.</td>
			<td>TO BE</td>
		</tr>
		<tr>
			<td>Associar informações do cargo ao candidato.</td>
			<td>TO BE</td>
		</tr>
		<tr>
			<td>Notificar vínculo de trabalho.</td>
			<td>TO BE</td>
		</tr>
		<tr>
			<td>Compartilhar informações relacionadas ao trabalho (jornada, atribuições...).</td>
			<td>TO BE</td>
		</tr>
		<tr>
			<td>Calcular pagamento proporcional.</td>
			<td>TO BE</td>
		</tr>
                <tr>
			<td>Compartilhar resumo de pagamento com link.</td>
			<td>TO BE</td>
		</tr>
                <tr>
			<td>Associar inforomações do candidato ao cargo e vincula candidato ao contratante.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Cadastra o usuário na plataforma.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Calcula o pagamento proporcional do candidato e envia uma notificação ao contratante.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Envia notificação ao contratante informando que chegou a data do pagamento junto ao resumo do pagamento necessário.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Apresentar formulário de cadastro de usuário.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Cadastrar novo usuário.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Apresentar formulário de Perfil do candidato (Tela do PMAN ID).</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Exibe as informações dos trabalhos atribuídos a ele.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Registra o ponto do candidato.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Informa ao candidato que o mesmo não está associado a nenhum trabalho.</td>
			<td>UC</td>
		</tr>
                <tr>
			<td>Exibir a tela de registro de ponto.</td>
			<td>UC</td>
		</tr>
	</tbody>
</table>
<br>

## Operações candidatas
<table class="tabela">
	<thead>
		<tr>
			<th>Tarefa</th>
		</tr>
	</thead>
	<tbody>
		<tr>
		        <td>Cadastrar usuário na plataforma.</td>
		</tr>
		<tr>
		        <td>Associar informações de trabalho ao candidato.</td>
		</tr>
		<tr>
		        <td>Vincular candidato ao contratante.</td>
		</tr>
		<tr>
		        <td>Notificar vínculo de trabalho ao candidato.</td>
		</tr>
		<tr>
		        <td>Exibir informações dos trabalhos do candidato.</td>
		</tr>
		<tr>
		        <td>Calcular pagamento proporcional do candidato.</td>
		</tr>
		<tr>
		        <td>Notificar contratante do pagamento pendente.</td>
		</tr>
		<tr>
		        <td>Gerar link de pagamento.</td>
		</tr>
		<tr>
		        <td>Exibir formulário de registro.</td>
		</tr>
		<tr>
		        <td>Exibir perfil do candidato (PMAN ID).</td>
		</tr>
		<tr>
		        <td>Registrar ponto.</td>
		</tr>
		<tr>
		        <td>Notificar candidato que o mesmo não está associado a nenhum trabalho.</td>
		</tr>
		<tr>
		        <td>Exibir tela de registro de ponto.</td>
		</tr>
         </tbody>
</table>
<br>
<table class="tabela">
	<thead>
		<tr>
			<th><< Serviço de Usuário >></th>
		</tr>
	</thead>
	<tbody>
		<tr>
<td>Tipo: Tarefa</td>
		<tr>
		<tr>
			<td>+ Cadastrar usuário na plataforma.</td>
		</tr>
		<tr>
			<td>+ Vincular candidato ao contratante.</td>
		</tr>
		<tr>
			<td>+ Associar informações de trabalho ao candidato.</td>
		</tr>
        </tbody>
</table>
<br>
<table class="tabela">
	<thead>
		<tr>
			<th><< Serviço de Pagamento >></th>
		</tr>
	</thead>
	<tbody>
		<tr>
<td>Tipo: Tarefa</td>
		<tr>
		<tr>
			<td>+ Calcular pagamento proporcional do candidato.</td>
		</tr>
		<tr>
			<td>+ Gerar link de pagamento.</td>
		</tr>
        </tbody>
</table>
<br>
<table class="tabela">
	<thead>
		<tr>
			<th><< Serviço de ponto>></th>
		</tr>
	</thead>
	<tbody>
		<tr>
<td>Tipo: Entidade</td>
		<tr>
		<tr>
			<td>+ Registrar ponto.</td>
		</tr>
        </tbody>
</table>
<br>
<table class="tabela">
	<thead>
		<tr>
			<th><< Serviço de notificação>></th>
		</tr>
	</thead>
	<tbody>
		<tr>
<td>Tipo: Utilitário</td>
		<tr>
		<tr>
			<td>+ Notificar vínculo de trabalho ao candidato.</td>
		</tr>
		<tr>
			<td>+ Notificar candidato que o mesmo não está associado a nenhum trabalho.</td>
		</tr>
		<tr>
			<td>+ Notificar contratante do pagamento pendente.</td>
		</tr>
        </tbody>
</table>
<br>
<table class="tabela">
	<thead>
		<tr>
			<th><< Serviço de exibição>></th>
		</tr>
	</thead>
	<tbody>
		<tr>
<td>Tipo: Utilitário</td>
		<tr>
		<tr>
			<td>+ Exibir informações dos trabalhos do candidato.</td>
		</tr>
		<tr>
			<td>+ Exibir tela de registro de ponto.</td>
		</tr>
		<tr>
			<td>+ Exibir formulário de registro.</td>
		</tr>
		<tr>
			<td>+ Exibir perfil do candidato (PMAN ID).</td>
		</tr>
        </tbody>
</table>
<br>


## Análise de Gaps <br>
**<< Serviço de Usuário >>**
Gap de lógica.<br>
Gap de dados.<br>
**<< Serviço de Pagamento >><br>**
Gap de lógica.<br>
Gap de formato.<br>
Gap de protocolo.<br>
**<< Serviço de ponto>><br>**
Gap de lógica.<br>
Gap de dados.<br>
**<< Serviço de notificação>><br>**
Gap de lógica.<br>
**<< Serviço de exibição>><br>**
Gap de lógica.<br>
<br>
## Cenários de Reuso <br>
Cadastrar usuário na plataforma. -  Operação não existente.<br>
Vincular candidato ao contratante. -  Operação não existente.<br>
Associar informações de trabalho ao candidato. -  Operação não existente.<br>
Calcular pagamento proporcional do candidato. -  Operação não existente.<br>
Gerar link de pagamento. -  Operação não existente.<br>
Registrar ponto. -  Operação não existente.<br>
Notificar vínculo de trabalho ao candidato. -  Operação não existente.<br>
Notificar candidato que o mesmo não está associado a nenhum trabalho. -  Operação não existente.<br>
Notificar contratante do pagamento pendente. -  Operação não existente.<br>
Exibir informações dos trabalhos do candidato. -  Operação não existente.<br>
Exibir tela de registro de ponto. -  Operação não existente.<br>
Exibir formulário de registro. -  Operação não existente.<br>
Exibir perfil do candidato (PMAN ID) -  Operação não existente.<br>

