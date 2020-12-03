### Exemplo CRUD 
* Neste exemplo temos Padrões de Projetos + Spring Boot + JPA + JPQL. <br />

* Branch:  exemplo-api-rest-utilizando-jpa-jpql. <br />

* Modelagem de dados inicial 
* Este modelo pode ser evoluído ? Sim informe em nosso grupo crie sua branch e realize a implemtanção. <br />
* Estamos evoluindo este exemplo 😀

![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/entidade_medico_consulta.png)


### Hierarquia de package deste exemplo 

* domain: Domain Model Patterns são padrões de desenvolvimento e estruturação de aplicações cujo domínio é o principal.

* model: (Modelos) fazem parte da arquitetura MVC. Eles representam os dados, as regras e a lógica de negócio.

* repository: Os Repositórios possuem acesso direto a camada de dados podendo persistir dados e realizar as consultas. 
Um repositório também pode consultar diretamente serviços externos.

* service: Os Serviços de Domínio implementam a lógica de negócios além das tarefas de negócio ficam todas validações 
tratamento de exceção antes de persistir os dados no banco de dados da aplicação.

* controller: As classes de Controller é semelhante ao controlador MVC elas lidam com solicitações HTTP
de entrada e envia uma resposta de volta ao chamador.

### Print teste localmente utilizando a API 

### GET

![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/GetMedicos.png)

### GET/ID
![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/GetIDMedicos.png)

### PUT
![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/PutMedico.png)

### PATCH
![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/PATCH.png)

### DELETE
![cat](https://github.com/renatoredes/exemplo_crud_jpa_api_padroes/blob/main/screenshot/DeleteMedico.png)
