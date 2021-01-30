# API Rest Crud Cadastro de médico 👨‍🔬

Para acessar essa implementação você deve baixar a branch: medico_feature   <br />
Passo 1 - git clone no projeto  <br />
git clone https://github.com/renatoredes/exemplos_api_rest.git  <br />

Passo 2 - git checkout medico_feature  <br />

Passo 3 - Adicionar no application.properties suas configurações de banco de dados.<br />

Passo 4 - Maven Update execultar o projeto.<br />

Passo 5 - execultar no Postman as url para testar. <br />

* Get - http://localhost:8080/api/v1/medico

```json
[
    {
        "id": 1,
        "nome": "Lucas",
        "sobreNome": "Ferreira",
        "rg": "",
        "cpf": "95094752030",
        "crmMedico": "1111111",
        "especialidade": "Clinico geral",
        "email": "medico@teste.com.br",
        "laudoMedicos": [
            {
                "id": 1,
                "descricaoLaudoMedico": "teste"
            }
        ]
    }
]
```
* Post - http://localhost:8080/api/v1/medico
```json
    {
       
        "nome": "Lucas",
        "sobreNome": "Ferreira",
        "rg": "",
        "cpf": "73498948059",
        "crmMedico": "1111111",
        "especialidade": "Clinico geral",
        "email": "medico@teste.com.br",
        "laudoMedicos": [
            {
                "descricaoLaudoMedico": "teste"
            }
        ]
    }

```

* GET/ID - http://localhost:8080/api/v1/medico/1
```json
    
{
    "id": 1,
    "nome": "Lucas",
    "sobreNome": "Ferreira",
    "rg": "",
    "cpf": "95094752030",
    "crmMedico": "1111111",
    "especialidade": "Clinico geral",
    "email": "medico@teste.com.br",
    "laudoMedicos": [
        {
            "id": 1,
            "descricaoLaudoMedico": "teste"
        }
    ]
}

```

* PUT/ID - http://localhost:8080/api/v1/medico/1
```json
{
    "id": 1,
    "nome": "Lucas",
    "sobreNome": "Silveira",
    "rg": "",
    "cpf": "95094752030",
    "crmMedico": "1111111",
    "especialidade": "Clinico geral",
    "email": "medico@teste.com.br",
    "laudoMedicos": [
        {
            "id": 1,
            "descricaoLaudoMedico": "teste"
        }
    ]
}

```

* DELETE/ID http://localhost:8080/api/v1/medico/2
```json
 return 204 No Content
```
# Fluxo classes método crud médico 

* Model: Medico
* DTO: MedicoDTO
* MedicoRepository para utilização do findAll
* MedicoService
* EntityNotFoundException - tratamentos de exeções
* MedicoMapper - Interface responsável por : realizar uma conversão de um objetos
* MedicoController: responsável tanto por receber requisições como por enviar a resposta ao usuário.








