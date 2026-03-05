# Diagramas y Flujos: Formularios con FormZ

## 1. Arquitectura General de la App

```
┌─────────────────────────────────────────────────────────────┐
│                     FORMULARIO CON FORMZ                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────PATH AL USUARIO─────────────────┐   │
│  │                                                         │   │
│  │  UI Layer (Pantalla)                                  │   │
│  │  ├─ RegisterScreen (Scaffold)                         │   │
│  │  └─ _RegisterForm (Formulario)                        │   │
│  │      ├─ CustomTextFormField (Usuario)                │   │
│  │      ├─ CustomTextFormField (Email)                  │   │
│  │      └─ CustomTextFormField (Contraseña)             │   │
│  │                    ↓                                   │   │
│  │  BLoC/Cubit Layer (Gestión de Estado)                │   │
│  │  └─ RegisterCubit                                     │   │
│  │      ├─ usernameChanged(value)                        │   │
│  │      ├─ emailChanged(value)                           │   │
│  │      ├─ passwordChanged(value)                        │   │
│  │      └─ onSubmit()                                    │   │
│  │           RegisterFormState                           │   │
│  │           ├─ username: Username                       │   │
│  │           ├─ email: Email                             │   │
│  │           ├─ password: Password                       │   │
│  │           ├─ isValid: bool                            │   │
│  │           └─ formStatus: FormStatus                   │   │
│  │                    ↓                                   │   │
│  │  Input Layer (Validación)                             │   │
│  │  ├─ Username (extends FormzInput)                     │   │
│  │  │   ├─ validator(value)                              │   │
│  │  │   ├─ isValid / isInvalid                           │   │
│  │  │   └─ errorMessage                                  │   │
│  │  │                                                    │   │
│  │  ├─ Email (extends FormzInput)                        │   │
│  │  │   ├─ validator(value)                              │   │
│  │  │   ├─ isValid / isInvalid                           │   │
│  │  │   └─ errorMessage                                  │   │
│  │  │                                                    │   │
│  │  └─ Password (extends FormzInput)                     │   │
│  │      ├─ validator(value)                              │   │
│  │      ├─ isValid / isInvalid                           │   │
│  │      └─ errorMessage                                  │   │
│  │                                                        │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Ciclo de Vida de un Campo

```
1️⃣ ESTADO PURO (Pure)
   └─ Username.pure() → value = '', isValid = true (no validado)
                        Usuario aún no ha escrito nada

2️⃣ USUARIO ESCRIBE
   └─ onChanged: 'Jo'
      → La función usernameChanged('Jo') se dispara

3️⃣ SE CREA DIRTY
   └─ Username.dirty('Jo')
      → Marca el campo como modificado por el usuario

4️⃣ VALIDACIÓN AUTOMÁTICA
   └─ validator('Jo') se ejecuta
      → Revisa si value.length < 6
      → Retorna: UsernameError.length

5️⃣ ESTADO INVÁLIDO
   └─ displayError = UsernameError.length
      errorMessage = 'Mínimo 6 caracteres'
      isValid = false

6️⃣ EMITE NUEVO ESTADO
   └─ emit(state.copyWith(username: Username.dirty('Jo')))
      → Notifica a los widgets

7️⃣ UI SE RECONSTRUYE
   └─ context.watch() detecta el cambio
      → CustomTextFormField.errorMessage = 'Mínimo 6 caracteres'
      → Muestra el error en rojo

8️⃣ USUARIO SIGUE ESCRIBIENDO
   └─ 'Johan' (5 caracteres)
      → Aún inválido (< 6)

9️⃣ USUARIO COMPLETA
   └─ 'johana' (6 caracteres)
      → validator() retorna null (válido!)
      → isValid = true
      → errorMessage = null
      → El error desaparece

🔟 AHORA SÍ VÁLIDO
   └─ Username.dirty('johana')
      ├─ isValid = true
      ├─ errorMessage = null
      └─ Listo para enviar
```

---

## 3. Flujo de Validación Completa del Formulario

```
Usuario escribe en un campo cualquiera
            ↓
┌──────────────────────────────────────────┐
│  onChanged: registerCubit.XXXXX(value)   │
└──────────────────────────────────────────┘
            ↓
┌──────────────────────────────────────────┐
│  Crear input dirty:                      │
│  var email = Email.dirty(value)          │
└──────────────────────────────────────────┘
            ↓
┌──────────────────────────────────────────┐
│  Validar TODO el formulario:             │
│  Formz.validate([                        │
│    email,          ← El que acaba cambiar│
│    state.password, ← Los otros           │
│    state.username  ← estados actuales    │
│  ])                                      │
└──────────────────────────────────────────┘
            ↓
        ¿TODOS VÁLIDOS?
         /          \
       SÍ            NO
       /              \
   isValid = true     isValid = false
   btnSave.enabled    btnSave.disabled
```

---

## 4. Máquina de Estados del Formulario

```
                ┌─────────────────────────┐
                │   ESTADO INICIAL        │
                │  FormStatus.invalid     │
                │  isValid = false        │
                └────────┬────────────────┘
                         │
                         │ Usuario empieza a escribir
                         ↓
        ┌────────────────────────────────┐
        │  FORMULARIO PARCIALMENTE VÁLIDO│
        │  FormStatus.invalid            │
        │  isValid = false               │
        │  (algunos campos válidos)      │
        └────────┬───────────────────────┘
                 │
                 │ Todos los campos son válidos
                 ↓
        ┌────────────────────────────────┐
        │  LISTO PARA ENVIAR             │
        │  FormStatus.valid              │
        │  isValid = true                │
        │  (botón habilitado)            │
        └────────┬───────────────────────┘
                 │
                 │ Usuario hace clic en "Enviar"
                 ↓
        ┌────────────────────────────────┐
        │  VALIDANDO ANTES DE ENVIAR     │
        │  FormStatus.validating         │
        │  (todos los campos → dirty)    │
        │  (botón deshabilitado)         │
        └────────┬───────────────────────┘
                 │
                 ↓
        ¿TODAVÍA VÁLIDO?
         /          \
       SÍ            NO
       /              \
  ┌─────────┐   ┌──────────────┐
  │ POSTING  │   │ INVÁLIDO     │
  │ Enviando │   │ Mostrar error│
  │ datos    │   │              │
  └────┬─────┘   └──────────────┘
       │
       ↓
    Éxito o error
```

---

## 5. Comparación: Pure vs Dirty

```
┌─────────────────────────────────────────────────────────────┐
│ PURE (sin modificar) vs DIRTY (modificado)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ PURE (State inicial):                                        │
│ ┌──────────────────────────────────┐                        │
│ │ const Username.pure()             │                        │
│ ├──────────────────────────────────┤                        │
│ │ value: ''                         │                        │
│ │ isPure: true                      │                        │
│ │ isDirty: false                    │                        │
│ │ isValid: true  ← No validado aún  │                        │
│ │ errorMessage: null                │                        │
│ │ Muestra en UI: sin errores        │                        │
│ └──────────────────────────────────┘                        │
│                                                              │
│ DIRTY (Usuario escribió ''):                                │
│ ┌──────────────────────────────────┐                        │
│ │ Username.dirty('')                │                        │
│ ├──────────────────────────────────┤                        │
│ │ value: ''                         │                        │
│ │ isPure: false                     │                        │
│ │ isDirty: true                     │                        │
│ │ isValid: false  ← Se valida!      │                        │
│ │ validator('') → UsernameError.empty
│ │ errorMessage: '¡Campo requerido!' │                        │
│ │ Muestra en UI: error en rojo      │                        │
│ └──────────────────────────────────┘                        │
│                                                              │
│ DIRTY (Usuario escribió 'johana'):                          │
│ ┌──────────────────────────────────┐                        │
│ │ Username.dirty('johana')          │                        │
│ ├──────────────────────────────────┤                        │
│ │ value: 'johana'                   │                        │
│ │ isPure: false                     │                        │
│ │ isDirty: true                     │                        │
│ │ isValid: true   ← ¡Válido!        │                        │
│ │ displayError: null                │                        │
│ │ errorMessage: null                │                        │
│ │ Muestra en UI: sin errores        │                        │
│ └──────────────────────────────────┘                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Integración: Widget → Cubit → Input → UI

```
                    ┌──────────────────────┐
                    │   USUARIO ESCRIBE    │
                    │   en CustomTextField │
                    └──────────┬───────────┘
                               │
                               ↓
              ┌────────────────────────────────┐
              │   onChanged: registerCubit    │
              │   .emailChanged('usuario@..')│
              └────────┬─────────────────────┘
                       │
                       ↓
         ┌──────────────────────────────────┐
         │   RegisterCubit (en el método)   │
         │                                   │
         │ void emailChanged(String value){ │
         │   final email =                  │
         │     Email.dirty(value)  ← Aquí  │
         │                                   │
         │   final isValid =                │
         │     Formz.validate([...])        │
         │                                   │
         │   emit(state.copyWith(           │
         │     email: email,                │
         │     isValid: isValid             │
         │   ))                             │
         │ }                                │
         └──────────────┬────────────────────┘
                        │
                        ↓
         ┌──────────────────────────────────┐
         │  Email.dirty ejecuta:             │
         │                                   │
         │  1. super.dirty(value)            │
         │     → Marca como dirty           │
         │                                   │
         │  2. validator(value) automático   │
         │     → Checa si es un email válido│
         │     → Retorna null o EmailError  │
         │                                   │
         │  3. isValid se calcula            │
         │     → true si validator = null   │
         │     → false si validator != null │
         │                                   │
         │  4. errorMessage se genera       │
         │     → null si isValid            │
         │     → "Correo inválido" si error │
         └──────────────┬────────────────────┘
                        │
                        ↓
         ┌──────────────────────────────────┐
         │  Estado nuevo emitido:            │
         │                                   │
         │  RegisterFormState(               │
         │    email: Email.dirty('u@..')    │
         │    isValid: true/false           │
         │    formStatus: invalid           │
         │  )                               │
         └──────────────┬────────────────────┘
                        │
                        ↓
         ┌──────────────────────────────────┐
         │ Los Widgets observan (watch)      │
         │ context.watch<RegisterCubit>()   │
         │                                   │
         │ Se reconstruyen con:              │
         │ - state.email.errorMessage        │
         │ - state.isValid                   │
         └──────────────┬────────────────────┘
                        │
                        ↓
         ┌──────────────────────────────────┐
         │  CustomTextFormField se actualiza:│
         │                                   │
         │  errorText: state.email           │
         │    .errorMessage                  │
         │                                   │
         │  Si errorMessage = null:          │
         │    → Sin error visual             │
         │                                   │
         │  Si errorMessage != null:         │
         │    → Muestra en rojo              │
         │                                   │
         │  isValid determina si botón:      │
         │    → enabled (verde)              │
         │    → disabled (gris)              │
         └──────────────┬────────────────────┘
                        │
                        ↓
                  ┌──────────────┐
                  │  RESULTADO   │
                  │  en la UI    │
                  └──────────────┘
```

---

## 7. Ejemplo Paso a Paso: Registrando un Usuario

```
INICIO
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username: Username.pure('')          │  Pure: sin validar
│   email: Email.pure('')                │
│   password: Password.pure('')          │
│   isValid: false                        │  Botón DESHABILITADO
│   formStatus: FormStatus.invalid        │
│ )                                       │
└────────────────────────────────────────┘

USUARIO ESCRIBE EN USERNAME: "jo"
┌────────────────────────────────────────┐
│ 1. usernameChanged("jo")                │
│ 2. Username.dirty("jo")                 │
│ 3. validator("jo") → length < 6         │
│    → UsernameError.length               │
│ 4. Formz.validate([...])                │
│    → false (por username: 2 chars)      │
└────────────────────────────────────────┘
                  ↓
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username:                             │
│     Username.dirty('jo')                │
│     value: 'jo'                         │
│     isValid: false                      │
│     displayError: UsernameError.length  │
│     errorMessage: 'Mínimo 6 caracteres' │
│   email: Email.pure('')                │
│   password: Password.pure('')          │
│   isValid: false                        │  Botón DESHABILITADO
│ )                                       │
└────────────────────────────────────────┘
    CustomTextFormField muestra:
    errorText = 'Mínimo 6 caracteres' ❌

USUARIO SIGUE ESCRIBIENDO: "johana"
┌────────────────────────────────────────┐
│ 1. usernameChanged("johana")            │
│ 2. Username.dirty("johana")             │
│ 3. validator("johana") → null ✓         │
│ 4. Formz.validate([..., joh, '', ''])   │
│    → false (falta email y pass)         │
└────────────────────────────────────────┘
                  ↓
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username:                             │
│     Username.dirty('johana')            │
│     isValid: true ✓                     │
│     displayError: null                  │
│     errorMessage: null                  │
│   email: Email.pure('')                │
│   password: Password.pure('')          │
│   isValid: false                        │  Botón DESHABILITADO
│ )                                       │
└────────────────────────────────────────┘
    CustomTextFormField: ¡Sin error! ✓

USUARIO ESCRIBE EMAIL: "jo@example.com"
┌────────────────────────────────────────┐
│ email: Email.dirty('jo@example.com')    │
│ isValid: true ✓                         │
│ validator usa regex: ✓                  │
└────────────────────────────────────────┘
                  ↓
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username: Username.dirty('johana') ✓ │
│   email: Email.dirty('jo@ex.com') ✓    │
│   password: Password.pure('')          │
│   isValid: false                        │  Aún falta password
│ )                                       │
└────────────────────────────────────────┘

USUARIO ESCRIBE PASSWORD: "secure123"
┌────────────────────────────────────────┐
│ password: Password.dirty('secure123')   │
│ length: 11 ≥ 6                          │
│ validator: null ✓                       │
└────────────────────────────────────────┘
                  ↓
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username: Username.dirty('johana') ✓ │
│   email: Email.dirty('jo@ex.com') ✓    │
│   password: Password.dirty('pass') ✓   │
│   isValid: TRUE 🎉                      │  Botón HABILITADO  
│   formStatus: FormStatus.valid          │
│ )                                       │
└────────────────────────────────────────┘
    ✅ Botón "Guardar" - HABILITADO

USUARIO HACE CLIC EN GUARDAR
┌────────────────────────────────────────┐
│ onSubmit()                              │
│ 1. Marcar como validating               │
│ 2. Marcar todos como dirty si no lo son │
│ 3. Validar todo de nuevo                │
│ 4. print('isValid: true')               │
└────────────────────────────────────────┘
                  ↓
┌────────────────────────────────────────┐
│ RegisterFormState(                      │
│   username: Username.dirty('johana') ✓ │
│   email: Email.dirty('jo@ex.com') ✓    │
│   password: Password.dirty('pass') ✓   │
│   isValid: true ✓                       │
│   formStatus: FormStatus.validating     │
│ )                                       │
└────────────────────────────────────────┘
    Aquí iría la lógica de envío al servidor
    - Validar en backend
    - Crear usuario
    - Guardar datos
    - Cambiar a FormStatus.posting

FIN
```

---

## 8. Estructura de Datos: States

```
RegisterFormState
    │
    ├─ username: Username                 
    │   ├─ value: String
    │   ├─ isValid: bool
    │   ├─ isPure: bool
    │   ├─ isDirty: bool
    │   ├─ displayError: UsernameError?
    │   └─ errorMessage: String?
    │
    ├─ email: Email
    │   ├─ value: String
    │   ├─ isValid: bool
    │   ├─ isPure: bool
    │   ├─ isDirty: bool
    │   ├─ displayError: EmailError?
    │   └─ errorMessage: String?
    │
    ├─ password: Password
    │   ├─ value: String
    │   ├─ isValid: bool
    │   ├─ isPure: bool
    │   ├─ isDirty: bool
    │   ├─ displayError: PasswordError?
    │   └─ errorMessage: String?
    │
    ├─ formStatus: FormStatus
    │   ├─ invalid
    │   ├─ valid
    │   ├─ validating
    │   └─ posting
    │
    └─ isValid: bool
        └─ ¿El formulario completo es válido?
```

---

## 9. Flujo de Datos: Cómo Se Conectan Las Cosas

```
                        USUARIO
                         │
                         │ Interactúa
                         ↓
                ┌────────────────────┐
                │  TextFormField     │
                │  onChanged()       │
                └────────┬───────────┘
                         │
                         ↓
              ┌──────────────────────────┐
              │  CUBIT (Lógica)          │
              │  usernameChanged(value)  │
              ├──────────────────────────┤
              │ 1. Crear input dirty     │
              │ 2. Validar todo          │
              │ 3. Emitir nuevo estado   │
              └────────┬─────────────────┘
                       │
                       ↓
              ┌──────────────────────────┐
              │  INPUT (Validación)      │
              │  Username.dirty()        │
              ├──────────────────────────┤
              │ 1. Recibir valor         │
              │ 2. Ejecutar validator()  │
              │ 3. Calcular isValid      │
              │ 4. Generar errorMessage  │
              └────────┬─────────────────┘
                       │
                       ↓
              ┌──────────────────────────┐
              │  STATE (Dato)            │
              │  RegisterFormState       │
              ├──────────────────────────┤
              │ Almacena:                │
              │ · Todos los inputs       │
              │ · isValid global         │
              │ · formStatus             │
              └────────┬─────────────────┘
                       │
                       ↓
              ┌──────────────────────────┐
              │  WIDGET (UI)             │
              │  context.watch()         │
              ├──────────────────────────┤
              │ 1. Observa cambios       │
              │ 2. Se reconstruye        │
              │ 3. Muestra errores       │
              │ 4. Habilita/deshabilita  │
              └────────┬─────────────────┘
                       │
                       ↓
                   PANTALLA
              se actualiza en tiempo real
```

---

## 10. Resumen: Los 5 Pasos Clave

```
┌─────────────────────────────────────────────────────────┐
│ PASO 1: DEFINIR INPUT VALIDADO                          │
│ └─ Extends FormzInput<String, ErrorType>                │
│    └─ Implementar validator()                           │
│       └─ Implementar errorMessage getter                │
└─────────────────────────────────────────────────────────┘
        │
        ↓
┌─────────────────────────────────────────────────────────┐
│ PASO 2: CREAR STATE                                     │
│ └─ Contiene todos los inputs                            │
│    └─ Contiene isValid y formStatus                     │
│       └─ Implementar copyWith()                         │
└─────────────────────────────────────────────────────────┘
        │
        ↓
┌─────────────────────────────────────────────────────────┐
│ PASO 3: CREAR CUBIT                                     │
│ └─ Método por cada campo (onXxxChanged)                 │
│    └─ En cada método: crear input dirty + validar      │
│       └─ onSubmit() para enviar                         │
└─────────────────────────────────────────────────────────┘
        │
        ↓
┌─────────────────────────────────────────────────────────┐
│ PASO 4: CREAR PANTALLA                                  │
│ └─ BlocProvider(create: Cubit)                          │
│    └─ Campos: CustomTextFormField                       │
│       └─ Conectar: onChanged = cubit.xxxChanged()       │
│          └─ Errores: errorMessage = field.errorMessage  │
└─────────────────────────────────────────────────────────┘
        │
        ↓
┌─────────────────────────────────────────────────────────┐
│ PASO 5: INTEGRAR EN APP                                 │
│ └─ Agregar ruta en router                               │
│    └─ Navegar a la pantalla                             │
│       └─ ¡Funciona! ✅                                  │
└─────────────────────────────────────────────────────────┘
```

---

## Notas Importantes

### ✅ Lo que SIEMPRE debes hacer:
1. **Un Input por campo** (Username, Email, Password, etc.)
2. **Extender FormzInput** en cada input
3. **Implementar validator()** con la lógica
4. **Crear errorMessage** getter para los mensajes
5. **Un método en Cubit** por campo (onXxxChanged)
6. **Formz.validate()** SIEMPRE valida todos los campos
7. **context.watch()** para observar cambios en la UI
8. **copyWith()** para actualizar estado inmutablemente

### ⚠️ Errores comunes:
- Olvidar hacer dirty el campo (validator no se ejecuta)
- No validar TODO el formulario (solo un campo)
- Olvidar @override props en el State
- Mezclar pure con dirty sin intención
- No usar context.watch() (UI no se actualiza)
- Emit sin copyWith (pierde estados previos)

### 🚀 Ventajas:
- **Validación reutilizable** (mismo input en N pantallas)
- **Validación automática** (al crear input dirty)
- **UI reactiva** (cambios automáticos en tiempo real)
- **Mantenible** (cambios en un solo lugar)
- **Testeable** (inputs sin dependencias de widgets)
