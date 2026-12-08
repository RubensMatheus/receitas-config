# receitas-config

Configuração dos microsserviços do Livro de Receitas, servida pelo Spring Cloud Config Server.

- `application.yml`: comum a todos os serviços (Eureka, Actuator, tracing).
- `<servico>.yml`: propriedades de cada serviço (`gateway`, `ms-receitas`, `ms-assistente`).
- `application-chaos-monkey.yml`: Chaos Monkey dos serviços com o perfil `chaos-monkey`.

Depois de um commit, `POST /actuator/refresh` em cada instância aplica a mudança sem reiniciar.
