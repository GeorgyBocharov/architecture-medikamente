# Privacy by Design Архитектура 

## Тегирование и доступы

описано в [1м задании](../Task1/confidential-data-audit.md)
---

## Аналитический слой с Privacy by Design

![описан на диаграмме потока данных](../Task1/data-flows/tobe/generated-diagrams/06-bi-ml-ai-flow.png)

[ссылка на puml](../Task1/data-flows/tobe/06-bi-ml-ai-flow.puml)


### Гарантии Privacy by Design в аналитическом слое

| Принцип | Реализация |
|---------|------------|
| Data Minimization | Из БД PII читается только UUID. PII_DIRECT никогда не попадает в ETL |
| Privacy as default | ClickHouse содержит только ANONYMIZED. Нет механизма «включить» PII |
| End-to-end security | mTLS между всеми компонентами. Service accounts с минимальными правами |
| Visibility and transparency | Atlas lineage: PHI → ANONYMIZED. SIEM: аудит каждого ETL run |
| Full functionality | Бизнес получает BI/ML/AI без компромисса конфиденциальности |

---

## Соответствие 152-ФЗ

| Требование 152-ФЗ | Реализация в архитектуре |
|-------------------|--------------------------|
| Локализация ПДн на территории РФ | Все БД и сервисы в РФ |
| Согласие на обработку ПДн | Consent Manager: учёт согласий, проверка при каждой операции |
| Отзыв согласия | Consent Manager → Data Retention: триггер удаления (right-to-be-forgotten) |
| Защита ПДн при передаче | TLS/mTLS между всеми компонентами |
| Учёт доступа к ПДн | SIEM: логирование всех операций с ПДн (кто, когда, какие данные) |
| Разграничение доступа | Keycloak RBAC + ABAC + OPA enforcement |
| Шифрование at-rest | TDE (PostgreSQL) + Vault Transit (column-level для PII/PHI) |
| Своевременное удаление | Data Retention: автоудаление по истечении срока |

---

## Диаграммы

### C4 Context 

[ссылка на puml](01-context-privacy-by-design.puml)

![C4 Context](generated-diagrams/01-context-privacy-by-design.png)

### C4 Container 

[ссылка на puml](02-container-privacy-by-design.puml)

![C4 Container](generated-diagrams/02-container-privacy-by-design.png)
