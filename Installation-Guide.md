# Installation Guide

This guide will walk you through installing and setting up React IndexedDB AsyncAPI in your project.

## Prerequisites

Before installing the library, ensure your environment meets these requirements:

### Browser Support
- **Modern browsers** that support:
  - IndexedDB
  - Promises
  - Proxy objects
  - Async/await (or transpilation support)

### Supported Environments
- **Node.js**: 14.x or higher (for development)
- **npm**: 6.x or higher
- **yarn**: 1.22.x or higher (optional)
- **pnpm**: 7.x or higher (optional)
- **bun**: 1.x or higher (optional)

## Installation Methods

### Using npm

```bash
npm install react-indexeddb-asyncapi
```

### Using yarn

```bash
yarn add react-indexeddb-asyncapi
```

### Using pnpm

```bash
pnpm add react-indexeddb-asyncapi
```

### Using bun

```bash
bun add react-indexeddb-asyncapi
```

## TypeScript Setup

The library comes with built-in TypeScript support. If you're using TypeScript, no additional type packages are needed.

### TypeScript Configuration

Ensure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "target": "ES2018",
    "lib": ["DOM", "ES2018"],
    "moduleResolution": "node",
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true
  }
}
```

## Import Methods

### ES6 Modules (Recommended)

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';
```

### CommonJS

```javascript
const IndexedDBAsyncAPI = require('react-indexeddb-asyncapi').default;
```

### UMD (Browser)

```html
<script src="node_modules/react-indexeddb-asyncapi/dist/bundle.js"></script>
<script>
  const IndexedDBAsyncAPI = window.IndexedDBAsyncAPI;
</script>
```

## Verification

To verify the installation, create a simple test:

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

// Simple verification
console.log('IndexedDBAsyncAPI loaded:', typeof IndexedDBAsyncAPI === 'function');

// Test database creation
const testDB = new IndexedDBAsyncAPI('test-db', (db) => {
  if (!db.objectStoreNames.contains('test-store')) {
    db.createObjectStore('test-store', { keyPath: 'id', autoIncrement: true });
  }
});

console.log('Database instance created:', testDB.name);
```

## Framework Integration

### React

```typescript
// hooks/useIndexedDB.ts
import { useEffect, useState } from 'react';
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

export const useIndexedDB = (dbName: string, schema: SchemaUpgradeCallback, version?: number) => {
  const [db, setDb] = useState<IndexedDBAsyncAPI | null>(null);
  const [isReady, setIsReady] = useState(false);

  useEffect(() => {
    const initDB = async () => {
      const dbInstance = new IndexedDBAsyncAPI(dbName, schema, version);
      await dbInstance.open();
      setDb(dbInstance);
      setIsReady(true);
    };

    initDB().catch(console.error);
  }, [dbName, schema, version]);

  return { db, isReady };
};
```

### Vue.js

```typescript
// composables/useIndexedDB.ts
import { ref, onMounted } from 'vue';
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

export function useIndexedDB(dbName: string, schema: SchemaUpgradeCallback, version?: number) {
  const db = ref<IndexedDBAsyncAPI | null>(null);
  const isReady = ref(false);

  onMounted(async () => {
    try {
      const dbInstance = new IndexedDBAsyncAPI(dbName, schema, version);
      await dbInstance.open();
      db.value = dbInstance;
      isReady.value = true;
    } catch (error) {
      console.error('Failed to initialize database:', error);
    }
  });

  return { db, isReady };
}
```

### Svelte

```typescript
// stores/database.ts
import { writable } from 'svelte/store';
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

export const database = writable<IndexedDBAsyncAPI | null>(null);
export const isReady = writable(false);

export const initDatabase = async (dbName: string, schema: SchemaUpgradeCallback, version?: number) => {
  try {
    const dbInstance = new IndexedDBAsyncAPI(dbName, schema, version);
    await dbInstance.open();
    database.set(dbInstance);
    isReady.set(true);
  } catch (error) {
    console.error('Failed to initialize database:', error);
  }
};
```

## Build Tools Configuration

### Vite

```typescript
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  // No special configuration needed
  optimizeDeps: {
    include: ['react-indexeddb-asyncapi']
  }
});
```

### Webpack

```javascript
// webpack.config.js
module.exports = {
  // No special configuration needed for most cases
  resolve: {
    extensions: ['.ts', '.tsx', '.js', '.jsx']
  }
};
```

### Rollup

```javascript
// rollup.config.js
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';

export default {
  plugins: [
    resolve(),
    commonjs()
  ]
};
```

## Testing Setup

### Jest

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts']
};
```

```typescript
// src/setupTests.ts
import 'fake-indexeddb/auto';
```

### Vitest

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'happy-dom',
    setupFiles: ['./src/setupTests.ts']
  }
});
```

## Common Issues

### 1. Module Not Found

**Error**: `Cannot resolve module 'react-indexeddb-asyncapi'`

**Solution**: Ensure the package is properly installed and check your import statement.

### 2. TypeScript Errors

**Error**: `Could not find declaration file for module`

**Solution**: The library includes TypeScript definitions. Ensure your TypeScript version is compatible.

### 3. Browser Compatibility

**Error**: `IndexedDB is not supported`

**Solution**: Check browser compatibility and provide fallbacks for older browsers.

```typescript
if (!window.indexedDB) {
  console.error('IndexedDB is not supported by this browser');
  // Provide fallback or show error message
}
```

## Next Steps

- Continue to [Quick Start](Quick-Start) to create your first database
- Learn about [Basic Concepts](Basic-Concepts) to understand the fundamentals
- Explore [Complete Examples](Complete-Examples) for real-world usage patterns

---

*Need help? Check our [Troubleshooting](Troubleshooting) guide or open an issue on GitHub.*
