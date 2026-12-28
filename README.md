# Calculadora Kuromi

Calculadora web hecha con React y Vite, con un personaje dibujado en CSS que reacciona al presionar los botones.

**Demo en vivo:** _https://proyecto1-web-calculadora.vercel.app/_

![Calculadora](docs/captura.png)

## Funcionalidades

- Suma, resta, multiplicación, división y módulo (`mod`).
- Operaciones encadenadas: al presionar otro operador se muestra el resultado parcial y se sigue calculando.
- Límite de 9 caracteres en pantalla, contando el punto y el signo negativo.
- Cambio de signo con `+/-`.
- Decimales con redondeo para que el resultado quepa en pantalla (`8 / 3` muestra `2.6666667`).
- Manejo de errores: muestra `ERROR` si se divide entre cero, si el resultado no cabe en pantalla o si se escribe un segundo punto decimal. Se limpia con `C`.
- Animación: los botones responden al presionarlos y el personaje guiña un ojo.
- Diseño adaptable a teléfono y escritorio.

## Requisitos técnicos que cumple

- Componentes de máximo 20 líneas, con la lógica de cálculo separada en el hook `useCalculate`.
- Tests con Vitest y Testing Library.
- ESLint con reglas propias: sin punto y coma y máximo 120 caracteres por línea.
- Storybook para los componentes: pantalla, botones, teclado y calculadora completa.

## Stack

React 19, Vite 6, CSS, Vitest, Testing Library, Storybook 8, Playwright y ESLint 9.

## Cómo correrlo

```bash
npm install
npm run dev
```

La calculadora se abre en http://localhost:5173/.

| Comando | Qué hace |
| --- | --- |
| `npm run test:unit` | Corre solo los tests de la calculadora |
| `npm test` | Corre todos los tests, incluidos los de Storybook en el navegador |
| `npm run lint` | Revisa el código con ESLint |
| `npm run storybook` | Abre Storybook en http://localhost:6006/ |
| `npm run build` | Genera la versión de producción en `dist` |

Antes de usar `npm test` por primera vez, instala el navegador de pruebas con `npx playwright install chromium`. Los tests de Storybook fallan si la ruta del proyecto tiene espacios; en ese caso, usa `npm run test:unit`.

## Créditos

Kuromi es un personaje de © Sanrio Co., Ltd. Esta calculadora es un ejercicio académico sin fines comerciales; el personaje se usó solo como inspiración visual para practicar CSS. No estoy afiliada a Sanrio.
