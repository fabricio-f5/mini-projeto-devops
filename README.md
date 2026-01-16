# Mini Projeto DevOps 🚀

## Descrição
Aplicação simples em Python (Flask) rodando em container Docker
em uma EC2 na AWS.

## Tecnologias
- AWS EC2
- Docker
- GitHub
- Python (Flask)

## Como executar
```bash
docker build -t devops-app .
docker run -d -p 80:5000 devops-app
