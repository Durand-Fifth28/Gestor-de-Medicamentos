# Gestor de Horarios de Medicamentos

Aplicación de escritorio desarrollada en C++ con Qt para gestionar horarios de medicamentos, evitando mezclar medicamentos incompatibles.

## Requisitos

- C++17 o superior
- CMake 3.16 o superior
- Qt 6 (o Qt 5 compatible)
- Compilador compatible (GCC, Clang, MSVC)

## Compilación

### Linux/macOS

```bash
mkdir build
cd build
cmake ..
make
```

### Windows (con Visual Studio)

```bash
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022"
cmake --build .
```

## Formato de Archivos

### medicamentos.txt

```
# Comentarios empiezan con #
# Formato: Nombre Frecuencia(horas) Duracion(dias)
Paracetamol 6 7
Ibuprofeno 8 5
Aspirina 12 3
```

### incompatibilidades.txt

```
# Comentarios empiezan con #
# Formato: Medicamento1 Medicamento2
Paracetamol Ibuprofeno
Aspirina Ibuprofeno
```