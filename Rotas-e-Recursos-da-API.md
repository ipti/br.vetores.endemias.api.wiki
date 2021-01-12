As requisições de consulta do tipo GET retornam um objeto tipo JSON. Para executar requisições POST e UPDATE será necessário informar um corpo na requisição também do tipo JSON. Como no exemplo abaixo:
```
{
   "name":"John", 
   "age":30, 
   "car":null
}
```

## Agente de Endemias
Endpoints:
> Path        | Request
> ----------- | ------
> /agente     | GET e POST
> /agente/:id | GET e UPDATE

Para **Cadastrar** um novo Agente de Endemias acesse:
> Path        | Request
> ----------- | ------
> /agente     | POST

e informe no corpo da requisição:
```  
{
    "agente_cns": "222224444466666",
    "agente_apelido": "Eloi",
    "agente_nome_completo": "Jose Eloi"
  }
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"agente_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um novo Agente de Endemias acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/agente/1022`:
> Path            | Request
> --------------- | ------
> /agente/:id     | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
    "agente_cns": "222224444466666",
    "agente_apelido": "Eloi",
    "agente_nome_completo": "Jose Eloi"
  }
```
Para **Visualizar** um novo Agente de Endemias acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/agente/1022`:
> Path            | Request
> --------------- | ------
> /agente/:id     | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/agente`
> Path            | Request
> --------------- | ------
> /agente/     | GET

## Atividade do Dia
Tipo de Atividade realizada no dia de trabalho <br>
Endpoints:
> Path        | Request
> ----------- | ------
> /atividade     | GET e POST
> /atividade/:id | GET e UPDATE

Para **Cadastrar** uma nova Atividade do Dia acesse:
> Path        | Request
> ----------- | ------
> /atividade     | POST

e informe no corpo da requisição:
```  
{
   "atv_dia_sigla": "T + AQ",
   "atv_dia_descricao": "Tratamento"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"atv_dia_id": 13}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** uma Atividade do Dia acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/atividade/13`:
> Path               | Request
> ------------------ | ------
> /atividade/:id     | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
   "atv_dia_sigla": "T + AQ",
   "atv_dia_descricao": "Tratamento e Aplicação"
}
```
Para **Visualizar** uma Atividade do Dia acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/atividade/13`:
> Path               | Request
> ------------------ | ------
> /atividade/:id     | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/atividade`
> Path           | Request
> -------------- | ------
> /atividade     | GET

## Tipo de Visita
Tipo de Visita realizada no dia de trabalho <br>
Endpoints:
> Path             | Request
> ---------------- | ------
> /visita/tipo     | GET e POST
> /visita/tipo/:id | GET e UPDATE

Para **Cadastrar** um novo Tipo de Visita acesse:
> Path             | Request
> ---------------- | ------
> /visita/tipo     | POST

e informe no corpo da requisição:
```  
{
    "visita_tipo_descricao": "Visita normal"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"visita_tipo_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Tipo de Visita acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/visita/tipo/1`:
> Path                 | Request
> -------------------- | ------
> /visita/tipo/:id     | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
    "visita_tipo_descricao": "Visita Recusada"
}
```
Para **Visualizar** um Tipo de Visita acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/visita/tipo/1`:
> Path                 | Request
> -------------------- | ------
> /visita/tipo/:id     | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/visita/tipo/`
> Path                 | Request
> -------------------- | ------
> /visita/tipo/     | GET

## Tipo de Status de uma Visita
Situação de uma Visita realizada <br>
Endpoints:
> Path               | Request
> ------------------ | ------
> /visita/status/    | GET e POST
> /visita/status/:id | GET e UPDATE

Para **Cadastrar** um novo Tipo de Status de Visita acesse:
> Path               | Request
> ------------------ | ------
> /visita/status/    | POST

e informe no corpo da requisição:
```  
{
   "visita_status_descricao": "Visita Realizada"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"visita_status_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Tipo de Status de Visita acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/visita/status/1`:
> Path               | Request
> --------------------- | ------
> /visita/status/:id    | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
   "visita_status_descricao": "Visita Cancelada"
}
```
Para **Visualizar** um Tipo de Status de Visita acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/visita/status/1`:
> Path                  | Request
> --------------------- | ------
> /visita/status/:id    | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/visita/status`
> Path               | Request
> ------------------ | ------
> /visita/status/    | GET

## Tipo de Imóvel Visitado
Tipo de Imóvel Visitado  <br>
Endpoints:
> Path              | Request
> ----------------- | ------
> /imovel/tipos/    | GET e POST
> /imovel/tipos/:id | GET e UPDATE

Para **Cadastrar** um novo Tipo de Imóvel Visitado acesse:
> Path              | Request
> ----------------- | ------
> /imovel/tipos/    | POST

e informe no corpo da requisição:
```  
{
    "imovel_tipo_descricao": "Residencial"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"imovel_tipo_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Tipo de Imóvel Visitado acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/imovel/tipos/1`:
> Path                 | Request
> -------------------- | ------
> /imovel/tipos/:id    | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
   "imovel_tipo_descricao": "Comercial"
}
```
Para **Visualizar** um Tipo de Imóvel Visitado acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/imovel/tipos/1`:
> Path                 | Request
> -------------------- | ------
> /imovel/tipos/:id    | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/imovel/tipos/`
> Path              | Request
> ----------------- | ------
> /imovel/tipos/    | GET

## Região
Regiões das localidades cadastradas para os ciclos <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /regioes/      | GET e POST
> /regioes/:id   | GET e UPDATE

Para **Cadastrar** uma nova Região acesse:
> Path           | Request
> -------------- | ------
> /regioes/      | POST

e informe no corpo da requisição:
```  
{
    "regiao_ciclo": 6,
    "regiao_ano": 2020, 
    "regiao_categoria": "povoado", 
    "regiao_zona": "urbana", 
    "localidade_localidade_id": 1
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"regiao_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** uma Região acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/regioes/1`:
> Path              | Request
> ----------------- | ------
> /regioes/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
    "regiao_ciclo": 6,
    "regiao_ano": 2020, 
    "regiao_categoria": "bairro", 
    "regiao_zona": "urbana", 
    "localidade_localidade_id": 1
}
```
Para **Visualizar** uma Região acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/regioes/1`:
> Path              | Request
> ----------------- | ------
> /regioes/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/regioes/`
> Path           | Request
> -------------- | ------
> /regioes/      | GET

## Localidade
Localidades cadastradas em um município <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /localidades/      | GET e POST
> /localidades/:id   | GET e UPDATE

Para **Cadastrar** uma nova Localidade acesse:
> Path           | Request
> -------------- | ------
> /localidades/      | POST

e informe no corpo da requisição:
```  
{
    "localidade_nome_localidade": "Crasto",
    "localidade_rua": "Estancia",
    "municipio_municipio_id": 62
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"localidade_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** uma Localidade acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/localidades/1`:
> Path           | Request
> -------------- | ------
> /localidades/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
    "localidade_nome_localidade": "Crasto",
    "localidade_rua": "Dr. Miguel Praças",
    "municipio_municipio_id": 62
}
```
Para **Visualizar** uma Localidade acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/localidades/1`:
> Path           | Request
> -------------- | ------
> /localidades/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/localidades/`
> Path           | Request
> -------------- | ------
> /localidades/      | GET

## Município
Municípios cadastradas servindo de base para Localidades e Regiões <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /municipios/      | GET e POST
> /municipios/:id   | GET e UPDATE

Para **Cadastrar** um novo Município acesse:
> Path           | Request
> -------------- | ------
> /municipios/      | POST

e informe no corpo da requisição:
```  
{
    "municipio_nome": "Estância",
    "municipio_cod_ibge": 2802106,
    "municipio_sigla_uf": "SE"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"municipio_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Município acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/municipios/1`:
> Path           | Request
> -------------- | ------
> /municipios/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
    "municipio_nome": "Santa Luzia do Itanhy",
    "municipio_cod_ibge": 2806305,
    "municipio_sigla_uf": "SE"
}
```
Para **Visualizar** um Município acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/municipios/1`:
> Path           | Request
> -------------- | ------
> /municipios/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/municipios/`
> Path           | Request
> -------------- | ------
> /municipios/      | GET

## Depósitos de focos para Aedes Aegypti
Base de tipos e suas descrições <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /depositos/      | GET e POST
> /depositos/:id   | GET e UPDATE

Para **Cadastrar** um novo Depósito acesse:
> Path           | Request
> -------------- | ------
> /depositos/      | POST

e informe no corpo da requisição:
```  
{
	"depositos_sigla": "A1", 
	"depositos_descricao": "Caixas D`Água"
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"depositos_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Depósito acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/depositos/1`:
> Path           | Request
> -------------- | ------
> /depositos/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
	"depositos_sigla": "A1", 
	"depositos_descricao": "Caixas Dágua"
}
```
Para **Visualizar** um Depósito acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/depositos/1`:
> Path           | Request
> -------------- | ------
> /depositos/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/depositos/`
> Path           | Request
> -------------- | ------
> /depositos/      | GET

## Visitas
Informações coletadas pelo agente de endemias durante uma visita domiciliar <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /visitas/      | GET e POST
> /visitas/:id   | GET e UPDATE

Para **Cadastrar** uma nova Visita acesse:
> Path           | Request
> -------------- | ------
> /visitas/      | POST

e informe no corpo da requisição:
```  
{
	"visita_lado_da_rua": "47-A", 
	"visita_n_casa": 215, 
	"visita_observacao": "Sem Observações",
	"visita_cns_responsavel": "333331111144444",
	"visita_data_nasc_responsavel": "15/12/2000",
	"regiao_id": 1,
	"visita_tipo_id": 1,
	"imovel_tipo_id": 1,
	"visita_status_id": 3,
	"agente_id": 1,
	"atv_dia_id": 13
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"visita_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** uma Visita acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/visitas/1`:
> Path           | Request
> -------------- | ------
> /visitas/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
	"visita_lado_da_rua": "47-A", 
	"visita_n_casa": 216, 
	"visita_observacao": "Sem Observações",
	"visita_cns_responsavel": "333331111144444",
	"visita_data_nasc_responsavel": "15/12/2000",
	"regiao_id": 1,
	"visita_tipo_id": 1,
	"imovel_tipo_id": 1,
	"visita_status_id": 3,
	"agente_id": 1,
	"atv_dia_id": 13
}
```
Para **Visualizar** uma Visita acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/visitas/1`:
> Path           | Request
> -------------- | ------
> /visitas/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/visitas/`
> Path           | Request
> -------------- | ------
> /visitas/      | GET

## Depósitos por Visita
Informações sobre depósitos identificados ou tratados pelo agente de endemias durante uma visita domiciliar <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /depositosvisitas/      | GET e POST
> /depositosvisitas/:id   | GET e UPDATE

Para **Cadastrar** novos Depósitos de Visitas acesse:
> Path           | Request
> -------------- | ------
> /depositosvisitas/      | POST

e informe no corpo da requisição:
```
{
	"depositosvisitas_larv1_tipo": "Larvicida Starycide",
	"depositosvisitas_larv1_qtd": 24,
	"depositosvisitas_larv1_qtd_dep_tratados": 2,
	"depositosvisitas_larv2_tipo": "Larvicida Starycide",
	"depositosvisitas_larv2_qtd": 25,
	"depositosvisitas_larv2_qtd_dep_tratados": 3,
	"depositosvisitas_adulticida_tipo": "Adulticida Sccipt",
	"depositosvisitas_larv1_qtd_cargas": 7,
	"depositos_id": 1,
	"visita_id": 5
}
```
Uma resposta em JSON é retornada em caso de sucesso, com o campo `{"depositosvisitas_id": 1}` informando o ID cadastrado e os demais campos enviados anteriormente.<br>
Para **Editar** um Depósito de Visita acesse o recurso informando o ID do registro que deseja alterar, por exemplo: `/depositosvisitas/1`:
> Path           | Request
> -------------- | ------
> /depositosvisitas/:id      | UPDATE ou PUT

e informe no corpo da requisição as mudanças que pretende realizar:<br>
```  
{
	"depositosvisitas_larv1_tipo": "Larvicida Starycide",
	"depositosvisitas_larv1_qtd": 24,
	"depositosvisitas_larv1_qtd_dep_tratados": 2,
	"depositosvisitas_larv2_tipo": "Larvicida Starycide",
	"depositosvisitas_larv2_qtd": 25,
	"depositosvisitas_larv2_qtd_dep_tratados": 3,
	"depositosvisitas_adulticida_tipo": "Adulticida Sccipt",
	"depositosvisitas_larv1_qtd_cargas": 7,
	"depositos_id": 1,
	"visita_id": 5
}
```
Para **Visualizar** um Depósito de Visita acesse o recurso informando o ID do registro que deseja consultar, por exemplo: `/depositosvisitas/1`:
> Path           | Request
> -------------- | ------
> /depositosvisitas/:id      | GET
ou caso deseje consultar todos os registros, apenas acesse o recurso com uma requisição GET, por exemplo: `/depositosvisitas/`
> Path           | Request
> -------------- | ------
> /depositosvisitas/      | GET

## Busca de agentes cadastrados
Informações sobre agentes de endemias cadastrados para simplificar o processo de login no aplicativo <br>
Endpoints:
> Path           | Request
> -------------- | ------
> /sessions      | POST

Para **Buscar** um usuário agente de endemias acesse:
> Path           | Request
> -------------- | ------
> /sessions/     | POST

e informe no corpo da requisição:
```
{
  "agente_cns": "999990000077777",
}
```
Uma resposta em JSON é retornada em caso de sucesso, com os campos `{"agente_id, agente_cns, agente_apelido e agente_nome_completo}`. Dados necessários para apresentar na tela de Dashboard do aplicativo. <br>