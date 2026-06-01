# 🔍 Kubernetes Resource Report

> Projeto de estudos sobre Kubernetes e gerenciamento de recursos em clusters, com script Python que inspeciona pods e gera relatório de uso de CPU/memória com recomendações. Atividade acadêmica para cumprimento de horas complementares.

---

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [O que o script faz](#o-que-o-script-faz)
- [Arquitetura](#arquitetura)
- [Como Usar](#como-usar)
- [Exemplo de Saída](#exemplo-de-saída)
- [Conceitos Kubernetes](#conceitos-kubernetes)
- [Boas Práticas de Recursos](#boas-práticas-de-recursos)
- [Referências](#referências)

---

## Sobre o Projeto

Em clusters Kubernetes, é comum ter recursos **mal dimensionados** — pods pedindo muito mais CPU/memória do que usam (overprovisioning) ou sem limites definidos (risco de OOM kill). Este script analisa todos os pods do cluster e gera um relatório com sugestões de ajuste.

### Problemas que resolve

| Problema | Impacto | O script detecta? |
|----------|---------|-------------------|
| Sem requests definidos | Scheduler não garante recursos | ✅ |
| Sem limits definidos | Pod pode consumir tudo do node | ✅ |
| Limits < Requests | Configuração inválida | ✅ |
| Overprovisioning | Desperdício de recursos e custo | ✅ |

---

## O que o script faz

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Conecta ao      │────►│  Lista todos os  │────►│  Analisa         │
│  cluster K8s     │     │  pods/containers │     │  requests/limits │
│  (kubeconfig)    │     │  (all namespaces)│     │                  │
└──────────────────┘     └──────────────────┘     └────────┬─────────┘
                                                            │
                                                            ▼
                                                  ┌──────────────────┐
                                                  │  Gera relatório  │
                                                  │  com sugestões   │
                                                  │  (tabela)        │
                                                  └──────────────────┘
```

### Funcionalidades

- Conecta ao cluster via `kubeconfig` local
- Lista todos os pods em todos os namespaces
- Extrai requests e limits de CPU e memória por container
- Converte unidades Kubernetes (m, Mi, Gi) para valores legíveis
- Identifica configurações problemáticas
- Gera relatório formatado em tabela

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                         │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Namespace A │  │  Namespace B │  │  Namespace C │      │
│  │  • Pod 1     │  │  • Pod 3     │  │  • Pod 5     │      │
│  │  • Pod 2     │  │  • Pod 4     │  │  • Pod 6     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
└──────────────────────────┬───────────────────────────────────┘
                           │ Kubernetes API
                           │ (list pods, get resources)
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  k8s_resource_report.py                                       │
│                                                               │
│  1. config.load_kube_config()                                 │
│  2. v1.list_pod_for_all_namespaces()                          │
│  3. Analisa container.resources.requests/limits               │
│  4. Gera sugestões                                            │
│  5. Imprime tabela formatada                                  │
└──────────────────────────────────────────────────────────────┘
```

---

## Como Usar

### Pré-requisitos

| Requisito | Descrição |
|-----------|-----------|
| Python | 3.6+ |
| kubectl | Configurado e conectado ao cluster |
| Permissões | Listar pods em todos os namespaces |

### Instalação

```bash
# Clonar repositório
git clone https://github.com/brunomacielsoeiro/k8s-resource-report.git
cd k8s-resource-report

# Instalar dependências
pip install kubernetes tabulate
```

### Execução

```bash
python k8s_resource_report.py
```

> O script usa o contexto atual do kubectl (`kubectl config current-context`).

---

## Exemplo de Saída

```
╒══════════════════════════════╤═══════════╤═════════╤═════════╤═════════╤═════════╤═══════════════════════╕
│ Pod                          │ Container │ CPU Req │ CPU Lim │ Mem Req │ Mem Lim │ Sugestão              │
╞══════════════════════════════╪═══════════╪═════════╪═════════╪═════════╪═════════╪═══════════════════════╡
│ default/api-server-7f8b9     │ api       │ 0.25    │ 0.50    │ 0.25Gi  │ 0.50Gi  │ ✅                    │
├──────────────────────────────┼───────────┼─────────┼─────────┼─────────┼─────────┼───────────────────────┤
│ default/worker-5c4d2         │ worker    │ 0.00    │ 0.00    │ 0.00Gi  │ 0.00Gi  │ ⚠️ Definir requests,  │
│                              │           │         │         │         │         │ ⚠️ Definir limits     │
├──────────────────────────────┼───────────┼─────────┼─────────┼─────────┼─────────┼───────────────────────┤
│ kube-system/coredns-6d4b7    │ coredns   │ 0.10    │ 0.00    │ 0.07Gi  │ 0.17Gi  │ ⚠️ Definir limits     │
╘══════════════════════════════╧═══════════╧═════════╧═════════╧═════════╧═════════╧═══════════════════════╛
```

---

## Conceitos Kubernetes

### Requests vs Limits

| Conceito | O que é | Impacto |
|----------|---------|---------|
| **Requests** | Mínimo garantido de recursos | Scheduler usa para alocar pod no node |
| **Limits** | Máximo que o container pode usar | Se exceder, é throttled (CPU) ou killed (memória) |

### Exemplo de spec

```yaml
resources:
  requests:
    cpu: "250m"        # 0.25 vCPU garantido
    memory: "256Mi"    # 256 MB garantido
  limits:
    cpu: "500m"        # Máximo 0.5 vCPU
    memory: "512Mi"    # Máximo 512 MB (OOM kill se exceder)
```

### Unidades Kubernetes

| Unidade | Significado | Exemplo |
|---------|-------------|---------|
| `m` (milli) | Milésimos de vCPU | `250m` = 0.25 vCPU |
| `Mi` (Mebibyte) | 1024² bytes | `256Mi` = 268 MB |
| `Gi` (Gibibyte) | 1024³ bytes | `1Gi` = 1.07 GB |
| Sem sufixo (CPU) | vCPUs inteiros | `1` = 1 vCPU |

### QoS Classes

| Classe | Condição | Prioridade de eviction |
|--------|----------|----------------------|
| **Guaranteed** | requests == limits (CPU e memória) | Última a ser removida |
| **Burstable** | requests < limits | Intermediária |
| **BestEffort** | Sem requests nem limits | Primeira a ser removida |

---

## Boas Práticas de Recursos

| Prática | Por quê |
|---------|---------|
| Sempre definir requests | Scheduler precisa para alocar |
| Sempre definir limits | Previne que um pod consuma o node inteiro |
| Requests ≤ Limits | Configuração válida |
| Monitorar uso real | Ajustar requests/limits com base em dados |
| Usar VPA (Vertical Pod Autoscaler) | Ajuste automático baseado em uso |
| Não usar BestEffort em produção | Será o primeiro a ser removido |

### Dimensionamento recomendado

```
Request = P95 do uso real (garante o necessário)
Limit = 2x Request (permite burst sem desperdiçar)

Exemplo:
  Uso real P95: CPU 100m, Memória 200Mi
  Request:      CPU 100m, Memória 200Mi
  Limit:        CPU 200m, Memória 400Mi
```

---

## Estrutura do Projeto

```
k8s-resource-report/
├── README.md                    ← Este arquivo
└── k8s_resource_report.py       ← Script de análise
```

---

## Conexão com outros projetos

| Projeto | Relação |
|---------|---------|
| `observabilidade-infra` | Métricas de uso real (Prometheus) |
| `containers-docker-fundamentos` | Containers são a base do K8s |
| `networking-cloud-fundamentos` | Pods precisam de rede (VPC, CNI) |
| `fundamentos-devops` | K8s é parte do ciclo DevOps |

---

## Referências

- [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Quality of Service (QoS)](https://kubernetes.io/docs/tasks/configure-pod-container/quality-service-pod/)
- [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [Python Kubernetes Client](https://github.com/kubernetes-client/python)

---

## 📄 Licença

MIT License
