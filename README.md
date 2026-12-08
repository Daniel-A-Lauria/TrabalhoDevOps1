Fiz um convertor de texto Markdown em HTML/CSS/JavaScript baseado em um tutorial que vi no youtube. Adicionei css próprio com base no estilo do meu site pessoal e implementei o que foi requisitado pro trabalho.
Foi utilizada assistência do Gemini para a implementação de testes.

O site: https://daniel-a-lauria.github.io/TrabalhoDevOps1/

## Versionamento Semântico e Rollback

### 1. Padrão de Versionamento Semântico (SemVer)
O projeto adota o padrão `MAJOR.MINOR.PATCH` (ex: `v1.0.0`) associado a tags do Git:
- **MAJOR (`v1.x.x`):** Modificações que quebram compatibilidade retroativa.
- **MINOR (`vx.1.x`):** Novas funcionalidades retrocompatíveis.
- **PATCH (`vx.x.1`):** Correções de falhas e bugs retrocompatíveis.

As tags criadas disparam automaticamente o pipeline de CD no GitHub Actions, gerando imagens imutáveis no GitHub Container Registry (GHCR) com as devidas tags de versão (`:v1.0.0`, `:v1.0`, `:latest`).

---

### 2. Simulação de Cenário de Falha e Procedimento de Rollback

#### Cenário de Falha Simulado
1. Foi publicada a versão `v1.0.0` estável em ambiente de homologação/produção.
2. Foi efetuada uma nova entrega com a tag `v1.0.1`, contendo alterações no renderizador de Markdown.
3. Após o deploy automatizado, a monitorização detetou um erro crítico que inviabilizou a conversão de cabeçalhos na interface web.

#### Procedimento de Rollback Operacional (Via Contentores)
Para restabelecer o serviço de imediato sem esperar por uma nova compilação de código, aponta-se o serviço em execução para a última imagem estável conhecida (`v1.0.0`):

1. **Atualizar o serviço para a versão anterior estável:**

# Alterar a tag da imagem no docker-compose.prod.yml ou via variável de ambiente:
   `export APP_VERSION=v1.0.0`
   `docker compose pull web`
   `docker compose up -d --no-deps web`

2. **Verificação do Estado:**

# Validação de que o contentor está ativo na versão estável anterior
`docker ps --filter "name=editor_markdown_app"`
`curl -I http://localhost:8080`

# Reversão no Controle de Versão (Git)

Para manter o histórico do repositório auditável e coerente:
1. **Reverter o commit**

`git revert HEAD --no-edit`

2. **Publicar um Rollback**

`git tag -a v1.0.2 -m "Rollback para 1.0"`
`git push origin main --tags`


## Arquitetura da Solução e Diagrama do Pipeline 

```mermaid
flowchart LR
    Dev[Developer / Git Push] --> GHA[GitHub Actions CI/CD]
    subgraph DevSecOps
        GHA --> Jest[Testes Unitários - Jest]
        Jest --> SCA[Auditoria NPM - SCA]
        SCA --> SAST[Análise Estática - Semgrep]
        SAST --> Build[Docker Build]
        Build --> Trivy[Scan de Vulnerabilidades - Trivy]
    end
    Trivy -->|Aprovado| GHCR[(GitHub Container Registry)]
    
    subgraph Observabilidade & Produção
        GHCR --> Web[Nginx Web App :8080]
        Web --> Redis[(Redis Cache :6379)]
        Web --> Exporter[Nginx Exporter :9113]
        cAdvisor[cAdvisor - CPU/RAM] --> Prom[(Prometheus :9090)]
        Exporter --> Prom
        Prom --> Grafana[Grafana Dashboard :3000]
    end
```
   ## Relatório Simplificado de Análise de Riscos e Post-Mortem

### 1. Análise de Riscos (Preventiva)
| Risco Identificado | Severidade | Mitigação Implementada |
| :--- | :--- | :--- |
| **Vulnerabilidades em dependências ou imagem base** | Alta | Bloqueio automático de deploy via `npm audit` (SCA) e scanner **Trivy** (`exit-code: 1` para falhas críticas) antes do envio ao GHCR. |
| **Exposição de rotas internas de telemetria** | Média | Restrição de acesso ao endpoint `/stub_status` no `nginx.conf` apenas para `127.0.0.1` e a sub-rede interna do Docker (`172.16.0.0/12`). |
| **Indisponibilidade silenciosa em produção** | Média | Coleta contínua a cada 5s via **Prometheus** e painel visual de disponibilidade (`Up/Down`) e tráfego no **Grafana**. |

### 2. Relatório de Post-Mortem (Incidente Real na Implantação da Stack)
* **Resumo do Incidente:** Durante a subida inicial da stack de observabilidade, a aplicação web (`editor_markdown_app`) não respondia na porta `8080` e o dashboard do Grafana exibia `No data`.
* **Causa Raiz:** 
  1. Duplicação de instruções `FROM` no `Dockerfile`, impedindo a aplicação correta da configuração personalizada do Nginx.
  2. Seleção do `datasource` padrão (`default`) no painel do Grafana em vez da instância configurada do `prometheus`.
* **Detecção:** Identificado via inspeção de logs do contêiner (`docker logs editor_markdown_app`) e verificação de status do alvo no Grafana.
* **Resolução:** Limpeza do `Dockerfile` para estágio único, reconstrução forçada dos contêineres (`docker compose up -d --build --force-recreate`) e apontamento do `datasource` para o Prometheus.
* **Lição Aprendida:** Padronizar templates de `Dockerfile` e validar o `datasource` imediatamente após o provisionamento dos painéis de telemetria.

### 3. Evidência de Bloqueio de Segurança na Pipeline (SCA)
* **Ocorrência:** Durante a validação da pipeline DevSecOps no GitHub Actions, a etapa de auditoria de dependências (`npm audit --audit-level=high`) bloqueou automaticamente o fluxo (`exit code 1`) ao identificar 23 vulnerabilidades (incluindo 4 de severidade alta e 1 crítica) em subdependências transitivas como `undici`, `ws` e `source-map-js`.
* **Análise Técnica:** Os pacotes afetados pertenciam exclusivamente ao ambiente de testes (Jest/JSDOM) e não eram empacotados na imagem final do Nginx, mas a regra de bloqueio agiu como portão de segurança (*Security Gate*) para impedir a progressão sem triagem.
* **Resolução:** Execução de `npm audit fix` para atualização segura do `package-lock.json`, eliminando todas as falhas de severidade alta e crítica sem introduzir *breaking changes* no Jest (mantendo apenas alertas moderados restritos ao ferramental de desenvolvimento).