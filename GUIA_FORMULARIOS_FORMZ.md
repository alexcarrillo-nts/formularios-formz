# Guía Completa: Formularios con Formz en Flutter

## Índice
1. [Introducción](#introducción)
2. [Conceptos Clave](#conceptos-clave)
3. [Estructura de la App](#estructura-de-la-app)
4. [Paso a Paso: Cómo Funciona](#paso-a-paso-cómo-funciona)
5. [Componentes Principales](#componentes-principales)
6. [Flujo de Validación](#flujo-de-validación)
7. [Ejemplos Prácticos](#ejemplos-prácticos)

---

## Introducción

**Formz** es un paquete de Flutter que simplifica la validación de formularios proporcionando:
- Validación declarativa y reutilizable
- Estados de validación automáticos
- Manejo de errores personalizados
- Integración fácil con BLoC/Cubit

En esta app, formz se usa para crear un formulario de registro con validación en tiempo real.

---

## Conceptos Clave

### 1. **FormzInput**
Clase base que representa un campo de formulario validado.

**Características:**
- Almacena el valor del campo
- Valida automáticamente cuando cambia
- Distingue entre campos puros (sin modificar) y dirty (modificados)
- Proporciona información sobre errores

### 2. **Estados de un campo:**
- **Pure**: No ha sido modificado por el usuario (valor inicial)
- **Dirty**: Ha sido modificado por el usuario
- **Valid**: El valor pasa la validación
- **Invalid**: El valor no pasa la validación

### 3. **FormStatus**
Enum que controla el estado general del formulario:
```dart
enum FormStatus { 
  invalid,     // No es válido
  valid,       // Es válido
  validating,  // Se está validando
  posting      // Se está enviando
}
```

---

## Estructura de la App

```
lib/
├── infrastructure/inputs/          # Definiciones de inputs validados
│   ├── username.dart              # Input para nombre de usuario
│   ├── email.dart                 # Input para correo
│   ├── password.dart              # Input para contraseña
│   └── inputs.dart                # Exportar todos los inputs
│
├── presentation/
│   ├── blocs/register/            # Lógica del formulario
│   │   ├── register_cubit.dart    # Cubit que gestiona el estado
│   │   └── register_state.dart    # Estado del formulario
│   │
│   ├── screens/
│   │   └── register_screen.dart   # Pantalla del formulario
│   │
│   └── widgets/inputs/
│       └── custom_text_form_field.dart  # Widget reutilizable de input
```

---

## Paso a Paso: Cómo Funciona

### Paso 1: Definir un Input Validado (infrastructure/inputs/username.dart)

```dart
import 'package:formz/formz.dart';

// 1. Definir los errores posibles para este campo
enum UsernameError { empty, length }

// 2. Extender FormzInput
class Username extends FormzInput<String, UsernameError> {
  
  // Constructor para campo pure (sin modificar)
  const Username.pure() : super.pure('');

  // Constructor para campo dirty (modificado)
  const Username.dirty(String value) : super.dirty(value);

  // Mensaje de error a mostrar en la UI
  String? get errorMessage {
    if (isValid || isPure) return null; // Sin error si es válido o puro

    if (displayError == UsernameError.empty) 
      return 'El campo es requerido';
    if (displayError == UsernameError.length) 
      return 'Mínimo 6 caracteres';

    return null;
  }

  // Lógica de validación
  @override
  UsernameError? validator(String value) {
    if (value.isEmpty || value.trim().isEmpty) 
      return UsernameError.empty;
    if (value.length < 6) 
      return UsernameError.length;

    return null; // null = válido
  }
}
```

**¿Qué pasa aquí?**
- `FormzInput<String, UsernameError>`: Dice que el input es de tipo String y sus errores son del tipo UsernameError
- `validator()` retorna el tipo de error (o null si es válido)
- `errorMessage` retorna el mensaje a mostrar según el error
- `pure()` y `dirty()` diferencian campos nuevos de modificados

---

### Paso 2: Crear el Estado del Formulario (register_state.dart)

```dart
enum FormStatus { invalid, valid, validating, posting }

class RegisterFormState extends Equatable {
  
  // Campos de validación
  final Username username;
  final Email email;
  final Password password;
  
  // Estados del formulario
  final FormStatus formStatus;
  final bool isValid;

  const RegisterFormState({
    this.formStatus = FormStatus.invalid,
    this.isValid = false,
    this.username = const Username.pure(),
    this.email = const Email.pure(),
    this.password = const Password.pure(),
  });

  // copyWith para actualizar el estado de forma inmutable
  RegisterFormState copyWith({
    FormStatus? formStatus,
    bool? isValid,
    Username? username,
    Email? email,
    Password? password,
  }) => RegisterFormState(
    formStatus: formStatus ?? this.formStatus,
    isValid: isValid ?? this.isValid,
    username: username ?? this.username,
    email: email ?? this.email,
    password: password ?? this.password,
  );

  @override
  List<Object> get props => [formStatus, isValid, username, email, password];
}
```

**¿Qué pasa aquí?**
- `RegisterFormState` contiene todo el estado del formulario
- Cada campo es un `FormzInput` (Username, Email, Password)
- `copyWith()` permite actualizar el estado de forma inmutable (patrón de Flutter)
- `@override props` define qué propiedades cambiar el estado (importante para Equatable)

---

### Paso 3: Crear el Cubit (register_cubit.dart)

```dart
class RegisterCubit extends Cubit<RegisterFormState> {
  
  // Estado inicial
  RegisterCubit() : super(const RegisterFormState());

  // Cuando el usuario cambia el nombre de usuario
  void usernameChanged(String value) {
    // 1. Crear un nuevo Username con el valor
    final username = Username.dirty(value);
    
    // 2. Validar TODO el formulario
    final isValid = Formz.validate([
      username,           // El nuevo username
      state.password,     // Los valores actuales
      state.email
    ]);

    // 3. Emitir nuevo estado
    emit(
      state.copyWith(
        username: username,
        isValid: isValid
      )
    );
  }

  // Cuando el usuario cambia el email
  void emailChanged(String value) {
    final email = Email.dirty(value);
    final isValid = Formz.validate([
      state.username,
      state.password,
      email
    ]);

    emit(
      state.copyWith(
        email: email,
        isValid: isValid
      )
    );
  }

  // Cuando el usuario cambia la contraseña
  void passwordChanged(String value) {
    final password = Password.dirty(value);
    final isValid = Formz.validate([
      state.username,
      state.email,
      password
    ]);

    emit(
      state.copyWith(
        password: password,
        isValid: isValid
      )
    );
  }

  // Cuando se envía el formulario
  void onSubmit() {
    // Marcar todos los campos como dirty
    emit(
      state.copyWith(
        formStatus: FormStatus.validating,
        username: Username.dirty(state.username.value),
        email: Email.dirty(state.email.value),
        password: Password.dirty(state.password.value),
        isValid: Formz.validate([
          state.username,
          state.email,
          state.password
        ])
      )
    );

    print('Formulario válido: ${state.isValid}');
    // Aquí iría la lógica de envío
  }
}
```

**¿Qué pasa aquí?**
- Cada método maneja un cambio en un campo
- `Username.dirty(value)` marca el campo como modificado
- `Formz.validate([])` valida TODOS los campos y retorna true/false
- `emit()` notifica a los widgets del cambio de estado

---

### Paso 4: Crear el Widget de Input (custom_text_form_field.dart)

```dart
class CustomTextFormField extends StatelessWidget {
  final String? label;
  final String? hint;
  final String? errorMessage;  // Mensaje del input validado
  final bool obscureText;
  final Function(String)? onChanged;

  const CustomTextFormField({
    super.key,
    this.label,
    this.hint,
    this.errorMessage,
    this.obscureText = false,
    this.onChanged,
  });

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
    final border = OutlineInputBorder(
      borderRadius: BorderRadius.circular(40)
    );

    return TextFormField(
      onChanged: onChanged,            // Reacciona a cambios
      obscureText: obscureText,        // Para contraseña
      decoration: InputDecoration(
        enabledBorder: border,
        focusedBorder: border.copyWith(
          borderSide: BorderSide(color: colors.primary)
        ),
        errorBorder: border.copyWith(
          borderSide: BorderSide(color: Colors.red.shade800)
        ),
        label: label != null ? Text(label!) : null,
        hintText: hint,
        errorText: errorMessage,       // Muestra el error de formz
      ),
    );
  }
}
```

**¿Qué pasa aquí?**
- El widget es reutilizable para cualquier campo
- `onChanged` conecta con el Cubit
- `errorMessage` muestra los errores de formz
- El widget no conoce la validación (responsabilidad del Cubit)

---

### Paso 5: Usar en la Pantalla (register_screen.dart)

```dart
class RegisterScreen extends StatelessWidget {
  const RegisterScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Nuevo usuario')),
      body: BlocProvider(
        create: (context) => RegisterCubit(),  // Crear el Cubit
        child: const _RegisterView(),
      ),
    );
  }
}

class _RegisterView extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 10),
        child: SingleChildScrollView(
          child: Column(
            children: const [
              FlutterLogo(size: 100),
              _RegisterForm(),
              SizedBox(height: 20),
            ],
          ),
        ),
      ),
    );
  }
}

class _RegisterForm extends StatelessWidget {
  const _RegisterForm();

  @override
  Widget build(BuildContext context) {
    // Observar los cambios del Cubit
    final registerCubit = context.watch<RegisterCubit>();
    final username = registerCubit.state.username;
    final email = registerCubit.state.email;
    final password = registerCubit.state.password;

    return Form(
      child: Column(
        children: [
          // Campo de usuario
          CustomTextFormField(
            label: 'Nombre de usuario',
            onChanged: registerCubit.usernameChanged,  // Conectar cambios
            errorMessage: username.errorMessage,       // Mostrar error
          ),
          const SizedBox(height: 10),

          // Campo de email
          CustomTextFormField(
            label: 'Correo electrónico',
            onChanged: registerCubit.emailChanged,
            errorMessage: email.errorMessage,
          ),
          const SizedBox(height: 10),

          // Campo de contraseña
          CustomTextFormField(
            label: 'Contraseña',
            obscureText: true,
            onChanged: registerCubit.passwordChanged,
            errorMessage: password.errorMessage,
          ),

          const SizedBox(height: 20),

          // Botón de envío
          FilledButton.tonalIcon(
            onPressed: registerCubit.state.isValid 
              ? () => registerCubit.onSubmit()
              : null,  // Deshabilitado si no es válido
            icon: const Icon(Icons.save),
            label: const Text('Guardar'),
          ),
        ],
      ),
    );
  }
}
```

**¿Qué pasa aquí?**
- `BlocProvider` proporciona el Cubit a toda la pantalla
- `context.watch<RegisterCubit>()` observa cambios del Cubit
- Los campos se conectan con los métodos del Cubit
- El botón se habilita/deshabilita según `state.isValid`

---

## Componentes Principales

### 1. **FormzInput** (Base para validación)

```
FormzInput<TipoValue, TipoError>
├── pure()         → Campo sin modificar
├── dirty()        → Campo modificado
├── validator()    → Método de validación
├── errorMessage   → Mensaje de error a mostrar
└── isValid        → ¿Es válido?
```

### 2. **Formz** (Utilidad principal)

```dart
// Valida una lista de inputs
Formz.validate([username, email, password])  // → true/false

// Verifica si un input es válido
username.isValid  // → true/false
```

### 3. **Cubit** (Gestión de estado)

```
RegisterCubit
├── usernameChanged()   → Actualizar username y re-validar
├── emailChanged()      → Actualizar email y re-validar
├── passwordChanged()   → Actualizar password y re-validar
└── onSubmit()          → Enviar formulario
```

---

## Flujo de Validación

### Flujo Completo de un Campo

```
Usuario escribe en el TextFormField
           ↓
onChanged: registerCubit.usernameChanged(value)
           ↓
Username.dirty(value) crea nuevo objeto
           ↓
validator(value) se ejecuta automáticamente
           ↓
Formz.validate([username, email, password])
           ↓
emit(state.copyWith(...))
           ↓
Cubit emite nuevo estado
           ↓
context.watch() detecta el cambio
           ↓
Widget se reconstruye con nuevos datos
           ↓
username.errorMessage se actualiza en la UI
           ↓
FormField muestra/oculta errores
```

### Diagrama de Estados

```
RegisterFormState
├── FormStatus.invalid      ← Estado inicial
├── FormStatus.valid        ← Todos los campos válidos
├── FormStatus.validating   ← Se está validando (al submit)
└── FormStatus.posting      ← Se está enviando

Además:
├── isValid: bool           ← ¿Puede enviar el formulario?
├── username: Username      ← Estado actual del usuario
├── email: Email            ← Estado actual del email
└── password: Password      ← Estado actual de la contraseña
```

---

## Ejemplos Prácticos

### Ejemplo 1: Agregar un nuevo campo (teléfono)

**1. Crear el input en `infrastructure/inputs/phone.dart`:**

```dart
import 'package:formz/formz.dart';

enum PhoneError { empty, format }

class Phone extends FormzInput<String, PhoneError> {
  static final RegExp phoneRegExp = RegExp(r'^\d{9,11}$');

  const Phone.pure() : super.pure('');

  const Phone.dirty(String value) : super.dirty(value);

  String? get errorMessage {
    if (isValid || isPure) return null;

    if (displayError == PhoneError.empty) return 'El teléfono es requerido';
    if (displayError == PhoneError.format) return 'Máximo 11 dígitos';

    return null;
  }

  @override
  PhoneError? validator(String value) {
    if (value.isEmpty) return PhoneError.empty;
    if (!phoneRegExp.hasMatch(value)) return PhoneError.format;

    return null;
  }
}
```

**2. Agregar al estado `RegisterFormState`:**

```dart
class RegisterFormState extends Equatable {
  final Username username;
  final Email email;
  final Password password;
  final Phone phone;  // ← Nuevo campo
  
  const RegisterFormState({
    // ...
    this.phone = const Phone.pure(),  // ← Agregar aquí
  });

  RegisterFormState copyWith({
    // ...
    Phone? phone,  // ← Agregar aquí
  }) => RegisterFormState(
    // ...
    phone: phone ?? this.phone,  // ← Agregar aquí
  );

  @override
  List<Object> get props => [
    formStatus, isValid, username, email, password, phone  // ← Agregar aquí
  ];
}
```

**3. Agregar método en `RegisterCubit`:**

```dart
void phoneChanged(String value) {
  final phone = Phone.dirty(value);
  final isValid = Formz.validate([
    state.username,
    state.email,
    state.password,
    phone  // ← Incluir en validación
  ]);

  emit(
    state.copyWith(
      phone: phone,
      isValid: isValid
    )
  );
}
```

**4. Agregar el campo en `_RegisterForm`:**

```dart
CustomTextFormField(
  label: 'Teléfono',
  onChanged: registerCubit.phoneChanged,
  errorMessage: registerCubit.state.phone.errorMessage,
),
```

---

### Ejemplo 2: Validación personalizada (fecha de nacimiento)

```dart
import 'package:formz/formz.dart';

enum DateError { empty, invalid, age }

class BirthDate extends FormzInput<String, DateError> {
  const BirthDate.pure() : super.pure('');

  const BirthDate.dirty(String value) : super.dirty(value);

  String? get errorMessage {
    if (isValid || isPure) return null;

    if (displayError == DateError.empty) return 'La fecha es requerida';
    if (displayError == DateError.invalid) return 'Formato inválido (DD/MM/YYYY)';
    if (displayError == DateError.age) return 'Debes tener al menos 18 años';

    return null;
  }

  @override
  DateError? validator(String value) {
    if (value.isEmpty) return DateError.empty;

    try {
      final parts = value.split('/');
      if (parts.length != 3) return DateError.invalid;

      final day = int.parse(parts[0]);
      final month = int.parse(parts[1]);
      final year = int.parse(parts[2]);

      final date = DateTime(year, month, day);
      final now = DateTime.now();
      final age = now.year - date.year;

      if (age < 18) return DateError.age;

      return null;
    } catch (e) {
      return DateError.invalid;
    }
  }
}
```

---

### Ejemplo 3: Validación asíncrona (verificar si el usuario existe)

```dart
class RegisterCubit extends Cubit<RegisterFormState> {
  final UserRepository userRepository;

  RegisterCubit({required this.userRepository}) 
    : super(const RegisterFormState());

  Future<void> usernameChanged(String value) async {
    final username = Username.dirty(value);
    
    emit(state.copyWith(username: username, isValidating: true));

    // Validar en el servidor
    final exists = await userRepository.usernameExists(value);

    emit(
      state.copyWith(
        username: username,
        usernameAvailable: !exists,
        isValidating: false,
      )
    );
  }
}
```

---

## Ventajas de FormZ

✅ **Validación declarativa**: Define la validación una sola vez, úsala en cualquier lugar  
✅ **Reutilizable**: Los inputs pueden usarse en múltiples formularios  
✅ **Automática**: Los inputs validan automáticamente  
✅ **Integración BLoC**: Funciona perfectamente con flutter_bloc  
✅ **Mantenible**: Cambios de validación en un solo lugar  
✅ **Testeable**: Fácil de testear inputs y validaciones  
✅ **UI-agnostic**: Los inputs no dependen de widgets específicos  

---

## Resumen del Flujo

1. **Usuario interactúa** → TextFormField.onChanged
2. **Cubit recibe cambio** → usernameChanged(value)
3. **Se crea input validado** → Username.dirty(value)
4. **Se valida automáticamente** → validator() ejecuta
5. **Se valida todo el formulario** → Formz.validate()
6. **Se emite nuevo estado** → emit(state.copyWith(...))
7. **Los widgets se reconstruyen** → context.watch() detecta cambios
8. **Se muestra la UI actualizada** → errorMessage se actualiza

¡Y todo esto sucede en milisegundos!

---

## Próximos Pasos

Para profundizar:
- Prueba agregar más campos
- Implementa validaciones más complejas
- Conecta con una API real en onSubmit()
- Agrega validaciones asincrónicas
- Teste tus inputs con unit tests
