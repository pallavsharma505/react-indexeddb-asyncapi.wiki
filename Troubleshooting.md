# Troubleshooting

Common issues and solutions when working with React IndexedDB AsyncAPI. This guide helps you diagnose and fix problems quickly.

## Common Error Messages

### "Database not opened. Call open() first."

**Cause:** Trying to perform database operations before calling `open()`.

**Solution:**
```typescript
const dbAPI = new IndexedDBAsyncAPI('mydb', schema, 1);

// ❌ Wrong - database not opened
// const store = dbAPI.query('users');

// ✅ Correct - open database first
await dbAPI.open();
const store = dbAPI.query('users');
```

**React Hook Pattern:**
```typescript
const [dbAPI, setDbAPI] = useState<IndexedDBAsyncAPI | null>(null);

useEffect(() => {
  const initDB = async () => {
    const db = new IndexedDBAsyncAPI('mydb', schema, 1);
    await db.open();
    setDbAPI(db);
  };
  
  initDB();
}, []);

// Only use dbAPI when it's available
if (dbAPI) {
  const store = dbAPI.query('users');
  // ... perform operations
}
```

### "ConstraintError: Key already exists in the object store"

**Cause:** Trying to add a record with a key that already exists.

**Solutions:**

**1. Use `put()` instead of `add()` for upserts:**
```typescript
// ❌ Fails if user with ID 123 exists
await store.add({ id: 123, name: 'John' });

// ✅ Works for both new and existing records
await store.put({ id: 123, name: 'John' });
```

**2. Check existence before adding:**
```typescript
const existingUser = await store.get(123);
if (!existingUser) {
  await store.add({ id: 123, name: 'John' });
} else {
  // Handle existing user case
  console.log('User already exists');
}
```

**3. Handle unique index violations:**
```typescript
try {
  await store.add({ email: 'john@example.com', name: 'John' });
} catch (error) {
  if (error.name === 'ConstraintError') {
    console.log('Email already exists');
    // Show user-friendly error message
  } else {
    throw error; // Re-throw unexpected errors
  }
}
```

### "TransactionInactiveError: A request was placed against a transaction which is currently not active"

**Cause:** Trying to use a transaction that has already completed or been aborted.

**Common Scenarios and Solutions:**

**1. Mixing async operations incorrectly:**
```typescript
// ❌ Wrong - transaction may complete between operations
const store = dbAPI.query('users');
await someAsyncOperation(); // This might take time
await store.add(userData); // Transaction might be inactive

// ✅ Correct - group related operations
const store = dbAPI.query('users');
const results = await Promise.all([
  store.add(user1),
  store.add(user2),
  store.add(user3)
]);
```

**2. Reusing store references:**
```typescript
// ❌ Wrong - reusing store across different operations
const store = dbAPI.query('users');
await store.add(user1);
// ... later in code
await store.add(user2); // May fail if transaction completed

// ✅ Correct - create new transaction for separate operations
const store1 = dbAPI.query('users');
await store1.add(user1);

const store2 = dbAPI.query('users');
await store2.add(user2);
```

### "QuotaExceededError: The operation failed because there was not enough remaining storage space"

**Cause:** Browser storage quota exceeded.

**Solutions:**

**1. Check available storage:**
```typescript
const checkStorageQuota = async () => {
  if ('storage' in navigator && 'estimate' in navigator.storage) {
    const estimate = await navigator.storage.estimate();
    const used = estimate.usage || 0;
    const quota = estimate.quota || 0;
    const available = quota - used;
    
    console.log(`Storage used: ${(used / 1024 / 1024).toFixed(2)} MB`);
    console.log(`Storage available: ${(available / 1024 / 1024).toFixed(2)} MB`);
    
    return { used, quota, available };
  }
  
  return null;
};
```

**2. Implement storage cleanup:**
```typescript
const cleanupOldData = async () => {
  const store = dbAPI.query('logs');
  const oneMonthAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);
  
  const cursor = await store.index('createdAt').openCursor(
    IDBKeyRange.upperBound(oneMonthAgo)
  );
  
  for await (const record of cursor) {
    await store.delete(record.key);
  }
};
```

**3. Request persistent storage:**
```typescript
const requestPersistentStorage = async () => {
  if ('storage' in navigator && 'persist' in navigator.storage) {
    const granted = await navigator.storage.persist();
    console.log('Persistent storage granted:', granted);
    return granted;
  }
  return false;
};
```

### "NotFoundError" or Operations on Non-existent Objects

**Cause:** Trying to access object stores or indexes that don't exist.

**Solutions:**

**1. Check object store existence:**
```typescript
const schema = (db: IDBDatabase) => {
  // Always check before creating
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    userStore.createIndex('email', 'email', { unique: true });
  }
};
```

**2. Validate store names:**
```typescript
const safeQuery = (storeName: string) => {
  if (!dbAPI.db) {
    throw new Error('Database not opened');
  }
  
  if (!dbAPI.db.objectStoreNames.contains(storeName)) {
    throw new Error(`Object store '${storeName}' does not exist`);
  }
  
  return dbAPI.query(storeName);
};
```

## Browser Compatibility Issues

### IndexedDB Not Supported

**Detection:**
```typescript
const checkIndexedDBSupport = () => {
  if (!('indexedDB' in window)) {
    console.error('IndexedDB is not supported');
    return false;
  }
  
  if (!('IDBKeyRange' in window)) {
    console.error('IDBKeyRange is not supported');
    return false;
  }
  
  return true;
};
```

**Fallback Implementation:**
```typescript
class StorageFallback {
  private data = new Map();
  
  async add(key: string, value: any) {
    this.data.set(key, value);
    localStorage.setItem('fallback_data', JSON.stringify([...this.data]));
  }
  
  async get(key: string) {
    return this.data.get(key);
  }
  
  async getAll() {
    return [...this.data.values()];
  }
  
  // ... other methods
}

const createStorage = async () => {
  if (checkIndexedDBSupport()) {
    const dbAPI = new IndexedDBAsyncAPI('mydb', schema, 1);
    await dbAPI.open();
    return dbAPI;
  } else {
    console.warn('Using localStorage fallback');
    return new StorageFallback();
  }
};
```

### Safari Private Mode Issues

**Detection and Handling:**
```typescript
const checkPrivateMode = async () => {
  try {
    const testDB = indexedDB.open('test');
    return new Promise((resolve) => {
      testDB.onsuccess = () => resolve(false);
      testDB.onerror = () => resolve(true);
    });
  } catch {
    return true;
  }
};

const initializeWithPrivateModeCheck = async () => {
  const isPrivate = await checkPrivateMode();
  
  if (isPrivate) {
    console.warn('Private mode detected, using session storage');
    // Use sessionStorage or memory-based storage
    return new SessionStorageFallback();
  }
  
  const dbAPI = new IndexedDBAsyncAPI('mydb', schema, 1);
  await dbAPI.open();
  return dbAPI;
};
```

## Performance Issues

### Slow Query Performance

**Problem:** Queries taking too long to execute.

**Solutions:**

**1. Use indexes for filtering:**
```typescript
// ❌ Slow - gets all records then filters in JavaScript
const allUsers = await store.getAll();
const activeUsers = allUsers.filter(user => user.isActive);

// ✅ Fast - uses index to filter in database
const activeUsers = await store.index('isActive').getAll(true);
```

**2. Use key ranges instead of full scans:**
```typescript
// ❌ Slow - scans all records
const cursor = await store.openCursor();
const recentUsers = [];
for await (const record of cursor) {
  if (record.value.createdAt > lastWeek) {
    recentUsers.push(record.value);
  }
}

// ✅ Fast - uses index with key range
const recentUsers = await store.index('createdAt').getAll(
  IDBKeyRange.lowerBound(lastWeek)
);
```

**3. Limit result sets:**
```typescript
// Get only what you need
const first10Users = await store.getAll(undefined, 10);

// Use cursors for large datasets
const processLargeDataset = async () => {
  const cursor = await store.openCursor();
  
  for await (const record of cursor) {
    await processRecord(record.value);
    // Only one record in memory at a time
  }
};
```

### Memory Issues with Large Datasets

**Problem:** Application running out of memory when processing large amounts of data.

**Solutions:**

**1. Use cursors instead of getAll():**
```typescript
// ❌ Memory intensive - loads all data at once
const allRecords = await store.getAll();
allRecords.forEach(processRecord);

// ✅ Memory efficient - processes one record at a time
const cursor = await store.openCursor();
for await (const record of cursor) {
  processRecord(record.value);
}
```

**2. Implement batching:**
```typescript
const processBatch = async (batchSize = 100) => {
  const cursor = await store.openCursor();
  let batch = [];
  
  for await (const record of cursor) {
    batch.push(record.value);
    
    if (batch.length >= batchSize) {
      await processBatchData(batch);
      batch = []; // Clear batch to free memory
    }
  }
  
  // Process remaining items
  if (batch.length > 0) {
    await processBatchData(batch);
  }
};
```

## Development and Testing Issues

### Testing with Fake IndexedDB

**Setup for Jest:**
```bash
npm install --save-dev fake-indexeddb
```

```javascript
// jest.config.js
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.js']
};
```

```javascript
// src/setupTests.js
require('fake-indexeddb/auto');
```

**Test Example:**
```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

describe('Database Tests', () => {
  let dbAPI: IndexedDBAsyncAPI;

  beforeEach(async () => {
    const schema = (db: IDBDatabase) => {
      if (!db.objectStoreNames.contains('users')) {
        db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
      }
    };

    dbAPI = new IndexedDBAsyncAPI('test-db', schema, 1);
    await dbAPI.open();
  });

  afterEach(async () => {
    await dbAPI.clear();
  });

  test('should add and retrieve user', async () => {
    const store = dbAPI.query('users');
    const userId = await store.add({ name: 'John', email: 'john@example.com' });
    const user = await store.get(userId);
    
    expect(user.name).toBe('John');
    expect(user.email).toBe('john@example.com');
  });
});
```

### React Testing Issues

**Problem:** Tests failing due to async database operations.

**Solution - Custom Hook Testing:**
```typescript
import { renderHook, waitFor } from '@testing-library/react';
import { useIndexedDB } from './useIndexedDB';

test('useIndexedDB hook', async () => {
  const { result } = renderHook(() => useIndexedDB('test-db', schema, 1));

  // Wait for database to initialize
  await waitFor(() => {
    expect(result.current.isReady).toBe(true);
  });

  expect(result.current.db).toBeTruthy();
});
```

**Component Testing:**
```typescript
import { render, screen, waitFor } from '@testing-library/react';
import { UserList } from './UserList';

test('renders user list', async () => {
  render(<UserList />);

  // Wait for database operations to complete
  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
});
```

## Type Safety Issues

### TypeScript Errors with AsyncProxy

**Problem:** TypeScript complaining about AsyncProxy types.

**Solutions:**

**1. Explicit type assertions:**
```typescript
const store = dbAPI.query('users') as any;
const user = await store.get(123);
```

**2. Custom type definitions:**
```typescript
interface TypedStore {
  add(user: User): Promise<number>;
  get(id: number): Promise<User | undefined>;
  getAll(): Promise<User[]>;
  put(user: User): Promise<number>;
  delete(id: number): Promise<void>;
}

const getTypedStore = (): TypedStore => {
  return dbAPI.query('users') as any;
};

const store = getTypedStore();
```

**3. Wrapper functions:**
```typescript
class TypedUserStore {
  private store = dbAPI.query('users');

  async addUser(user: Omit<User, 'id'>): Promise<number> {
    return await (this.store as any).add(user);
  }

  async getUser(id: number): Promise<User | undefined> {
    return await (this.store as any).get(id);
  }

  // ... other methods
}
```

## Debugging Tips

### Enable Detailed Logging

```typescript
class DebuggingWrapper {
  constructor(private dbAPI: IndexedDBAsyncAPI) {}

  query(storeName: string, mode?: IDBTransactionMode) {
    console.log(`Creating transaction for store: ${storeName}, mode: ${mode}`);
    const store = this.dbAPI.query(storeName, mode);
    
    return new Proxy(store, {
      get(target, prop) {
        const value = (target as any)[prop];
        
        if (typeof value === 'function') {
          return async (...args: any[]) => {
            console.log(`Calling ${String(prop)} with args:`, args);
            try {
              const result = await value.apply(target, args);
              console.log(`${String(prop)} result:`, result);
              return result;
            } catch (error) {
              console.error(`${String(prop)} error:`, error);
              throw error;
            }
          };
        }
        
        return value;
      }
    });
  }
}

const debugDB = new DebuggingWrapper(dbAPI);
const store = debugDB.query('users');
```

### Browser DevTools Inspection

```typescript
// Add this to window for debugging in DevTools
(window as any).debugDB = {
  dbAPI,
  inspectDatabase: async () => {
    if (!dbAPI.db) return 'Database not opened';
    
    const stores = [...dbAPI.db.objectStoreNames];
    const data: any = {};
    
    for (const storeName of stores) {
      const store = dbAPI.query(storeName, 'readonly');
      data[storeName] = await (store as any).getAll();
    }
    
    return data;
  }
};

// Usage in DevTools Console:
// await debugDB.inspectDatabase()
```

### Performance Monitoring

```typescript
class PerformanceMonitor {
  private static times = new Map<string, number>();

  static startTimer(operation: string) {
    this.times.set(operation, performance.now());
  }

  static endTimer(operation: string) {
    const start = this.times.get(operation);
    if (start) {
      const duration = performance.now() - start;
      console.log(`${operation} took ${duration.toFixed(2)}ms`);
      this.times.delete(operation);
    }
  }

  static async measure<T>(operation: string, fn: () => Promise<T>): Promise<T> {
    this.startTimer(operation);
    try {
      return await fn();
    } finally {
      this.endTimer(operation);
    }
  }
}

// Usage
const users = await PerformanceMonitor.measure('Get All Users', async () => {
  const store = dbAPI.query('users', 'readonly');
  return await (store as any).getAll();
});
```

## Getting Help

### Information to Include in Bug Reports

When reporting issues, include:

1. **Environment details:**
   - Browser and version
   - Operating system
   - Library version

2. **Code snippets:**
   - Database schema
   - Operation that's failing
   - Complete error message

3. **Reproduction steps:**
   - Minimal code to reproduce the issue
   - Expected vs actual behavior

4. **Data context:**
   - Size of database
   - Number of records
   - Complexity of schema

### Useful Debug Information

```typescript
const getDebugInfo = async () => {
  const info: any = {
    browserSupport: {
      indexedDB: 'indexedDB' in window,
      IDBKeyRange: 'IDBKeyRange' in window,
      promises: 'Promise' in window,
      asyncAwait: true // If this code runs, async/await is supported
    },
    database: {
      name: dbAPI.name,
      version: dbAPI.version,
      isOpen: !!dbAPI.db
    }
  };

  if (dbAPI.db) {
    info.database.objectStores = [...dbAPI.db.objectStoreNames];
  }

  if ('storage' in navigator && 'estimate' in navigator.storage) {
    info.storage = await navigator.storage.estimate();
  }

  return info;
};
```

Remember: Most issues can be resolved by carefully reading error messages and understanding the async nature of IndexedDB operations. When in doubt, ensure proper error handling and transaction management.

---

*For more specific help, check the [API Reference](API-Reference) or explore [Complete Examples](Complete-Examples) for working patterns.*
