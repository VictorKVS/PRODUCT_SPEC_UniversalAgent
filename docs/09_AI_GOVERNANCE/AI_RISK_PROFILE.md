# AI Risk Profile — Universal Agent


## 1. Risk Categories
- **Data Leakage Risk**: утечки данных или передача вне периметра
- **Hallucination Risk**: некорректные ответы моделей
- **Compliance Risk**: несоответствие ФЗ/ФСТЭК/ISO
- **Authorization Risk**: выполнение задач неподходящими агентами
- **Decision Risk**: ошибочные решения при голосовании моделей


## 2. Risk Levels
- Low: минимальные последствия
- Medium: требуется проверка SEC-Agent
- High: запрещено без ручного подтверждения


## 3. Risk Controls
- KM-6 Контракт безопасности
- Decision Gates
- SEC-Agent Veto
- Логирование и аудит
- Ограничение данных Zero Trust


## 4. Risk Mitigation
- Повторная проверка моделей
- Использование нескольких LLM (consensus)
- Изоляция данных
- Автоматические Compliance-проверки