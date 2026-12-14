# Secure Web Analytics

![Secure Web Analytics: painel demonstrativo do Umami](./assets/banner.png)

*Dados ilustrativos; não representam tráfego real.*

> Plataforma de Web Analytics self-hosted com foco em segurança, privacidade e soberania de dados.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange) ![ARM64](https://img.shields.io/badge/architecture-ARM64-blue)

## Visão geral

Projeto independente de implementação do [Umami](https://umami.is/) em infraestrutura própria na Oracle Cloud, com foco em minimização de dados, segurança e observabilidade.

## Arquitetura proposta

```mermaid
flowchart TD
 A[Aplicações web] -->|Eventos| B[Cloudflare]
 C[Administrador] -->|Acesso protegido planejado| B
 B --> D[Traefik / Coolify]
 D --> E[Umami]
 E --> F[(PostgreSQL dedicado)]
 F --> G[Backup planejado]
```

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| Umami | Web Analytics |
| Ubuntu / OCI / ARM64 | Infraestrutura |
| Docker / Coolify | Deployment |
| PostgreSQL | Persistência |
| Traefik / Cloudflare | Reverse proxy e proteção |
| Prometheus / Grafana | Observabilidade planejada |

## Roadmap

- [x] Auditoria inicial de capacidade
- [x] Validação dos manifests ARM64 do Umami e PostgreSQL 16
- [x] Documentação inicial
- [ ] Fixação das versões de produção
- [ ] Deployment pelo Coolify
- [ ] DNS e HTTPS
- [ ] Hardening e isolamento do banco
- [ ] Zero Trust sem bloquear a coleta pública
- [ ] Backup e teste de restauração
- [ ] Monitoramento e integração com aplicações
- [ ] Testes funcionais e de segurança
- [ ] Publicação dos resultados

## Segurança e privacidade

Controles planejados: banco sem portas publicadas no host, credenciais exclusivas, HTTPS, proteção administrativa, minimização de dados e backups. Os controles serão registrados como implementados somente após validação. Segredos, IPs de origem, logs pessoais e dumps de produção não serão publicados.

## Estado atual

A capacidade inicial e a compatibilidade ARM64 foram verificadas. O deployment e os testes de execução ainda estão pendentes.

## Autor

Wilton Lima — [GitHub](https://github.com/willimaofc) · [Portfólio](https://wiltonlima.de/) · [LinkedIn](https://www.linkedin.com/in/wil-limaofc/)

Projeto independente, sem afiliação oficial com o Umami.
