# Web API - .NET 8 (ASP.NET Core) com Docker + CI/CD Azure DevOps

Este projeto é uma **ASP.NET Core Web API em .NET 8** configurada para:

- Execução via Docker
- Pipeline CI/CD no Azure DevOps
- Deploy automatizado para Azure App Service (Container)
- Publicação de imagem no Azure Container Registry (ACR)

---

# 📋 Pré-requisitos

- .NET SDK 8.0
- Docker Desktop
- Conta no Azure
- Azure DevOps Organization
- Azure CLI (opcional)

Verificar instalações:

```bash
dotnet --version
docker --version
```

---


# 🐳 Docker

## Dockerfile

Crie um arquivo `Dockerfile` na raiz do projeto:

```dockerfile
# Stage 1 - Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

COPY *.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /out

# Stage 2 - Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /out .

EXPOSE 8080

ENTRYPOINT ["dotnet", "Projeto.dll"]
```

---

## Build local da imagem

```bash
docker build -t APITempoDIO:local .
```

Executar container:

```bash
docker run -p 8080:8080 APITempoDIO:local
```

A API estará disponível em:

```
http://localhost:8080
```

---

# ☁️ Azure - Estrutura Recomendada

Criar no Azure:

- Azure Container Registry (ACR)
- Azure App Service (Linux)
- Service Connection no Azure DevOps

---

# 🚀 CI/CD - Azure DevOps

Criar arquivo:

```
azure-pipelines.yml
```

---

## Pipeline YAML Completo

```yaml
trigger:
- main

variables:
  imageName: 'APITempoDIO'
  dockerRegistryServiceConnection: 'ACR-ServiceConnection'
  containerRegistry: 'meuregistro.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/Dockerfile'
  tag: '$(Build.BuildId)'

stages:

- stage: Build
  displayName: Build and Push Image
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:

    - task: Docker@2
      displayName: Build and Push
      inputs:
        command: buildAndPush
        repository: $(imageName)
        dockerfile: $(dockerfilePath)
        containerRegistry: $(dockerRegistryServiceConnection)
        tags: |
          $(tag)
          latest

- stage: Deploy
  displayName: Deploy to App Service
  dependsOn: Build
  jobs:
  - job: Deploy
    pool:
      vmImage: 'ubuntu-latest'
    steps:

    - task: AzureWebAppContainer@1
      displayName: Deploy to Azure Web App
      inputs:
        azureSubscription: 'Azure-ServiceConnection'
        appName: 'nome-do-app-service'
        containers: '$(containerRegistry)/$(imageName):$(tag)'
```

---

# 🔐 Service Connections Necessárias

No Azure DevOps → Project Settings → Service Connections:

1. Azure Resource Manager
2. Docker Registry (Azure Container Registry)

---

# 🌎 Configuração de Variáveis no Azure

No Azure App Service:

```
Configuration → Application Settings
```

Adicionar:

- ASPNETCORE_ENVIRONMENT
- ConnectionStrings
- Secrets

Nunca armazenar secrets no repositório.

---

# 🧪 Fluxo do Pipeline

1. Commit na branch `main`
2. Pipeline executa:
   - Build da imagem Docker
   - Push para ACR
   - Deploy automático para App Service

---

# 🗂️ Publicação Manual (Opcional)

```bash
docker tag APITempoDIO meuregistro.azurecr.io/APITempoDIO:latest
docker push meuregistro.azurecr.io/APITempoDIO:latest
```

---

# 🔎 Logs no Azure

Azure Portal → App Service → Log Stream

---

# 🧹 Comandos Úteis

Limpar imagens locais:

```bash
docker system prune -a
```

Publicar manual .NET:

```bash
dotnet publish -c Release
```

---

# 🏗️ Arquitetura do Deploy

```
Azure DevOps
     ↓
Build Docker Image
     ↓
Push para ACR
     ↓
Azure App Service (Linux Container)
     ↓
Aplicação rodando
```

---

# 📌 Observações Importantes

- App Service deve estar configurado como **Linux**
- Porta exposta deve ser 8080
- .NET 8 deve estar como TargetFramework no .csproj:

```xml
<TargetFramework>net8.0</TargetFramework>
```

---

