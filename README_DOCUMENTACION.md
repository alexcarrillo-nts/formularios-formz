# 📚 Documentación: Formularios con FormZ en Flutter

Este directorio contiene documentación completa sobre cómo implementar formularios validados con el paquete **FormZ** (formz) en Flutter.

---

## 📖 Documentos Incluidos

### 1. **GUIA_FORMULARIOS_FORMZ.md** - Guía Completa (40+ páginas)
La guía definitiva que explica TODO en profundidad.

**Contenido:**
- ✅ Introducción a FormZ
- ✅ Conceptos clave (Pure, Dirty, Valid, Invalid)
- ✅ Estructura de la app
- ✅ Paso a paso de CADA componente
- ✅ Explicación detallada de validación
- ✅ Ejemplos prácticos (email, teléfono, fecha)
- ✅ Validaciones personalizadas
- ✅ Validaciones asincrónicas
- ✅ Ventajas de FormZ

**Cuándo usarla:**
- Cuando quieres entender todo en profundidad
- Para aprender correctamente desde cero
- Para consultas detalladas sobre un concepto
- Cuando tienes dudas sobre por qué algo funciona así

**Ejemplo:**
> "¿Qué es Pure vs Dirty?" → Sección "Conceptos Clave"
> "¿Cómo agregar un nuevo campo?" → Sección "Ejemplo 1"

---

### 2. **REFERENCIA_RAPIDA_FORMZ.md** - Cheat Sheet (Copy-Paste)
La guía de referencia rápida para implementar formularios rápidamente.

**Contenido:**
- ✅ Templates listos para copiar y pegar
- ✅ Estructura de carpetas recomendada
- ✅ Código mínimo necesario para cada componente
- ✅ Snippets de validaciones comunes
- ✅ Checklist de implementación
- ✅ Testing básico
- ✅ Regex para validaciones

**Cuándo usarla:**
- Cuando necesitas implementar rápidamente
- Cuando ya entiendes FormZ y solo quieres referencia
- Para copiar y pegar código
- Como checklist durante desarrollo

**Ejemplo:**
> "Necesito agregar validación de email" → Ve al snippet "Email"
> "¿Cuál es la estructura de carpetas recomendada?" → Sección "10. Estructura"

---

### 3. **DIAGRAMAS_Y_FLUJOS.md** - Diagramas Visuales
Diagramas ASCII y flujos visuales para entender el sistema.

**Contenido:**
- ✅ Arquitectura general
- ✅ Ciclo de vida de un campo
- ✅ Máquinas de estado
- ✅ Flujos completos con ejemplos
- ✅ Comparaciones visuales (Pure vs Dirty)
- ✅ Integración: Widget → Cubit → Input → UI

**Cuándo usarla:**
- Cuando eres visual y necesitas diagramas
- Para explicar a otros cómo funciona
- Para entender el flujo global
- Antes de empezar a programar

**Ejemplo:**
> "¿Qué pasa cuando el usuario escribe?" → Flujo paso a paso
> "¿Cuál es la arquitectura?" → Diagrama en ASCII

---

## 🎯 Cómo Usar Esta Documentación

### Eres Principiante en FormZ:
1. 📖 Lee **DIAGRAMAS_Y_FLUJOS.md** (5-10 min) para ver el panorama
2. 📖 Lee **GUIA_FORMULARIOS_FORMZ.md** completamente
3. 💾 Ten **REFERENCIA_RAPIDA_FORMZ.md** a mano

### Entiendes FormZ pero Necesitas Implementar Rápido:
1. ⚡ Ve directamente a **REFERENCIA_RAPIDA_FORMZ.md**
2. 📖 Consulta **GUIA_FORMULARIOS_FORMZ.md** si tienes dudas
3. 📊 Usa **DIAGRAMAS_Y_FLUJOS.md** como referencia visual

### Tienes un Problema Específico:
1. 🔍 Busca en cada documento
2. 📊 Mira los diagramas en **DIAGRAMAS_Y_FLUJOS.md**
3. 📖 Lee la sección correspondiente en **GUIA_FORMULARIOS_FORMZ.md**
4. 💾 Copia el código de **REFERENCIA_RAPIDA_FORMZ.md**

### Quieres Explicar a Otros:
1. 📊 Muestra los diagramas de **DIAGRAMAS_Y_FLUJOS.md**
2. 📖 Explica con ejemplos de **GUIA_FORMULARIOS_FORMZ.md**
3. 💾 Haz que practiquen con **REFERENCIA_RAPIDA_FORMZ.md**

---

## 🚀 Inicio Rápido (5 minutos)

Si tienes prisa, sigue estos pasos:

### 1. Agregar Dependencias
```yaml
dependencies:
  flutter_bloc: ^8.1.2
  formz: ^0.5.0+1
  equatable: ^2.0.5
```

### 2. Crear un Input
```dart
// lib/infrastructure/inputs/email.dart
import 'package:formz/formz.dart';

enum EmailError { empty, format }

class Email extends FormzInput<String, EmailError> {
  static final RegExp emailRegExp = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');

  const Email.pure() : super.pure('');
  const Email.dirty(String value) : super.dirty(value);

  String? get errorMessage {
    if (isValid || isPure) return null;
    if (displayError == EmailError.empty) return 'Requerido';
    if (displayError == EmailError.format) return 'Formato inválido';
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

### 3. Crear el State
```dart
// lib/presentation/blocs/form/form_state.dart
enum FormStatus { invalid, valid, validating, posting }

class MyFormState extends Equatable {
  final Email email;
  final FormStatus formStatus;
  final bool isValid;

  const MyFormState({
    this.email = const Email.pure(),
    this.formStatus = FormStatus.invalid,
    this.isValid = false,
  });

  MyFormState copyWith({
    Email? email,
    FormStatus? formStatus,
    bool? isValid,
  }) => MyFormState(
    email: email ?? this.email,
    formStatus: formStatus ?? this.formStatus,
    isValid: isValid ?? this.isValid,
  );

  @override
  List<Object> get props => [email, formStatus, isValid];
}
```

### 4. Crear el Cubit
```dart
// lib/presentation/blocs/form/form_cubit.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:formz/formz.dart';

class MyFormCubit extends Cubit<MyFormState> {
  MyFormCubit() : super(const MyFormState());

  void emailChanged(String value) {
    final email = Email.dirty(value);
    emit(
      state.copyWith(
        email: email,
        isValid: Formz.validate([email]),
      ),
    );
  }

  void onSubmit() {
    emit(state.copyWith(formStatus: FormStatus.validating));
    // Tu lógica aquí
  }
}
```

### 5. Usar en la Pantalla
```dart
class MyForm extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final form = context.watch<MyFormCubit>();
    
    return Column(
      children: [
        TextFormField(
          onChanged: form.emailChanged,
          decoration: InputDecoration(
            errorText: form.state.email.errorMessage,
          ),
        ),
        FilledButton(
          onPressed: form.state.isValid ? form.onSubmit : null,
          child: const Text('Enviar'),
        ),
      ],
    );
  }
}
```

¡Listo! Eso es lo mínimo para un formulario funcionando.

---

## 📋 Índice de Temas por Documento

### GUIA_FORMULARIOS_FORMZ.md
- [Introducción](#introducción)
- [Conceptos Clave](#conceptos-clave)
- [FormzInput](#1-formzinput)
- [Estados de un campo](#2-estados-de-un-campo)
- [FormStatus](#3-formstatus)
- [Estructura de la App](#estructura-de-la-app)
- [Crear un Input](#paso-1-definir-un-input-validado)
- [Crear el Estado](#paso-2-crear-el-estado-del-formulario)
- [Crear el Cubit](#paso-3-crear-el-cubit)
- [Crear Widget](#paso-4-crear-el-widget-de-input)
- [Usar en Pantalla](#paso-5-usar-en-la-pantalla)
- [Ejemplos Prácticos](#ejemplos-prácticos)
- [Validación Personalizada](#ejemplo-1-agregar-un-nuevo-campo-teléfono)
- [Validación Asincrónica](#ejemplo-3-validación-asíncrona)

### REFERENCIA_RAPIDA_FORMZ.md
- [Dependencias](#1-agregar-dependencias)
- [Template Input](#2-crear-un-input-validado)
- [Ejemplos de Inputs](#ejemplos-rápidos)
- [Exportación](#3-crear-el-archivo-de-exportación)
- [Estado Template](#4-crear-el-estado-del-formulario)
- [Cubit Template](#5-crear-el-cubit)
- [Widget Template](#6-crear-widget-de-input-reutilizable)
- [Pantalla Template](#7-crear-la-pantalla)
- [Checklist](#8-checklist-de-implementación)
- [Snippets Útiles](#9-snippets-útiles)
- [Estructura de Carpetas](#10-estructura-de-carpetas-recomendada)
- [Validaciones Comunes](#11-validaciones-comunes)
- [Testing](#12-testing-básico)

### DIAGRAMAS_Y_FLUJOS.md
- [Arquitectura General](#1-arquitectura-general-de-la-app)
- [Ciclo de Vida](#2-ciclo-de-vida-de-un-campo)
- [Validación Completa](#3-flujo-de-validación-completa-del-formulario)
- [Máquina de Estados](#4-máquina-de-estados-del-formulario)
- [Pure vs Dirty](#5-comparación-pure-vs-dirty)
- [Widget → Cubit → Input](#6-integración-widget--cubit--input--ui)
- [Paso a Paso](#7-ejemplo-paso-a-paso-registrando-un-usuario)
- [Estructura de Datos](#8-estructura-de-datos-states)
- [Flujo de Datos](#9-flujo-de-datos-cómo-se-conectan-las-cosas)
- [5 Pasos Clave](#10-resumen-los-5-pasos-clave)

---

## ❓ Preguntas Frecuentes Rápidas

**P: ¿Cuál es la diferencia entre pure y dirty?**
A: Pure = sin modificar (inicial), Dirty = modificado por el usuario. Ver: DIAGRAMAS_Y_FLUJOS.md sección "Pure vs Dirty"

**P: ¿Cómo agrego un nuevo campo?**
A: 1) Crear input en infrastructure 2) Agregar a State 3) Agregar método en Cubit. Ver: REFERENCIA_RAPIDA_FORMZ.md sección "9. Snippets"

**P: ¿Qué es Formz.validate()?**
A: Valida todos los inputs en la lista y retorna true si TODOS son válidos. Ver: GUIA_FORMULARIOS_FORMZ.md sección "Componentes Principales"

**P: ¿Por qué no se actualiza la UI?**
A: Probablemente no estés usando context.watch(). Ver: GUIA_FORMULARIOS_FORMZ.md sección "Paso 5"

**P: ¿Cómo hago validación asincrónica?**
A: Usa Future en el Cubit. Ver: GUIA_FORMULARIOS_FORMZ.md sección "Ejemplo 3"

**P: ¿Cómo envío los datos?**
A: En el método onSubmit() del Cubit. Ver: REFERENCIA_RAPIDA_FORMZ.md sección "9. Snippets Útiles"

---

## 🔗 Enlaces Útiles

- **Formz Pub.Dev**: https://pub.dev/packages/formz
- **Formz GitHub**: https://github.com/VeryGoodOpenSource/formz
- **Flutter Bloc**: https://bloclibrary.dev
- **Equatable**: https://pub.dev/packages/equatable

---

## 📝 Notas Importantes

### ✅ SIEMPRE recuerda:
1. Un Input extends FormzInput
2. Implementar validator() con la lógica
3. Crear errorMessage getter
4. Un método en Cubit por campo
5. Formz.validate() valida todo
6. context.watch() para observar en UI
7. copyWith() para actualizar estado

### ⚠️ Errores comunes:
- Olvidar hacer dirty el campo
- No validar todo el formulario
- Olvidar @override props en State
- No usar context.watch()
- emit sin copyWith()

### 🚀 Flujo general:
1. Usuario escribe → onChanged dispara
2. Cubit crea input dirty
3. Formz valida todo
4. se emite nuevo State
5. context.watch() reconstruye UI
6. errorMessage se muestra/oculta

---

## 📊 Mapa Mental Rápido

```
FormZ App
├─ Infrastructure (Validaciones)
│  └─ inputs/
│     ├─ email.dart
│     ├─ password.dart
│     └─ inputs.dart
│
├─ Presentation (UI)
│  ├─ blocs/
│  │  └─ form/
│  │     ├─ form_cubit.dart
│  │     └─ form_state.dart
│  │
│  ├─ screens/
│  │  └─ form_screen.dart
│  │
│  └─ widgets/
│     └─ inputs/
│        └─ custom_text_form_field.dart
│
└─ main.dart (Configuración)
```

---

## 🎓 Plan de Aprendizaje Recomendado

**Día 1:**
- ⏱️ 30 min: Lee DIAGRAMAS_Y_FLUJOS.md
- ⏱️ 30 min: Lee "Conceptos Clave" en GUIA
- ⏱️ 30 min: Practica crear un input simple

**Día 2:**
- ⏱️ 60 min: Lee GUIA_FORMULARIOS_FORMZ.md (Pasos 1-5)
- ⏱️ 60 min: Crea un formulario con 2-3 campos

**Día 3:**
- ⏱️ 60 min: Lee ejemplos en GUIA
- ⏱️ 60 min: Implementa las validaciones

**Día 4:**
- ⏱️ 60 min: Lee REFERENCIA_RAPIDA_FORMZ.md
- ⏱️ 60 min: Crea un nuevo formulario desde cero

**Día 5:**
- ⏱️ 60 min: Implementa validación asincrónica
- ⏱️ 60 min: Agrega testing

---

## 💡 Consejos Finales

1. **Comienza simple**: Un input, validación básica, luego expande
2. **Reutiliza**: Los inputs pueden usarse en múltiples pantallas
3. **No hagas cargo de todo**: Mantén la validación en los inputs
4. **Testea**: Los inputs son fáciles de testear
5. **Documenta**: Deja comentarios en tus inputs personalizados
6. **Consulta frecuentemente**: Va a necesitar revisar esta doc :)

---

## 📞 Resumen de Documentos

| Documento | Uso | Tiempo |
|-----------|-----|--------|
| DIAGRAMAS_Y_FLUJOS.md | Entender visualmente | 5-10 min |
| GUIA_FORMULARIOS_FORMZ.md | Aprender en profundidad | 60-90 min |
| REFERENCIA_RAPIDA_FORMZ.md | Implementar rápido | 10-20 min |

¡Éxito con tus formularios! 🎉
