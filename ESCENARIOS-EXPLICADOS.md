# 🎯 ESCENARIOS AVANZADOS DE NEEDS Y RULES

## 📋 **Introducción**
Este archivo explica los 10 escenarios avanzados de `needs` y `rules` implementados en `.gitlab-ci-scenarios.yml`, similar al pipeline `rl-dashboard-full-pipeline-proposed.yml`.

## 🔍 **ESCENARIO 1: Rules Básicas con Múltiples Condiciones**

### **Código:**
```yaml
validate-changes:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push"'
      when: always
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: always
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
      when: never
```

### **¿Cómo funciona?**
- ✅ **Push**: Siempre se ejecuta
- ✅ **Merge Request**: Siempre se ejecuta  
- ❌ **Schedule**: Nunca se ejecuta

### **Variables GitLab CI usadas:**
- `$CI_PIPELINE_SOURCE`: Tipo de pipeline (push, merge_request_event, schedule)
- `$CI_COMMIT_BRANCH`: Rama actual
- `$CI_COMMIT_AUTHOR`: Autor del commit

---

## 🔍 **ESCENARIO 2: Needs Específico y Rules Condicionales**

### **Código:**
```yaml
lint-code:
  needs: ["validate-changes"]  # ← Solo espera a este job
  rules:
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH != "main"'
      when: on_success
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: on_success
    - if: '$SKIP_LINT == "true"'
      when: never
```

### **¿Cómo funciona?**
- **Push a branches no-main**: Se ejecuta si tiene éxito
- **Merge Request**: Se ejecuta si tiene éxito
- **Si SKIP_LINT=true**: Nunca se ejecuta

### **Concepto clave:**
`needs: ["validate-changes"]` significa que **solo espera a ese job específico**, no a todos los del stage anterior.

---

## 🔍 **ESCENARIO 3: Needs Múltiples**

### **Código:**
```yaml
security-scan:
  needs:
    - validate-changes      # ← Espera a validación
    - lint-code            # ← Y a lint
  rules:
    - if: '$ENABLE_SECURITY == "true"'
      when: on_success
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: never
```

### **¿Cómo funciona?**
- **Espera a DOS jobs**: `validate-changes` Y `lint-code`
- **Solo si security habilitado**: `ENABLE_SECURITY == "true"`
- **No en main**: Nunca en rama main

### **Ventaja:**
Control granular de dependencias, no depende del orden de stages.

---

## 🔍 **ESCENARIO 4: Ejecución Paralela**

### **Código:**
```yaml
unit-tests:
  needs: ["security-scan"]

integration-tests:
  needs: ["security-scan"]    # ← Mismo needs

performance-tests:
  needs: ["security-scan"]    # ← Mismo needs
```

### **¿Cómo funciona?**
- **Los 3 jobs esperan solo a `security-scan`**
- **Se ejecutan en paralelo** entre ellos
- **No esperan** a los otros jobs del mismo stage

### **Resultado:**
```
security-scan
    ↓
├── unit-tests        ← Paralelo
├── integration-tests ← Paralelo
└── performance-tests← Paralelo
```

---

## 🔍 **ESCENARIO 5: Rules Complejas y Deploy Manual**

### **Código:**
```yaml
build-application:
  needs:
    - unit-tests
    - integration-tests
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'
      when: manual
      allow_failure: true
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == "develop"'
      when: on_success
```

### **¿Cómo funciona?**
- **MR a main**: Manual, permite fallos
- **Push a develop**: Automático si tiene éxito

### **Conceptos avanzados:**
- `when: manual`: Requiere intervención humana
- `allow_failure: true`: No detiene el pipeline si falla
- `$CI_MERGE_REQUEST_TARGET_BRANCH_NAME`: Rama destino del MR

---

## 🔍 **ESCENARIO 6: Deploy por Ambiente**

### **Código:**
```yaml
deploy-staging:
  rules:
    - if: '$ENABLE_DEPLOY == "true" && $CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == "develop"'
      when: manual
    - if: '$CI_PIPELINE_SOURCE == "schedule" && $CI_COMMIT_BRANCH == "main"'
      when: on_success
  environment:
    name: staging
    url: https://staging.example.com
```

### **¿Cómo funciona?**
- **Staging**: Manual si push a develop
- **Staging**: Automático si schedule a main
- **Environment**: Crea ambiente en GitLab

---

## 🔍 **ESCENARIO 7: Job que Siempre se Ejecuta**

### **Código:**
```yaml
cleanup:
  stage: .post
  rules:
    - when: always  # ← Siempre, sin importar resultado
```

### **¿Cómo funciona?**
- **`.post`**: Stage especial que se ejecuta al final
- **`when: always`**: Se ejecuta incluso si jobs anteriores fallan
- **Ideal para**: Limpieza, notificaciones, reportes

---

## 🔍 **ESCENARIO 8: Manejo de Fallos**

### **Código:**
```yaml
demo-failure:
  rules:
    - if: '$CI_COMMIT_BRANCH == "demo-failure"'
      when: on_success
  script:
    - exit 1
  allow_failure: true  # ← No detiene el pipeline
```

### **¿Cómo funciona?**
- **Falla intencionalmente**: `exit 1`
- **No detiene pipeline**: `allow_failure: true`
- **Solo en branch demo-failure**: Para pruebas

---

## 🔍 **ESCENARIO 9: Ejecución Inmediata**

### **Código:**
```yaml
fast-check:
  needs: []  # ← No espera a nadie
  stage: validate
```

### **¿Cómo funciona?**
- **`needs: []`**: Array vacío = sin dependencias
- **Se ejecuta inmediatamente** al iniciar el pipeline
- **Útil para**: Checks rápidos que no dependen de nada

---

## 🔍 **ESCENARIO 10: Variables Dinámicas en Rules**

### **Código:**
```yaml
dynamic-job:
  rules:
    - if: '$CI_COMMIT_MESSAGE =~ /\[security\]/ && $ENABLE_SECURITY == "true"'
      when: on_success
```

### **¿Cómo funciona?**
- **Busca patrón**: `[security]` en el mensaje del commit
- **Expresión regular**: `~ /\[security\]/`
- **Solo si security habilitado**: `&& $ENABLE_SECURITY == "true"`

### **Ejemplo:**
```bash
git commit -m "Fix security vulnerability [security]"
# Este job se ejecutará
```

---

## 🎯 **Tabla Resumen de Escenarios**

| Escenario | Needs | Rules Clave | Uso |
|----------|--------|-------------|-----|
| 1. Validación básica | Ninguno | Múltiples `if` | Control por tipo de pipeline |
| 2. Lint condicional | Específico | `&&` y variables | Ejecución selectiva |
| 3. Security | Múltiple | `&&` y `!=` | Dependencias complejas |
| 4. Tests paralelos | Compartido | Simple | Ejecución paralela |
| 5. Build manual | Múltiple | `&&` complejas | Deploy controlado |
| 6. Deploy por ambiente | Múltiple | Por branch | Multi-ambiente |
| 7. Cleanup | Ninguno | `when: always` | Siempre ejecutar |
| 8. Demo failure | Específico | Por branch | Manejo de fallos |
| 9. Fast check | Vacío `[]` | Simple | Ejecución inmediata |
| 10. Dinámico | Específico | Regex en commit | Trigger por mensaje |

---

## 🚀 **Cómo Probar estos Escenarios**

### **1. Crear branches específicos:**
```bash
git checkout -b demo-failure
git push origin demo-failure
```

### **2. Commits con tags:**
```bash
git commit -m "Add new feature [security]"
git push origin feature/new-security
```

### **3. Variables personalizadas:**
```yaml
# En GitLab CI/CD Variables
ENABLE_DEPLOY = "true"
SKIP_LINT = "false"
ENABLE_SECURITY = "true"
```

### **4. Merge Requests:**
- Crear MR a main para probar rules de MR
- Crear MR a develop para probar deploy manual

---

## 📚 **Variables GitLab CI Útiles**

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `$CI_PIPELINE_SOURCE` | Tipo de pipeline | push, merge_request_event, schedule |
| `$CI_COMMIT_BRANCH` | Rama actual | main, develop, feature/xyz |
| `$CI_COMMIT_MESSAGE` | Mensaje del commit | "Fix bug [security]" |
| `$CI_COMMIT_AUTHOR` | Autor del commit | "John Doe" |
| `$CI_MERGE_REQUEST_TARGET_BRANCH_NAME` | Rama destino del MR | main |
| `$CI_COMMIT_TAG` | Tag del commit | v1.0.0 |
| `$CI_COMMIT_SHORT_SHA` | SHA corto del commit | abc1234 |

---

## 🎯 **Conclusión**

Estos 10 escenarios demuestran:
- ✅ **Control granular** con `needs`
- ✅ **Ejecución condicional** con `rules`
- ✅ **Paralelismo** para optimizar tiempo
- ✅ **Manejo de fallos** sin detener pipeline
- ✅ **Automatización inteligente** con variables

¡Ahora tienes un conjunto completo de patrones para usar en tus pipelines! 🎉
