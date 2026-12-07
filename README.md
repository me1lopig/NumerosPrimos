# 🔢 NúmerosPrimos

> Búsqueda de parejas de números primos separados por una distancia dada: primos gemelos, primos primos y primos sexis.

## 📌 Descripción

Pequeños scripts en Python que exploran la distribución de los números primos con ayuda de `sympy`:

- 👯 **Primos gemelos**: parejas (p, p + 2), como (11, 13) o (17, 19).
- 📏 **Separación arbitraria**: parejas (p, p + k) para cualquier k; por ejemplo, k = 6 da los *primos sexis*.

## 🗂️ Estructura

```text
NumerosPrimos/
└── test/
    ├── primos_gemelos.py   # Primos gemelos hasta un límite
    └── primos_quater.py    # Parejas con separación configurable
```

## ⚙️ Requisitos

```bash
pip install sympy
```

## 🚀 Uso

```bash
python test/primos_gemelos.py    # gemelos hasta 100
python test/primos_quater.py     # separación 6 hasta 10 000
```

Cambia `limite` y `separacion` al final de cada script para explorar otros casos.

---

## 👤 Autor

**Germán López Pineda** · [GitHub @me1lopig](https://github.com/me1lopig) · [Directorio de repositorios](https://me1lopig.github.io)
