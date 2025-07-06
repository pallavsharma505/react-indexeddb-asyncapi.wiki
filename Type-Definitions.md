# Type Definitions

This page provides a comprehensive reference of all TypeScript interfaces, types, and enums used in the React IndexedDB AsyncAPI library.

## Table of Contents
- [Core Interfaces](#core-interfaces)
- [Database Schema Types](#database-schema-types)
- [Query Types](#query-types)
- [Export/Import Types](#exportimport-types)
- [Error Types](#error-types)
- [Utility Types](#utility-types)

## Core Interfaces

### IndexedDBAsyncAPI

The main class interface providing all database operations.

```typescript
interface IndexedDBAsyncAPI<T = any> {
  // Database management
  openDatabase(name: string, version?: number, schema?: DatabaseSchema): Promise<void>;
  deleteDatabase(name: string): Promise<void>;
  getDatabaseNames(): Promise<string[]>;
  
  // Data operations
  addData(storeName: string, data: T): Promise<IDBValidKey>;
  getData(storeName: string, key: IDBValidKey): Promise<T | undefined>;
  updateData(storeName: string, data: T): Promise<IDBValidKey>;
  deleteData(storeName: string, key: IDBValidKey): Promise<void>;
  
  // Bulk operations
  addBulkData(storeName: string, data: T[]): Promise<IDBValidKey[]>;
  getBulkData(storeName: string, keys: IDBValidKey[]): Promise<(T | undefined)[]>;
  deleteBulkData(storeName: string, keys: IDBValidKey[]): Promise<void>;
  
  // Query operations
  getAllData(storeName: string): Promise<T[]>;
  getDataByIndex(storeName: string, indexName: string, value: any): Promise<T[]>;
  searchData(storeName: string, query: QueryOptions): Promise<T[]>;
  
  // Cursor operations
  iterateData(storeName: string, options?: CursorOptions): AsyncGenerator<T, void, unknown>;
  iterateIndex(storeName: string, indexName: string, options?: CursorOptions): AsyncGenerator<T, void, unknown>;
  
  // Transaction operations
  executeTransaction(storeNames: string[], mode: IDBTransactionMode, operations: TransactionCallback<T>): Promise<any>;
  
  // Export/Import
  exportDatabase(): Promise<ExportedDatabase>;
  importDatabase(data: ExportedDatabase): Promise<void>;
  exportStore(storeName: string): Promise<ExportedStore>;
  importStore(storeName: string, data: ExportedStore): Promise<void>;
  
  // Schema operations
  upgradeDatabase(newVersion: number, upgradeCallback: UpgradeCallback): Promise<void>;
  getStoreNames(): Promise<string[]>;
  getIndexNames(storeName: string): Promise<string[]>;
}
```

### AsyncProxy

Proxy interface for individual object stores.

```typescript
interface AsyncProxy<T = any> {
  storeName: string;
  
  // Basic operations
  add(data: T): Promise<IDBValidKey>;
  get(key: IDBValidKey): Promise<T | undefined>;
  put(data: T): Promise<IDBValidKey>;
  delete(key: IDBValidKey): Promise<void>;
  
  // Bulk operations
  addBulk(data: T[]): Promise<IDBValidKey[]>;
  getBulk(keys: IDBValidKey[]): Promise<(T | undefined)[]>;
  deleteBulk(keys: IDBValidKey[]): Promise<void>;
  
  // Query operations
  getAll(): Promise<T[]>;
  getAllKeys(): Promise<IDBValidKey[]>;
  count(): Promise<number>;
  
  // Index operations
  getByIndex(indexName: string, value: any): Promise<T[]>;
  getKeysByIndex(indexName: string, value: any): Promise<IDBValidKey[]>;
  
  // Cursor operations
  iterate(options?: CursorOptions): AsyncGenerator<T, void, unknown>;
  iterateIndex(indexName: string, options?: CursorOptions): AsyncGenerator<T, void, unknown>;
  
  // Clear operations
  clear(): Promise<void>;
}
```

## Database Schema Types

### DatabaseSchema

```typescript
interface DatabaseSchema {
  stores: StoreSchema[];
  version?: number;
}
```

### StoreSchema

```typescript
interface StoreSchema {
  name: string;
  keyPath?: string | string[];
  autoIncrement?: boolean;
  indexes?: IndexSchema[];
}
```

### IndexSchema

```typescript
interface IndexSchema {
  name: string;
  keyPath: string | string[];
  unique?: boolean;
  multiEntry?: boolean;
}
```

### UpgradeCallback

```typescript
type UpgradeCallback = (
  db: IDBDatabase,
  transaction: IDBTransaction,
  oldVersion: number,
  newVersion: number
) => void | Promise<void>;
```

## Query Types

### QueryOptions

```typescript
interface QueryOptions {
  index?: string;
  range?: IDBKeyRange;
  direction?: IDBCursorDirection;
  limit?: number;
  offset?: number;
  filter?: (item: any) => boolean;
}
```

### CursorOptions

```typescript
interface CursorOptions {
  range?: IDBKeyRange;
  direction?: IDBCursorDirection;
  unique?: boolean;
  limit?: number;
  offset?: number;
}
```

### RangeOptions

```typescript
interface RangeOptions {
  lower?: any;
  upper?: any;
  lowerOpen?: boolean;
  upperOpen?: boolean;
}
```

## Export/Import Types

### ExportedDatabase

```typescript
interface ExportedDatabase {
  name: string;
  version: number;
  stores: ExportedStore[];
  exportDate: string;
  metadata?: {
    [key: string]: any;
  };
}
```

### ExportedStore

```typescript
interface ExportedStore {
  name: string;
  keyPath?: string | string[];
  autoIncrement?: boolean;
  indexes: ExportedIndex[];
  data: any[];
  recordCount: number;
}
```

### ExportedIndex

```typescript
interface ExportedIndex {
  name: string;
  keyPath: string | string[];
  unique: boolean;
  multiEntry: boolean;
}
```

### ImportOptions

```typescript
interface ImportOptions {
  clearExisting?: boolean;
  skipDuplicates?: boolean;
  validateSchema?: boolean;
  onProgress?: (progress: ImportProgress) => void;
}
```

### ImportProgress

```typescript
interface ImportProgress {
  storeName: string;
  processed: number;
  total: number;
  percentage: number;
}
```

## Error Types

### IndexedDBError

```typescript
class IndexedDBError extends Error {
  name: 'IndexedDBError';
  code: string;
  storeName?: string;
  operation?: string;
  originalError?: Error;
  
  constructor(message: string, code: string, details?: ErrorDetails);
}
```

### ErrorDetails

```typescript
interface ErrorDetails {
  storeName?: string;
  operation?: string;
  originalError?: Error;
  context?: {
    [key: string]: any;
  };
}
```

### ErrorCodes

```typescript
enum ErrorCodes {
  DATABASE_NOT_OPEN = 'DATABASE_NOT_OPEN',
  STORE_NOT_FOUND = 'STORE_NOT_FOUND',
  INDEX_NOT_FOUND = 'INDEX_NOT_FOUND',
  TRANSACTION_FAILED = 'TRANSACTION_FAILED',
  QUOTA_EXCEEDED = 'QUOTA_EXCEEDED',
  VERSION_ERROR = 'VERSION_ERROR',
  SCHEMA_ERROR = 'SCHEMA_ERROR',
  IMPORT_ERROR = 'IMPORT_ERROR',
  EXPORT_ERROR = 'EXPORT_ERROR',
  CURSOR_ERROR = 'CURSOR_ERROR'
}
```

## Utility Types

### TransactionCallback

```typescript
type TransactionCallback<T = any> = (
  stores: { [storeName: string]: AsyncProxy<T> },
  transaction: IDBTransaction
) => Promise<any> | any;
```

### DatabaseEventHandler

```typescript
type DatabaseEventHandler = (event: DatabaseEvent) => void;
```

### DatabaseEvent

```typescript
interface DatabaseEvent {
  type: 'blocked' | 'versionchange' | 'close';
  version?: number;
  newVersion?: number;
  oldVersion?: number;
}
```

### StoreValidKey

```typescript
type StoreValidKey = string | number | Date | ArrayBufferView | ArrayBuffer | IDBValidKey[];
```

### KeyPathValue

```typescript
type KeyPathValue<T, K extends keyof T> = T[K] extends IDBValidKey ? T[K] : never;
```

## Generic Type Helpers

### WithKey

```typescript
type WithKey<T, K extends IDBValidKey = IDBValidKey> = T & {
  id?: K;
};
```

### StoreRecord

```typescript
type StoreRecord<T = any> = {
  key: IDBValidKey;
  value: T;
};
```

### CursorResult

```typescript
type CursorResult<T = any> = {
  key: IDBValidKey;
  primaryKey: IDBValidKey;
  value: T;
};
```

## Usage Examples

### Type-Safe Store Operations

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
}

const db = new IndexedDBAsyncAPI<User>();

// Type-safe operations
const user: User = await db.getData('users', 1);
const users: User[] = await db.getAllData('users');
const newUserId: IDBValidKey = await db.addData('users', {
  name: 'John Doe',
  email: 'john@example.com',
  createdAt: new Date()
});
```

### Type-Safe Query Operations

```typescript
const searchOptions: QueryOptions = {
  index: 'email',
  range: IDBKeyRange.bound('a', 'z'),
  limit: 10
};

const users: User[] = await db.searchData('users', searchOptions);
```

### Type-Safe Cursor Iteration

```typescript
const cursorOptions: CursorOptions = {
  direction: 'next',
  limit: 100
};

for await (const user of db.iterateData('users', cursorOptions)) {
  console.log(user.name, user.email);
}
```

---

For more information about using these types in practice, see:
- [TypeScript Guide](TypeScript-Guide) - Advanced TypeScript patterns
- [API Reference](API-Reference) - Complete method documentation
- [Basic Concepts](Basic-Concepts) - Understanding the core concepts

*Last updated: July 6, 2025*
