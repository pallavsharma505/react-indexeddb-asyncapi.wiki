# Migration Guide

This guide helps you migrate from other IndexedDB libraries to React IndexedDB AsyncAPI, or upgrade between versions of this library.

## Table of Contents
- [From Native IndexedDB](#from-native-indexeddb)
- [From Dexie.js](#from-dexiejs)
- [From localForage](#from-localforage)
- [From idb](#from-idb)
- [Version Upgrades](#version-upgrades)
- [Common Migration Patterns](#common-migration-patterns)
- [Troubleshooting Migration](#troubleshooting-migration)

## From Native IndexedDB

### Key Differences

| Native IndexedDB | React IndexedDB AsyncAPI |
|------------------|---------------------------|
| Callback-based | Promise/async-await based |
| Manual transaction handling | Automatic transaction management |
| Complex cursor iteration | Simple async generators |
| Manual error handling | Structured error handling |

### Migration Steps

#### 1. Replace Database Opening

**Before (Native IndexedDB):**
```javascript
const request = indexedDB.open('myDB', 1);
request.onsuccess = (event) => {
  const db = event.target.result;
  // Use database
};
request.onerror = (event) => {
  console.error('Database error:', event.target.error);
};
```

**After (AsyncAPI):**
```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI();
try {
  await db.openDatabase('myDB', 1, {
    stores: [
      {
        name: 'store1',
        keyPath: 'id',
        autoIncrement: true
      }
    ]
  });
} catch (error) {
  console.error('Database error:', error);
}
```

#### 2. Replace CRUD Operations

**Before (Native IndexedDB):**
```javascript
const transaction = db.transaction(['store1'], 'readwrite');
const store = transaction.objectStore('store1');
const request = store.add({ name: 'John' });
request.onsuccess = () => {
  console.log('Data added');
};
```

**After (AsyncAPI):**
```typescript
try {
  const key = await db.addData('store1', { name: 'John' });
  console.log('Data added with key:', key);
} catch (error) {
  console.error('Add error:', error);
}
```

#### 3. Replace Cursor Iteration

**Before (Native IndexedDB):**
```javascript
const transaction = db.transaction(['store1'], 'readonly');
const store = transaction.objectStore('store1');
const request = store.openCursor();
request.onsuccess = (event) => {
  const cursor = event.target.result;
  if (cursor) {
    console.log(cursor.value);
    cursor.continue();
  }
};
```

**After (AsyncAPI):**
```typescript
for await (const item of db.iterateData('store1')) {
  console.log(item);
}
```

## From Dexie.js

### Key Differences

| Dexie.js | React IndexedDB AsyncAPI |
|----------|---------------------------|
| Table-based API | Store-based API |
| Built-in schema declaration | Schema object |
| Collection queries | Index-based queries |
| Built-in React hooks | Separate React integration |

### Migration Steps

#### 1. Replace Database Declaration

**Before (Dexie):**
```javascript
import Dexie from 'dexie';

class MyDatabase extends Dexie {
  constructor() {
    super('MyDatabase');
    this.version(1).stores({
      users: '++id, name, email',
      posts: '++id, title, userId'
    });
  }
}

const db = new MyDatabase();
```

**After (AsyncAPI):**
```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI();
await db.openDatabase('MyDatabase', 1, {
  stores: [
    {
      name: 'users',
      keyPath: 'id',
      autoIncrement: true,
      indexes: [
        { name: 'name', keyPath: 'name' },
        { name: 'email', keyPath: 'email', unique: true }
      ]
    },
    {
      name: 'posts',
      keyPath: 'id',
      autoIncrement: true,
      indexes: [
        { name: 'title', keyPath: 'title' },
        { name: 'userId', keyPath: 'userId' }
      ]
    }
  ]
});
```

#### 2. Replace CRUD Operations

**Before (Dexie):**
```javascript
// Add
await db.users.add({ name: 'John', email: 'john@example.com' });

// Get
const user = await db.users.get(1);

// Update
await db.users.update(1, { name: 'John Doe' });

// Delete
await db.users.delete(1);
```

**After (AsyncAPI):**
```typescript
// Add
await db.addData('users', { name: 'John', email: 'john@example.com' });

// Get
const user = await db.getData('users', 1);

// Update
await db.updateData('users', { id: 1, name: 'John Doe', email: 'john@example.com' });

// Delete
await db.deleteData('users', 1);
```

#### 3. Replace Query Operations

**Before (Dexie):**
```javascript
// Get all
const users = await db.users.toArray();

// Filter
const activeUsers = await db.users.where('active').equals(1).toArray();

// Order and limit
const recentUsers = await db.users.orderBy('createdAt').reverse().limit(10).toArray();
```

**After (AsyncAPI):**
```typescript
// Get all
const users = await db.getAllData('users');

// Filter by index
const activeUsers = await db.getDataByIndex('users', 'active', 1);

// Complex queries with filtering
const recentUsers = await db.searchData('users', {
  index: 'createdAt',
  direction: 'prev',
  limit: 10
});
```

## From localForage

### Key Differences

| localForage | React IndexedDB AsyncAPI |
|-------------|---------------------------|
| Key-value store | Full IndexedDB features |
| Simple API | Rich query capabilities |
| Single store | Multiple stores |
| No indexing | Full indexing support |

### Migration Steps

#### 1. Replace Configuration

**Before (localForage):**
```javascript
import localforage from 'localforage';

localforage.config({
  name: 'myApp',
  storeName: 'keyvaluepairs'
});
```

**After (AsyncAPI):**
```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI();
await db.openDatabase('myApp', 1, {
  stores: [
    {
      name: 'keyvaluepairs',
      keyPath: 'key'
    }
  ]
});
```

#### 2. Replace Operations

**Before (localForage):**
```javascript
// Set
await localforage.setItem('key', value);

// Get
const value = await localforage.getItem('key');

// Remove
await localforage.removeItem('key');

// Clear
await localforage.clear();
```

**After (AsyncAPI):**
```typescript
// Set
await db.addData('keyvaluepairs', { key: 'key', value: value });

// Get
const item = await db.getData('keyvaluepairs', 'key');
const value = item?.value;

// Remove
await db.deleteData('keyvaluepairs', 'key');

// Clear
const proxy = await db.getStore('keyvaluepairs');
await proxy.clear();
```

## From idb

### Key Differences

| idb | React IndexedDB AsyncAPI |
|-----|---------------------------|
| Thin wrapper | Feature-rich API |
| Manual schema management | Structured schema |
| Basic promise support | Advanced async patterns |
| No built-in utilities | Export/import, cursors |

### Migration Steps

**Before (idb):**
```javascript
import { openDB } from 'idb';

const db = await openDB('myDB', 1, {
  upgrade(db) {
    db.createObjectStore('store1', { keyPath: 'id' });
  }
});

const tx = db.transaction('store1', 'readwrite');
await tx.store.add({ id: 1, name: 'John' });
await tx.done;
```

**After (AsyncAPI):**
```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI();
await db.openDatabase('myDB', 1, {
  stores: [
    {
      name: 'store1',
      keyPath: 'id'
    }
  ]
});

await db.addData('store1', { id: 1, name: 'John' });
```

## Version Upgrades

### From v1.x to v2.x

#### Breaking Changes
1. **Schema Definition**: Schema format changed to object-based
2. **Error Handling**: New structured error types
3. **Export Format**: Export format updated for better compatibility

#### Migration Steps

**Update Schema Definition:**
```typescript
// v1.x
await db.openDatabase('myDB', 1, [
  'store1',
  'store2'
]);

// v2.x
await db.openDatabase('myDB', 1, {
  stores: [
    { name: 'store1', keyPath: 'id' },
    { name: 'store2', keyPath: 'id' }
  ]
});
```

**Update Error Handling:**
```typescript
// v1.x
try {
  await db.addData('store1', data);
} catch (error) {
  console.error(error.message);
}

// v2.x
try {
  await db.addData('store1', data);
} catch (error) {
  if (error instanceof IndexedDBError) {
    console.error(`${error.code}: ${error.message}`);
  }
}
```

## Common Migration Patterns

### 1. Batch Operations

Convert individual operations to batch operations for better performance:

```typescript
// Instead of multiple individual operations
for (const item of items) {
  await db.addData('store1', item);
}

// Use batch operations
await db.addBulkData('store1', items);
```

### 2. Transaction Scoping

Use transaction scoping for related operations:

```typescript
// Instead of separate operations
await db.addData('users', user);
await db.addData('profiles', profile);

// Use transactions
await db.executeTransaction(['users', 'profiles'], 'readwrite', async (stores) => {
  await stores.users.add(user);
  await stores.profiles.add(profile);
});
```

### 3. Index-Based Queries

Replace manual filtering with index-based queries:

```typescript
// Instead of filtering all data
const allUsers = await db.getAllData('users');
const activeUsers = allUsers.filter(user => user.active);

// Use index queries
const activeUsers = await db.getDataByIndex('users', 'active', true);
```

## Troubleshooting Migration

### Common Issues

#### 1. Schema Mismatch
**Problem**: Existing database schema doesn't match new schema definition.

**Solution**: Use database versioning and upgrade callbacks:
```typescript
await db.upgradeDatabase(2, (db, transaction, oldVersion, newVersion) => {
  if (oldVersion < 2) {
    // Add new indexes or stores
    const store = transaction.objectStore('users');
    store.createIndex('email', 'email', { unique: true });
  }
});
```

#### 2. Data Format Changes
**Problem**: Existing data format incompatible with new operations.

**Solution**: Migrate data during upgrade:
```typescript
await db.upgradeDatabase(2, async (db, transaction) => {
  const store = transaction.objectStore('users');
  const cursor = store.openCursor();
  
  cursor.onsuccess = (event) => {
    const cursor = event.target.result;
    if (cursor) {
      const user = cursor.value;
      // Transform data format
      user.fullName = `${user.firstName} ${user.lastName}`;
      cursor.update(user);
      cursor.continue();
    }
  };
});
```

#### 3. Performance Issues
**Problem**: Migration from simple key-value to complex queries is slow.

**Solution**: 
- Add appropriate indexes
- Use batch operations
- Implement progressive migration

```typescript
// Add indexes for better query performance
const schema = {
  stores: [
    {
      name: 'users',
      keyPath: 'id',
      indexes: [
        { name: 'email', keyPath: 'email', unique: true },
        { name: 'active', keyPath: 'active' },
        { name: 'createdAt', keyPath: 'createdAt' }
      ]
    }
  ]
};
```

### Migration Checklist

- [ ] Update schema definition format
- [ ] Replace callback-based operations with async/await
- [ ] Update error handling patterns
- [ ] Add appropriate indexes for query performance
- [ ] Convert to batch operations where applicable
- [ ] Test with existing data
- [ ] Update TypeScript types if using TypeScript
- [ ] Review and update React integration patterns

---

For additional help with migration, see:
- [API Reference](API-Reference) - Complete API documentation
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [TypeScript Guide](TypeScript-Guide) - Type-safe migration patterns

*Last updated: July 6, 2025*
