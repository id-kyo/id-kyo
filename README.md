# Caio Vinícius

**Cloud e DevOps · Infraestrutura como código · Kubernetes · GitOps**

Trabalho com infraestrutura em nuvem, automação e entrega contínua. Uso este espaço para documentar decisões de arquitetura e compartilhar laboratórios que outras pessoas possam reproduzir.

[LinkedIn](https://www.linkedin.com/in/nascimento-csv/) · [E-mail](mailto:nascimento.csv@gmail.com) · [Credenciais no Credly](https://www.credly.com/users/nascimentocsv)

## Projetos em destaque

### [Arquitetura em três camadas na AWS](https://github.com/id-kyo/terraform/tree/master/intermediary-project/infra-3tier)

Como separar a entrada HTTP dos servidores de aplicação e do banco de dados? O laboratório mostra o caminho da requisição pelo balanceador e as regras que limitam o acesso ao MySQL. Inclui um diagrama, duas zonas de disponibilidade e exemplos de Auto Scaling.

### [Estimativa de custos com Terraform](https://github.com/id-kyo/terraform/tree/master/complex-project/aws-pricing-modules)

Quanto muda a estimativa mensal ao alterar a quantidade de instâncias? Dois exercícios mostram como comparar preços de EC2 e EBS usando os filtros do catálogo da AWS.

### [Entrega gradual com Traefik e Gateway API](https://github.com/id-kyo/kubernetes/tree/master/projects/traefik)

Como testar uma versão candidata no Kubernetes antes de liberar todo o tráfego? Com Traefik e Kustomize, o laboratório envia 10% das requisições para a candidata, permite escolhê-la por cabeçalho e mostra como voltar à versão estável alterando apenas a rota.

## Laboratórios

| Repositório | Por onde começar |
| --- | --- |
| [Docker](https://github.com/id-kyo/docker) | Criar uma imagem, conectar serviços com Compose e consultar métricas no Grafana. |
| [Kubernetes](https://github.com/id-kyo/kubernetes) | Identificar o Pod que respondeu com Whoami, comparar [políticas de escala](https://github.com/id-kyo/kubernetes/tree/master/projects/hpa) e testar o [Ingress com Helm](https://github.com/id-kyo/kubernetes/tree/master/projects/helm/hpa-deployment). |
| [Terraform](https://github.com/id-kyo/terraform/blob/master/INDEX.md) | Explorar 16 exercícios de AWS, incluindo [módulos aninhados para SNS, SQS e ECR](https://github.com/id-kyo/terraform/tree/master/nested-modules) com testes locais. |

## Ferramentas

| Área | Tecnologias |
| --- | --- |
| Nuvem | AWS, Azure e Google Cloud |
| Infraestrutura como código e configuração | Terraform, Pulumi, CloudFormation e Ansible |
| Contêineres e plataformas | Docker, Kubernetes, Helm e Rancher |
| Entrega contínua e GitOps | GitLab CI/CD e Argo CD |
| Observabilidade e custos | Prometheus, Grafana e Infracost |
| Automação e desenvolvimento | Linux, Bash, Git, Python, Node.js, JavaScript, HTML e CSS |

## Certificações

<div>
  <a href="https://www.credly.com/users/nascimentocsv">
    <img src="https://images.credly.com/size/340x340/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="105" alt="AWS Certified Cloud Practitioner">
  </a>
  <a href="https://www.credly.com/users/nascimentocsv">
    <img src="https://images.credly.com/size/680x680/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="105" alt="AWS Certified Solutions Architect – Associate">
  </a>
  <a href="https://www.credly.com/users/nascimentocsv">
    <img src="https://images.credly.com/images/f28f1d88-428a-47f6-95b5-7da1dd6c1000/KCNA_badge.png" width="105" alt="KCNA">
  </a>
</div>

<details>
<summary>Estatísticas do GitHub</summary>

<p align="center">
  <img alt="Atividade no GitHub" height="155" src="https://github-readme-stats.shion.dev/api?username=id-kyo&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true" />
  <img alt="Linguagens dos repositórios" height="155" src="https://github-readme-stats.shion.dev/api/top-langs/?username=id-kyo&layout=compact&theme=tokyonight" />
</p>

</details>
