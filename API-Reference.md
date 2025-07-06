# API Reference

Complete API documentation for React IndexedDB AsyncAPI. This reference covers all classes, interfaces, methods, and their parameters.

## IndexedDBAsyncAPI Class

The main class for database operations.

### Constructor

```typescript
new IndexedDBAsyncAPI(db_name: string, schema: SchemaUpgradeCallback, version?: number)
```

**Parameters:**
- `db_name` (string): Name of the IndexedDB database
- `schema` (SchemaUpgradeCallback): Function to define database schema during upgrades
- `version` (number, optional): Database version number

**Example:**
```typescript
const dbAPI = new IndexedDBAsyncAPI('my-app-db', schema, 1);
```

### Properties

#### `readonly name: string`
The name of the database.

#### `readonly schema: SchemaUpgradeCallback`
The schema upgrade callback function.

#### `readonly version?: number`
The database version (if specified).

#### `db: IDBDatabase | null`
The underlying IndexedDB database instance. `null` until `open()` is called successfully.

### Methods

#### `open(): Promise<IndexedDBAsyncAPI>`

Opens the database connection and applies schema upgrades if needed.

**Returns:** Promise that resolves to the IndexedDBAsyncAPI instance

**Example:**
```typescript
await dbAPI.open();
console.log('Database opened');
```

**Throws:**
- Database opening errors
- Schema upgrade errors

---

#### `query(objectStoreName, mode?, oncomplete?, onerror?): AsyncProxy<IDBObjectStore>`

Creates a transaction and returns an async-enabled object store.

**Parameters:**
- `objectStoreName` (string): Name of the object store
- `mode` (IDBTransactionMode, optional): Transaction mode. Default: `'readwrite'`
  - `'readonly'`: Read-only operations
  - `'readwrite'`: Read and write operations
- `oncomplete` (function, optional): Transaction completion callback
- `onerror` (function, optional): Transaction error callback

**Returns:** AsyncProxy wrapper around IDBObjectStore

**Example:**
```typescript
const userStore = dbAPI.query('users', 'readwrite');
const readOnlyStore = dbAPI.query('users', 'readonly');

// With callbacks
const store = dbAPI.query('users', 'readwrite', 
  (event) => console.log('Transaction completed'),
  (event) => console.error('Transaction failed')
);
```

**Throws:**
- Error if database is not opened
- Transaction creation errors

---

#### `export(keyRange?, count?): Promise<string>`

Exports database data as JSON string.

**Parameters:**
- `keyRange` (IDBKeyRange, optional): Key range to limit export
- `count` (number, optional): Maximum number of records per store

**Returns:** Promise that resolves to JSON string containing exported data

**Example:**
```typescript
// Export all data
const allData = await dbAPI.export();

// Export with limits
const limitedData = await dbAPI.export(undefined, 100);

// Export specific range
const rangeData = await dbAPI.export(IDBKeyRange.bound(1, 50));
```

**Throws:**
- Error if database is not opened
- Export operation errors

---

#### `import(data, keyPaths): Promise<void>`

Imports data from JSON string.

**Parameters:**
- `data` (string): JSON string containing data to import
- `keyPaths` (KeyPaths): Object mapping store names to key paths for stores without keyPath

**Returns:** Promise that resolves when import is complete

**Example:**
```typescript
const keyPaths = {
  'users': 'id',
  'posts': 'postId'
};

await dbAPI.import(jsonData, keyPaths);
```

**Throws:**
- JSON parsing errors
- Import operation errors
- Missing keyPath errors

---

#### `clear(): Promise<void>`

Deletes the entire database.

**Returns:** Promise that resolves when database is deleted

**Example:**
```typescript
await dbAPI.clear();
console.log('Database deleted');
```

**Throws:**
- Database deletion errors

---

#### `static proxy<T>(obj): AsyncProxy<T>`

Creates an async proxy for IDBObjectStore or IDBIndex. This is used internally but can be useful for advanced use cases.

**Parameters:**
- `obj` (IDBObjectStore | IDBIndex): Object to wrap with async proxy

**Returns:** AsyncProxy wrapper

**Example:**
```typescript
const nativeStore = db.transaction('users').objectStore('users');
const asyncStore = IndexedDBAsyncAPI.proxy(nativeStore);
```

## AsyncProxy<IDBObjectStore> Methods

The AsyncProxy wrapper provides async versions of all IDBObjectStore methods.

### Data Manipulation

#### `add(value, key?): Promise<IDBValidKey>`

Adds a new record to the object store.

**Parameters:**
- `value` (any): Data to store
- `key` (IDBValidKey, optional): Key for stores without keyPath

**Returns:** Promise that resolves to the generated or provided key

**Example:**
```typescript
const userId = await store.add({ name: 'John', email: 'john@example.com' });
await store.add(logData, 'log-123'); // With explicit key
```

---

#### `put(value, key?): Promise<IDBValidKey>`

Adds or updates a record in the object store.

**Parameters:**
- `value` (any): Data to store
- `key` (IDBValidKey, optional): Key for stores without keyPath

**Returns:** Promise that resolves to the key

**Example:**
```typescript
await store.put({ id: 1, name: 'Updated Name' });
```

---

#### `get(key): Promise<any>`

Retrieves a record by key.

**Parameters:**
- `key` (IDBValidKey): Key to retrieve

**Returns:** Promise that resolves to the record or undefined if not found

**Example:**
```typescript
const user = await store.get(123);
if (user) {
  console.log('Found user:', user);
}
```

---

#### `delete(key): Promise<undefined>`

Deletes a record by key.

**Parameters:**
- `key` (IDBValidKey | IDBKeyRange): Key or key range to delete

**Returns:** Promise that resolves when deletion is complete

**Example:**
```typescript
await store.delete(123);
await store.delete(IDBKeyRange.bound(1, 10)); // Delete range
```

---

#### `clear(): Promise<undefined>`

Deletes all records from the object store.

**Returns:** Promise that resolves when clearing is complete

**Example:**
```typescript
await store.clear();
```

### Data Retrieval

#### `getAll(query?, count?): Promise<any[]>`

Retrieves multiple records.

**Parameters:**
- `query` (IDBValidKey | IDBKeyRange, optional): Key or key range to retrieve
- `count` (number, optional): Maximum number of records to return

**Returns:** Promise that resolves to array of records

**Example:**
```typescript
const allUsers = await store.getAll();
const first10 = await store.getAll(undefined, 10);
const range = await store.getAll(IDBKeyRange.bound(1, 100));
```

---

#### `getAllKeys(query?, count?): Promise<IDBValidKey[]>`

Retrieves multiple keys.

**Parameters:**
- `query` (IDBValidKey | IDBKeyRange, optional): Key or key range
- `count` (number, optional): Maximum number of keys to return

**Returns:** Promise that resolves to array of keys

**Example:**
```typescript
const allIds = await store.getAllKeys();
const someIds = await store.getAllKeys(IDBKeyRange.upperBound(100), 50);
```

---

#### `count(query?): Promise<number>`

Counts records in the object store.

**Parameters:**
- `query` (IDBValidKey | IDBKeyRange, optional): Key or key range to count

**Returns:** Promise that resolves to the count

**Example:**
```typescript
const totalUsers = await store.count();
const activeUsers = await store.count(IDBKeyRange.only(true)); // If using index
```

### Cursor Operations

#### `openCursor(range?, direction?): Promise<AsyncCursorResult>`

Opens a cursor for iteration.

**Parameters:**
- `range` (IDBValidKey | IDBKeyRange, optional): Key range for cursor
- `direction` (IDBCursorDirection, optional): Cursor direction
  - `'next'` (default): Forward order
  - `'nextunique'`: Forward order, unique keys only
  - `'prev'`: Reverse order
  - `'prevunique'`: Reverse order, unique keys only

**Returns:** Promise that resolves to AsyncCursorResult

**Example:**
```typescript
const cursor = await store.openCursor();
for await (const record of cursor) {
  console.log(record.key, record.value);
}

// With range and direction
const reverseCursor = await store.openCursor(
  IDBKeyRange.bound(1, 100),
  'prev'
);
```

---

#### `openKeyCursor(range?, direction?): Promise<AsyncCursorResult>`

Opens a key-only cursor for iteration.

**Parameters:**
- `range` (IDBValidKey | IDBKeyRange, optional): Key range for cursor
- `direction` (IDBCursorDirection, optional): Cursor direction

**Returns:** Promise that resolves to AsyncCursorResult (keys only)

**Example:**
```typescript
const keyCursor = await store.openKeyCursor();
for await (const record of keyCursor) {
  console.log('Key:', record.key);
  // record.value is undefined for key cursors
}
```

### Index Access

#### `index(name): AsyncProxy<IDBIndex>`

Gets an index by name.

**Parameters:**
- `name` (string): Index name

**Returns:** AsyncProxy wrapper around IDBIndex

**Example:**
```typescript
const emailIndex = store.index('email');
const user = await emailIndex.get('john@example.com');
```

### Store Properties

All IDBObjectStore properties are available:

- `name: string` - Store name
- `keyPath: string | string[]` - Key path
- `indexNames: DOMStringList` - Available indexes
- `autoIncrement: boolean` - Auto-increment setting

## AsyncProxy<IDBIndex> Methods

The AsyncProxy wrapper for IDBIndex provides async versions of all IDBIndex methods.

### Data Retrieval

#### `get(key): Promise<any>`

Retrieves a record by index key.

#### `getAll(query?, count?): Promise<any[]>`

Retrieves multiple records by index.

#### `getAllKeys(query?, count?): Promise<IDBValidKey[]>`

Retrieves keys by index.

#### `count(query?): Promise<number>`

Counts records by index.

### Cursor Operations

#### `openCursor(range?, direction?): Promise<AsyncCursorResult>`

Opens a cursor on the index.

#### `openKeyCursor(range?, direction?): Promise<AsyncCursorResult>`

Opens a key cursor on the index.

### Index Properties

- `name: string` - Index name
- `keyPath: string | string[]` - Index key path
- `unique: boolean` - Uniqueness constraint
- `multiEntry: boolean` - Multi-entry setting

## Type Definitions

### SchemaUpgradeCallback

```typescript
interface SchemaUpgradeCallback {
  (db: IDBDatabase): void;
}
```

Function called during database upgrades to define schema.

**Example:**
```typescript
const schema: SchemaUpgradeCallback = (db) => {
  if (!db.objectStoreNames.contains('users')) {
    const store = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    store.createIndex('email', 'email', { unique: true });
  }
};
```

### KeyPaths

```typescript
interface KeyPaths {
  [objectStoreName: string]: string;
}
```

Mapping of object store names to key paths for import operations.

**Example:**
```typescript
const keyPaths: KeyPaths = {
  'users': 'id',
  'posts': 'postId',
  'comments': 'commentId'
};
```

### CursorResult

```typescript
interface CursorResult<T = any> {
  key: IDBValidKey;
  value: T;
  primaryKey: IDBValidKey;
}
```

Single result from cursor iteration.

### AsyncCursorResult

```typescript
interface AsyncCursorResult<T = any> {
  request: IDBRequest<IDBCursor>;
  cursor: IDBCursor;
  [Symbol.asyncIterator](): AsyncGenerator<CursorResult<T>, void, unknown>;
}
```

Async iterable cursor result.

**Example:**
```typescript
const cursor = await store.openCursor();
for await (const record of cursor) {
  // record is CursorResult<T>
  console.log(record.key, record.value, record.primaryKey);
}
```

### AsyncProxy

```typescript
type AsyncProxy<T> = {
  [K in keyof T]: T[K] extends (...args: infer Args) => IDBRequest<infer R>
    ? R extends IDBCursor
      ? (...args: Args) => Promise<AsyncCursorResult>
      : (...args: Args) => Promise<R>
    : T[K] extends (...args: infer Args) => IDBIndex
      ? (...args: Args) => AsyncProxy<IDBIndex>
      : T[K];
};
```

Type that converts IDBObjectStore/IDBIndex methods to async versions.

## Error Types

Common IndexedDB errors you may encounter:

### ConstraintError
Thrown when a uniqueness constraint is violated.

```typescript
try {
  await store.add({ email: 'existing@example.com' });
} catch (error) {
  if (error.name === 'ConstraintError') {
    console.log('Email already exists');
  }
}
```

### NotFoundError
Thrown when a requested object is not found.

### QuotaExceededError
Thrown when storage quota is exceeded.

### TransactionInactiveError
Thrown when trying to use an inactive transaction.

### AbortError
Thrown when a transaction is aborted.

## IDBKeyRange Reference

Utility class for creating key ranges:

### Static Methods

#### `IDBKeyRange.only(value)`
Creates a range containing only the specified value.

#### `IDBKeyRange.lowerBound(lower, open?)`
Creates a range with a lower bound.

#### `IDBKeyRange.upperBound(upper, open?)`
Creates a range with an upper bound.

#### `IDBKeyRange.bound(lower, upper, lowerOpen?, upperOpen?)`
Creates a range with both bounds.

**Example:**
```typescript
// Exact match
const exact = IDBKeyRange.only(42);

// Greater than or equal to 10
const gte10 = IDBKeyRange.lowerBound(10);

// Greater than 10 (exclusive)
const gt10 = IDBKeyRange.lowerBound(10, true);

// Less than or equal to 100
const lte100 = IDBKeyRange.upperBound(100);

// Between 10 and 100 (inclusive)
const between = IDBKeyRange.bound(10, 100);

// Between 10 (exclusive) and 100 (inclusive)
const betweenEx = IDBKeyRange.bound(10, 100, true, false);
```

## Migration and Versioning

### Version Management

```typescript
// Version 1: Initial schema
const schemaV1 = (db: IDBDatabase) => {
  const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
  userStore.createIndex('email', 'email', { unique: true });
};

// Version 2: Add posts store
const schemaV2 = (db: IDBDatabase) => {
  // Check current version to apply incremental changes
  const transaction = db.transaction.objectStoreNames;
  
  if (!db.objectStoreNames.contains('users')) {
    // Apply V1 changes
    const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    userStore.createIndex('email', 'email', { unique: true });
  }
  
  if (!db.objectStoreNames.contains('posts')) {
    // V2 changes
    const postStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
    postStore.createIndex('userId', 'userId');
    postStore.createIndex('createdAt', 'createdAt');
  }
};

const dbAPI = new IndexedDBAsyncAPI('myapp', schemaV2, 2);
```

---

*This API reference provides complete documentation for all features. For usage examples and patterns, see the other wiki pages.*
