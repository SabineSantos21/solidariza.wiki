# **Solidariza**

Bem-vindo(a) à documentação do **Solidariza**, uma aplicação desenvolvida para conectar doadores, voluntários e organizações, facilitando campanhas de doação e voluntariado.

---

## **Descrição do Software**
**Solidariza** é uma plataforma criada com o objetivo de aproximar pessoas interessadas em contribuir para causas solidárias, permitindo que:
- **Doadores** encontrem campanhas confiáveis para realizar suas doações.
- **Voluntários** descubram oportunidades para se engajar em ações voluntárias.
- **Organizações** promovam, gerenciem e acompanhem campanhas e atividades sociais.

A missão do projeto é **facilitar a conexão entre os interessados em ajudar e as instituições que necessitam de suporte**, garantindo transparência, praticidade e uma experiência amigável.

---

## **Tecnologias Utilizadas**

A arquitetura do **Solidariza** aproveita tecnologias modernas e escaláveis para garantir otimização e confiabilidade:

| Componente           | Tecnologia        |
|-----------------------|-------------------|
| **Backend**          | .NET             |
| **Frontend**         | Angular          |
| **Banco de Dados**   | MySQL            |
| **Hospedagem**       | Azure            |

### **Ferramentas de Suporte**
Além das tecnologias principais, o projeto utiliza ferramentas para aumentar a eficiência e melhorar a qualidade do software:
1. **Controle de Versão:**
   - GitHub para versionamento do código e rastreamento de tarefas.
2. **CI/CD (Pipeline):**
   - **GitHub Actions:** Automatiza testes, análise de código e deploy.
3. **Monitoramento:**
   - **Azure Application Insights:** Garantia de desempenho e coleta de métricas.
4. **Qualidade de Código:**
   - **SonarQube Cloud:** Identifica possíveis bugs e garante qualidade técnica.

---

## **Funcionalidades Principais**

### **Para Doadores**
- Cadastro de doações em campanhas específicas.
- Histórico de contribuições realizadas.

### **Para Voluntários**
- Busca por campanhas de voluntariado baseadas em localidade ou perfil de atuação.
- Inscrição e acompanhamento de atividades.

### **Para Organizações**
- Criação e gerenciamento de campanhas (doação ou voluntariado).
- Visualização de relatórios em tempo real sobre arrecadações e engajamento.

---

## **Arquitetura do Sistema**

O **Solidariza** foi construído seguindo uma arquitetura de **três camadas** para promover organização, escalabilidade e manutenção facilitada. A arquitetura inclui os seguintes principais componentes:  
1. **Frontend:** Desenvolvido em Angular. 
Framework completo, alta performance, componentização e suporte para interfaces ricas.

2. **Backend:** API criada em .NET.
Alta performance, segurança integrada, compatibilidade com Azure e APIs REST modernas.
  
3. **Banco de Dados:** MySQL para armazenamento relacional dos dados.
Estrutura relacional, confiabilidade e integração fácil com o backend.

```text
Frontend (Angular) <-> Backend (.NET API) <-> Banco de Dados (MySQL)
         ↑                                           ↑
Hospedagem e Monitoramento: Azure             Hospedagem e Monitoramento: Azure
```

# **Ferramentas Utilizadas no Solidariza**

O desenvolvimento do **Solidariza** contou com uma série de ferramentas que facilitaram o processo de criação, automação, monitoramento e qualidade do software. Abaixo está uma descrição detalhada de cada ferramenta usada, bem como sua importância e os benefícios para o projeto.

---

## **1. Hospedagem: Microsoft Azure**

### **O que é?**
- **Azure** é uma plataforma de cloud computing da Microsoft.
- Proporciona serviços como hospedagem de sites, APIs, gerenciamento de banco de dados e monitoramento de aplicações.

### **Como foi utilizada no Solidariza?**
- Hospedagem da API backend e do frontend Angular.
- Provisão de serviços de banco de dados MySQL em um ambiente gerenciado.
- Monitoramento de desempenho por meio do **Azure Application Insights**.

### **Por que Azure?**
- Escalabilidade automática: A infraestrutura ajusta-se a picos de uso sem intervenção manual.
- Soluções integradas: Suporte nativo para tecnologias como .NET e MySQL.
- Facilidade de gestão: Backups automatizados e alto controle sobre a infraestrutura.

---

## **2. Controle de Versão: GitHub**

### **O que é?**
- O GitHub é uma plataforma de colaboração e controle de versão baseada em Git, amplamente utilizada por desenvolvedores.

### **Como foi utilizado no Solidariza?**
- Armazenamento do código-fonte do projeto (backend e frontend).
- Gerenciamento de issues para atribuição de tarefas e rastreamento de bugs.
- Integração com workflows do **GitHub Actions** para automação de CI/CD.

### **Por que GitHub?**
- Ampla adoção no mercado, com ferramentas intuitivas de colaboração.
- Integração perfeita com **GitHub Actions**, facilitando pipelines automatizados.
- Suporte para documentação no formato de Wiki para centralizar informações do projeto.

---

## **3. Automação de CI/CD: GitHub Actions**

### **O que é?**
- **GitHub Actions** é uma ferramenta de integração contínua e entrega contínua (CI/CD) que permite a automação de workflows no ciclo de vida do software.

### **Como foi utilizado no Solidariza?**
- Execução automática de:
  - **Testes unitários** para garantir a qualidade do backend.
  - **Análise de qualidade de código** com SonarQube.
  - **Deploy automatizado** para o Azure após validações bem-sucedidas.
- Gatilhos configurados para rodar pipelines sempre que há commits ou pull requests.

### **Por que GitHub Actions?**
- Automação completa integrada ao repositório do GitHub.
- Redução de erros manuais e aumento da confiabilidade do código.
- Facilidade de configuração com suporte a YAML.

---

## **4. Monitoramento: Azure Application Insights**

### **O que é?**
- Ferramenta de monitoramento de desempenho e diagnóstico oferecida pela Microsoft Azure.

### **Como foi utilizado no Solidariza?**
- Coleta de **métricas em tempo real**, como:
  - Tempo de resposta de requisições da API.
  - Taxa de erros ocorridos nos endpoints.
  - Informações sobre desempenho do banco de dados.
- Configuração de alertas para identificar falhas e gargalos no sistema.

### **Por que Azure Application Insights?**
- Integração nativa com aplicações .NET e Azure.
- Diagnósticos detalhados, úteis para corrigir problemas rapidamente.
- Visualização clara de dados e relatórios personalizáveis.

---

## **5. Análise de Qualidade: SonarQube Cloud**

### **O que é?**
- O SonarQube é uma ferramenta para análise estática de código, que identifica problemas de qualidade e segurança no software.

### **Como foi utilizado no Solidariza?**
- Configuração no pipeline CI/CD para validação do código antes do deploy.
- Principais análises realizadas:
  - Identificação de duplicações de código.
  - Medição da cobertura de testes unitários.
  - Detecção de vulnerabilidades de segurança no backend.

### **Por que SonarQube?**
- Garantia de que o código esteja sempre dentro de altos padrões de qualidade.
- Redução de débito técnico, graças às sugestões automáticas de melhoria.
- Auxílio no monitoramento de métricas importantes, como complexidade ciclomática.

---

## **6. Banco de Dados Gerenciado: Azure Database for MySQL**

### **O que é?**
- Serviço gerenciado de banco de dados relacional MySQL na plataforma Azure.

### **Como foi utilizado no Solidariza?**
- Armazenamento seguro de informações, como:
  - Usuários (doador, voluntário, organizações).
  - Campanhas e suas participações.
  - Histórico de doações realizadas.
- Configuração automatizada de backups e otimização do desempenho do banco.

### **Por que usar um banco gerenciado no Azure?**
- Redução do esforço operacional com backups automáticos.
- Alta disponibilidade e recuperação em caso de falhas.
- Escalabilidade conforme o volume de dados cresce.

---

## **7. Planejamento e Organização: GitHub Issues**

### **O que é?**
- Sistema de gerenciamento de tarefas integrado ao GitHub.

### **Como foi utilizado no Solidariza?**
- Rastrear de forma eficaz tarefas e bugs relacionados ao projeto.
- Organização de sprints de desenvolvimento com base nas prioridades das funcionalidades.
- Registros de discussão e progresso sobre cada atividade vinculada ao repositório.

### **Por que GitHub Issues?**
- Integração direta com o repositório de código.
- Transparência: fácil para qualquer colaborador ver o status de tarefas pendentes.
- Histórico claro de decisões ou problemas encontrados durante o desenvolvimento.

---

## **Resumo das Ferramentas**

| Ferramenta                    | Uso no Projeto                                                                 |
|-------------------------------|------------------------------------------------------------------------------|
| **Azure**                     | Hospedagem de frontend, backend e banco de dados; monitoramento com Application Insights. |
| **GitHub**                    | Versionamento de código e centralização de tarefas no GitHub Issues.         |
| **GitHub Actions**            | Pipeline CI/CD para automação de testes, análise e deploy.                  |
| **SonarQube**                 | Garantia de qualidade do código através de análises estáticas automáticas.  |
| **Azure Application Insights**| Monitoramento de desempenho e coleta de métricas do sistema.                |
| **Azure Database for MySQL**  | Banco de dados gerenciado para armazenar informações de campanhas e usuários.|

---
## **8. Testes Unitários**

Os testes unitários foram incluídos no pipeline como parte fundamental para garantir a qualidade da aplicação. Implementados tanto no **backend** quanto no **frontend**, os testes automatizados garantem que cada funcionalidade funcione conforme o esperado, mesmo após alterações no código.
---
## **Conclusão**

As ferramentas selecionadas para o desenvolvimento do **Solidariza** foram escolhidas com base em três pilares principais:
1. **Automação:** Redução do trabalho manual com CI/CD bem configurado.
2. **Escalabilidade:** Uso do Azure como hospedagem para suportar o crescimento do projeto.
3. **Qualidade:** Ferramentas como **SonarQube** e **Azure Application Insights** garantiram códigos limpos e desempenho otimizado.

Essas tecnologias aumentaram a eficiência da equipe, possibilitando o desenvolvimento de um sistema robusto e confiável.
