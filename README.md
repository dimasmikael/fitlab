<p align="center">
  <img src="assets/capa.png" alt="FitLab: treinos, evolução e gestão para personal trainers e seus alunos. Três telas do app: início do professor, execução de treino e conquistas." width="100%">
</p>

# FitLab

**Plataforma para personal trainers montarem treinos, acompanharem alunos e gerirem o próprio negócio, com app para o aluno.** Cada professor tem seu espaço, com a própria marca e os próprios alunos.

**Meu papel:** projetei e desenvolvi sozinho o produto inteiro: app, painel web, backend, modelo de dados, cobrança e pipeline.

`Flutter` · `Vue 3` · `Firebase` · `Mercado Pago` · `GitHub Actions`

[Read in English](README.en.md) · [Veja um pipeline público meu rodando](https://github.com/dimasmikael/3033-bloc-com-cubit/actions/workflows/seguranca.yml)

## Telas

Os dados das imagens são fictícios e rodam em emuladores locais.

| <img src="assets/app-prof-inicio.webp" alt="Início do professor com resumo de alunos, treinos e sessões da semana" width="260"> | <img src="assets/app-prof-alunos.webp" alt="Lista de alunos com objetivo e situação de pagamento" width="260"> | <img src="assets/app-prof-editor.webp" alt="Montagem de treino com volume por grupo muscular e lista de exercícios" width="260"> |
|:---:|:---:|:---:|
| Início do professor | Lista de alunos | Montagem de treino |
| <img src="assets/app-aluno-execucao.webp" alt="Execução de treino com séries, carga e cronômetro de descanso" width="260"> | <img src="assets/app-aluno-evolucao.webp" alt="Progresso do aluno com total de treinos, sequência e frequência de 8 semanas" width="260"> | <img src="assets/app-aluno-conquistas.webp" alt="Conquistas do aluno com nível, recordes e medalhas" width="260"> |
| Execução do treino | Evolução do aluno | Conquistas |

**Painel web: visão geral**

<img src="assets/painel-dashboard.webp" alt="Painel web com indicadores de alunos, recebimentos, sessões dos últimos 7 dias e alunos mais ativos" width="100%">

**Painel web: alunos**

<img src="assets/painel-alunos.webp" alt="Painel web com a lista de alunos" width="100%">

**Painel web: editor de treino**

<img src="assets/painel-editor.webp" alt="Painel web com o editor de treino e o volume por grupo muscular" width="100%">

## Status

| Recurso | Estado |
|---|---|
| Painel web do professor | Em produção |
| Backend (autenticação, dados, regras de negócio) | Em produção |
| App Android e iOS: treinos, execução, evolução, conquistas, avaliação física | Em teste |
| Assinatura do professor (Mercado Pago) | Em teste |
| Análise de postura pela câmera, no próprio aparelho | Em teste |
| Geração de treino por IA | Em desenvolvimento |
| Pipeline de qualidade e segurança | Em desenvolvimento (implementado, em revisão) |

## Arquitetura

```mermaid
flowchart LR
    Aluno([Aluno]) --> App[App Flutter]
    Prof([Professor]) --> App
    Prof --> Painel[Painel web em Vue]
    App --> Auth[Autenticação]
    Painel --> Auth
    App --> Backend[Funções de backend]
    Painel --> Backend
    App --> Banco[(Banco de dados e arquivos)]
    Painel --> Banco
    Backend --> Banco
    Backend --> Pag[Pagamentos: Mercado Pago]
    Backend --> Push[Notificações push]
    Push --> App
    Backend -.-> IA["Provedores de IA (em desenvolvimento)"]
```

## Desafios que resolvi

### Isolamento entre professores num sistema multi-tenant
- **Problema:** muitos professores usam o mesmo sistema, e nenhum pode ver ou alterar dados de alunos de outro.
- **Decisão:** aplicar o isolamento no próprio banco, por papel (administrador, professor, aluno) e por dono do registro, sem depender do que a tela mostra.
- **Resultado:** as regras têm testes automatizados de ataque e de uso legítimo, 70 casos passando no emulador (em revisão, junto com o pipeline).

### Ciclo de assinatura com fases, upgrade e downgrade
- **Problema:** atraso de pagamento não deve derrubar o professor de uma vez, e trocar de plano no meio do período precisa ser justo.
- **Decisão:** fases explícitas (período de teste, ativa, aviso, carência, bloqueada e suspensa), cada uma liberando um conjunto de ações. Upgrade proporcional aos dias restantes; downgrade agendado para o fim do período.
- **Resultado:** o acesso segue um estado único e previsível, com cancelamento, reativação e reembolso tratados no mesmo ciclo.

### Pagamento sem cobrança duplicada
- **Problema:** o provedor de pagamento pode reenviar a mesma notificação, e qualquer um pode tentar forjar uma.
- **Decisão:** conferir a assinatura de cada notificação e processar cada pagamento uma única vez, pela identidade dele.
- **Resultado:** uma notificação repetida não repete o efeito na assinatura.

### Geração de treino por IA com vários provedores e cota no servidor
*Em desenvolvimento, ainda não publicada.*
- **Problema:** chamadas de IA custam dinheiro, provedores falham e uma chave dentro do app pode ser extraída.
- **Decisão:** chamar os provedores só pelo backend, atrás de uma camada comum, e reservar a cota no servidor antes de cada geração.
- **Resultado esperado:** trocar de provedor sem atualizar o app e ter o gasto limitado por cota.

### Pipeline com testes, análise de código e checagem de segredos
*Implementado, em revisão.*
- **Problema:** trabalhando sozinho, não há outra pessoa para revisar cada mudança.
- **Decisão:** transformar a revisão em checagens automáticas a cada pull request e exigir aprovação manual para publicar.
- **Resultado:** as checagens de qualidade e segurança passam no pull request. A publicação ainda não rodou de verdade.

## DevSecOps e CI/CD

> **Cada mudança passa por testes e checagens de segurança antes de poder ir pra produção, e a publicação exige aprovação humana.**

Esse é o desenho do pipeline. **Estado em 23/12/2026:** as checagens de qualidade e segurança rodam e passam no pull request, ainda sem merge na `main`. As etapas de publicação estão escritas e nunca rodaram.

```mermaid
flowchart TD
    C[Commit] --> PR[Pull request]
    PR --> Q{Qualidade}
    Q -- falhou --> S1[PARA: PR reprovado]
    Q -- passou --> SEG{Segurança}
    SEG -- falhou --> S2[PARA: PR reprovado]
    SEG -- passou --> M[Merge]
    M --> T[Tag de versão]
    T --> G{Portões da release}
    G -- falhou --> S3[PARA: não gera a versão]
    G -- passou --> A{Aprovação manual}
    A -- negada --> S4[PARA: não publica]
    A -- aprovada --> B[Build assinado e atestado]
    B --> P[Publicação]
    P -.se der problema.-> R[Rollback para a versão anterior]
    classDef stop fill:#E63946,color:#fff,stroke:#E63946
    class S1,S2,S3,S4 stop
```

### O que acontece em cada etapa

| Etapa | O que verifica | Ferramenta | Se falhar |
|---|---|---|---|
| Qualidade | Formato, erros, testes e build | Flutter analyze/test, GitHub Actions | Reprova o PR |
| Regras do banco | Casos de ataque e de uso legítimo | Firebase Emulator | Reprova o PR |
| Segredos | Senha ou chave no código | gitleaks | Reprova o PR |
| Dependências (SCA) | Biblioteca com falha conhecida | OSV-Scanner | Crítica reprova o PR, alta segura a release |
| Inventário (SBOM) | Lista de tudo que compõe o app | CycloneDX | Só registra |
| Código (SAST) | Padrões inseguros em JavaScript e nos próprios workflows | CodeQL | Crítica reprova, as demais ficam registradas |
| Endurecimento | Configuração insegura | Checagens baseadas em OWASP MASVS e ASVS | Reprova o PR |
| Release | Versão, portões e assinatura | Tag + aprovação manual | Não gera a versão |
| Procedência | Prova de que o arquivo saiu do pipeline | Atestação do GitHub | Não gera a versão |
| Deploy web | Publicação sem chave guardada | OIDC / Workload Identity Federation | Não publica |

O código Dart é coberto pelo analisador do Flutter e pelas checagens de endurecimento, porque o CodeQL não analisa Dart.

### Estado de cada item

| Estado | Itens |
|---|---|
| Ativo (na `main` e já rodou) | Nenhum ainda |
| Implementado, em revisão | Qualidade, regras do banco, segredos, dependências, SBOM, SAST, endurecimento |
| Preparado (existe, nunca rodou) | Release, aprovação manual, build assinado, procedência, deploy web com OIDC, rollback |
| Planejado | DAST (desligado) |

### Práticas

Já escritas no pipeline que está em revisão:

- Actions fixadas por hash, não por tag.
- Cada job pede só a permissão de que precisa.
- Lockfile congelado: o build usa exatamente as versões registradas.
- A chave de assinatura é apagada do runner depois do build.
- Dependências atualizadas por Dependabot.
- Relatório semanal de vulnerabilidades.
- Plano de rollback escrito antes de precisar.

<details>
<summary>Glossário</summary>

- **CI:** integração contínua, checar cada mudança automaticamente.
- **CD:** entrega contínua, levar a versão aprovada até a publicação.
- **SAST:** análise do código em busca de padrões inseguros, sem executá-lo.
- **SCA:** análise das bibliotecas de terceiros em busca de falhas conhecidas.
- **SBOM:** a lista de componentes de um software.
- **DAST:** testes de segurança contra a aplicação em execução.
- **OIDC:** forma de o pipeline se identificar na nuvem sem guardar uma chave fixa.

</details>

## Qualidade e LGPD

- Análise estática e testes automatizados no app, e testes das regras do banco (em revisão).
- Política de privacidade e termos de uso publicados.
- Exclusão de conta dentro do app e por página web.
- No monitoramento de erros do painel, a gravação de sessão mascara textos e mídias.

---

**Código proprietário. Posso apresentar o projeto e trechos numa conversa.** [LinkedIn](https://www.linkedin.com/in/dimasmikaelsouza) · Todos os direitos reservados, veja [LICENSE](LICENSE).
