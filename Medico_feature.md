# API Rest Crud Cadastro de médico 👨‍🔬

Get - http://localhost:8080/api/v1/medico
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
# Fluxo classes método crud médico 

* Model: Medico
* DTO: MedicoDTO
* MedicoRepository para utilização do findAll
* MedicoService
* EntityNotFoundException - tratamentos de exeções
* MedicoMapper - Interface responsável por : realizar uma conversão de um objetos
* MedicoController: responsável tanto por receber requisições como por enviar a resposta ao usuário.








