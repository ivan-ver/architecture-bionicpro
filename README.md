# Задание 1

Обновленная [схема С4](BionicPRO_C4_model.drawio.xml) представлена ниже:

![img1.png](img1.png)

Введен слой Identity Federation Gateway + Backend-for-Frontend (BFF), где все операции авторизации и работа с 
access/refresh-токенами выполняются на сервере, а фронтенды (включая мобильные) получают только короткоживущие 
сессионные маркеры/HttpOnly cookies или — для мобильных — используют PKCE (чтобы токены не были компрометированы) и 
хранение токенов в защищённом хранилище клиента; при этом per-country персональные/медданные хранятся в региональных 
репозиториях и запрашиваются по необходимости через Federation Gateway.

### A. System Context (кто взаимодействует с системой)
**Пользователь (пациент)** — использует Android/iOS приложение и веб-интерфейс.

**Администратор / Сервис поддержки.**

**Identity Federation Gateway (IFG)** — центральный компонент аутентификации/авторизации BionicPRO.

**Региональные IdP (в каждой стране представительства)** — там хранятся локальные учётные данные и медицинская информация в соответствии с требованиями локального законодательства.

**Keycloak (или несколько инстансов Keycloak/IdP)** — может быть использован как локальный IdP или как broker; IFG выступает брокером/переключателем.

пользователь ↔ приложения ↔ BFF/IFG ↔ региональные IdP ↔ Backend Services (CRM, ClickHouse).

### B. Container (контейнеры и границы доверия)

**1. Frontend (Web SPA)**

* Не хранит IdP-токены. Общается с BFF (Server side) через защищённую HTTPS сессионную cookie (HttpOnly, Secure, SameSite=Strict). 
* Для SSO: инициирует redirect на IFG, получает авторизацию, но реальные токены живут на BFF.

**2. Mobile apps (Android / iOS)**

* Для мобильного приложения: использовать Authorization Code Flow + PKCE (клиент — public).
* Токены хранятся в аппаратно защищённом хранилище (Android Keystore / iOS Keychain).
* При необходимости мобильное приложение общается с BFF для получения краткоживущих персистентных сессионных маркеров.

**3. BFF / Session Service (один для веб-приложения, опционально отдельные для админки и support)**

* Хостит сессионную логику, держит access/refresh-токены, выполняет обмен кодов с IFG/IdP.
* Выдаёт фронтенду только HttpOnly сессионную cookie или короткий JWT (если нужно) с маленьким TTL.
* Реализует проверку прав доступа к отчётам (must: only user's prosthesis data).

**4. Identity Federation Gateway (IFG)**

* Брокер/агрегатор внешних региональных IdP. Может быть реализован на Keycloak (broker mode) или специализированном шлюзе.
* Отвечает за маршрутизацию аутентификации к региональному IdP, применяет политики локализации данных (data residency).
* Поддерживает токен-exchange (RFC 8693) для обмена token от IdP на локальные/внутренние токены.

**5. Token Vault / Token Store (HSM / Vault / Redis + encryption)**

* Хранит refresh-токены и долгоживущие credenials шифрованными. Для критичных секретов использовать HSM / HashiCorp Vault.

* **6. API Gateway / Microservices**

* API Gateway принимает короткоживущие внутренние токены (или использует mTLS) от BFF/Service account. 
* Микросервисы проверяют токен через introspection или локальную проверку JWT (публичные ключи IFG).

**7. Data Stores**

* PostgreSQL — для транзакционных данных (минимизировать PII).
* ClickHouse — для аналитики и отчётов (экспорт из CRM через ETL, данные анонимизируются/псевдонимизируются при необходимости).
* Региональные хранилища — персональная и медицинская информация хранится в странах представительства по требованиям локального законодательства.

**8. Audit & SIEM**

* Логирование аутентификаций, выдачи/отзыва токенов, доступа к отчётам. Логи направляются в SIEM, доступ с ограничениями.

### C. Component level (внутри BFF / IFG)
**BFF компоненты:**

* Auth Controller — endpoint для входа/выхода, перенаправления на IFG, callback обработки Authorization Code.
* Session Manager — создаёт/поддерживает серверные сессии, ставит HttpOnly cookie, session expiration, device binding.
* Token Manager — хранение/ротация refresh-токенов в Token Vault, токен-introspection, refresh token rotation.
* User Policy Enforcer — проверяет, что пользователь может скачать только свои отчёты (scope & resource owner checks).
* Audit Logger — запись действий авторизации/запросов.
* Risk Engine (опционально)** — анализ аномалий, MFA trigger.

**IFG компоненты:**

* IdP Router / Broker — проксирует запросы к региональным IdP.
* Consent & Claims Mapper — собирает согласия пользователей и маппит claims в нужный формат.
* Token Exchange Service — выполняет exchange между внешними IdP и внутренними токенами.
* Policy Store — правила локализации/retention.


### Поток аутентификации: технически (без передачи IdP-токенов фронту)
**Веб (рекомендуемый BFF pattern)**

1. Пользователь → Web SPA → нажимает «Войти». 
2. SPA перенаправляет на BFF /auth/login. 
3. BFF делает redirect на IFG/IdP (authorization endpoint) с response_type=code и state. 
4. IdP аутентифицирует пользователя (региональный IdP по настройкам IFG) → redirect на BFF callback с code. 
5. BFF обменивает code на access/refresh token напрямую с IFG/IdP (конфиденциальный клиент + client_secret или mTLS). 
6. BFF сохраняет refresh token в Token Vault (шифрует) и держит access token в памяти/short cache. 
7. BFF создаёт собственную сессию (session id) и устанавливает HttpOnly, Secure, SameSite cookie во фронтенд. Фронтенд никогда не видит access/refresh токены IdP. 
8. При вызове API SPA передаёт cookie, BFF прикрепляет/проверяет токен и форвардит запросы к микросервисам с внутренним short-lived token или mTLS.

**Mobile (PKCE)**

1. Приложение стартует Authorization Code Flow с PKCE (генерирует code_verifier и code_challenge).
2. Пользователь проходит аутентификацию в system browser / custom tab и IdP редиректит обратно на мобильный callback с code.
3. Приложение посылает code + code_verifier на IFG/IdP (или на BFF if app wants server exchange).
   * Рекомендация: мобильное приложение выполняет обмен на своём устройстве (публичный клиент) с PKCE; однако критично — refresh токен нужно хранить в Keystore/Keychain и использовать rotating refresh tokens.
   * Альтернатива: мобильное приложение использует PKCE до получения code, затем отправляет code в BFF, и BFF выполняет обмен (тогда мобильное приложение получает только session cookie / short token). Это исключает хранение IdP токенов в мобильном клиенте, но усложняет offline-функции.


### Технический план: замена Code Grant → PKCE (пошагово, практический план)

**Шаг 0 — подготовка**

* Снять метрики с текущей системы (сессии, количество активных пользователей, среднее время отклика).
* Создать staging и canary окружения.
* Обновить Keycloak/IdP до версии с поддержкой PKCE и security patches.

**Шаг 1 — конфигурация IdP/Keycloak**

* Для всех public clients (Android/iOS) включить Authorization Code Flow with PKCE и обязать использование PKCE (кодовое поле S256).
* Для веб-клиента — отключить Implicit Flow и Hybrid Flow. Для веба оставить Authorization Code (но BFF обязателен).
* Включить refresh token rotation и revocation endpoint.
* Настроить client settings: redirect URIs, PKCE required, token lifetimes (short access token TTL), consent settings.

**Шаг 2 — мобильные приложения**

* Реализовать PKCE: code_verifier (random), code_challenge = base64url(SHA256(code_verifier)).
* Использовать system browser / custom tabs for auth (recommended) — избегать embedded webview.
* Хранение токенов: Android Keystore / iOS Keychain; refresh token rotation logic (на сервере).
* Обновить логику получения / обновления токенов. Обрабатывать errors (invalid_grant → force reauth).

**Шаг 3 — веб / BFF**

* Внедрить BFF (или доработать существующий) чтобы обмен кода на токен происходил только на сервере. Фронт получает HttpOnly cookie (session id).
* Если раньше фронт напрямую обменивал code → token, теперь пересмотреть редиректы так, чтобы callback шёл на BFF.
* Реализовать session expiry, logout (revoke token at IdP) и CSRF protections.

**Шаг 4 — rollout и backward compatibility**

* Canary deploy: включить PKCE для новых mobile-clients, оставить старые клиенты работать пока не обновятся (если возможно). Выдать deadline для обязательного обновления приложений.
* Включить логи для мониторинга ошибок авторизации: PKCE failures, mismatched code_verifier, expired codes.
* Постепенно отключать старые flows (implicit, legacy code without PKCE).

**Шаг 5 — тестирование и аудит**

* Провести end-to-end тесты (web, mobile), pentest на flows.
* Тесты на token replay, session fixation, CSRF, Open Redirects.

**Шаг 6 — чистка и улучшения**

* Отозвать старые refresh tokens (если требуется). Проводить rotation ключей.
* Внедрить MFA, anomaly detection, и регулярные обзоры.


### Как исключить передачу токенов IdP во фронтенд (технические паттерны)

* Web: BFF only (HttpOnly cookie). Веб-SPA никогда не получает raw access token.
* Mobile: PKCE — токены находятся в Keystore/Keychain; можно дополнительно проксировать весь трафик через BFF чтобы не хранить токены на устройстве.
* Third-party embedding / analytics: никогда не отправлять PII/токены на третий-сторонний JS; CSP и strict content policies.

### Контроль доступа к отчётам (требование: пользователь видит только свои данные)

* Owner check: при выгрузке отчёта BFF проверяет subject (sub) пользователя и привязанные prosthesis IDs в CRM; строит запрос к ClickHouse/CRM, возвращает только данные по этим IDs.
* Scopes & Claims: выдавать токен с claims prosthesis_ids или контролировать через UserPolicyService.
* Audit trail: лог каждого скачивания (user id, prosthesis id, timestamp, IP).
* Rate limiting / DLP: контроль массовых экспортов; при подозрительной активности — требовать MFA или заблокировать.