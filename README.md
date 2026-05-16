# Exam
├── src/ │  └── OCP/ │       ├── antipattern/ │       │   └── ShapeCalculator.ts │       └── refactored/ │           ├── shapes/ │           │   ├── Shape.ts │           │   ├── Circle.ts │           │   ├── Rectangle.ts │           │   └── Triangle.ts │           └── AreaCalculator.ts ├── .editorconfig ├── .gitignore ├── package.json └── README.md
{
  "name": "solid-ocp-demo",
  "version": "1.0.0",
  "description": "Демонстрація Open-Closed Principle (SOLID)",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start:antipattern": "ts-node src/OCP/antipattern/ShapeCalculator.ts",
    "start:refactored": "ts-node src/OCP/refactored/AreaCalculator.ts",
    "dev": "ts-node src/OCP/refactored/AreaCalculator.ts"
  },
  "devDependencies": {
    "typescript": "^5.4.0",
    "ts-node": "^10.9.2",
    "@types/node": "^20.0.0"
  }
}root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
trim_trailing_whitespace = true
node_modules/
dist/
*.log
# SOLID — Open-Closed Principle (OCP)

## Антипатерн
Клас `ShapeCalculator` використовує `switch` / `if-else`.  
При додаванні нової фігури (наприклад `Pentagon`) треба змінювати цей клас → **порушення OCP**.

## Рефакторинг (Best Practice)
- Інтерфейс `Shape`
- Кожна фігура — окремий клас, що імплементує `Shape`
- `AreaCalculator` працює з будь-якою фігурою через абстракцію
- Система **відкрита для розширення** і **закрита для модифікації**

Запуск:
```bash
npm run start:antipattern
npm run start:refactored
