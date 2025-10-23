# 🧠 Gerenciamento de Instâncias EC2 na AWS - DIO

## 📋 Descrição do Desafio
Este projeto foi desenvolvido como parte do laboratório da **Digital Innovation One (DIO)** com o objetivo de consolidar os conhecimentos adquiridos sobre o gerenciamento de instâncias EC2 na AWS.  
O desafio propõe a criação de um repositório organizado e documentado, servindo como material de apoio e consulta para estudos e futuras implementações.

## 🎯 Objetivos de Aprendizagem
Ao concluir este projeto, você será capaz de:

- ✅ Aplicar conceitos aprendidos sobre EC2 em um ambiente prático.
- ✅ Documentar processos técnicos de forma clara e estruturada.
- ✅ Utilizar o **GitHub** para compartilhar documentação técnica e registrar aprendizados.

## ☁️ Conceitos Aplicados
Durante o desenvolvimento do laboratório, foram estudados e aplicados os seguintes conceitos:

- **O que é o Amazon EC2 (Elastic Compute Cloud)**
- **Criação de Instâncias EC2**
- **Configuração de Segurança**
- **Conexão à Instância**
- **Gerenciamento de Instâncias**

## 🪄 Passo a Passo Realizado
1. **Criação da Instância**
   - Nome: `DIO-Lab-EC2`
   - AMI: Ubuntu Server 22.04 LTS
   - Tipo: `t2.micro`
   - Configuração de chaves e segurança

2. **Conexão via Terminal**
   ```bash
   ssh -i "minha-chave.pem" ubuntu@ec2-xx-xx-xx-xx.compute-1.amazonaws.com
   sudo apt update && sudo apt upgrade -y
   ```

3. **Configuração de Servidor Web**
   ```bash
   sudo apt install apache2 -y
   ```

4. **Encerramento da Instância**
   - Instância parada e encerrada após testes.

## 🧾 Anotações e Insights
- EC2 é flexível e escalável.
- Key Pairs garantem a segurança do acesso.
- Security Groups funcionam como firewalls.
- CloudWatch auxilia no monitoramento.
- AWS CLI pode automatizar processos.

## 🖼️ Estrutura de Pastas
```
/aws-ec2-lab-dio
│   README.md
└── images/
    ├── ec2-dashboard.png
    ├── apache-running.png
    └── security-group.png
```

## 🧰 Ferramentas e Tecnologias
- AWS EC2
- Ubuntu Server
- Apache2
- Git & GitHub
- Markdown

## 💡 Aprendizados
> “Entender como gerenciar instâncias EC2 me ajudou a compreender como a nuvem funciona na prática — desde a criação até o controle de acesso e custo.”

## 🪴 Próximos Passos
- Automatizar via AWS CLI
- Configurar domínio próprio
- Integrar com S3, CloudFront e RDS

## 👩‍💻 Autora
**Nayara Souza**  
💬 *"Buscando sempre aprender, evoluir e contribuir com o crescimento de empresas inovadoras."*

🔗 [Meu GitHub](https://github.com/)
📧 Contato: *adicione seu e-mail, se desejar*

## 📚 Referências
- [Documentação Oficial AWS - EC2](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/concepts.html)
- [Guia Markdown GitHub](https://www.markdownguide.org/basic-syntax/)
- [GitHub Documentation](https://docs.github.com/)
- [DIO - Formação AWS Cloud Practitioner](https://web.dio.me/)
