# Database Operations

Comprehensive guide to database management operations with React IndexedDB AsyncAPI. Learn how to create, open, configure, and manage IndexedDB databases effectively.

## Database Creation and Opening

### Basic Database Setup

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

// Define your database schema
const schema = (db: IDBDatabase) => {
  // Create object stores during database creation/upgrade
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('name', 'name');
    userStore.createIndex('isActive', 'isActive');
  }
};

// Create and open database
const dbAPI = new IndexedDBAsyncAPI('my-app-db', schema, 1);
await dbAPI.open();

console.log('Database opened successfully');
console.log('Database name:', dbAPI.name);
console.log('Database version:', dbAPI.version);
```

### Database Versioning

Version your database to handle schema changes over time:

```typescript
// Version 1: Initial schema
const schemaV1 = (db: IDBDatabase) => {
  const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
  userStore.createIndex('email', 'email', { unique: true });
};

// Version 2: Add posts store
const schemaV2 = (db: IDBDatabase) => {
  // Handle incremental upgrades
  if (!db.objectStoreNames.contains('users')) {
    // Apply V1 changes if needed
    const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    userStore.createIndex('email', 'email', { unique: true });
  }
  
  // V2 additions
  if (!db.objectStoreNames.contains('posts')) {
    const postStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
    postStore.createIndex('userId', 'userId');
    postStore.createIndex('createdAt', 'createdAt');
  }
};

// Version 3: Add new indexes
const schemaV3 = (db: IDBDatabase) => {
  // Previous version handling
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    userStore.createIndex('email', 'email', { unique: true });
  }
  
  if (!db.objectStoreNames.contains('posts')) {
    const postStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
    postStore.createIndex('userId', 'userId');
    postStore.createIndex('createdAt', 'createdAt');
  }
  
  // V3 additions - add new index to existing store
  const transaction = db.transaction(['posts'], 'versionchange');
  const postStore = transaction.objectStore('posts');
  
  if (!postStore.indexNames.contains('status')) {
    postStore.createIndex('status', 'status');
  }
};

// Use latest version
const dbAPI = new IndexedDBAsyncAPI('my-app-db', schemaV3, 3);
```

## Schema Design Patterns

### Object Store Configuration

```typescript
const comprehensiveSchema = (db: IDBDatabase) => {
  // Auto-incrementing primary key
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    
    // Simple indexes
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('username', 'username', { unique: true });
    userStore.createIndex('age', 'age');
    userStore.createIndex('isActive', 'isActive');
    
    // Compound indexes for complex queries
    userStore.createIndex('nameAge', ['name', 'age']);
    userStore.createIndex('activeRole', ['isActive', 'role']);
  }

  // String primary key
  if (!db.objectStoreNames.contains('settings')) {
    const settingsStore = db.createObjectStore('settings', { 
      keyPath: 'key' // String key like 'theme', 'language', etc.
    });
  }

  // External key (no keyPath)
  if (!db.objectStoreNames.contains('logs')) {
    const logStore = db.createObjectStore('logs'); // Keys provided externally
    logStore.createIndex('timestamp', 'timestamp');
    logStore.createIndex('level', 'level');
    logStore.createIndex('source', 'source');
  }

  // Complex data with multiple indexes
  if (!db.objectStoreNames.contains('products')) {
    const productStore = db.createObjectStore('products', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    
    productStore.createIndex('sku', 'sku', { unique: true });
    productStore.createIndex('category', 'category');
    productStore.createIndex('price', 'price');
    productStore.createIndex('isActive', 'isActive');
    productStore.createIndex('tags', 'tags', { multiEntry: true }); // Array values
    
    // Compound indexes for filtering
    productStore.createIndex('categoryPrice', ['category', 'price']);
    productStore.createIndex('activeCategory', ['isActive', 'category']);
  }
};
```

### Index Design Best Practices

```typescript
const optimizedSchema = (db: IDBDatabase) => {
  if (!db.objectStoreNames.contains('orders')) {
    const orderStore = db.createObjectStore('orders', { keyPath: 'id', autoIncrement: true });
    
    // Index frequently queried fields
    orderStore.createIndex('customerId', 'customerId');      // Filter by customer
    orderStore.createIndex('status', 'status');              // Filter by status
    orderStore.createIndex('createdAt', 'createdAt');        // Date-based queries
    orderStore.createIndex('totalAmount', 'totalAmount');    // Price range queries
    
    // Compound indexes for common query patterns
    orderStore.createIndex('customerStatus', ['customerId', 'status']);
    orderStore.createIndex('statusDate', ['status', 'createdAt']);
    orderStore.createIndex('customerDate', ['customerId', 'createdAt']);
    
    // Multi-entry index for array fields
    orderStore.createIndex('productIds', 'productIds', { multiEntry: true });
  }
};

// Query examples that benefit from these indexes
const getCustomerOrders = async (customerId: number, status?: string) => {
  const store = dbAPI.query('orders', 'readonly');
  
  if (status) {
    // Uses compound index 'customerStatus'
    return await store.index('customerStatus').getAll([customerId, status]);
  } else {
    // Uses simple index 'customerId'
    return await store.index('customerId').getAll(customerId);
  }
};
```

## Database Inspection and Management

### Inspecting Database Structure

```typescript
class DatabaseInspector {
  constructor(private dbAPI: IndexedDBAsyncAPI) {}

  getInfo() {
    if (!this.dbAPI.db) {
      throw new Error('Database not opened');
    }

    const db = this.dbAPI.db;
    const info = {
      name: db.name,
      version: db.version,
      objectStores: []
    };

    for (const storeName of db.objectStoreNames) {
      const transaction = db.transaction(storeName, 'readonly');
      const store = transaction.objectStore(storeName);
      
      const storeInfo = {
        name: store.name,
        keyPath: store.keyPath,
        autoIncrement: store.autoIncrement,
        indexes: []
      };

      for (const indexName of store.indexNames) {
        const index = store.index(indexName);
        storeInfo.indexes.push({
          name: index.name,
          keyPath: index.keyPath,
          unique: index.unique,
          multiEntry: index.multiEntry
        });
      }

      info.objectStores.push(storeInfo);
    }

    return info;
  }

  async getStoreCounts() {
    if (!this.dbAPI.db) {
      throw new Error('Database not opened');
    }

    const counts: Record<string, number> = {};
    
    for (const storeName of this.dbAPI.db.objectStoreNames) {
      const store = this.dbAPI.query(storeName, 'readonly');
      counts[storeName] = await (store as any).count();
    }

    return counts;
  }

  async getStoreStatistics() {
    const info = this.getInfo();
    const counts = await this.getStoreCounts();
    
    return {
      databaseInfo: info,
      recordCounts: counts,
      totalRecords: Object.values(counts).reduce((sum, count) => sum + count, 0)
    };
  }
}

// Usage
const inspector = new DatabaseInspector(dbAPI);
const dbInfo = inspector.getInfo();
console.log('Database structure:', dbInfo);

const stats = await inspector.getStoreStatistics();
console.log('Database statistics:', stats);
```

### Connection Management

```typescript
class DatabaseManager {
  private dbAPI: IndexedDBAsyncAPI | null = null;
  private isOpening = false;

  constructor(
    private dbName: string,
    private schema: (db: IDBDatabase) => void,
    private version: number
  ) {}

  async ensureOpen(): Promise<IndexedDBAsyncAPI> {
    if (this.dbAPI?.db) {
      return this.dbAPI;
    }

    if (this.isOpening) {
      // Wait for existing open operation
      while (this.isOpening) {
        await new Promise(resolve => setTimeout(resolve, 10));
      }
      if (this.dbAPI?.db) {
        return this.dbAPI;
      }
    }

    this.isOpening = true;
    try {
      this.dbAPI = new IndexedDBAsyncAPI(this.dbName, this.schema, this.version);
      await this.dbAPI.open();
      return this.dbAPI;
    } finally {
      this.isOpening = false;
    }
  }

  async close(): Promise<void> {
    if (this.dbAPI?.db) {
      this.dbAPI.db.close();
      this.dbAPI = null;
    }
  }

  async isOpen(): Promise<boolean> {
    return !!(this.dbAPI?.db);
  }

  async getDatabase(): Promise<IndexedDBAsyncAPI | null> {
    return this.dbAPI;
  }
}

// Usage
const dbManager = new DatabaseManager('my-app', schema, 1);

// Ensure database is open before operations
const db = await dbManager.ensureOpen();
const store = db.query('users');
```

## Database Migration Strategies

### Safe Migration Patterns

```typescript
class DatabaseMigrator {
  constructor(
    private dbName: string,
    private targetVersion: number
  ) {}

  // Migration from version 1 to 2
  private migrateV1ToV2(db: IDBDatabase) {
    // Add posts object store
    if (!db.objectStoreNames.contains('posts')) {
      const postStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
      postStore.createIndex('userId', 'userId');
      postStore.createIndex('createdAt', 'createdAt');
    }
  }

  // Migration from version 2 to 3
  private migrateV2ToV3(db: IDBDatabase) {
    // Add index to existing store
    const transaction = db.transaction(['users'], 'versionchange');
    const userStore = transaction.objectStore('users');
    
    if (!userStore.indexNames.contains('lastLoginAt')) {
      userStore.createIndex('lastLoginAt', 'lastLoginAt');
    }
  }

  // Migration from version 3 to 4
  private migrateV3ToV4(db: IDBDatabase) {
    // Add new object store
    if (!db.objectStoreNames.contains('notifications')) {
      const notificationStore = db.createObjectStore('notifications', { 
        keyPath: 'id', 
        autoIncrement: true 
      });
      notificationStore.createIndex('userId', 'userId');
      notificationStore.createIndex('isRead', 'isRead');
      notificationStore.createIndex('createdAt', 'createdAt');
    }
  }

  // Comprehensive migration handler
  getMigrationSchema() {
    return (db: IDBDatabase) => {
      const currentVersion = db.version;
      
      // Always ensure base schema exists
      if (!db.objectStoreNames.contains('users')) {
        const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
        userStore.createIndex('email', 'email', { unique: true });
        userStore.createIndex('name', 'name');
      }

      // Apply incremental migrations
      if (currentVersion < 2) {
        this.migrateV1ToV2(db);
      }
      
      if (currentVersion < 3) {
        this.migrateV2ToV3(db);
      }
      
      if (currentVersion < 4) {
        this.migrateV3ToV4(db);
      }
    };
  }

  async migrate(): Promise<IndexedDBAsyncAPI> {
    const dbAPI = new IndexedDBAsyncAPI(
      this.dbName, 
      this.getMigrationSchema(), 
      this.targetVersion
    );
    
    await dbAPI.open();
    return dbAPI;
  }
}

// Usage
const migrator = new DatabaseMigrator('my-app-db', 4);
const dbAPI = await migrator.migrate();
```

### Data Migration

```typescript
class DataMigrator {
  constructor(private dbAPI: IndexedDBAsyncAPI) {}

  // Migrate data structure changes
  async migrateUserData() {
    const userStore = this.dbAPI.query('users');
    const cursor = await (userStore as any).openCursor();

    for await (const record of cursor) {
      const user = record.value;
      let needsUpdate = false;

      // Example: Split fullName into firstName and lastName
      if (user.fullName && !user.firstName) {
        const nameParts = user.fullName.split(' ');
        user.firstName = nameParts[0] || '';
        user.lastName = nameParts.slice(1).join(' ') || '';
        delete user.fullName;
        needsUpdate = true;
      }

      // Example: Convert string dates to Date objects
      if (typeof user.createdAt === 'string') {
        user.createdAt = new Date(user.createdAt);
        needsUpdate = true;
      }

      // Example: Add default values for new fields
      if (user.preferences === undefined) {
        user.preferences = {
          theme: 'light',
          notifications: true
        };
        needsUpdate = true;
      }

      if (needsUpdate) {
        await (userStore as any).put(user);
      }
    }
  }

  // Batch data migration with progress tracking
  async migrateDataWithProgress(
    onProgress: (current: number, total: number) => void
  ) {
    const userStore = this.dbAPI.query('users', 'readonly');
    const total = await (userStore as any).count();
    
    const writeStore = this.dbAPI.query('users');
    const cursor = await (userStore as any).openCursor();

    let processed = 0;
    const batch = [];
    const BATCH_SIZE = 100;

    for await (const record of cursor) {
      const user = record.value;
      
      // Apply transformations
      const transformedUser = this.transformUser(user);
      
      if (transformedUser !== user) {
        batch.push(transformedUser);
      }

      processed++;

      // Process batch
      if (batch.length >= BATCH_SIZE) {
        await this.processBatch(writeStore, batch);
        batch.length = 0;
      }

      // Report progress
      if (processed % 10 === 0) {
        onProgress(processed, total);
      }
    }

    // Process remaining items
    if (batch.length > 0) {
      await this.processBatch(writeStore, batch);
    }

    onProgress(total, total);
  }

  private transformUser(user: any): any {
    const transformed = { ...user };
    
    // Apply transformations here
    if (typeof transformed.settings === 'string') {
      try {
        transformed.settings = JSON.parse(transformed.settings);
      } catch {
        transformed.settings = {};
      }
    }

    return transformed;
  }

  private async processBatch(store: any, batch: any[]) {
    await Promise.all(
      batch.map(item => store.put(item))
    );
  }
}
```

## Database Utilities

### Backup and Restore Operations

```typescript
class DatabaseBackup {
  constructor(private dbAPI: IndexedDBAsyncAPI) {}

  async createBackup(options: {
    includeStores?: string[];
    excludeStores?: string[];
    dateRange?: { from: Date; to: Date };
  } = {}): Promise<string> {
    const { includeStores, excludeStores, dateRange } = options;
    
    if (!this.dbAPI.db) {
      throw new Error('Database not opened');
    }

    const backup: any = {
      metadata: {
        databaseName: this.dbAPI.db.name,
        version: this.dbAPI.db.version,
        createdAt: new Date().toISOString(),
        stores: []
      },
      data: {}
    };

    // Determine which stores to backup
    let storesToBackup = [...this.dbAPI.db.objectStoreNames];
    
    if (includeStores) {
      storesToBackup = storesToBackup.filter(name => includeStores.includes(name));
    }
    
    if (excludeStores) {
      storesToBackup = storesToBackup.filter(name => !excludeStores.includes(name));
    }

    // Backup each store
    for (const storeName of storesToBackup) {
      const store = this.dbAPI.query(storeName, 'readonly');
      let data;

      if (dateRange && this.hasDateIndex(storeName)) {
        // Use date range if store has date index
        const keyRange = IDBKeyRange.bound(dateRange.from, dateRange.to);
        data = await (store as any).index('createdAt').getAll(keyRange);
      } else {
        data = await (store as any).getAll();
      }

      backup.data[storeName] = data;
      backup.metadata.stores.push({
        name: storeName,
        recordCount: data.length
      });
    }

    return JSON.stringify(backup);
  }

  async restoreBackup(backupData: string, options: {
    clearExisting?: boolean;
    mergeStrategy?: 'overwrite' | 'skip' | 'merge';
  } = {}): Promise<void> {
    const { clearExisting = false, mergeStrategy = 'overwrite' } = options;
    
    const backup = JSON.parse(backupData);
    
    // Validate backup format
    if (!backup.metadata || !backup.data) {
      throw new Error('Invalid backup format');
    }

    // Clear existing data if requested
    if (clearExisting) {
      for (const storeName of Object.keys(backup.data)) {
        const store = this.dbAPI.query(storeName);
        await (store as any).clear();
      }
    }

    // Restore data
    for (const [storeName, storeData] of Object.entries(backup.data)) {
      await this.restoreStoreData(storeName, storeData as any[], mergeStrategy);
    }
  }

  private async restoreStoreData(
    storeName: string, 
    data: any[], 
    mergeStrategy: 'overwrite' | 'skip' | 'merge'
  ) {
    const store = this.dbAPI.query(storeName);

    for (const item of data) {
      switch (mergeStrategy) {
        case 'overwrite':
          await (store as any).put(item);
          break;
          
        case 'skip':
          const existing = await (store as any).get(item.id);
          if (!existing) {
            await (store as any).add(item);
          }
          break;
          
        case 'merge':
          const existingItem = await (store as any).get(item.id);
          if (existingItem) {
            const merged = { ...existingItem, ...item };
            await (store as any).put(merged);
          } else {
            await (store as any).add(item);
          }
          break;
      }
    }
  }

  private hasDateIndex(storeName: string): boolean {
    if (!this.dbAPI.db) return false;
    
    const transaction = this.dbAPI.db.transaction(storeName, 'readonly');
    const store = transaction.objectStore(storeName);
    
    return store.indexNames.contains('createdAt') || 
           store.indexNames.contains('updatedAt') ||
           store.indexNames.contains('timestamp');
  }
}

// Usage
const backup = new DatabaseBackup(dbAPI);

// Create backup
const backupData = await backup.createBackup({
  excludeStores: ['temp_data', 'cache'],
  dateRange: {
    from: new Date('2024-01-01'),
    to: new Date('2024-12-31')
  }
});

// Save backup to file
const blob = new Blob([backupData], { type: 'application/json' });
const url = URL.createObjectURL(blob);
const link = document.createElement('a');
link.href = url;
link.download = `database-backup-${new Date().toISOString().split('T')[0]}.json`;
link.click();

// Restore backup
await backup.restoreBackup(backupData, {
  clearExisting: false,
  mergeStrategy: 'merge'
});
```

Database operations form the foundation of your IndexedDB application. Understanding these patterns will help you build robust, scalable data management solutions.

For more advanced topics, explore:
- [CRUD Operations](CRUD-Operations) for data manipulation
- [Performance Optimization](Performance-Optimization) for scaling strategies
- [Schema Management](Schema-Management) for advanced schema design
- [Troubleshooting](Troubleshooting) for common database issues
