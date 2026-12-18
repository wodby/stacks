# Wodby stacks

This repository is the index of Wodby-managed stack repositories for Wodby 2.0.

Application stacks are reusable blueprints for user workloads. A stack selects
the [services](https://github.com/wodby/services) an app should use and defines
their default configuration, links, versions, resources, and optional
components.

Kubernetes system stacks are different: Wodby installs and manages them as
cluster infrastructure when required by the cluster provider and configuration.
They are not templates for user-deployed applications.

- Stack catalog: https://wodby.com/stacks
- Stack docs: https://wodby.com/docs/2.0/stacks/
- Stack template reference: https://wodby.com/docs/2.0/stacks/template/
- Stack boilerplate: https://github.com/wodby/stack

## Create a stack

Use the [stack boilerplate](https://github.com/wodby/stack) when you want to
create a custom Git-backed stack. It includes a valid `stack.yml` and README
guidance for stack service references, links, and overrides.

For a single stack repository, put `stack.yml` at the repository root. For a
repository that contains multiple stacks, add an `index.yml` with stack
directories:

```yaml
stacks:
- api
- worker
```

Before publishing a stack for others to use, review:

- [Stack template reference](https://wodby.com/docs/2.0/stacks/template/)
- [Stack services](https://wodby.com/docs/2.0/stacks/services/)
- [Stack updates](https://wodby.com/docs/2.0/stacks/updates/)
- [Naming rules](https://wodby.com/docs/2.0/naming/)

## Managed stacks

### Application stacks

| Stack | Repository |
| --- | --- |
| HTML | [wodby/stack-html](https://github.com/wodby/stack-html) |
| Angular | [wodby/stack-angular](https://github.com/wodby/stack-angular) |
| React | [wodby/stack-react](https://github.com/wodby/stack-react) |
| Vue | [wodby/stack-vue](https://github.com/wodby/stack-vue) |
| PHP | [wodby/stack-php](https://github.com/wodby/stack-php) |
| Drupal | [wodby/stack-drupal](https://github.com/wodby/stack-drupal) |
| WordPress | [wodby/stack-wordpress](https://github.com/wodby/stack-wordpress) |
| Ghost | [wodby/stack-ghost](https://github.com/wodby/stack-ghost) |
| Laravel | [wodby/stack-laravel](https://github.com/wodby/stack-laravel) |
| Laravel Go | [wodby/stack-laravel-go](https://github.com/wodby/stack-laravel-go) |
| Laravel Rust | [wodby/stack-laravel-rust](https://github.com/wodby/stack-laravel-rust) |
| Symfony | [wodby/stack-symfony](https://github.com/wodby/stack-symfony) |
| Matomo | [wodby/stack-matomo](https://github.com/wodby/stack-matomo) |
| Matomo (buildable) | [wodby/stack-matomo-buildable](https://github.com/wodby/stack-matomo-buildable) |
| Mautic | [wodby/stack-mautic](https://github.com/wodby/stack-mautic) |
| Mautic (buildable) | [wodby/stack-mautic-buildable](https://github.com/wodby/stack-mautic-buildable) |
| Moodle | [wodby/stack-moodle](https://github.com/wodby/stack-moodle) |
| Moodle (buildable) | [wodby/stack-moodle-buildable](https://github.com/wodby/stack-moodle-buildable) |
| Odoo | [wodby/stack-odoo](https://github.com/wodby/stack-odoo) |
| Odoo (buildable) | [wodby/stack-odoo-buildable](https://github.com/wodby/stack-odoo-buildable) |
| Python | [wodby/stack-python](https://github.com/wodby/stack-python) |
| Django | [wodby/stack-django](https://github.com/wodby/stack-django) |
| FastAPI | [wodby/stack-fastapi](https://github.com/wodby/stack-fastapi) |
| Flask | [wodby/stack-flask](https://github.com/wodby/stack-flask) |
| Ruby | [wodby/stack-ruby](https://github.com/wodby/stack-ruby) |
| Rails | [wodby/stack-rails](https://github.com/wodby/stack-rails) |
| Discourse | [wodby/stack-discourse](https://github.com/wodby/stack-discourse) |
| Discourse (buildable) | [wodby/stack-discourse-buildable](https://github.com/wodby/stack-discourse-buildable) |
| Go | [wodby/stack-go](https://github.com/wodby/stack-go) |
| Java | [wodby/stack-java](https://github.com/wodby/stack-java) |
| Rust | [wodby/stack-rust](https://github.com/wodby/stack-rust) |
| Spring Boot | [wodby/stack-spring-boot](https://github.com/wodby/stack-spring-boot) |
| Kotlin | [wodby/stack-kotlin](https://github.com/wodby/stack-kotlin) |
| ASP.NET Core | [wodby/stack-aspnetcore](https://github.com/wodby/stack-aspnetcore) |
| Node.js | [wodby/stack-node](https://github.com/wodby/stack-node) |
| Next.js | [wodby/stack-nextjs](https://github.com/wodby/stack-nextjs) |
| TanStack Start | [wodby/stack-tanstack-start](https://github.com/wodby/stack-tanstack-start) |
| Nuxt | [wodby/stack-nuxt](https://github.com/wodby/stack-nuxt) |
| SvelteKit | [wodby/stack-sveltekit](https://github.com/wodby/stack-sveltekit) |
| Astro | [wodby/stack-astro](https://github.com/wodby/stack-astro) |
| Strapi | [wodby/stack-strapi](https://github.com/wodby/stack-strapi) |
| Dagster | [wodby/stack-dagster](https://github.com/wodby/stack-dagster) |
| Chatwoot | [wodby/stack-chatwoot](https://github.com/wodby/stack-chatwoot) |
| Zammad | [wodby/stack-zammad](https://github.com/wodby/stack-zammad) |
| Redmine | [wodby/stack-redmine](https://github.com/wodby/stack-redmine) |
| Plane | [wodby/stack-plane](https://github.com/wodby/stack-plane) |
| Jitsi Meet | [wodby/stack-jitsi](https://github.com/wodby/stack-jitsi) |
| Mattermost | [wodby/stack-mattermost](https://github.com/wodby/stack-mattermost) |
| eLabFTW | [wodby/stack-elabftw](https://github.com/wodby/stack-elabftw) |
| SENAITE LIMS | [wodby/stack-senaite](https://github.com/wodby/stack-senaite) |
| openBIS | [wodby/stack-openbis](https://github.com/wodby/stack-openbis) |
| Metabase | [wodby/stack-metabase](https://github.com/wodby/stack-metabase) |
| n8n | [wodby/stack-n8n](https://github.com/wodby/stack-n8n) |
| Slack Inviter | [wodby/stack-slack-inviter](https://github.com/wodby/stack-slack-inviter) |

### Backend platforms

| Stack | Repository |
| --- | --- |
| Supabase | [wodby/stack-supabase](https://github.com/wodby/stack-supabase) |
| Gitea | [wodby/stack-gitea](https://github.com/wodby/stack-gitea) |
| Forgejo | [wodby/stack-forgejo](https://github.com/wodby/stack-forgejo) |

### Data, messaging, and search stacks

| Stack | Repository |
| --- | --- |
| MariaDB | [wodby/stack-mariadb](https://github.com/wodby/stack-mariadb) |
| MySQL | [wodby/stack-mysql](https://github.com/wodby/stack-mysql) |
| PostgreSQL | [wodby/stack-postgres](https://github.com/wodby/stack-postgres) |
| PostGIS | [wodby/stack-postgis](https://github.com/wodby/stack-postgis) |
| Cloud MySQL | [wodby/stack-cloud-mysql](https://github.com/wodby/stack-cloud-mysql) |
| Cloud MariaDB | [wodby/stack-cloud-mariadb](https://github.com/wodby/stack-cloud-mariadb) |
| Cloud PostgreSQL | [wodby/stack-cloud-postgres](https://github.com/wodby/stack-cloud-postgres) |
| Valkey | [wodby/stack-valkey](https://github.com/wodby/stack-valkey) |
| Redis | [wodby/stack-redis](https://github.com/wodby/stack-redis) |
| Memcached | [wodby/stack-memcached](https://github.com/wodby/stack-memcached) |
| RabbitMQ | [wodby/stack-rabbitmq](https://github.com/wodby/stack-rabbitmq) |
| Sockudo | [wodby/stack-sockudo](https://github.com/wodby/stack-sockudo) |
| Distribution Registry | [wodby/stack-distribution](https://github.com/wodby/stack-distribution) |
| Solr | [wodby/stack-solr](https://github.com/wodby/stack-solr) |
| Elasticsearch | [wodby/stack-elasticsearch](https://github.com/wodby/stack-elasticsearch) |
| OpenSearch | [wodby/stack-opensearch](https://github.com/wodby/stack-opensearch) |
| Meilisearch | [wodby/stack-meilisearch](https://github.com/wodby/stack-meilisearch) |
| ClickHouse | [wodby/stack-clickhouse](https://github.com/wodby/stack-clickhouse) |
| Apache Kafka | [wodby/stack-kafka](https://github.com/wodby/stack-kafka) |
| Apache Spark | [wodby/stack-spark](https://github.com/wodby/stack-spark) |
| Apache Airflow | [wodby/stack-airflow](https://github.com/wodby/stack-airflow) |
| ZooKeeper | [wodby/stack-zookeeper](https://github.com/wodby/stack-zookeeper) |

### Utilities and integrations

| Stack | Repository |
| --- | --- |
| Mailpit | [wodby/stack-mailpit](https://github.com/wodby/stack-mailpit) |
| OpenSMTPD | [wodby/stack-opensmtpd](https://github.com/wodby/stack-opensmtpd) |
| Gotenberg | [wodby/stack-gotenberg](https://github.com/wodby/stack-gotenberg) |
| Tailscale | [wodby/stack-tailscale](https://github.com/wodby/stack-tailscale) |
| NetBird | [wodby/stack-netbird](https://github.com/wodby/stack-netbird) |
| 3X UI | [wodby/stack-3xui](https://github.com/wodby/stack-3xui) |
| FRP Server | [wodby/stack-frps](https://github.com/wodby/stack-frps) |
| RustDesk Server | [wodby/stack-rustdesk](https://github.com/wodby/stack-rustdesk) |
| Open WebUI | [wodby/stack-open-webui](https://github.com/wodby/stack-open-webui) |
| OpenClaw | [wodby/stack-openclaw](https://github.com/wodby/stack-openclaw) |
| T3 Code | [wodby/stack-t3code](https://github.com/wodby/stack-t3code) |

### Identity and access

| Stack | Repository |
| --- | --- |
| authentik | [wodby/stack-authentik](https://github.com/wodby/stack-authentik) |
| Keycloak | [wodby/stack-keycloak](https://github.com/wodby/stack-keycloak) |
| Keycloak (buildable) | [wodby/stack-keycloak-buildable](https://github.com/wodby/stack-keycloak-buildable) |
| OpenBao | [wodby/stack-openbao](https://github.com/wodby/stack-openbao) |
| Vault | [wodby/stack-vault](https://github.com/wodby/stack-vault) |

### AI inference stacks

| Stack | Repository |
| --- | --- |
| vLLM (preview) | [wodby/stack-vllm](https://github.com/wodby/stack-vllm) |

The vLLM stack requires GPU-ready Kubernetes nodes and private-network app access.
See its README for prerequisites and outstanding runtime validation.

### Observability app stacks

| Stack | Repository |
| --- | --- |
| Prometheus | [wodby/stack-prometheus](https://github.com/wodby/stack-prometheus) |
| Grafana | [wodby/stack-grafana](https://github.com/wodby/stack-grafana) |
| Grafana Loki | [wodby/stack-loki](https://github.com/wodby/stack-loki) |
| VictoriaMetrics | [wodby/stack-victoria-metrics](https://github.com/wodby/stack-victoria-metrics) |
| Grafana Tempo | [wodby/stack-tempo](https://github.com/wodby/stack-tempo) |
| Observability | [wodby/stack-observability](https://github.com/wodby/stack-observability) |

### Kubernetes system stacks

Wodby provisions these stacks as Kubernetes system apps. Their availability and
configuration depend on the cluster provider and selected infrastructure
features.

| Stack | Repository |
| --- | --- |
| Envoy Gateway | [wodby/stack-envoy-gateway](https://github.com/wodby/stack-envoy-gateway) |
| External Secrets Operator | [wodby/stack-external-secrets](https://github.com/wodby/stack-external-secrets) |
| Monitoring | [wodby/stack-monitoring](https://github.com/wodby/stack-monitoring) |
| Metrics | [wodby/stack-metrics](https://github.com/wodby/stack-metrics) |
| AWS LB Controller | [wodby/stack-aws-lb-controller](https://github.com/wodby/stack-aws-lb-controller) |
| FRPC | [wodby/stack-frpc](https://github.com/wodby/stack-frpc) |
