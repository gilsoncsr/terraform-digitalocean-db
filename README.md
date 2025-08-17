# Terraform DigitalOcean Database

Infraestrutura como código para banco de dados PostgreSQL na DigitalOcean usando Terraform, desenvolvido durante o NLW Unite da Rocketseat.

## 🚀 Tecnologias

- **Terraform**: Infraestrutura como código
- **DigitalOcean**: Provedor de nuvem
- **PostgreSQL**: Sistema de banco de dados
- **Docker**: Containerização do ambiente

## 📁 Estrutura do Projeto

```
terraform-digitalocean-db/
├── api/           # API da aplicação
├── terraform/     # Configurações Terraform
│   ├── main.tf    # Recursos principais
│   ├── providers.tf # Configuração dos provedores
│   └── variables.tf # Variáveis de entrada
└── docker-compose.yml # Configuração Docker
```

## ⚙️ Configuração

1. Configure o token da DigitalOcean:

```bash
export DIGITALOCEAN_TOKEN="seu-token-aqui"
```

2. Navegue para a pasta terraform:

```bash
cd terraform
```

3. Inicialize o Terraform:

```bash
terraform init
```

4. Planeje a infraestrutura:

```bash
terraform plan
```

5. Aplique as mudanças:

```bash
terraform apply
```

## 🏗️ Recursos Criados

- **Database Cluster**: Cluster de banco PostgreSQL
- **Database**: Instância de banco de dados
- **Region**: Região de implantação (NYC1)

## 🔧 Variáveis Configuráveis

- **Engine**: PostgreSQL 16
- **Size**: db-s-1vcpu-1gb
- **Region**: nyc1
- **Node Count**: 1 nó

## 🐳 Docker

Para desenvolvimento local, use o docker-compose:

```bash
docker-compose up -d
```

## 📝 Licença

Este projeto foi desenvolvido durante o NLW Unite da Rocketseat.
