# Watson: Estrutura em camadas com .NET 6

Projeto de estudo em **C# / ASP.NET Core (.NET 6)** com a **estrutura base** de uma aplicação em camadas, preparada para receber mensagens com um `contexto` e integrar com o **Watson**.

> **Em construção.** Este repositório registra a etapa inicial: a organização das camadas, os DTOs de mensagem e a API de exemplo. A lógica de integração ainda será implementada.

---

## O que este projeto pratica

- Organização de uma solução em camadas (Host, Application, Domain, Infra)
- Criação de **DTOs** de entrada e saída com `Newtonsoft.Json` e validação por `DataAnnotations`
- Definição de contratos por **interfaces** antes da implementação
- API Web com **Swagger / OpenAPI** (projeto `Watson`)
- Aplicação **MVC** como host (projeto `Exercicio.Host`)

---

## Estrutura

```
Watson.sln
├── Watson                    → API de exemplo com Swagger (WeatherForecast)
├── Exercicio.Host            → Aplicação ASP.NET Core MVC (camada de apresentação)
├── Exercicio.Application     → DTOs (MensagemRecebida / MensagemEnviada) e interfaces
├── Exercicio.Domain          → Models e interfaces de serviço
└── Exercicio.Infra.Data      → Acesso a dados (a implementar)
```

### Mensagens

Os DTOs seguem o formato JSON abaixo, com o campo `contexto` obrigatório na entrada:

```json
{ "contexto": "texto da mensagem" }
```

---

## Como executar

**Pré-requisito:** [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)

```bash
git clone https://github.com/manu4566/watson-mensagens-dotnet.git
cd watson-mensagens-dotnet

dotnet restore

# API de exemplo (Swagger disponível em /swagger no ambiente Development)
dotnet run --project Watson

# Aplicação MVC
dotnet run --project Exercicio.Host
```

---

## Tecnologias

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_6-512BD4?style=flat&logo=dotnet&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

---

## Próximos passos

- [ ] Implementar `IProcessarMensagemRecebida` na camada de Application
- [ ] Criar o modelo `Mensagem` e o serviço de domínio
- [ ] Implementar a integração com o Watson na camada de Infra
- [ ] Expor o fluxo em um endpoint da API

---

Autora: [Emanuela](https://github.com/manu4566)
