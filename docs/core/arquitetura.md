# Arquitetura do Core

[Voltar](README.md)

- Domain: conceitos do domínio.
- Contracts: interfaces e formatos compartilhados.
- Application: gerenciamento de módulos e Event Bus.
- Infrastructure: SQLite, EF Core e descoberta de manifestos.
- Api: REST, WebSocket, autenticação, dispositivos e diagnóstico.
- UnitTests e IntegrationTests: testes de componentes e API.

O Core é o serviço central local. As interfaces Desktop, Android e Web e os demais módulos são planejados, não entregues pelo Core. O Event Bus distribui notificações internas; SQLite guarda configurações e eventos; WebSocket comunica eventos a clientes autorizados. Não há garantia de entrega nem isolamento individual de eventos. TLS, descoberta de rede e credenciais persistentes continuam pendentes.
