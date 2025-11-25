universal_agent_gateway/
├── README.md
│     → Общее описание проекта, цели, контекст и правила использования. → L1
│
├── architecture/                                  # 🏗️ Архитектура системы
│   ├── UAG_Architecture_Overview.md
│   │     → Высокоуровневый обзор системы, слои и принципы. → L1
│   ├── UAG_Component_Specifications.md
│   │     → Спецификация компонентов, обязанности, интерфейсы. → L1
│   ├── UAG_Interaction_Flows.md
│   │     → Потоки взаимодействий: execute, discover, policy-eval. → L1
│   ├── diagrams/
│   │   ├── uag_layers.puml
│   │   │     → PUML-диаграмма архитектурных уровней. → L1
│   │   ├── uag_sequence_create_ticket.puml
│   │   │     → Последовательность выполнения create_ticket. → L2
│   │   └── uag_context_diagram.puml
│   │         → Контекстная диаграмма системы. → L1
│   └── architecture_index.yaml
│         → Машиночитаемый индекс всех архитектурных артефактов. → L3
│
├── capabilities/                                   # ⚙️ Capability Model
│   ├── registry/
│   │   ├── capabilities.yaml
│   │   │     → Полный список доступных capabilities. → L3
│   │   ├── schemas/
│   │   │   ├── create_ticket.json
│   │   │   │     → JSON Schema параметров операции. → L2
│   │   │   ├── get_status.json
│   │   │   └── update_order.json → L3
│   │   └── risk_tags.yaml
│   │         → Метки риска для операций (low/medium/high). → L3
│   │
│   └── examples/
│       ├── capability_example_1.yaml
│       │     → Пример декларации capability. → L1 (черновик)
│       └── capability_example_2.yaml
│             → Пример со сложными параметрами. → L3
│
├── policy_engine/                                  # 🛡️ Политики
│   ├── policies_raw/
│   │   ├── global_policy_template.md
│   │   │     → Шаблон глобальной политики доступа. → L1
│   │   ├── capability_policy_template.yaml
│   │   │     → Шаблон политик по возможностям. → L1
│   │   └── risk_policy_template.yaml
│   │         → Базовый шаблон политики рисков. → L1
│   │
│   ├── compiled_policies/
│   │   ├── policy_main.yaml
│   │   │     → Итоговая собранная политика. → L3
│   │   ├── capability_rules.yaml
│   │   │     → Матричные правила доступа. → L3
│   │   └── risk_matrix.yaml
│   │         → Матрица risk-severity и ограничений. → L3
│   │
│   ├── policy_engine_core/
│   │   ├── evaluator.py
│   │   │     → Логика принятия решений (allow/deny/warn). → L2
│   │   ├── decision_model.yaml
│   │   │     → Модель принятия решения. → L3
│   │   └── helpers/
│   │       ├── validate_parameters.py
│   │       │     → Проверка параметров capability. → L2
│   │       ├── context_rules.py
│   │       │     → Проверка контекста (время, субъект). → L3
│   │       └── risk_evaluator.py
│   │             → Калькулятор риска и аномалий. → L3
│   │
│   └── tests/
│       ├── test_capability_rules.py → L2
│       └── test_risk_filters.py → L3
│
├── guardrails/                                     # 🚨 Guardrails & Risk Filters
│   ├── anomaly_models/
│   │   ├── simple_anomaly_model.py
│   │   │     → Примитивная ML-модель выявления аномалий. → L3
│   │   └── rule_based_anomaly.yaml
│   │         → Правила анализа запросов. → L3
│   │
│   ├── risk_filters/
│   │   ├── high_risk_parameters.yaml
│   │   │     → Параметры, запрещённые для агентов. → L3
│   │   ├── unsafe_patterns.yaml
│   │   │     → Паттерны потенциально вредных операций. → L3
│   │   └── deny_rules.yaml
│   │         → Жёсткие блокировки. → L3
│   │
│   └── guardrail_engine.py
│         → Сборка guardrails и проверок. → L3
│
├── provider_layer/                                 # 🔌 Интеграции
│   ├── mapper/
│   │   ├── provider_mapping.yaml
│   │   │     → Карта соответствия capability → API метода. → L2
│   │   ├── provider_mapper.py
│   │   │     → Логика нормализации запросов. → L2
│   │   └── mapping_examples/
│   │       ├── crm_mapping.yaml → L2
│   │       └── erp_mapping.yaml → L3
│   │
│   ├── connectors/
│   │   ├── crm_rest_connector.py
│   │   │     → REST-коннектор CRM-службы. → L2
│   │   ├── erp_graphql_connector.py
│   │   │     → GraphQL-коннектор ERP. → L3
│   │   ├── legacy_soap_connector.py
│   │   │     → Коннектор для старых SOAP систем. → L3
│   │   └── dwh_db_connector.py
│   │         → Прямой доступ к DWH. → L3
│   │
│   └── tests/
│       ├── test_mapper.py → L2
│       └── test_connectors.py → L3
│
├── identity_layer/                                 # 👤 Агент → субъект
│   ├── agent_profiles.yaml
│   │     → Профили агентов: роли, лимиты, метаданные. → L2
│   ├── delegation_rules.yaml
│   │     → Правила делегирования пользователь → агент. → L2
│   ├── identity_core.py
│   │     → Логика аутентификации и субъектности агента. → L2
│   └── identity_tests.py → L2
│
├── api_layer/                                      # 🌐 API: REST / MCP
│   ├── rest_api/
│   │   ├── api.py
│   │   │     → Основной входной REST API. → L2
│   │   ├── request_models.yaml
│   │   │     → Форматы входных запросов. → L2
│   │   └── response_models.yaml
│   │         → Форматы ответов. → L2
│   │
│   ├── mcp_api/
│   │   ├── mcp_interface.py
│   │   │     → MCP интерфейс (инструменты, discovery). → L3
│   │   └── mcp_capabilities.json
│   │         → Доступные MCP operations. → L3
│   │
│   ├── webhook_api/
│   │   └── webhook_listener.py
│   │         → Поддержка входящих событий. → L3
│   │
│   └── api_tests/
│       └── test_rest_api.py → L2
│
├── audit_layer/                                   # 📜 Audit & Telemetry
│   ├── audit_events.yaml
│   │     → Типы событий аудита. → L3
│   ├── audit_core.py
│   │     → Логика логирования и нормализации. → L3
│   ├── exporters/
│       ├── elastic_exporter.py
│       │     → Отправка в Elastic. → L4
│       ├── file_exporter.py
│       │     → Логи в локальные файлы. → L2
│       └── siem_exporter.py
│             → Интеграция с SIEM системами. → L4
│
├── samples/                                        # 📚 Примеры для лаборатории
│   ├── example_request_create_ticket.json → L2
│   ├── example_policy_eval.json → L3
│   ├── example_capability_discovery.json → L3
│   └── example_audit_log.json → L3
│
└── tools/                                          # 🛠 Утилиты
    ├── generate_capability.py → L3
    ├── compile_policies.py → L3
    ├── validate_request.py → L2
    └── run_uag_local.py → L2