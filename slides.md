---
# try also 'default' to start simple
theme: apple-basic
colorSchema: light
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://images.unsplash.com/photo-1556075798-4825dfaaf498?ixlib=rb-4.0.3&auto=format&fit=crop&w=2076&q=80
# some information about your slides (markdown enabled)
title: Принципы непрерывной интеграции
info: |
  ## Лекция 1: CI/CD Fundamentals
  Сравнение Jenkins, GitHub Actions и GitLab CI. Контейнеры в CI.

  Живой рассказ + мини-демо (3 часа)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---
# Системы непрерывной интеграции

## Лекция 1: Введение в курс

<div class="mt-30 text-center">
  <div class="text-4xl mb-4">🚀</div>
  <p class="text-xl opacity-80">Изучение современных практик CI/CD</p>
  <p class="text-lg opacity-70 mt-4">Комплексное изучение инструментов и подходов к автоматизации разработки</p>
</div>
---
---
# Преподаватель

<div class="mt-32 text-center">

## Мельников Андрей

### Ведущий архитектор

<div class="mt-8 grid grid-cols-2 gap-8 max-w-2xl mx-auto">

<div class="text-center">
  <p class="font-mono text-m">@ufadev</p>
</div>

<div class="text-center">
  <p class="font-mono text-m">ufadev@gmail.com</p>
</div>

</div>

</div>
---
---
# Организация курса

## План лекций

<div class="mt-24 text-center">

<div class="grid grid-cols-3 gap-6 max-w-2xl mx-auto">

<div class="p-4 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
  <div class="text-2xl mb-2">📚</div>
  <p class="text-lg font-semibold">7 лекций</p>
</div>

<div class="p-4 bg-green-50 dark:bg-green-900/20 rounded-lg">
  <div class="text-2xl mb-2">🧪</div>
  <p class="text-lg font-semibold">4 лабораторных работы</p>
</div>

<div class="p-4 bg-purple-50 dark:bg-purple-900/20 rounded-lg">
  <div class="text-2xl mb-2">🎯</div>
  <p class="text-lg font-semibold">дифференциальный зачет</p>
</div>

</div>

</div>
---
---

# Ожидаемые результаты

<div class="grid grid-cols-2 gap-8 mt-24">

<div>

## Навыки

- Уверенная ориентация в терминологии CI
- Понимание архитектурных различий платформ
- Умение читать/писать простые конвейеры

</div>

<div>

## Термины для изучения

- job, runner/agent, stage, step, matrix
- artifacts, cache, concurrency, secrets
- environment, needs, rules/if, workflow_call

</div>

</div>

<div class="mt-8 text-center p-6 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
  <p class="text-lg">🎯 Цель: понимать роль контейнеров в CI и стратегию воспроизводимых сборок</p>
</div>

---
---

# Архитектура CI/CD экосистемы

<div class="mt-8">

## Компоненты современной CI/CD системы:

<div class="grid grid-cols-3 gap-6 mt-24">

<div class="text-center p-4 border rounded-lg">
  <div class="text-3xl mb-2">🔧</div>
  <h4>CI Server</h4>
  <p class="text-sm opacity-80">Центральный контроллер</p>
</div>

<div class="text-center p-4 border rounded-lg">
  <div class="text-3xl mb-2">🏃</div>
  <h4>Runners/Agents</h4>
  <p class="text-sm opacity-80">Исполнители задач</p>
</div>

<div class="text-center p-4 border rounded-lg">
  <div class="text-3xl mb-2">📦</div>
  <h4>Artifacts</h4>
  <p class="text-sm opacity-80">Продукты сборки</p>
</div>

</div>

</div>

---
---

# CI/CD Pipeline: детальный взгляд

<div class="mt-24">

```mermaid {scale: 0.6}
%%{init: { "theme": "default", "flowchart": { "curve": "basis" }}}%%
graph LR
    subgraph "Source Control"
        A[MR] --> B[Trigger]
    end

    subgraph "CI Pipeline"
        B --> C[Validate]
        C --> D[Install Deps]
        D --> E[Run Tests]
        E --> F[Build Artifacts]
        F --> G[Security Scan]
    end
```
<div class="mt-8"></div>
```mermaid {scale: 0.6}
%%{init: { "theme": "default", "flowchart": { "curve": "basis" }}}%%
graph LR
    subgraph "CD Pipeline"
        H[Deploy to Dev] --> I[Integration Tests]
        I --> J[Deploy to Staging]
        J --> K[E2E Tests]
        K --> L[Deploy to Prod]
    end

    L --> M[Monitor & Alert]
```

</div>

---
---

# Типы триггеров в CI/CD

<div class="grid grid-cols-2 gap-8 mt-16">

<div>

## Основные триггеры

- **Push** - коммит в ветку
- **Pull Request** - запрос на слияние
- **Manual** - ручной запуск
- **Schedule** - по расписанию (cron)

</div>

<div>

## Продвинутые триггеры

- **Tag** - релизы по тегам
- **Release** - публикация релиза
- **Workflow Run** - зависимость от других workflow
- **External Events** - вебхуки

</div>

</div>

<div class="mt-6 p-4 bg-yellow-50 dark:bg-yellow-900/20 rounded-lg">
  <h4 class="font-bold mb-2">💡 Совет:</h4>
  <p class="text-sm">Используйте разные триггеры для разных типов проверок</p>
</div>

---
---

# Матричные сборки: подробный разбор

<div class="mt-24">

## Зачем нужны матрицы?

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="text-center p-3 bg-green-50 dark:bg-green-900/20 rounded">
  <div class="text-2xl mb-1">⚡</div>
  <strong>Быстрая обратная связь</strong>
  <p class="text-xs opacity-70">Тестирование на всех платформах параллельно</p>
</div>

<div class="text-center p-3 bg-blue-50 dark:bg-blue-900/20 rounded">
  <div class="text-2xl mb-1">🔍</div>
  <strong>Выявление проблем</strong>
  <p class="text-xs opacity-70">Разные ОС/версии показывают разные баги</p>
</div>

<div class="text-center p-3 bg-purple-50 dark:bg-purple-900/20 rounded">
  <div class="text-2xl mb-1">📊</div>
  <strong>Детальная отчетность</strong>
  <p class="text-xs opacity-70">Результаты по каждой комбинации</p>
</div>

</div>

</div>

---
---

# Пример матрицы в GitHub Actions

<div class="mt-8">

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [18, 20, 22]
    include:
      - os: ubuntu-latest
        node: 18
        experimental: true
    exclude:
      - os: macos-latest
        node: 18
```

<div class="mt-4 p-4 bg-gray-50 dark:bg-gray-900/20 rounded-lg">
  <p class="text-sm"><strong>Результат:</strong> 3 ОС × 3 версии Node - 1 macos = 8 параллельных задач</p>
</div>

</div>
---
---

# Кэширование: стратегии и лучшие практики

<div class="grid grid-cols-2 gap-8 mt-24">

<div>

## Типы кэша
<v-click>

- **Зависимости** - node_modules, vendor
- **Слои Docker** - промежуточные образы
- **Артефакты сборки** - compiled assets
- **Тестовые данные** - fixtures, mocks

</v-click>
</div>

<div>

## Ключи кэширования
<v-click>

```yaml
# Плохой ключ (слишком общий)
key: npm-cache

# Хороший ключ (специфичный)
key: npm-${{ hashFiles('package-lock.json') }}
key: node-modules-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
```

</v-click>
</div>

</div>

---
---

# Управление секретами в CI/CD

<div class="mt-24">

## Хранилища секретов:

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="text-center p-3 border rounded">
  <div class="text-2xl mb-1">🔐</div>
  <strong>GitHub Secrets</strong>
  <p class="text-xs opacity-70">Organization/Repo levels</p>
</div>

<div class="text-center p-3 border rounded">
  <div class="text-2xl mb-1">⚙️</div>
  <strong>Jenkins Credentials</strong>
  <p class="text-xs opacity-70">Global/Domain/Folder</p>
</div>

<div class="text-center p-3 border rounded">
  <div class="text-2xl mb-1">🦊</div>
  <strong>GitLab Variables</strong>
  <p class="text-xs opacity-70">Project/Group levels</p>
</div>

</div>

</div>

---
---

# Безопасное использование секретов

<div class="mt-12">

## Правильные паттерны:

```bash
# ❌ Плохо - секрет в логах
echo "Password: $PASSWORD"

# ✅ Хорошо - пайп в stdin
echo "$PASSWORD" | docker login --password-stdin

# ✅ Хорошо - переменная окружения
docker login --username="$USERNAME" --password="$PASSWORD"
```

<div class="mt-6 p-4 bg-red-50 dark:bg-red-900/20 rounded-lg">
  <h4 class="font-bold mb-2">🚨 Важно!</h4>
  <p class="text-sm">Никогда не логируйте секреты! Используйте маскировку или скрытые параметры</p>
</div>

</div>
---
---

# Конвейерные паттерны: Fan-In/Fan-Out

<div class="mt-12">

```mermaid {scale: 0.8}
graph TD
    A[Commit] --> B[Test Node 18]
    A --> C[Test Node 20]
    A --> D[Test Node 22]
    B --> E[All Tests Passed]
    C --> E
    D --> E
    E --> F[Build & Deploy]
```

<div class="mt-4 text-sm opacity-70">
  Fan-Out: параллельное выполнение → Fan-In: сборка результатов
</div>

</div>

---
---

# Условная логика в пайплайнах

<div class="grid grid-cols-2 gap-8 mt-24">

<div>

## Jenkins: when

```groovy
stage('Deploy') {
  when {
    allOf {
      branch 'main'
      expression { currentBuild.result != 'FAILURE' }
    }
  }
  steps { /* deploy steps */ }
}
```

</div>

<div>

## GitHub Actions: if

```yaml
- name: Deploy to Prod
  if: |
    github.ref == 'refs/heads/main' &&
    needs.test.result == 'success'
  run: echo "Deploying to production"
```

</div>

</div>

---
---

# Базовые принципы CI

<div class="mt-8">

### 1. Идемпотентность и изоляция

- Один запуск → один результат
- Чистое окружение (контейнер, одноразовые воркеры)
- Фиксированные версии зависимостей


### 2. Воспроизводимость

- Lock-файлы (`package-lock.json`, `poetry.lock`, `go.sum`)
- Пиннинг базовых образов по digest
- Зафиксированные версии CLI


</div>

---
---

# Детерминизм зависимостей

<div class="mt-8">

## Lock-файлы по языкам:

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">📦 JavaScript/Node.js</h4>
  <div class="text-sm space-y-1">
    <div>• <code>package-lock.json</code></div>
    <div>• <code>yarn.lock</code></div>
    <div>• <code>pnpm-lock.yaml</code></div>
  </div>
</div>

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🐍 Python</h4>
  <div class="text-sm space-y-1">
    <div>• <code>requirements.txt</code> + <code>constraints.txt</code></div>
    <div>• <code>poetry.lock</code></div>
    <div>• <code>Pipfile.lock</code></div>
  </div>
</div>

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🔷 .NET</h4>
  <div class="text-sm space-y-1">
    <div>• <code>packages.lock.json</code></div>
    <div>• <code>paket.lock</code></div>
  </div>
</div>

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🦀 Rust</h4>
  <div class="text-sm space-y-1">
    <div>• <code>Cargo.lock</code></div>
  </div>
</div>

</div>

</div>

---
---

# Пиннинг Docker образов

<div class="mt-8">

## Почему важно пиннить по digest?

```dockerfile
# ❌ Плохо - floating tag
FROM node:20

# ✅ Хорошо - конкретный digest
FROM node@sha256:1234567890abcdef...

# ✅ Альтернатива - конкретная версия
FROM node:20.10.0-bookworm-slim
```

<div class="mt-4 p-4 bg-yellow-50 dark:bg-yellow-900/20 rounded-lg">
  <h4 class="font-bold mb-2">⚠️ Проблема:</h4>
  <p class="text-sm">Тег <code>node:20</code> может измениться, сломав сборку</p>
</div>

</div>

---
---

# Инструменты управления версиями

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

## Version managers

- **asdf** - универсальный менеджер версий
- **mise** - современная замена asdf
- **nvm** - для Node.js
- **pyenv** - для Python
- **rbenv** - для Ruby

</div>

<div>

## Пример .tool-versions

```text
nodejs 20.10.0
python 3.11.6
golang 1.21.4
ruby 3.2.2
```

<div class="mt-4 p-4 bg-green-50 dark:bg-green-900/20 rounded-lg">
  <p class="text-sm">Файл <code>.tool-versions</code> фиксирует версии инструментов</p>
</div>

</div>

</div>

---
---

# Jenkins: основы и декларативный Pipeline

<div class="mt-8">

### Архитектура Jenkins
- **Controller** планирует джобы и раздаёт их агентам
- **Agent** — JVM-процесс на машине/контейнере с `workspace`
- **Node labels** для выбора исполнителей


### Scripted vs Declarative
- **Declarative Pipeline** — предпочтительная форма
- YAML-подобный Groovy-DSL
- Строгая структура с блоками

</div>
---
---

# Архитектура Jenkins

<div class="mt-8">

## Компоненты системы:

<div class="grid grid-cols-3 gap-6 mt-6">

<div class="text-center p-4 border-2 border-blue-200 rounded-lg">
  <div class="text-4xl mb-3">🎛️</div>
  <h3>Master/Controller</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Управление джобами</div>
    <div>• Распределение задач</div>
    <div>• Сбор логов и артефактов</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-green-200 rounded-lg">
  <div class="text-4xl mb-3">🏃</div>
  <h3>Agents/Nodes</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Исполнение задач</div>
    <div>• Различные ОС/платформы</div>
    <div>• Настраиваемые labels</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-purple-200 rounded-lg">
  <div class="text-4xl mb-3">🔗</div>
  <h3>Executors</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Параллельное выполнение</div>
    <div>• Ресурсоемкие задачи</div>
    <div>• Настройка количества</div>
  </div>
</div>

</div>

</div>

---
---

# Типы агентов в Jenkins

<div class="grid grid-cols-2 gap-8 mt-24">

<div>

## Постоянные агенты

- **Физические машины** - dedicated servers
- **Виртуальные машины** - облачные инстансы
- **Контейнеры** - Docker/Kubernetes
- **Настраиваемые labels** для разных задач


</div>

<div>

## Временные агенты


- **Dynamically provisioned** - создаются по требованию
- **Cloud agents** - AWS, Azure, GCP
- **Kubernetes pods** - для изоляции
- **Автоматическое масштабирование**


</div>

</div>

---
---

# Настройка агентов в Jenkins

<div class="mt-0">

```groovy
pipeline {
  agent {
    label 'linux && docker && high-memory'
  }
  stages {
    stage('Build') {
      agent { label 'docker' }
      steps { sh 'docker build -t app .' }
    }
    stage('Test') {
      agent { label 'linux' }
      steps { sh 'npm test' }
    }
  }
}
```

<div class="mt-0 p-4 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
  <h4 class="font-bold mb-2">💡 Labels позволяют:</h4>
  <div class="text-sm space-y-1">
    <div>• Выбирать подходящие агенты для задач</div>
    <div>• Балансировать нагрузку</div>
    <div>• Обеспечивать наличие нужного ПО</div>
  </div>
</div>

</div>

---
---

# Jenkins Pipeline DSL

<div class="mt-8">

## Структура Declarative Pipeline:

```groovy
pipeline {
  // 1. Агент выполнения
  agent { ... }

  // 2. Глобальные настройки
  options { ... }

  // 3. Переменные окружения
  environment { ... }

  // 4. Этапы выполнения
  stages { ... }

  // 5. Пост-обработка
  post { ... }
}
```

</div>

---
---

# Матрица в Jenkins

```groovy
stage('Matrix') {
  matrix {
    axes {
      axis { name 'NODE'; values '18','20' }
    }
    stages {
      stage('Test Matrix') {
        steps { sh 'npx --yes vitest run --reporter=junit' }
      }
    }
  }
}
```

---
---

# GitHub Actions: структура workflow

<div class="mt-8">

### Hosted-runner'ы и удобство для OSS
- Workflow в `.github/workflows/*.yml`
- Триггеры: `push`, `pull_request`, `schedule`, `workflow_dispatch`
- Каждый job — отдельная ВМ/контейнер


### Ключевые понятия:
- `on`, `jobs`, `steps`, `runs-on`
- `uses`/`run`, `env`, `if`, `matrix`
- `permissions`, `concurrency`, артефакты/кэш

</div>
---
---

# GitHub Actions: архитектура

<div class="mt-8">

## Компоненты экосистемы:

<div class="grid grid-cols-3 gap-6 mt-6">

<div class="text-center p-4 border-2 border-green-200 rounded-lg">
  <div class="text-4xl mb-3">🏃‍♂️</div>
  <h3>GitHub-hosted Runners</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Ubuntu, Windows, macOS</div>
    <div>• Предустановленное ПО</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-blue-200 rounded-lg">
  <div class="text-4xl mb-3">🏢</div>
  <h3>Self-hosted Runners</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Кастомная инфраструктура</div>
    <div>• Контроль окружения</div>
    <div>• Экономия на больших объемах</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-purple-200 rounded-lg">
  <div class="text-4xl mb-3">📦</div>
  <h3>Actions Marketplace</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Готовые actions</div>
    <div>• Community maintained</div>
    <div>• Проверенные решения</div>
  </div>
</div>

</div>

</div>

---
---

# Actions Marketplace: популярные actions

<div class="mt-8">

## Категории actions:

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="space-y-3">
  <div class="p-3 border rounded">
    <h4 class="font-bold">🔧 Setup</h4>
    <div class="text-sm space-y-1">
      <div>• <code>actions/setup-node</code></div>
      <div>• <code>actions/setup-python</code></div>
      <div>• <code>actions/setup-go</code></div>
      <div>• <code>actions/setup-java</code></div>
    </div>
  </div>

  <div class="p-3 border rounded">
    <h4 class="font-bold">☁️ Cloud</h4>
    <div class="text-sm space-y-1">
      <div>• <code>aws-actions/configure-aws-credentials</code></div>
      <div>• <code>azure/login</code></div>
      <div>• <code>google-github-actions/setup-gcloud</code></div>
    </div>
  </div>
</div>

<div class="space-y-3">
  <div class="p-3 border rounded">
    <h4 class="font-bold">🐳 Container</h4>
    <div class="text-sm space-y-1">
      <div>• <code>docker/setup-buildx-action</code></div>
      <div>• <code>docker/login-action</code></div>
      <div>• <code>docker/build-push-action</code></div>
    </div>
  </div>

  <div class="p-3 border rounded">
    <h4 class="font-bold">📦 Package</h4>
    <div class="text-sm space-y-1">
      <div>• <code>actions/upload-artifact</code></div>
      <div>• <code>actions/download-artifact</code></div>
      <div>• <code>cycjimmy/semantic-release-action</code></div>
    </div>
  </div>
</div>

</div>

</div>

---
---

# Создание кастомного action

<div class="mt-0">

<Transform :scale="0.8">
```yaml
name: 'Hello World'
description: 'Greet someone and record the time'
inputs:
  who-to-greet:
    description: 'Who to greet'
    required: true
    default: 'World'
outputs:
  time:
    description: 'The time we greeted'
runs:
  using: 'composite'
  steps:
    - name: Set the time
      shell: bash
      run: echo "time=$(date)" >> $GITHUB_OUTPUT

    - name: Create greeting
      shell: bash
      run: echo "Hello ${{ inputs.who-to-greet }}!"

    - name: Save greeting
      shell: bash
      run: echo "${{ inputs.who-to-greet }}" > greeting.txt

    - name: Upload greeting
      uses: actions/upload-artifact@v3
      with:
        name: greeting
        path: greeting.txt
```
</Transform>

</div>

---
---

# Пример GitHub Actions workflow

```yaml
name: ci
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    strategy:
      matrix: { node: [18, 20] }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ matrix.node }}, cache: 'npm' }
      - run: npm ci
      - run: npm test -- --ci
      - uses: actions/upload-artifact@v4
        with: { name: coverage, path: coverage/** }
```

---
---

# Условные шаги в GHA

<div class="mt-8">


```yaml
steps:
  - run: npm run deploy
    if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
```


</div>

---
---

# Контейнеры в CI: роли и стратегии

<div class="mt-8">


### 1. Build image vs runtime image
- **Multi-stage Dockerfile**: этап сборки с SDK
- Минимальный рантайм (alpine/distroless/ubi-minimal)
- Артефакты переносятся только необходимые


### 2. Service containers
- Базы данных (Postgres/Redis)
- Selenium для E2E тестов
- Изоляция интеграционных тестов


</div>
---
---

# Контейнеры в CI: детальный анализ

<div class="mt-8">

## Роли контейнеров в пайплайнах:

<div class="grid grid-cols-3 gap-6 mt-6">

<div class="text-center p-4 border-2 border-blue-200 rounded-lg">
  <div class="text-4xl mb-3">🏗️</div>
  <h3>Build containers</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Компиляция кода</div>
    <div>• Сборка артефактов</div>
    <div>• Тяжелые зависимости</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-green-200 rounded-lg">
  <div class="text-4xl mb-3">🧪</div>
  <h3>Test containers</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Изолированное тестирование</div>
    <div>• Service dependencies</div>
    <div>• Контроль окружения</div>
  </div>
</div>

<div class="text-center p-4 border-2 border-purple-200 rounded-lg">
  <div class="text-4xl mb-3">🚀</div>
  <h3>Runtime containers</h3>
  <div class="text-sm space-y-1 mt-2">
    <div>• Финальные образы</div>
    <div>• Минимальный размер</div>
    <div>• Оптимизированная производительность</div>
  </div>
</div>

</div>

</div>

---
---

# Стратегии оптимизации контейнеров

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

## Multi-stage builds

```dockerfile
# Этап 1: Сборка
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Этап 2: Production
FROM nginx:alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
```

</div>

<div>

## Преимущества

<div class="space-y-3 mt-4">
  <div class="p-3 bg-green-50 dark:bg-green-900/20 rounded">
    <strong>Размер:</strong> только необходимые компоненты
  </div>
  <div class="p-3 bg-blue-50 dark:bg-blue-900/20 rounded">
    <strong>Безопасность:</strong> минимум attack surface
  </div>
  <div class="p-3 bg-purple-50 dark:bg-purple-900/20 rounded">
    <strong>Производительность:</strong> быстрый запуск
  </div>
</div>
</div>

</div>

---
---

# Service containers в тестировании

<div class="mt-8">

```yaml
# GitHub Actions
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: test
    ports:
      - 5432:5432
```

</div>

---
---

# Стратегии кэширования слоев Docker

<div class="mt-8">

## Оптимизация порядка команд:

```dockerfile
# ❌ Плохо - зависимости пересчитываются часто
FROM node:20
COPY . .
RUN npm ci
RUN npm run build

# ✅ Хорошо - зависимости кэшируются отдельно
FROM node:20
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
```



</div>

---
---

# Пример многоэтапного Dockerfile

```dockerfile
FROM node:20-bookworm AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM gcr.io/distroless/nodejs20-debian12
WORKDIR /app
COPY --from=build /app/dist ./dist
ENV NODE_ENV=production
CMD ["dist/index.js"]
```


---
---



# Сравнение платформ CI/CD

<div class="mt-8">


## Матрица сравнения:

| Характеристика | Jenkins | GitHub Actions | GitLab CI |
|---|---|---|---|
| **Установка** | Самостоятельная | Встроенная в GitHub | Встроенная в GitLab |
| **Runners** | Любая инфраструктура | GitHub + self-hosted | GitLab + self-hosted |
| **Стоимость** | Бесплатно (инфраструктура) | Бесплатно для OSS | Бесплатно в SaaS |
| **Кривая обучения** | Высокая | Низкая | Средняя |
| **Готовые actions** | Плагины | Marketplace | Меньше готовых |



</div>

---
---

# Конвейер в Jenkins

```groovy
pipeline {
  agent any
  stages {
    stage('Lint')  {
      steps { sh 'npm ci && npm run lint' }
    }
    stage('Test')  {
      steps { sh 'npm test -- --ci' }
      post { always { junit 'reports/junit/*.xml' } } }
    stage('Build') {
      steps { sh 'npm run build' }
    }
    stage('Image') {
      when { expression { return env.BRANCH_NAME == 'main' } }
      steps {
        sh 'docker build -t ghcr.io/org/app:${BUILD_NUMBER} . && docker push ghcr.io/org/app:${BUILD_NUMBER}'
      }
    }
  }
}
```

---
---

# Конвейер в GitHub Actions

```yaml
name: ci
on: [push, pull_request]
jobs:
  lint-test-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'npm' }
      - run: npm ci && npm run lint && npm test -- --ci && npm run build
      - uses: actions/upload-artifact@v4
        with: { name: coverage, path: coverage/** }

  image:
    if: github.ref == 'refs/heads/main'
    needs: lint-test-build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          echo "${{ github.token }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
          docker buildx build --push -t ghcr.io/${{ github.repository }}/app:${{ github.sha }} .
```

---
---

# Выберите все верные утверждения

<div class="mt-8">


<div class="grid grid-cols-1 gap-4 mt-4">

<div class="flex items-center gap-2">
  <input type="checkbox" > <span>Лучше кэшировать node_modules без lock-файла</span>
</div>

<div class="flex items-center gap-2">
  <input type="checkbox"  > <span>Секреты публиковать в Git запрещено</span>
</div>

<div class="flex items-center gap-2">
  <input type="checkbox"  > <span>Матрицы ускоряют обратную связь</span>
</div>

<div class="flex items-center gap-2">
  <input type="checkbox"  > <span>Артефакты позволяют повторно анализировать результаты</span>
</div>

</div>


</div>

---
---

# Найдите ошибку

<div class="mt-8">

```yaml
steps:
  - run: echo ${{ secrets.MY_TOKEN }}
```

</div>

---
---

# Разбираем Dockerfile

<div class="mt-8">

```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build && npm prune --production

FROM node:20-alpine AS runner
WORKDIR /app
RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001
COPY --from=builder --chown=nextjs:nodejs /app ./
USER nextjs
EXPOSE 3000
CMD ["npm", "start"]
```

</div>
---
---


# Отладка пайплайнов

<div class="mt-8">

## Стратегии отладки пайплайнов:

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🔍 Логи и диагностика</h4>
  <div class="text-sm space-y-2">
    <div>• Включить verbose логи</div>
    <div>• Использовать <code>set -x</code> в bash</div>
    <div>• Сохранять промежуточные артефакты</div>
    <div>• Проверять переменные окружения</div>
  </div>
</div>

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🧪 Локальное тестирование</h4>
  <div class="text-sm space-y-2">
    <div>• Реплицировать окружение локально</div>
    <div>• Использовать те же версии инструментов</div>
    <div>• Тестировать с теми же данными</div>
    <div>• Валидировать Docker образы</div>
  </div>
</div>

</div>

</div>

---
---

# Мониторинг и алертинг CI/CD

<div class="mt-8">

## Метрики для отслеживания:

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="text-center p-3 bg-red-50 dark:bg-red-900/20 rounded">
  <div class="text-2xl mb-2">⏱️</div>
  <strong>Время выполнения</strong>
  <p class="text-xs opacity-70">Среднее время пайплайна</p>
</div>

<div class="text-center p-3 bg-yellow-50 dark:bg-yellow-900/20 rounded">
  <div class="text-2xl mb-2">❌</div>
  <strong>Частота ошибок</strong>
  <p class="text-xs opacity-70">Процент неудачных сборок</p>
</div>

<div class="text-center p-3 bg-green-50 dark:bg-green-900/20 rounded">
  <div class="text-2xl mb-2">🚀</div>
  <strong>Частота деплоев</strong>
  <p class="text-xs opacity-70">Количество релизов в день</p>
</div>

</div>

</div>

---
---

# Интеграция с внешними сервисами

<div class="mt-8">

## Популярные интеграции:

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="space-y-3">
  <div class="p-3 border rounded">
    <h4 class="font-bold">📧 Уведомления</h4>
    <div class="text-sm space-y-1">
      <div>• Slack/Discord вебхуки</div>
      <div>• Email уведомления</div>
      <div>• SMS для критических алертов</div>
    </div>
  </div>

  <div class="p-3 border rounded">
    <h4 class="font-bold">📊 Мониторинг</h4>
    <div class="text-sm space-y-1">
      <div>• DataDog, New Relic</div>
      <div>• Prometheus + Grafana</div>
      <div>• Sentry для ошибок</div>
    </div>
  </div>
</div>

<div class="space-y-3">
  <div class="p-3 border rounded">
    <h4 class="font-bold">🔒 Безопасность</h4>
    <div class="text-sm space-y-1">
      <div>• Snyk, Black Duck</div>
      <div>• SonarQube, CodeQL</div>
      <div>• OWASP ZAP</div>
    </div>
  </div>

  <div class="p-3 border rounded">
    <h4 class="font-bold">📦 Репозитории</h4>
    <div class="text-sm space-y-1">
      <div>• Docker registries</div>
      <div>• NPM, PyPI, NuGet</div>
      <div>• Helm charts</div>
    </div>
  </div>
</div>

</div>

</div>

---
---

# Рекомендации для production

<div class="mt-8">

<div class="grid grid-cols-2 gap-6 mt-24">

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🚀 Производительность</h4>
  <div class="text-sm space-y-2">
    <div>• Параллельное выполнение независимых джоб</div>
    <div>• Агрессивное кэширование зависимостей</div>
    <div>• Оптимизация Docker слоев</div>
    <div>• Использование матриц для тестирования</div>
  </div>
</div>

<div class="p-4 border rounded-lg">
  <h4 class="font-bold mb-2">🔒 Безопасность</h4>
  <div class="text-sm space-y-2">
    <div>• Минимизация permissions</div>
    <div>• Регулярная ротация секретов</div>
    <div>• Сканирование зависимостей</div>
    <div>• Подписание артефактов</div>
  </div>
</div>

</div>

</div>

---
---

# Спасибо за внимание!

<div class="text-center mt-12">

## Вопросы?

<div class="mt-8">
  <div class="text-3xl mb-4">🎓</div>
  <p class="text-xl">Успешного изучения CI/CD!</p>
</div>

<div class="mt-8 p-4 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
  <p class="text-lg">Следующая лекция: углубленное изучение Jenkins</p>
</div>

</div>