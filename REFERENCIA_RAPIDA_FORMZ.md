# Referencia Rápida: Implementar Formularios con FormZ

**Documento para copiar y pegar en futuras aplicaciones**

---

## 1. Agregar Dependencias

**pubspec.yaml:**
```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_bloc: ^8.1.2
  formz: ^0.5.0+1
  equatable: ^2.0.5
  go_router: ^6.2.0  # (opcional, para rutas)
```

**Comando:**
```bash
flutter pub get
```

---

## 2. Crear un Input Validado

**Estructura: `lib/infrastructure/inputs/<field_name>.dart`**

### Template Básico:

```dart
import 'package:formz/formz.dart';

// 1. Define los tipos de error posibles
enum <FieldName>Error { 
  empty,
  format,  // u otros según necesites
  custom,
}

// 2. Extiende FormzInput
class <FieldName> extends FormzInput<String, <FieldName>Error> {

  // Constructor para campo sin modificar
  const <FieldName>.pure() : super.pure('');

  // Constructor para campo modificado
  const <FieldName>.dirty(String value) : super.dirty(value);

  // Mensaje de error que se mostrará
  String? get errorMessage {
    if (isValid || isPure) return null;

    if (displayError == <FieldName>Error.empty) 
      return 'Este campo es requerido';
    if (displayError == <FieldName>Error.format) 
      return 'El formato no es válido';
    if (displayError == <FieldName>Error.custom) 
      return 'Mensaje de error personalizado';

    return null;
  }

  // Lógica de validación
  @override
  <FieldName>Error? validator(String value) {
    if (value.isEmpty || value.trim().isEmpty) 
      return <FieldName>Error.empty;
    
    // Agrega tu validación aquí
    // if (!customValidation) return <FieldName>Error.format;

    return null; // null = válido
  }
}
```

### Ejemplos Rápidos:

**Email:**
```dart
import 'package:formz/formz.dart';

enum EmailError { empty, format }

class Email extends FormzInput<String, EmailError> {
  static final RegExp emailRegExp = RegExp(
    r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$',
  );

  const Email.pure() : super.pure('');
  const Email.dirty(String value) : super.dirty(value);

  String? get errorMessage {
    if (isValid || isPure) return null;
    if (displayError == EmailError.empty) return 'El correo es requerido';
    if (displayError == EmailError.format) return 'Formato de correo inválido';
    return null;
  }

  @override
  EmailError? validator(String value) {
    if (value.isEmpty) return EmailError.empty;
    if (!emailRegExp.hasMatch(value)) return EmailError.format;
    return null;
  }
}
```

**Password (6+ caracteres):**
```dart
import 'package:formz/formz.dart';

enum PasswordError { empty, length }

class Password extends FormzInput<String, PasswordError> {
  const Password.pure() : super.pure('');
  const Password.dirty(String value) : super.dirty(value);

  String? get errorMessage {
    if (isValid || isPure) return null;
    if (displayError == PasswordError.empty) return 'La contraseña es requerida';
    if (displayError == PasswordError.length) return 'Mínimo 6 caracteres';
    return null;
  }

  @override
  PasswordError? validator(String value) {
    if (value.isEmpty) return PasswordError.empty;
    if (value.length < 6) return PasswordError.length;
    return null;
  }
}
```

**Teléfono:**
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
    if (displayError == PhoneError.format) return 'Formato inválido (9-11 dígitos)';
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

---

## 3. Crear el Archivo de Exportación

**`lib/infrastructure/inputs/inputs.dart`:**
```dart
export 'email.dart';
export 'password.dart';
export 'phone.dart';
export 'username.dart';
// ... otros inputs
```

---

## 4. Crear el Estado del Formulario

**`lib/presentation/blocs/<form_name>/form_state.dart`:**

```dart
part of 'form_cubit.dart';

// Enum para estados del formulario
enum FormStatus { 
  invalid,      // No válido
  valid,        // Válido
  validating,   // Validando
  posting       // Enviando
}

// Estado principal
class MyFormState extends Equatable {
  
  // Campos validados (FormzInputs)
  final Email email;
  final Password password;
  final Phone phone;
  
  // Estados
  final FormStatus formStatus;
  final bool isValid;

  const MyFormState({
    this.formStatus = FormStatus.invalid,
    this.isValid = false,
    this.email = const Email.pure(),
    this.password = const Password.pure(),
    this.phone = const Phone.pure(),
  });

  // Método para actualizar el estado inmutablemente
  MyFormState copyWith({
    FormStatus? formStatus,
    bool? isValid,
    Email? email,
    Password? password,
    Phone? phone,
  }) => MyFormState(
    formStatus: formStatus ?? this.formStatus,
    isValid: isValid ?? this.isValid,
    email: email ?? this.email,
    password: password ?? this.password,
    phone: phone ?? this.phone,
  );

  @override
  List<Object> get props => [formStatus, isValid, email, password, phone];
}
```

---

## 5. Crear el Cubit

**`lib/presentation/blocs/<form_name>/form_cubit.dart`:**

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:equatable/equatable.dart';
import 'package:formz/formz.dart';
import 'package:forms_app/infrastructure/inputs/inputs.dart';

part 'form_state.dart';

class MyFormCubit extends Cubit<MyFormState> {
  
  MyFormCubit() : super(const MyFormState());

  // Cuando cambia email
  void emailChanged(String value) {
    final email = Email.dirty(value);
    final isValid = Formz.validate([
      email,
      state.password,
      state.phone,
    ]);

    emit(
      state.copyWith(
        email: email,
        isValid: isValid,
      ),
    );
  }

  // Cuando cambia password
  void passwordChanged(String value) {
    final password = Password.dirty(value);
    final isValid = Formz.validate([
      state.email,
      password,
      state.phone,
    ]);

    emit(
      state.copyWith(
        password: password,
        isValid: isValid,
      ),
    );
  }

  // Cuando cambia phone
  void phoneChanged(String value) {
    final phone = Phone.dirty(value);
    final isValid = Formz.validate([
      state.email,
      state.password,
      phone,
    ]);

    emit(
      state.copyWith(
        phone: phone,
        isValid: isValid,
      ),
    );
  }

  // Cuando se envía el formulario
  void onSubmit() {
    emit(
      state.copyWith(
        formStatus: FormStatus.validating,
        email: Email.dirty(state.email.value),
        password: Password.dirty(state.password.value),
        phone: Phone.dirty(state.phone.value),
        isValid: Formz.validate([
          state.email,
          state.password,
          state.phone,
        ]),
      ),
    );

    // Aquí va tu lógica de envío
    // if (state.isValid) {
    //   _sendForm();
    // }
  }

  // Método para enviar datos
  // Future<void> _sendForm() async {
  //   try {
  //     emit(state.copyWith(formStatus: FormStatus.posting));
  //     // await _repository.sendForm(...);
  //     emit(state.copyWith(formStatus: FormStatus.valid));
  //   } catch (e) {
  //     emit(state.copyWith(formStatus: FormStatus.invalid));
  //   }
  // }
}
```

---

## 6. Crear Widget de Input Reutilizable

**`lib/presentation/widgets/inputs/custom_text_form_field.dart`:**

```dart
import 'package:flutter/material.dart';

class CustomTextFormField extends StatelessWidget {
  final String? label;
  final String? hint;
  final String? errorMessage;
  final bool obscureText;
  final Function(String)? onChanged;
  final TextInputType keyboardType;
  final int? maxLines;
  final int? minLines;

  const CustomTextFormField({
    super.key,
    this.label,
    this.hint,
    this.errorMessage,
    this.obscureText = false,
    this.onChanged,
    this.keyboardType = TextInputType.text,
    this.maxLines = 1,
    this.minLines,
  });

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;

    final border = OutlineInputBorder(
      borderRadius: BorderRadius.circular(12),
    );

    return TextFormField(
      onChanged: onChanged,
      obscureText: obscureText,
      keyboardType: keyboardType,
      minLines: minLines,
      maxLines: maxLines,
      decoration: InputDecoration(
        enabledBorder: border,
        focusedBorder: border.copyWith(
          borderSide: BorderSide(color: colors.primary),
        ),
        errorBorder: border.copyWith(
          borderSide: BorderSide(color: Colors.red.shade800),
        ),
        focusedErrorBorder: border.copyWith(
          borderSide: BorderSide(color: Colors.red.shade800),
        ),
        isDense: true,
        label: label != null ? Text(label!) : null,
        hintText: hint,
        errorText: errorMessage,
        contentPadding: const EdgeInsets.symmetric(
          horizontal: 16,
          vertical: 12,
        ),
      ),
    );
  }
}
```

---

## 7. Crear la Pantalla

**`lib/presentation/screens/my_form_screen.dart`:**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:forms_app/presentation/blocs/my_form/my_form_cubit.dart';
import 'package:forms_app/presentation/widgets/widgets.dart';

class MyFormScreen extends StatelessWidget {
  const MyFormScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Mi Formulario'),
      ),
      body: BlocProvider(
        create: (context) => MyFormCubit(),
        child: const _MyFormView(),
      ),
    );
  }
}

class _MyFormView extends StatelessWidget {
  const _MyFormView();

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 16),
        child: SingleChildScrollView(
          child: Column(
            children: const [
              SizedBox(height: 30),
              _MyForm(),
              SizedBox(height: 30),
            ],
          ),
        ),
      ),
    );
  }
}

class _MyForm extends StatelessWidget {
  const _MyForm();

  @override
  Widget build(BuildContext context) {
    // Observar cambios del Cubit
    final formCubit = context.watch<MyFormCubit>();
    final state = formCubit.state;

    return Form(
      child: Column(
        children: [
          // Email
          CustomTextFormField(
            label: 'Correo Electrónico',
            hint: 'ejemplo@correo.com',
            keyboardType: TextInputType.emailAddress,
            onChanged: formCubit.emailChanged,
            errorMessage: state.email.errorMessage,
          ),
          const SizedBox(height: 16),

          // Password
          CustomTextFormField(
            label: 'Contraseña',
            obscureText: true,
            onChanged: formCubit.passwordChanged,
            errorMessage: state.password.errorMessage,
          ),
          const SizedBox(height: 16),

          // Phone
          CustomTextFormField(
            label: 'Teléfono',
            keyboardType: TextInputType.phone,
            onChanged: formCubit.phoneChanged,
            errorMessage: state.phone.errorMessage,
          ),
          const SizedBox(height: 24),

          // Botón de envío
          FilledButton(
            onPressed: state.isValid ? () => formCubit.onSubmit() : null,
            child: const Padding(
              padding: EdgeInsets.symmetric(vertical: 12),
              child: Text('Enviar Formulario'),
            ),
          ),

          // Mostrar estado
          if (state.formStatus.name == 'validating')
            Padding(
              padding: const EdgeInsets.only(top: 16),
              child: Text(
                'Validando...',
                style: Theme.of(context).textTheme.bodySmall,
              ),
            ),
        ],
      ),
    );
  }
}
```

---

## 8. Checklist de Implementación

### Para cada nuevo formulario:

- [ ] Crear inputs en `infrastructure/inputs/`
- [ ] Crear `inputs.dart` para exportar
- [ ] Crear `form_state.dart` con estados
- [ ] Crear `form_cubit.dart` con lógica
- [ ] Crear pantalla que use el Cubit
- [ ] Conectar campos al Cubit con `onChanged`
- [ ] Mostrar errores con `errorMessage`
- [ ] Habilitar/deshabilitar botón con `isValid`
- [ ] Implementar lógica de envío en `onSubmit()`

---

## 9. Snippets Útiles

### Resetear Formulario:
```dart
void reset() {
  emit(const MyFormState()); // Vuelve al estado inicial
}
```

### Cargar datos en formulario:
```dart
void loadForm({
  required String email,
  required String password,
  required String phone,
}) {
  emit(
    state.copyWith(
      email: Email.dirty(email),
      password: Password.dirty(password),
      phone: Phone.dirty(phone),
      isValid: Formz.validate([
        Email.dirty(email),
        Password.dirty(password),
        Phone.dirty(phone),
      ]),
    ),
  );
}
```

### Validación asíncrona:
```dart
Future<void> checkEmailAvailable(String email) async {
  emit(state.copyWith(formStatus: FormStatus.validating));
  
  try {
    final available = await _repository.isEmailAvailable(email);
    emit(
      state.copyWith(
        email: Email.dirty(email),
        formStatus: available ? FormStatus.valid : FormStatus.invalid,
      ),
    );
  } catch (e) {
    emit(state.copyWith(formStatus: FormStatus.invalid));
  }
}
```

### Mostrar mensajes al usuario:
```dart
void onSubmit() async {
  emit(state.copyWith(formStatus: FormStatus.validating));
  
  if (!state.isValid) return;

  try {
    emit(state.copyWith(formStatus: FormStatus.posting));
    // await _repository.submitForm(...);
    
    if (mounted && context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('¡Enviado correctamente!')),
      );
    }
    
    emit(const MyFormState()); // Reset
  } catch (e) {
    emit(state.copyWith(formStatus: FormStatus.invalid));
    
    if (mounted && context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: $e')),
      );
    }
  }
}
```

---

## 10. Estructura de Carpetas Recomendada

```
lib/
├── infrastructure/
│   └── inputs/
│       ├── email.dart
│       ├── password.dart
│       ├── phone.dart
│       └── inputs.dart
│
├── presentation/
│   ├── blocs/
│   │   └── my_form/
│   │       ├── my_form_cubit.dart
│   │       └── my_form_state.dart
│   │
│   ├── screens/
│   │   └── my_form_screen.dart
│   │
│   └── widgets/
│       ├── inputs/
│       │   └── custom_text_form_field.dart
│       └── widgets.dart
│
└── main.dart
```

---

## 11. Validaciones Comunes

### URL:
```dart
static final RegExp urlRegExp = RegExp(
  r'^https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)$',
);
```

### Número:
```dart
static final RegExp numberRegExp = RegExp(r'^\d+$');
```

### Solo letras:
```dart
static final RegExp lettersRegExp = RegExp(r'^[a-zA-Z ]+$');
```

### Contraseña fuerte (mayúscula, minúscula, número, especial):
```dart
static final RegExp strongPasswordRegExp = RegExp(
  r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$',
);
```

---

## 12. Testing Básico

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:forms_app/infrastructure/inputs/email.dart';

void main() {
  group('Email', () {
    test('empty email returns error', () {
      const email = Email.dirty('');
      expect(email.isValid, false);
    });

    test('invalid email format returns error', () {
      const email = Email.dirty('invalid');
      expect(email.isValid, false);
    });

    test('valid email returns no error', () {
      const email = Email.dirty('test@example.com');
      expect(email.isValid, true);
    });
  });
}
```

---

## Referencias

- **Documentación Formz**: https://pub.dev/packages/formz
- **Flutter Bloc**: https://bloclibrary.dev
- **Equatable**: https://pub.dev/packages/equatable

---

**¡Cópialo y úsalo en tu próxima aplicación!** 🚀
