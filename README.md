# TypeScript Constructs Demo

A comprehensive demonstration project showcasing all major TypeScript language constructs and features. This project is designed to help developers learn and understand TypeScript's powerful type system and language features through practical examples.

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone or download this project
2. Install dependencies:
   ```bash
   npm install
   ```

### Running the Demo

Run all demonstrations:
```bash
npm run dev
```

Build the project:
```bash
npm run build
```

Run the compiled JavaScript:
```bash
npm start
```

## 📚 What's Included

This project demonstrates the following TypeScript constructs:

### 1. Basic Types (`src/01-basic-types/`)
- **Primitive Types**: boolean, number, string, null, undefined
- **Arrays and Tuples**: Various array syntax and tuple definitions  
- **Object Types**: Object literals, optional properties, readonly
- **Type Assertions**: Angle bracket and 'as' syntax
- **Literal Types**: String, numeric, and boolean literals
- **Any and Unknown**: Type-unsafe any vs type-safe unknown

### 2. Interfaces and Type Aliases (`src/02-interfaces-and-types/`)
- **Basic Interfaces**: Object shape definitions
- **Optional Properties**: Making properties optional with `?`
- **Readonly Properties**: Immutable object properties
- **Function Types**: Defining function signatures
- **Indexable Types**: String and numeric index signatures
- **Extending Interfaces**: Interface inheritance
- **Type Aliases**: Alternative to interfaces for complex types
- **Intersection Types**: Combining multiple types with `&`
- **Conditional Types**: Types that depend on conditions
- **Mapped Types**: Creating new types by transforming existing ones

### 3. Classes (`src/03-classes/`)
- **Basic Classes**: Constructor, properties, methods
- **Inheritance**: Extending classes with `extends` and `super`
- **Access Modifiers**: public, private, protected
- **Readonly Modifier**: Immutable class properties
- **Parameter Properties**: Shorthand property declarations
- **Accessors**: Getters and setters
- **Static Properties**: Class-level properties and methods
- **Abstract Classes**: Base classes that cannot be instantiated
- **Method Overloading**: Multiple function signatures

### 4. Functions (`src/04-functions/`)
- **Function Types**: Explicit typing for functions
- **Arrow Functions**: Modern JavaScript function syntax
- **Optional Parameters**: Parameters with default values
- **Rest Parameters**: Functions with variable arguments
- **Function Overloads**: Multiple function signatures
- **This Parameters**: Explicit typing for `this` context
- **Callback Functions**: Functions as parameters
- **Higher-Order Functions**: Functions that return functions
- **Async Functions**: Promise-based async/await patterns

### 5. Enums (`src/05-enums/`)
- **Numeric Enums**: Auto-incrementing numeric values
- **String Enums**: Explicit string values
- **Heterogeneous Enums**: Mixed string and numeric
- **Computed Members**: Calculated enum values
- **Const Enums**: Compile-time constants
- **Reverse Mapping**: Looking up enum names by value
- **Enums as Types**: Using enums in type definitions

### 6. Generics (`src/06-generics/`)
- **Generic Functions**: Functions that work with any type
- **Generic Interfaces**: Reusable interface definitions
- **Generic Classes**: Classes with type parameters
- **Generic Constraints**: Limiting generic types with `extends`
- **Using Type Parameters**: Keyof and indexed access
- **Class Types in Generics**: Constructor function types
- **Conditional Types**: Generic conditional logic
- **Mapped Types**: Generic type transformations

### 7. Advanced Types (`src/07-advanced-types/`)
- **Union Types**: Multiple possible types with `|`
- **Intersection Types**: Combining types with `&`
- **Type Guards**: Runtime type checking
- **Discriminated Unions**: Type-safe unions with discriminants
- **Index Types**: `keyof` operator and indexed access
- **Mapped Types**: Creating new types from existing ones
- **Conditional Types**: Type-level conditional logic
- **Template Literal Types**: String manipulation at type level
- **Recursive Types**: Self-referencing type definitions

### 8. Decorators (`src/08-decorators/`)
- **Class Decorators**: Modifying class constructors
- **Method Decorators**: Decorating class methods
- **Property Decorators**: Adding metadata to properties
- **Parameter Decorators**: Decorating function parameters
- **Decorator Factories**: Parameterized decorators
- **Metadata**: Using reflect-metadata for runtime info
- **Practical Examples**: Validation, logging, caching

### 9. Modules (`src/09-modules/`)
- **ES6 Modules**: Import and export syntax
- **Default Exports**: Single default export per module
- **Named Exports**: Multiple exports per module
- **Re-exports**: Barrel pattern for organizing exports
- **Dynamic Imports**: Runtime module loading
- **Namespaces**: Organizing code with namespaces
- **Module Augmentation**: Extending existing modules
- **Ambient Modules**: Declaring external modules

### 10. Utility Types (`src/10-utility-types/`)
- **Partial<T>**: Make all properties optional
- **Required<T>**: Make all properties required
- **Readonly<T>**: Make all properties readonly
- **Pick<T, K>**: Select specific properties
- **Omit<T, K>**: Remove specific properties
- **Record<K, T>**: Create object with specific key-value types
- **Exclude<T, U>**: Remove types from union
- **Extract<T, U>**: Extract types from union
- **NonNullable<T>**: Remove null and undefined
- **ReturnType<T>**: Get function return type
- **Parameters<T>**: Get function parameter types
- **Custom Utilities**: Creating your own utility types

## 🏗️ Project Structure

```
typescript-constructs-demo/
├── src/
│   ├── 01-basic-types/
│   │   └── index.ts
│   ├── 02-interfaces-and-types/
│   │   └── index.ts
│   ├── 03-classes/
│   │   └── index.ts
│   ├── 04-functions/
│   │   └── index.ts
│   ├── 05-enums/
│   │   └── index.ts
│   ├── 06-generics/
│   │   └── index.ts
│   ├── 07-advanced-types/
│   │   └── index.ts
│   ├── 08-decorators/
│   │   └── index.ts
│   ├── 09-modules/
│   │   ├── index.ts
│   │   ├── math-utils.ts
│   │   ├── string-utils.ts
│   │   ├── database.ts
│   │   └── logger.ts
│   ├── 10-utility-types/
│   │   └── index.ts
│   └── index.ts
├── package.json
├── tsconfig.json
└── README.md
```

## 🛠️ Configuration

### TypeScript Configuration (`tsconfig.json`)

The project uses a comprehensive TypeScript configuration that enables:

- **Strict Mode**: Maximum type safety
- **Experimental Decorators**: For decorator examples
- **ES2020 Target**: Modern JavaScript features
- **Source Maps**: For debugging
- **Declaration Files**: Type definitions output

### Package Scripts

- `npm run build` - Compile TypeScript to JavaScript
- `npm run dev` - Run with ts-node for development
- `npm start` - Run compiled JavaScript
- `npm run watch` - Watch mode compilation
- `npm run clean` - Clean build directory

## 🧠 Learning Path

For beginners, we recommend following this order:

1. **Basic Types** - Foundation of TypeScript's type system
2. **Functions** - Understanding function types and signatures
3. **Interfaces and Types** - Defining object shapes and contracts
4. **Classes** - Object-oriented programming in TypeScript
5. **Enums** - Working with named constants
6. **Generics** - Writing reusable, type-safe code
7. **Advanced Types** - Complex type manipulations
8. **Utility Types** - Built-in helpers for common patterns
9. **Modules** - Code organization and imports/exports
10. **Decorators** - Meta-programming and annotations

## 💡 Key Takeaways

After going through this demo, you should understand:

- How TypeScript's static type system prevents runtime errors
- When to use interfaces vs type aliases
- How to leverage generics for reusable code
- The power of advanced types for complex scenarios
- How to organize code with modules and namespaces
- How decorators enable meta-programming
- The extensive utility type system TypeScript provides

## 🤝 Contributing

Feel free to contribute by:

- Adding more examples
- Improving documentation
- Fixing bugs or typos
- Suggesting better explanations

## 📝 License

This project is licensed under the MIT License - see the package.json file for details.

## 📖 Additional Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Utility Types Reference](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [Advanced Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)

---

Happy TypeScript learning! 🎉
