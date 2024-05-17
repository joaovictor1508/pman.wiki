# Serviço de Pagamento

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

## Políticas e SLAs do serviço

- Suportar conexões e atualizações simultâneas (Disponibilidade). <br>
- Seguir protocolos de segurança e privacidade para manipulação de informações sensíveis. (Segurança)

## Métricas, Alertas, Incidência e Ações corretivas
### Tempo de espera de conexão
> Disponibilidade
- 0s a 2s = Normal
- 2s a 4s = Alerta
- mais que 4s = Incidente <br><br>

**Ações corretivas:** <br>
- Teste de performance de execução do servidor 
- Verificação de estabilidade de conexão com o servidor
- Expansão da capacidade de conexão e processamento do servidor 


***
### Fila de espera de conexões por mais de 2s
> Disponibilidade
- 0 a 1 = Normal
- 1 a 2 = Alerta
- mais que 2 = Incidente <br><br>

**Ações corretivas:** <br>
- Analise dos logs de erro
- Medição da capacidade de processamento do servidor
- Expansão da capacidade de conexão e processamento do servidor 

***
### Taxa de incidentes de vazamento de dados
> Segurança
- 0 vazamentos = Normal
- 1 vazamento = Alerta
- mais que 1 vazamento = Incidente <br><br>

**Ações corretivas:** <br>
- Analise dos logs de erro e dados vazados
- Revisão da criptografia utilizada na comunicação
- Checagem de conexões não autorizadas e segurança em rede local. 

<br>

## Métricas de negócio
- ### Taxa de solicitações de pagamento atendidas
- ### Taxa de pagamentos concluídos
- ### Percentual de solicitações negadas por irregularidades de segurança
- ### Valor total movimentado em transações por período de tempo