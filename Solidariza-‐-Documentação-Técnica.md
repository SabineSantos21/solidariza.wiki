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
