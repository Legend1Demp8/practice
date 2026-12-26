Вы работаете в крупной компании, которая строит систему на основе микросервисной архитектуры. Вам как DevOps-специалисту необходимо выдвинуть предложение по организации инфраструктуры для разработки и эксплуатации.

## Задание 1: API Gateway
Предложите решение для обеспечения реализации API Gateway. Составьте сравнительную таблицу возможностей различных программных решений. На основе таблицы сделайте выбор решения.

Решение должно соответствовать следующим требованиям:
1) маршрутизация запросов к нужному сервису на основе конфигурации,
2) возможность проверки аутентификационной информации в запросах,
3) обеспечение терминации HTTPS.

## Решение

Таблица
| Решение | Маршрутизация по конфигурации | Аутентификация | Терминация HTTPS | Модель развёртывания и управление | Ключевые особенности для enterprise |
|---|---|---|---|---|---|
| **Kong Gateway** | Гибкая: path/host/header-маршруты, декларативная конфигурация или Admin API | JWT, Basic Auth, OAuth 2.0, OIDC, mTLS, ACL, API keys — через плагины | Да, встроенная SSL/TLS-терминация; в 3.15+ добавлена проверка `tls_certificate_verify` по умолчанию | Self-hosted, Kubernetes, multi-cloud; OSS + Enterprise | Крупнейшая экосистема плагинов, независимость от облака, декларативное управление через CI/CD |
| **Apigee (Google)** | Маршрутизация через API-прокси и TargetEndpoint | API-ключи, OAuth 2.0, mTLS; threat protection и rate limiting | Да, TLS и mutual TLS как на входе, так и к бэкенду | Managed cloud (Google Cloud) или гибрид | Полный жизненный цикл API: порталы, аналитика, монетизация; избыточен, если нужен только шлюз |
| **AWS API Gateway** | REST/HTTP/WebSocket API, маршруты задаются в конфигурации API | IAM, Cognito, Lambda-authorizers, JWT, mTLS (включая исходящий mTLS к бэкенду с 2026) | Да, встроенные SSL/TLS-сертификаты, mTLS для клиентов и бэкенда | Полностью managed в AWS | Глубокая интеграция с Lambda, IAM, CloudWatch; сильная привязка к AWS |
| **Azure API Management** | Маршрутизация через политики и операции API | Azure AD / Entra ID, OAuth 2.0, JWT, mTLS, клиентские сертификаты | Да, TLS 1.2/1.3 по умолчанию, mTLS для клиентов и бэкенда | Managed в Azure; возможен self-hosted gateway | Сильная интеграция с корпоративной идентификацией Microsoft; оптимален для Azure-центричных организаций |
| **Citrix NetScaler ADC** | Content Switching, AppExpert-политики, path/header-маршрутизация; Ingress Controller и Kubernetes Gateway Controller для Kubernetes | OAuth 2.0, OIDC, JWT-валидация, LDAP, SAML, RADIUS, mTLS; кэширование токенов | Да, централизованная TLS-терминация, SSL offload, управление сертификатами, включая post-quantum-криптографию | Традиционный appliance (MPX/VPX) или контейнер (CPX); управление через NetScaler Console или декларативный API (OpenAPI 3.0) | Интегрированный WAF, Bot Management, GSLB, AI Gateway; но тяжёлый appliance, требующий специализированных навыков и внимания к патчингу |
| **Envoy Gateway** | Маршрутизация через Kubernetes Gateway API / HTTPRoute, xDS-конфигурация | JWT, Basic Auth, mTLS; политики через SecurityPolicy | Да, TLS-терминация через Gateway listener; BackendTLSPolicy для проверки бэкенда | Kubernetes-native, service mesh (Istio) | Стандарт де-факто для Kubernetes и service mesh; требует экспертизы в Gateway API |
| **Traefik** | Автоматическое обнаружение сервисов в Docker/Kubernetes, маршруты через labels/CRD | JWT, Basic Auth, forward auth; OAuth 2.0/OIDC — только в коммерческой версии Traefik Hub | Да, TLS-терминация, автоматический Let’s Encrypt, mTLS в v3.8+ | Kubernetes-native, self-hosted | Простой ingress для контейнерных сред; полноценное API-управление — в платной версии |
| **NGINX / NGINX Plus** | Маршрутизация через `location`/`upstream`, конфигурационные файлы | JWT, OAuth 2.0, OIDC, mTLS (в Plus и API Gateway) | Да, классическая TLS-терминация | Self-hosted, Kubernetes, on-prem | Лёгкий и быстрый reverse proxy; для полноценного API-управления нужны Plus/API Gateway |
| **Tyk** | Path/host-based routing, Kubernetes Operator | JWT, mTLS, auth token, Basic Auth; OAuth 2.0 в enterprise | Да, TLS и mTLS для входящих и исходящих соединений | Self-hosted, Kubernetes, OSS + Enterprise | Лёгкий Go-based шлюз с хорошей поддержкой GraphQL/gRPC; портал и аналитика — платные |
| **Apache APISIX** | Маршрутизация по URI, методам, заголовкам, regex | JWT, OAuth 2.0 introspection, HMAC, LDAP, API key, OIDC | Да, TLS-терминация и управление сертификатами | Self-hosted, Kubernetes-friendly | Динамическая конфигурация, активное open-source-сообщество; эксплуатация — на стороне команды |
| **KrakenD** | Декларативная JSON-конфигурация, агрегация бэкендов | JWT-валидация, mTLS, OAuth-токены | Да, TLS 1.3 по умолчанию, HSTS | Self-hosted, stateless | Хорош для BFF-паттернов и агрегации ответов; меньше готовых политик управления API |
| **MuleSoft (Flex Gateway)** | Маршрутизация через API-инстансы и политики | OAuth 2.0, JWT, API key, rate limiting | Да, TLS-терминация и сертификаты | Гибрид: managed control plane + self-hosted data plane | Часть экосистемы Anypoint для интеграции и API-менеджмента; избыточен для роли «только шлюз» |
