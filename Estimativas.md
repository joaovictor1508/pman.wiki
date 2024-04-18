## Pontos de UC

### Tabela completa
<table>
	<thead>
	<tr>
		<th>Caso de uso</th>
		<th>Tipo de interação</th>
		<th>Regras de negócio</th>
		<th>Entidades</th>
		<th>Tipos de manipulação</th>
		<th>Total PNAs</th>
		<th>Coeficiente</th>
		<th>PA</th>
		<th>DA</th>
		<th>PUC</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>UC001 - Atribuir um cargo ao candidato</td>
		<td>3</td>
		<td>1</td>
		<td>2</td>
		<td>3</td>
		<td>9</td>
		<td>1</td>
		<td>9</td>
		<td>23</td>
		<td>5,75</td>
	</tr>
	<tr>
		<td>UC002 - Realizar pagamento</td>
        <td>3</td>
		<td>1</td>
		<td>2</td>
		<td>2</td>
		<td>8</td>
		<td>1</td>
		<td>8</td>
		<td>23</td>
		<td>5,11</td>
	</tr>
	<tr>
		<td>UC003 - Cadastrar na plataforma</td>
        <td>3</td>
		<td>1</td>
		<td>1</td>
		<td>2</td>
		<td>7</td>
		<td>1</td>
		<td>7</td>
		<td>23</td>
		<td>4,47</td>
	</tr>
	<tr>
		<td>UC004 - Consultar informações do trabalho</td>
        <td>3</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
		<td>6</td>
		<td>1</td>
		<td>6</td>
		<td>23</td>
		<td>3,83</td>
	</tr>
	<tr>
		<td>UC005 - Registrar ponto<br></td>
        <td>3</td>
		<td>1</td>
		<td>2</td>
		<td>2</td>
		<td>8</td>
		<td>1</td>
		<td>8</td>
		<td>23</td>
		<td>5,11</td>
	</tr>
	<tr>
		<td>TOTAL</td>
        <td>18</td>
		<td>5</td>
		<td>8</td>
		<td>10</td>
		<td>38</td>
		<td>5</td>
		<td>38</td>
		<td>115</td>
		<td>23,77</td>
	</tr>
	<tbody>
</table>

PA = PNA * C <br>
PUC = (PA * DA)/36


### Valores
Calcule o esforço, prazo e custo do projeto levando em consideração: tamanho da equipe, valor hora de trabalho = $70,00, jornada de trabalho de 8 horas e uma estimativa de 20horas por PUC.

PUC = 23,13
Produtividade = 20h/PUC
Equipe = 3
Jornada = 8h/dia
Valor/h = R$30,00

**Total de horas = 20 * 23,13 = 462,6h**

Total de dias = 462,6/8 = 57,82 <br>
Dias/Equipe = 57,82/3 = 19,3

**Custo = 462,6 * 30 = R$13.878**



### Detalhamento por UC

<table>
	<tbody>
	<tr>
		<td>UC:</td>
		<td>UC001 - Atribuir informações de trabalho ao candidato<br></td>
	</tr>
	<tr>
		<td>Tipo de interação:</td>
		<td>Complexa (Interface gráfica)</td>
	</tr>
	<tr>
		<td>Regras de negócio:</td>
		<td>1. A empresa do contratante ter uma conta no PMAN.</td>
	</tr>
	<tr>
		<td>Entidades:</td>
		<td>1. Candidato<br>2. Contratante</td>
	</tr>
	<tr>
		<td>Tipo de manipulação:</td>
		<td>Complexa (Atualizar)</td>
	</tr>
	<tbody>
</table>

<table>
	<tbody>
	<tr>
		<td>UC:</td>
		<td>UC002 - Realizar pagamento<br></td>
	</tr>
	<tr>
		<td>Tipo de interação:</td>
		<td>Complexa (Interface gráfica)</td>
	</tr>
	<tr>
		<td>Regras de negócio:</td>
		<td>1. Uma data de pagamento deve ter sido estipulada pelo contratante.</td>
	</tr>
	<tr>
		<td>Entidades:</td>
		<td>1. Pagamento<br>2. Contratante</td>
	</tr>
	<tr>
		<td>Tipo de manipulação:</td>
		<td>Média (Criar)</td>
	</tr>
	<tbody>
</table>

<table>
	<tbody>
	<tr>
		<td>UC:</td>
		<td>UC003 - Cadastrar na plataforma<br></td>
	</tr>
	<tr>
		<td>Tipo de interação:</td>
		<td>Complexa (Interface gráfica)</td>
	</tr>
	<tr>
		<td>Regras de negócio:</td>
		<td>1. O candidato necessita ter um CPF.</td>
	</tr>
	<tr>
		<td>Entidades:</td>
		<td>1. Candidato</td>
	</tr>
	<tr>
		<td>Tipo de manipulação:</td>
		<td>Média (Criar)</td>
	</tr>
	<tbody>
</table>

<table>
	<tbody>
	<tr>
		<td>UC:</td>
		<td>UC004 - Consultar informações do trabalho<br></td>
	</tr>
	<tr>
		<td>Tipo de interação:</td>
		<td>Complexa (Interface gráfica)</td>
	</tr>
	<tr>
		<td>Regras de negócio:</td>
		<td>1. O candidato precisa ter informações do cargo em eu perfil.</td>
	</tr>
	<tr>
		<td>Entidades:</td>
		<td>1. Candidato</td>
	</tr>
	<tr>
		<td>Tipo de manipulação:</td>
		<td>Simples (Ler, excluir)</td>
	</tr>
	<tbody>
</table>

<table>
	<tbody>
	<tr>
		<td>UC:</td>
		<td>UC005 - Registrar ponto<br></td>
	</tr>
	<tr>
		<td>Tipo de interação:</td>
		<td>Complexa (Interface gráfica)</td>
	</tr>
	<tr>
		<td>Regras de negócio:</td>
		<td>1. O candidato precisa ter informações do cargo em eu perfil.</td>
	</tr>
	<tr>
		<td>Entidades:</td>
		<td>1. Candidato<br>2. Ponto</td>
	</tr>
	<tr>
		<td>Tipo de manipulação:</td>
		<td>Média (Criar)</td>
	</tr>
	<tbody>
</table>