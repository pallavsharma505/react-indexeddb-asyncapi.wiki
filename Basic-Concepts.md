# Basic Concepts

Understanding the fundamental concepts behind IndexedDB and how React IndexedDB AsyncAPI modernizes them is crucial for effective usage. This guide covers the core principles and mental models you need.

## IndexedDB Fundamentals

### What is IndexedDB?

IndexedDB is a browser-based database that provides:
- **NoSQL storage** - Store JavaScript objects directly
- **Large capacity** - Much more storage than localStorage
- **Async operations** - Non-blocking database operations
- **Transactions** - ACID compliance for data integrity
- **Indexes** - Fast querying capabilities

### Traditional IndexedDB vs AsyncAPI

#### Traditional IndexedDB (Callback-based)
```javascript
// Traditional IndexedDB is verbose and callback-heavy
const request = indexedDB.open('mydb', 1);
request.onsuccess = function(event) {
  const db = event.target.result;
  const transaction = db.transaction(['users'], 'readwrite');
  const store = transaction.objectStore('users');
  const addRequest = store.add({ name: 'John', email: 'john@example.com' });
  
  addRequest.onsuccess = function() {
    console.log('User added successfully');
  };
  
  addRequest.onerror = function() {
    console.error('Failed to add user');
  };
};
```

#### React IndexedDB AsyncAPI (Modern Async)
```typescript
// Clean, modern async/await syntax
const dbAPI = new IndexedDBAsyncAPI('mydb', schema, 1);
await dbAPI.open();

const userStore = dbAPI.query('users');
await userStore.add({ name: 'John', email: 'john@example.com' });
console.log('User added successfully');
```

## Core Components

### 1. Database Instance

The database is your main entry point:

```typescript
interface IndexedDBAsyncAPI {
  readonly name: string;           // Database name
  readonly schema: SchemaUpgradeCallback; // Schema definition
  readonly version?: number;       // Database version
  db: IDBDatabase | null;         // Native IndexedDB instance
}
```

**Key Methods:**
- `open()` - Opens/creates the database
- `query()` - Gets an object store for operations
- `export()` - Exports database contents
- `import()` - Imports data into database
- `clear()` - Deletes entire database

### 2. Schema Definition

The schema function defines your database structure:

```typescript
const schema = (db: IDBDatabase) => {
  // Create object stores (like tables)
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', {
      keyPath: 'id',        // Primary key field
      autoIncrement: true   // Auto-generate IDs
    });
    
    // Create indexes for efficient queries
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('age', 'age');
    userStore.createIndex('name', 'name');
  }
  
  // Multiple stores in one database
  if (!db.objectStoreNames.contains('posts')) {
    const postStore = db.createObjectStore('posts', {
      keyPath: 'id',
      autoIncrement: true
    });
    
    postStore.createIndex('userId', 'userId'); // Foreign key-like
    postStore.createIndex('createdAt', 'createdAt');
  }
};
```

### 3. Object Stores

Object stores are like tables in SQL databases:

```typescript
// Different key strategies
const schema = (db: IDBDatabase) => {
  // Auto-incrementing integer keys
  db.createObjectStore('users', { 
    keyPath: 'id', 
    autoIncrement: true 
  });
  
  // String keys
  db.createObjectStore('settings', { 
    keyPath: 'key' 
  });
  
  // External keys (no keyPath)
  db.createObjectStore('logs');
};

// Usage examples
const userStore = dbAPI.query('users');
await userStore.add({ name: 'John' }); // ID auto-generated

const settingsStore = dbAPI.query('settings');
await settingsStore.add({ key: 'theme', value: 'dark' }); // 'theme' is the key

const logStore = dbAPI.query('logs');
await logStore.add(logData, Date.now()); // External key provided
```

### 4. Indexes

Indexes enable efficient querying on non-key fields:

```typescript
const schema = (db: IDBDatabase) => {
  const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
  
  // Simple index
  userStore.createIndex('email', 'email', { unique: true });
  
  // Compound index (array of fields)
  userStore.createIndex('fullName', ['firstName', 'lastName']);
  
  // Non-unique index
  userStore.createIndex('age', 'age', { unique: false });
  
  // Multientry index (for array values)
  userStore.createIndex('tags', 'tags', { multiEntry: true });
};

// Querying with indexes
const userStore = dbAPI.query('users');

// Query by email
const userByEmail = await userStore.index('email').get('john@example.com');

// Query by age range
const youngUsers = await userStore.index('age').getAll(IDBKeyRange.upperBound(30));

// Query by compound key
const user = await userStore.index('fullName').get(['John', 'Doe']);
```

## Async Patterns

### Promise-Based Operations

Every operation returns a Promise:

```typescript
// Single operation
const user = await userStore.get(123);

// Chained operations
const userId = await userStore.add(userData);
const savedUser = await userStore.get(userId);
console.log('Saved:', savedUser);

// Error handling
try {
  await userStore.add(invalidData);
} catch (error) {
  console.error('Failed to save:', error);
}
```

### Async Iterators for Cursors

Cursors provide efficient data iteration:

```typescript
const userStore = dbAPI.query('users');
const cursor = await userStore.openCursor();

// Iterate through all records
for await (const record of cursor) {
  console.log(`User ${record.key}:`, record.value);
  
  // Process record
  if (record.value.age > 65) {
    // Perform operations on senior users
  }
}

// Iterate with filtering
const cursorWithRange = await userStore.openCursor(
  IDBKeyRange.bound(100, 200) // IDs between 100-200
);

for await (const record of cursorWithRange) {
  console.log('Record in range:', record.value);
}
```

## Transaction Management

### Automatic Transactions

The library automatically manages transactions:

```typescript
// Each query() call creates a new transaction
const userStore = dbAPI.query('users', 'readwrite'); // Default mode

// Read-only for better performance
const readOnlyStore = dbAPI.query('users', 'readonly');
const users = await readOnlyStore.getAll();

// Custom transaction handlers
const store = dbAPI.query('users', 'readwrite',
  (event) => console.log('Transaction completed'),
  (event) => console.error('Transaction failed')
);
```

### Transaction Scope

Operations within the same store share a transaction:

```typescript
const userStore = dbAPI.query('users');

// These operations share the same transaction
const userId1 = await userStore.add(user1);
const userId2 = await userStore.add(user2);
await userStore.put({ id: userId1, name: 'Updated Name' });

// New query = new transaction
const anotherStore = dbAPI.query('users');
await anotherStore.delete(userId2);
```

## Data Types and Serialization

### Supported Data Types

IndexedDB natively supports:

```typescript
// Primitive types
await store.add({
  string: 'Hello',
  number: 42,
  boolean: true,
  null: null,
  undefined: undefined // Note: becomes null in storage
});

// Objects and arrays
await store.add({
  object: { nested: 'value' },
  array: [1, 2, 3],
  date: new Date(),
  regexp: /pattern/g, // Note: loses regex functionality
  file: new File(['content'], 'file.txt') // Blob storage
});

// Not supported (will throw or be corrupted)
// functions, symbols, Map, Set, etc.
```

### Best Practices for Data Storage

```typescript
// Good: Store serializable data
interface User {
  id?: number;
  name: string;
  email: string;
  createdAt: Date;
  preferences: {
    theme: 'light' | 'dark';
    notifications: boolean;
  };
}

// Handle non-serializable data
const userData = {
  name: 'John',
  email: 'john@example.com',
  createdAt: new Date(),
  preferences: {
    theme: 'dark' as const,
    notifications: true
  }
  // Don't store: functions, class instances, etc.
};

await userStore.add(userData);
```

## Key Ranges and Filtering

### IDBKeyRange for Efficient Queries

```typescript
// All records
const allUsers = await userStore.getAll();

// Single value
const specificUser = await userStore.get(123);

// Range queries
const recentUsers = await userStore.getAll(
  IDBKeyRange.lowerBound(1000) // IDs >= 1000
);

const userRange = await userStore.getAll(
  IDBKeyRange.bound(100, 200, false, true) // 100 <= ID < 200
);

// Index ranges
const youngUsers = await userStore.index('age').getAll(
  IDBKeyRange.upperBound(30) // age <= 30
);

// Multiple specific values (not direct range support)
const specificAges = await userStore.index('age').getAll(25);
```

### Advanced Range Patterns

```typescript
// Date ranges
const lastWeek = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
const recentPosts = await postStore.index('createdAt').getAll(
  IDBKeyRange.lowerBound(lastWeek)
);

// String ranges (alphabetical)
const namesAtoM = await userStore.index('name').getAll(
  IDBKeyRange.bound('A', 'M\uffff') // Includes all names starting A-M
);

// Compound key ranges
const userPosts = await postStore.index('userIdAndDate').getAll(
  IDBKeyRange.bound([userId, startDate], [userId, endDate])
);
```

## Performance Considerations

### Efficient Patterns

```typescript
// Good: Use indexes for filtering
const activeUsers = await userStore.index('isActive').getAll(true);

// Bad: Get all and filter in JavaScript
const allUsers = await userStore.getAll();
const activeUsers = allUsers.filter(user => user.isActive);

// Good: Use key ranges
const recentUsers = await userStore.getAll(IDBKeyRange.lowerBound(1000));

// Good: Limit results
const topUsers = await userStore.getAll(undefined, 10);

// Good: Use cursors for large datasets
const cursor = await userStore.openCursor();
for await (const record of cursor) {
  // Process one at a time, memory efficient
}
```

### Memory Management

```typescript
// For large datasets, use cursors instead of getAll()
const processLargeDataset = async () => {
  const cursor = await userStore.openCursor();
  
  for await (const record of cursor) {
    await processUser(record.value);
    
    // Memory is freed after each iteration
    // Only current record is in memory
  }
};

// Batch operations for efficiency
const batchInsert = async (users: User[]) => {
  const userStore = dbAPI.query('users');
  
  // All operations share the same transaction
  const promises = users.map(user => userStore.add(user));
  await Promise.all(promises);
};
```

## Error Handling Patterns

### Common Error Types

```typescript
try {
  await userStore.add(userData);
} catch (error) {
  if (error.name === 'ConstraintError') {
    // Unique constraint violation (duplicate email, etc.)
    console.log('User already exists');
  } else if (error.name === 'TransactionInactiveError') {
    // Transaction already completed
    console.log('Transaction expired');
  } else if (error.name === 'QuotaExceededError') {
    // Storage quota exceeded
    console.log('Not enough storage space');
  } else {
    // Other errors
    console.error('Database error:', error);
  }
}
```

### Robust Error Handling

```typescript
const safeOperation = async (operation: () => Promise<any>, retries = 3) => {
  for (let i = 0; i < retries; i++) {
    try {
      return await operation();
    } catch (error) {
      console.warn(`Attempt ${i + 1} failed:`, error);
      
      if (i === retries - 1) throw error; // Last attempt
      
      // Wait before retry
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
};

// Usage
const result = await safeOperation(async () => {
  const userStore = dbAPI.query('users');
  return await userStore.add(userData);
});
```

## Next Steps

Now that you understand the basic concepts:

- Explore [Database Operations](Database-Operations) for database management
- Learn [CRUD Operations](CRUD-Operations) for data manipulation
- Master [Querying Data](Querying-Data) for advanced queries
- Study [Transaction Management](Transaction-Management) for complex operations

---

*Understanding these concepts will help you build more efficient and reliable applications with IndexedDB AsyncAPI.*
